# Phytos construits par le serveur : conception

Exigences : `brainstorm_phytos_auto.md`, avec les décisions Q1 (le build tourne en administrateur), Q5 (le serveur
numérote) et Q7 (une tâche planifiée de Dokploy). Ce document dit **comment**. Il ne contient pas de code.

## 1. Vue d'ensemble

```
          Dokploy : tâche planifiée « phytos », lundi 01:00 UTC
                                  │  docker exec builder ./lexicon-cli server build phytos
                                  ▼
┌──────────────────────────── pile docker-compose.server.yml ─────────────────────────────┐
│                                                                                         │
│  builder (nouveau, même image que loader)            loader (existant)                  │
│  ┌───────────────────────────────┐                   ┌──────────────────────────┐       │
│  │ Server::Build                 │  1. graine        │ server watch (300 s)     │       │
│  │  ├ Seeder ─────────────────────┼──────────┐       │  Loader.sync             │       │
│  │  ├ ship (check, run, check,   │          │       │   + groupes « together » │       │
│  │  │        package)            │          │       │  BundleAssembler         │       │
│  │  ├ Designation (index, groupe)│          │       │  StatusFile              │       │
│  │  ├ BuildJournal ──────────────┼────┐     │       │  BuildWatch (âge, mail)  │       │
│  │  └ Notifier (SMTP) ───────────┼─┐  │     │       └────────────┬─────────────┘       │
│  └──────────────┬────────────────┘ │  │     │                    │                     │
│     raw/, out/  │  /packages (rw)  │  │     ▼                    ▼                     │
│     (volumes)   └──────────────────┼──┼─► db : lexicon_build   db : lexicon            │
│                                    │  │       (build)          (servie) + lexicon_meta │
│                                    │  └────────────────────────► lexicon_meta.builds   │
│                                    ▼                                  ▲                │
│                             mail (SMTP)                    api : /admin/builds          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

**Principe : rien de neuf côté mise en service.** Le builder fait sur le serveur ce que `ship` fait sur un poste.
Il construit dans une base à part, empaquette dans le dépôt servi (`/packages`) et désigne. Le loader existant met
en service avec tous ses garde-fous (Checker, Swapper, retour arrière automatique).

Ce qui est nouveau :

| Pièce | Rôle | Exigences |
|---|---|---|
| service `builder` | conteneur au repos, où Dokploy lance le build | F1, Q7 |
| base `lexicon_build` | base de build, dans le même cluster que la base servie | F1.2 |
| `Server::Build` | enchaîne un job de build : verrou, graine, ship, désignation, journal, alerte | F1, F2, F3 |
| `Server::Seeder` | charge dans `lexicon_build` les paquets en service dont un jeu à construire a besoin | F2.3 |
| groupes `together` dans l'index | le loader met en service ensemble les paquets d'un même groupe | F2.2 |
| numérotation par le dépôt servi | `next_version` tient compte des versions de la production ; la publication refuse un numéro pris | F5.2, F5.3, Q5 |
| `lexicon_meta.builds` | journal des builds, lu par l'API | F4.2 |
| `Notifier` | mail SMTP en cas d'échec, de retenue ou de silence | F4.1, F4.3 |
| `BuildWatch` (dans `server watch`) | alerte si aucun build n'a abouti depuis 8 jours | F4.3 |
| `/admin/builds` (API) | page d'état réservée aux administrateurs | F4.2, Q8 |
| plafond des dérogations | `LEXICON_DEROGATIONS_MAX_NEW` dans `Phytosanitary::Derogations` | F3.2 |

## 2. Déploiement

### 2.1 Service `builder`

Il est ajouté à `docker-compose.server.yml`. Il utilise la même image que `loader` (`build: context: .`), qui a
déjà PostGIS, GDAL, rsync, poppler, Tesseract, PyMuPDF et DuckDB.

```yaml
builder:
  build: { context: . }
  restart: unless-stopped
  entrypoint: ["sleep", "infinity"]       # au repos : Dokploy y lance le build par docker exec
  environment:
    POSTGRES_HOST: db
    POSTGRES_NAME: lexicon_build          # base de build ; la base servie s'appelle lexicon
    POSTGRES_USER: lexicon                # Q1 : administrateur, comme le loader
    POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?}
    LEXICON_SERVER_DATABASE_URL: postgres://lexicon:${POSTGRES_PASSWORD:?}@db:5432/lexicon
    LEXICON_PACKAGES_ROOT: /packages      # le dépôt servi : le builder y empaquette directement (§4)
    ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY:-}
    LEXICON_DEROGATIONS_MAX_NEW: ${LEXICON_DEROGATIONS_MAX_NEW:-20}
    LEXICON_SMTP_URL: ${LEXICON_SMTP_URL:-}
    LEXICON_MAIL_FROM: ${LEXICON_MAIL_FROM:-}
    LEXICON_ALERT_TO: ${LEXICON_ALERT_TO:-}
  volumes:
    - ${LEXICON_PACKAGES_DIR:?}:/packages
    - lexicon_build_raw:/lexicon/raw      # dérogations et fichiers datés, gardés d'une semaine à l'autre (F1.3)
  depends_on: { db: { condition: service_healthy } }
  networks: [lexicon]                     # sortie internet par le réseau par défaut de Docker
```

- **Même utilisateur que le loader** dans le conteneur. Les fichiers écrits dans `/packages` ont donc les
  propriétaires et les droits que le loader et le serveur de fichiers attendent (paquet ouvert : lisible par tous ;
  réservé : `D700,F600`).
- **Pas de `out/` persistant** : les paquets vont directement dans `/packages` (§4). Les bundles filtrés ne sont pas
  l'affaire du builder.
- **`loader` reçoit en plus** `LEXICON_SMTP_URL`, `LEXICON_MAIL_FROM` et `LEXICON_ALERT_TO`, pour `BuildWatch`.

### 2.2 Base `lexicon_build`

Elle est dans le même cluster que la base servie (`db`), comme base séparée. La garde existante
(`LEXICON_SERVER_DATABASE_URL` ≠ URL de build) reste valable, puisque les noms de base diffèrent. `Server::Build` la
crée au premier lancement (`CREATE DATABASE lexicon_build` puis `CREATE EXTENSION postgis`) en se connectant à
`postgres`.

Pourquoi le même cluster : les phytos tiennent en quelques centaines de Mo et le build dure quelques minutes, la nuit.
Un second Postgres immobiliserait de la mémoire toute la semaine. Si un jour le serveur construit des jeux lourds
(SIRENE, cadastre), on passera à un conteneur de build à part, sans rien changer au reste.

### 2.3 Tâche planifiée Dokploy (Q7)

Dans Dokploy, application `osfarm_lexicon` (compose), onglet Schedules :

| Champ | Valeur |
|---|---|
| Service | `builder` |
| Commande | `./lexicon-cli server build phytos` |
| Cron | `0 1 * * 1` (lundi 01:00 UTC, soit 02:00 en hiver et 03:00 en été à Paris) |

Dokploy garde l'historique et la sortie de chaque lancement. La commande sort avec un code non nul quand le build
échoue ou est retenu : Dokploy marque alors le lancement en échec. Ce n'est qu'un complément : l'alerte qui fait foi
est le mail (§7).

### 2.4 Premier remplissage de `raw/` (Q6)

Avant la première nuit, on copie une fois `raw/phytosanitary/derogations/` du poste du bureau dans le volume
`lexicon_build_raw`, par `rsync`. Cette copie, lancée par David, comprend les PDF et les `<sha>.ocr.json` du
2026-12-18. Sans elle, le serveur relirait tous les PDF encore sur la page : environ 35 appels à Haiku, quelques
centimes, mais ce serait aussi au-dessus du plafond de 20 (F3.2), donc une première nuit retenue.
`phytosanitary_substances` n'a pas besoin de copie : ses fichiers sont datés du jour et retéléchargés.

## 3. Jobs de build

Un fichier `resources/server_builds.yml` décrit ce que le serveur construit. Le nom du job est l'argument de
`server build` :

```yaml
phytos:
  build: [phytosanitary, phytosanitary_substances]   # dans cet ordre
  rebuild_after:                                     # refait quand l'un des jeux nommés change
    prices: [phytosanitary]
  together:                                          # mis en service ensemble, ou pas du tout (F2.2)
    - [phytosanitary, prices]
  max_age_days: 8                                    # BuildWatch : silence au-delà (F4.3)
```

- **`build`** : chaque jeu passe par les étapes de `ship` (Declarations, Build, Built data, Packages).
- **`rebuild_after`** : `prices` n'est refait que si `phytosanitary` a pris une version nouvelle. Une semaine sans
  changement ne produit donc ni `phytosanitary` ni `prices` (F1.4).
- **`together`** : le couple est désigné en un seul groupe (§5).
- `rd_agri` lit `phytosanitary` pendant sa normalisation, mais seulement pour vérifier qu'une table n'est pas vide.
  Il ne fait pas partie du job (Q2 : rien à refaire).

## 4. Numérotation par le serveur (Q5)

**Règle : le dépôt servi est le seul registre des numéros.** Un numéro qu'il connaît est pris. Elle vaut pour
**tous** les paquets, pas seulement les phytos : c'est elle qui règle aussi la numérotation entre les deux postes
(Q4 de la note de reprise).

### 4.1 Sur le serveur

Le builder empaquette avec `LEXICON_PACKAGES_ROOT=/packages` : son `Packaging::Repository` **est** le dépôt servi.

- `next_version` voit toutes les versions publiées, y compris celles des postes : aucun numéro n'est pris deux fois.
- `Builder#build` compare le nouveau paquet au dernier du dépôt servi. Une semaine sans changement ne pose donc
  pas de version (F1.4), même si la dernière version a été publiée depuis un poste.
- Le paquet s'écrit dans `/packages/<nom>/.building-<version>/`, puis il est renommé, le manifeste en dernier
  (comme aujourd'hui). Une version sans manifeste n'existe pas pour le loader.
- La publication se réduit à la désignation (§5). Il n'y a rien à copier.

### 4.2 Sur un poste

- `Repository#next_version(name, date)` prend aussi les rangs des versions de la production. Il les lit dans l'index
  public `https://lexicon-packages.osfarm.org/index.json` (`LEXICON_PRODUCTION_INDEX_URL`), en HTTPS et sans
  clé : il marche dans le conteneur, qui n'a pas l'agent SSH. L'index public liste aussi les paquets réservés (pas
  leur contenu).
- **Index injoignable** : `package` le dit en jaune et numérote sur le seul dépôt local. Le garde-fou de la
  publication (ci-dessous) rattrape une collision.
- `Publisher#publish` refuse d'envoyer `nom@version` si le dépôt cible a déjà cette version avec un manifeste
  différent (`structure_hash` ou condensés des tables). Le message dit : « numéro pris par le serveur : refaire
  `package` ». Aujourd'hui, rsync écraserait la version en place.
- `Publisher#designate` refuse de désigner une version plus ancienne que la version désignée (F5.3), sauf avec
  `--force`, qui sert pour un retour arrière voulu.

## 5. Mise en service ensemble : groupes de l'index

La boucle `server watch` met en service chaque paquet désigné séparément. Si `phytosanitary` passait seul, la clé
étrangère de `prices` vers ses produits pourrait le faire refuser. Pour l'éviter :

- **Index** : une entrée peut porter `"together": "<identifiant>"`, écrit par le builder dans la même écriture
  atomique pour `phytosanitary` et `prices` :
  ```json
  "phytosanitary": { "current": "2026.12.21.1", "versions": [...], "together": "build-42" },
  "prices":        { "current": "2026.12.21.1", "versions": [...], "together": "build-42" }
  ```
- **Loader** : `Loader#sync` sans cible groupe les paquets à mettre en service par leur valeur `together`, et
  passe chaque groupe comme `sync(group, together: true)`. Un paquet sans groupe passe seul, comme aujourd'hui.
- **Poste** : `publish a b --together` écrit le même champ. `ship` le pose quand il publie un couple lié par une clé
  étrangère.
- La valeur reste dans l'index après la mise en service. Une version plus récente d'un seul des deux, publiée sans
  groupe, efface le champ de son entrée.

Le builder n'appelle pas le loader lui-même : il désigne, puis attend que `status.json` montre les deux versions en
service, ou un refus (`last_failures`). C'est ce que fait déjà `deliver` dans `ship`. Le délai est de 15 minutes :
c'est l'intervalle de `watch` (5 minutes) et le temps du swap.

## 6. Déroulé d'un build

```
server build phytos
 │
 ├─ 0. verrou consultatif pg (clé propre aux builds) ; déjà pris → sortie « déjà en cours », pas d'alerte
 ├─ 1. journal : builds(id, job, started_at, state = running)
 ├─ 2. base lexicon_build : créée si absente
 │
 ├─ 3. pour chaque jeu de build (phytosanitary, puis phytosanitary_substances) :
 │     ├─ Declarations (check --static)                          échec → failed
 │     ├─ Build : collect, load, normalize                       source injoignable, fichier court,
 │     │                                                         plafond dérogations → failed / held
 │     ├─ Built data (check, check_baseline.yml)                 baisse de volume → held
 │     └─ Packages → /packages ; « unchanged » → rien à désigner
 │     un jeu en échec n'empêche pas l'autre (substances ne dépend pas de phytosanitary)
 │
 ├─ 4. rebuild_after : phytosanitary a une version nouvelle ?
 │     ├─ oui → Seeder : lexicon_build reçoit les versions en service des dépendances de prices
 │     │        (fertilizers, seeds, phytosanitary_prices, fuel_prices, technical_workflows, variants, …)
 │     │        puis ship prices (étapes 3) contre ces tables et le phytosanitary tout juste construit
 │     └─ non → rien
 │
 ├─ 5. désignation : une seule écriture de l'index ; groupe together {phytosanitary, prices}
 ├─ 6. attente : status.json montre les versions en service, ou un refus
 ├─ 7. journal : state = ok | unchanged | held | failed, versions, rapport
 └─ 8. Notifier : mail si held ou failed (F4.1) ; code de sortie 0 seulement pour ok et unchanged
```

### 6.1 Seeder

`Server::Seeder` charge dans `lexicon_build` les paquets en service dont un jeu a besoin. Il reprend les pièces du
loader, `Stager` et `Swapper`, construites sur la connexion de `lexicon_build`, avec le dépôt `/packages`. Il ne
crée pas de `lexicon_meta` dans `lexicon_build`.

- **Ce qu'il charge** : la fermeture des `depends_on` du dernier manifeste de `prices`, les clés étrangères
  comprises (`units`, `variants`, …). Le dernier manifeste est la source de vérité, ce qui évite une liste à
  entretenir.
- **Le jeu à construire n'est jamais semé** : `phytosanitary` vient de l'étape 3, `prices` est refait.
- **Paquets réservés** : le builder tourne sous le propriétaire des paquets (Q1). Il lit
  `phytosanitary_prices`, `fertilizers` et `seeds` (`D700,F600`). Les tables restent dans `lexicon_build`, qui
  n'est pas servie.
- **Tables déjà à la bonne version** (journal `lexicon_build.lexicon_seed`, version par paquet) : elles ne sont pas
  rechargées. Une semaine ordinaire ne recharge que ce qui a changé.

### 6.2 Plafond des dérogations (F3.2)

`Phytosanitary::Derogations#collect` compte les PDF sans `<sha>.ocr.json` avant le premier appel à Haiku. S'ils
sont plus de `LEXICON_DEROGATIONS_MAX_NEW` (20 par défaut, Q4), il ne lit rien, garde les PDF téléchargés et lève
`Derogations::TooManyNew`. `Server::Build` classe le jeu en **held**. C'est le même mécanisme que
`LEXICON_BSV_MAX_NEW`. Pour débloquer, on lance une fois le build avec un plafond plus haut, depuis Dokploy ou à la
main dans le conteneur.

### 6.3 EIQ et HRAC injoignables (F3.1)

`PhytosanitarySubstances#collect` : si Cornell ou HRAC ne répond pas et qu'un fichier plus ancien existe dans
`raw/`, il garde le plus récent et ajoute un **avertissement** au rapport. `load` lit déjà `latest(...)`. Sans
fichier plus ancien, c'est **failed**. Un avertissement envoie aussi un mail, mais le build n'échoue pas (§7).

## 7. États, journal et alertes

### 7.1 États d'un build

| État | Sens | Mis en service | Mail |
|---|---|---|---|
| `ok` | au moins une version nouvelle mise en service | oui | non (un avertissement en déclenche un) |
| `unchanged` | rien n'a changé dans les sources | — | non |
| `held` | un garde-fou a retenu un jeu (plafond, baisse de volume, refus du loader) | non pour ce jeu | oui |
| `failed` | erreur (source injoignable, exception, base) | non pour ce jeu | oui |
| `running` depuis plus de 2 h | build bloqué | — | oui, par `BuildWatch` |

L'état du build est le pire de ses jeux. Chaque jeu a son propre état dans le rapport.

### 7.2 Table `lexicon_meta.builds`

Elle est créée par `Meta#setup` comme les autres tables, et elle est lisible par le rôle de l'API (ses privilèges
par défaut couvrent `lexicon_meta`).

| Colonne | Type | |
|---|---|---|
| `id` | bigserial | |
| `job` | text | `phytos` |
| `started_at`, `finished_at` | timestamptz | |
| `state` | text | `running`, `ok`, `unchanged`, `held`, `failed` |
| `tool_revision` | text | commit du code (variable `SOURCE_COMMIT` de Dokploy, sinon `VERSION`) |
| `report` | jsonb | par jeu : état, étape, cause en une phrase, version produite, avertissements ; pour `phytosanitary` : dérogations gardées, nouvelles, échues depuis le build précédent, refusées (identifiant, produit, motif) |
| `alerted_at` | timestamptz | mail envoyé ; évite les doublons |

On garde 52 lignes par job, soit un an.

### 7.3 Notifier (F4.1)

`Lexicon::Notifier` envoie un mail en texte brut par `net-smtp`, avec `LEXICON_SMTP_URL`
(`smtps://user:pass@host:465`, le même format que l'API), `LEXICON_MAIL_FROM` et `LEXICON_ALERT_TO`.

- **Objet** : `[Lexicon] phytos : held (phytosanitary : 27 PDF nouveaux, plafond 20)`.
- **Corps** : l'état par jeu, la cause, ce qui reste en service (version et date), et le lien
  `https://lexicon.osfarm.org/admin/builds/<id>`.
- **Sans SMTP configuré** : le build l'écrit dans sa sortie. La page d'état et Dokploy montrent quand même l'échec.
- **Q3, compte rendu à chaque version** : pas de mail quand tout va bien. Le rapport des dérogations est sur la page.

### 7.4 BuildWatch (F4.3)

À chaque tour de `server watch`, pour chaque job de `resources/server_builds.yml` :

- dernier `finished_at` en `ok` ou `unchanged` plus vieux que `max_age_days` ;
- ou un `running` depuis plus de 2 h.

Dans ces deux cas, il envoie un mail et note `alerted_at`, une fois par jour au plus. Ce cas couvre la tâche
Dokploy supprimée, le conteneur `builder` arrêté et le serveur redémarré qui a perdu la planification.

### 7.5 Page `/admin/builds` (API, F4.2, Q8)

C'est une page réservée aux administrateurs, à côté de `/admin` (membres).

- **Par job** : le dernier build, son état, sa durée, les versions mises en service, puis l'historique (52 lignes).
- **Détail d'un build** (`/admin/builds/<id>`) : le rapport par jeu, les dérogations nouvelles, échues et refusées,
  et les avertissements.
- **Lecture seule**, sur `lexicon_meta.builds`. L'API n'écrit rien et ne déclenche rien.
- **Côté public, rien de neuf** : `status.json` et le catalogue donnent déjà la date de chaque version en service.

## 8. Cohabitation avec les postes (F5)

| Cas | Comportement |
|---|---|
| `ship phytosanitary` depuis un poste un lundi après-midi | `next_version` lit l'index de la production et prend `.2` si le serveur a pris `.1`. Le paquet passe par la pile locale, puis `publish --production`. Le builder de la semaine suivante le compare comme dernier paquet du dépôt. |
| Poste sans réseau | le paquet est numéroté sur le seul dépôt local. `publish --production` refuse un numéro pris : on refait `package`. |
| `ship prices` depuis un poste le lundi | construit contre le `phytosanitary` de la base du poste. Si celui-ci est plus ancien que celui en service, `prices` passe sans erreur (il ne prend que les produits qui existent), mais il est `stale` : la routine du lundi doit alors commencer par `server sync` local ou `ship phytosanitary --no-build`, ou laisser le serveur refaire `prices` (voir Q-D2). |
| Retour arrière | `server rollback phytosanitary` remet la version d'avant. Si `prices` du même groupe la référence, le loader le dit : on fait le retour arrière du groupe, `server rollback phytosanitary prices --together`. Lot 2, voir §9. |

La routine du lundi (`doc/datasources/intrants.md`) ne contient plus `ship phytosanitary`. Elle garde
`ship prices` en dernier.

## 9. Lots

| Lot | Contenu | Tests |
|---|---|---|
| **1. Numérotation** | `next_version` avec l'index de la production ; refus d'un numéro pris ; refus de désigner une version plus ancienne | `repository_test`, `publisher_test` (dépôt cible local) |
| **2. Groupes together** | champ `together` de l'index ; `Loader#sync` par groupes ; `publish --together` ; retour arrière d'un groupe | `loader_test` (base jetable existante) : un couple dont la clé étrangère casse seule passe ensemble |
| **3. Plafond et repli** | `LEXICON_DEROGATIONS_MAX_NEW` ; repli EIQ et HRAC sur le dernier fichier, avec avertissement | `phytosanitary_test`, `phytosanitary_substances_test` |
| **4. Build** | `resources/server_builds.yml`, `Server::Build`, `Server::Seeder`, `lexicon_meta.builds`, `server build JOB` | base jetable : seed, build d'un petit jeu de test, désignation, états |
| **5. Alertes** | `Notifier`, `BuildWatch` dans `server watch` | SMTP factice (`Net::SMTP` remplacé), horloge injectée |
| **6. API** | `/admin/builds` et son détail | lexicon-rest-api, tests sur une base de test |
| **7. Déploiement** | service `builder`, variables, volume ; copie de `raw/` ; tâche Dokploy ; `doc/PUBLICATION.md` (nouvelle section) ; routine du lundi | à la main : `server build phytos` lancé une fois depuis Dokploy, puis une nuit réelle |

Les lots 1 à 3 servent aussi sans le builder : ils peuvent être fusionnés et déployés d'abord. Les lots 4 et 5
forment le cœur du builder. Le lot 6 se fait dans l'API et peut venir après la première nuit réelle : le mail suffit
pour démarrer.

## 10. Critères d'acceptation (brainstorm §5) et vérification

| # | Critère | Vérification |
|---|---|---|
| 1 | lundi matin, `phytosanitary` du jour, `prices` non stale | `status.json` ; `builds` en `ok` |
| 2 | semaine sans changement : rien | `builds` en `unchanged` ; aucune version ; aucun mail |
| 3 | source coupée : rien de publié, un mail | lot 4 : URL E-Phy remplacée par une adresse injoignable dans la base jetable ; en vrai : une nuit avec une variable de test |
| 4 | plafond à 1 et 2 PDF nouveaux : aucun appel à Haiku | lot 3 |
| 5 | produit retiré avec un prix : le couple passe | lot 2 |
| 6 | poste et serveur le même jour : deux numéros | lot 1 |
| 7 | retour arrière : `prices` cohérent | lot 2 |

## 11. Décisions prises ici et points restants

Décidé dans ce document (à confirmer à la relecture) :

- **Q2** : `rd_agri` n'est pas refait.
- **Q3** : pas de mail quand tout va bien ; le compte rendu est sur la page.
- **Q4** : plafond à 20 PDF.
- **Q6** : `raw/` est copié depuis le bureau une fois.
- **Q8** : page réservée aux administrateurs.
- **Q5 étendue** : la numérotation par le dépôt servi vaut pour tous les paquets.
- **Même cluster** Postgres pour `lexicon_build`.

Points restants :

- **Q-D1** : est-ce que Dokploy expose le commit déployé (`SOURCE_COMMIT`) dans l'environnement du conteneur ? Sinon,
  on le passe en argument de build de l'image. À vérifier dans Dokploy.
- **Q-D2** : quand le serveur a mis en service un `phytosanitary` plus récent que celui du poste, `ship prices`
  depuis le poste donne un `prices` `stale`. Deux solutions : le poste fait d'abord
  `server sync phytosanitary` sur sa pile depuis la production, ou la routine du lundi laisse `prices` au serveur
  (le job `phytos` le refait déjà). Le second est plus simple, mais `prices` doit alors lire des prix du lundi
  publiés après la nuit.
- **Q-D3** : faut-il pouvoir lancer `server build phytos` à la main depuis un poste (en SSH vers Dokploy), ou Dokploy
  (« Run now ») suffit-il ?
- **Q-D4** : le fuseau du cron de Dokploy : UTC supposé, à vérifier.

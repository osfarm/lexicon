# Mise à jour automatique des phytos sur le serveur : exigences (brainstorm du 2026-12-19)

Le 2026-12-18, on avait décidé de garder la collecte manuelle (`brainstorm_reprise_2026-12-18.md`). On revient
dessus **pour les phytos seulement** : le serveur `osfarm_lexicon` les construit et les met en service seul, sans
intervention. Ce document dit **quoi** faire, pas comment : la conception viendra ensuite (`/sc:design`).

## 1. Ce qui est en place (constaté le 2026-12-19)

- **`phytosanitary`** (ouvert, `schema_revision 2`) ne dépend d'aucun autre jeu. Ses sources :
  - les deux archives E-Phy de data.gouv.fr (XML et CSV) ;
  - la page des dérogations de 120 jours du ministère. Chaque PDF est gardé dans `raw/phytosanitary/derogations/`,
    jamais vidé, et n'est lu qu'une fois, par PyMuPDF et Tesseract puis Haiku 5.5 (`ANTHROPIC_API_KEY`) ;
  - `authorized` est calculé le jour du build, et `source_date` vient de la date de décision la plus récente.
  Son `raw/` pèse 186 Mo. Le build du 2026-12-18 a gardé 33 décisions et en a refusé 8 (contrôles de `Decision`).
- **`phytosanitary_substances`** (ouvert) ne dépend d'aucun autre jeu. Ses sources : E-Phy, l'EIQ de Cornell
  (`cornell.box.com`, avec un cookie jar) et HRAC (`hracglobal.com`). Les fichiers sont datés du jour. `load` refuse
  des fichiers trop courts (`MINIMUM`) avant de toucher aux tables. Un fichier injoignable se dépose aujourd'hui à
  la main. Dernier paquet : `2026.10.07.1`.
- **Dépendants de `phytosanitary`** :
  - `prices` : clé étrangère `master_phytosanitary_prices.reference_article_name` vers
    `registered_phytosanitary_products.id`. Le Swapper refuse une version qui casse cette clé (`a foreign key does
    not hold`) et laisse la précédente en service. `prices` est marqué `stale` après chaque nouvelle version de
    `phytosanitary`.
  - `rd_agri` le lit pendant sa normalisation (pas de clé étrangère).
- **`prices`** se construit à partir des tables de `fertilizers`, `seeds`, `phytosanitary_prices` (réservé aux
  adhérents), `fuel_prices`, `phytosanitary`, `technical_workflows`, `variants`, et de ses fichiers `data/prices/`.
- **Bundles suivis** qui contiennent `phytosanitary` : `ekylibre` et `fourmy`. Ils prennent seuls la version en
  service à chaque tour de `server watch`.
- **Serveur** : 12 cœurs, 30 Go de mémoire (19 disponibles), 457 Go de disque libre, une charge de 0,3. La pile
  `docker-compose.server.yml` (db, loader, packages, API, contribute, editor) est déployée par Dokploy. `ubuntu`
  n'a pas accès à Docker. Le serveur n'a **ni base de build, ni image de runner, ni `raw/`**.
- **Les postes** construisent avec `ship` (pile locale, puis `publish --production` lancé à la main). Le numéro de
  version `YYYY.MM.DD.N` est calculé à partir du seul dépôt local.

## 2. Décisions

| Question | Décision |
|---|---|
| Périmètre | `phytosanitary` et `phytosanitary_substances`. Pas `phytosanitary_prices` (marchands), ni le reste de la routine du lundi |
| Rythme | Une fois par semaine, **dans la nuit de dimanche à lundi** |
| Jusqu'où | **Tout automatique** : construire, contrôler, mettre en service. On n'est prévenu que si ça coince |
| `prices` | **Le serveur reconstruit `prices` aussi**, après `phytosanitary`, pour qu'il ne soit plus `stale` ni bloquant |
| Alertes | **Un mail** et **une page d'état de l'API** |
| Coût Haiku | **Un plafond par build** : au-delà de N PDF nouveaux, rien n'est envoyé et on est prévenu |
| Postes | **Les deux restent possibles** : un poste peut encore construire et publier `phytosanitary` à la main, en secours |
| Droits (Q1) | Le build tourne **en administrateur** : sous le propriétaire des paquets, comme le loader, il lit les paquets réservés |
| Numérotation (Q5) | **Le serveur numérote** : il attribue seul les numéros `YYYY.MM.DD.N`, y compris pour un paquet construit sur un poste |
| Lancement (Q7) | **Une tâche planifiée de Dokploy** lance le build ; aucune boucle de plus dans la pile |

## 3. Exigences fonctionnelles

### F1 : Construire sur le serveur
- F1.1 : chaque nuit de dimanche à lundi, le serveur collecte, charge, normalise, vérifie (`check`) et empaquette
  `phytosanitary`, puis `phytosanitary_substances`, sans personne.
- F1.2 : la construction ne touche pas la base servie (`lexicon`) : elle se fait dans une base à part sur le
  serveur, comme la règle qui interdit `LEXICON_SERVER_DATABASE_URL` = base de build.
- F1.3 : `raw/phytosanitary/derogations/` et les fichiers datés de `phytosanitary_substances` sont gardés sur le
  serveur, d'une semaine à l'autre : un PDF déjà lu n'est jamais relu.
- F1.4 : quand rien n'a changé, aucune version nouvelle (comme `package` aujourd'hui) et aucune alerte.

### F2 : Mettre en service sans personne
- F2.1 : un paquet qui passe `check` est mis en service par le loader existant, avec ses garde-fous : `Checker`
  avant et après staging, un échec laisse la version précédente en service.
- F2.2 : `phytosanitary` et `prices` reconstruit passent ensemble, dans une seule transaction (`--together`),
  pour que la clé étrangère tienne et que `prices` ne soit jamais `stale`.
- F2.3 : `prices` est reconstruit à partir des **paquets en service** de ses autres jeux (`fertilizers`, `seeds`,
  `phytosanitary_prices`, `fuel_prices`, `technical_workflows`, `variants`…), jamais en interrogeant les marchands
  depuis le serveur.
- F2.4 : les bundles `ekylibre` et `fourmy` prennent la nouvelle version au tour suivant de `server watch`. C'est
  déjà le cas, mais à vérifier après un build automatique.

### F3 : Garde-fous qui remplacent la validation humaine
- F3.1 : une source injoignable ou un fichier trop court ou mal formé (E-Phy, page des dérogations, EIQ, HRAC) ne
  publie rien et déclenche une alerte. Pour EIQ et HRAC, garder les derniers fichiers bons est acceptable, avec
  une alerte.
- F3.2 : plus de N PDF de dérogations nouveaux : rien n'est envoyé à Haiku, l'alerte le dit, et la version
  précédente reste en service. N est réglable, comme `LEXICON_BSV_MAX_NEW`.
- F3.3 : une baisse anormale du volume (`check`, `resources/check_baseline.yml`) bloque la publication.
- F3.4 : les dérogations refusées par `Decision` ne bloquent pas la publication, mais le rapport les liste.
- F3.5 : `authorized` reflète le jour du build. Une dérogation qui finit un mardi reste `authorized` jusqu'au
  lundi suivant : c'est accepté.

### F4 : Prévenir
- F4.1 : **un mail** à l'adresse de David (configurable) quand un build échoue ou est retenu : sa phase, la cause
  en une phrase, ce qui reste en service. Pas de mail quand tout va bien. Le rapport des dérogations
  (nouvelles, échues, refusées) est **à trancher** (Q3).
- F4.2 : **une page d'état dans l'API** qui donne, pour chaque jeu construit par le serveur : le dernier build
  réussi, la version en service, le dernier échec et sa cause.
- F4.3 : un build qui n'a pas eu lieu (serveur arrêté, tâche plantée) se voit : l'absence de build depuis plus de
  8 jours déclenche une alerte, ou au moins un signal sur la page.

### F5 : Cohabitation avec les postes
- F5.1 : un poste peut encore construire et publier `phytosanitary` et `phytosanitary_substances` à la main.
- F5.2 : le serveur et un poste ne peuvent jamais produire deux paquets différents sous le même numéro de version.
  C'est le serveur qui attribue les numéros (Q5) : un paquet publié depuis un poste reçoit le sien du serveur, ou
  est refusé s'il en porte un déjà pris.
- F5.3 : une version publiée par un poste et plus récente n'est pas écrasée par un build automatique plus ancien.
  L'ordre des versions doit rester juste.
- F5.4 : `ship prices` depuis un poste, le lundi, reste possible et ne casse pas ce que le serveur a fait la nuit.
- F5.5 : la routine du lundi (`doc/datasources/intrants.md`) ne contient plus `ship phytosanitary` ; elle dit
  quand le faire à la main.

## 4. Exigences non fonctionnelles

- **Sécurité** : le build tourne avec les seuls droits nécessaires. `ANTHROPIC_API_KEY` reste dans
  l'environnement du service et n'est jamais dans le dépôt. Le build ne peut rien écrire dans la base servie, sauf
  par le loader.
- **Coût** : Haiku seulement pour les PDF nouveaux, avec le plafond de F3.2. Les lectures déjà payées sont gardées
  (F1.3).
- **Charge** : la nuit, sans gêner l'API. La construction doit tenir en moins d'une heure.
- **Déploiement** : par Dokploy et `docker-compose.server.yml`, comme le reste. Rien à lancer en SSH, puisque
  `ubuntu` n'a pas Docker. Le dimanche soir, c'est une tâche planifiée de Dokploy qui lance le build (Q7) : son
  horaire et son historique se lisent dans Dokploy.
- **Droits** : le build tourne sous le propriétaire des paquets (Q1). Il peut lire les paquets réservés pour
  refaire `prices`, mais il n'écrit dans la base servie que par le loader.
- **Reproductibilité** : le code construit est celui d'une version connue de `v2` (image taguée). Le manifeste dit
  quelle version du code a construit le paquet.
- **Réversibilité** : `server rollback phytosanitary` marche sur une version faite par le serveur.

## 5. Critères d'acceptation

1. Un lundi matin, sans que personne n'ait rien fait, `status.json` donne `phytosanitary` daté du dimanche ou du
   lundi, et `prices` non `stale`. Pareil pour `phytosanitary_substances` quand sa source a changé.
2. Une semaine où E-Phy et les dérogations n'ont pas changé : aucune version nouvelle, aucun mail.
3. En coupant l'accès à data.gouv.fr (ou en simulant un fichier trop court) : rien n'est publié, la version
   précédente reste en service, un mail arrive et la page d'état dit l'échec.
4. Avec le plafond fixé à 1 et 2 PDF nouveaux : aucun appel à Haiku, et une alerte.
5. Un produit E-Phy retiré qui avait un prix : la mise en service de `phytosanitary` et `prices` réussit ensemble.
6. Un `ship phytosanitary` depuis un poste, le même jour qu'un build du serveur : deux numéros de version
   différents, et le plus récent est en service.
7. `server rollback phytosanitary` remet la version précédente, et `prices` reste cohérent.

## 6. Questions ouvertes

- ~~Q1~~ : tranchée, le build tourne en administrateur, sous le propriétaire des paquets.
- **Q2** : `rd_agri` lit `phytosanitary` pendant sa normalisation. Faut-il le reconstruire aussi, ou peut-il
  garder la version d'avant ?
- **Q3** : faut-il un mail de compte rendu à chaque version publiée (dérogations nouvelles, échues, refusées), ou
  rien quand tout va bien ?
- **Q4** : la valeur du plafond Haiku : 20 PDF par build ? Une semaine normale en compte une dizaine au plus.
- ~~Q5~~ : tranchée, le serveur numérote. Reste à dire, en conception, comment un poste obtient son numéro avant
  d'empaqueter, ou au moment de publier ; et ce qu'il fait quand le serveur ne répond pas.
- **Q6** : le `raw/phytosanitary/derogations/` du serveur part-il de zéro, avec une relecture de tous les PDF
  encore sur la page payée une fois, ou d'une copie du bureau ou du portable ?
- ~~Q7~~ : tranchée, une tâche planifiée de Dokploy.
- **Q8** : la page d'état est-elle publique (dates de fraîcheur seulement), ou réservée aux administrateurs (avec
  les causes d'échec) ?

## 7. Suite

Q1, Q5 et Q7 sont tranchées (2026-12-19) : place à `/sc:design`. Q2, Q3, Q4, Q6 et Q8 se trancheront pendant la
conception.

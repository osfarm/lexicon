# Reprise de Lexicon : exigences (brainstorm du 2026-12-18)

Fait suite à `etat_2026-12-18.md`. Ce document fixe **quoi** faire et dans quel ordre, pas comment.

## 1. Constats vérifiés le 2026-12-18 (corrigent la note d'état)

- **SSH** : accès rétabli depuis l'hôte (agent `gcr`, `SSH_AUTH_SOCK=/run/user/1000/gcr/ssh`). Le conteneur
  `lexicon_runner` ne l'a toujours pas : `./lexicon status --production` y échoue (`Permission denied (publickey)`).
- **Production saine** : `status.json` du loader écrit le 2026-12-18 à 15:07, `last_failures` vide.
- **Production ≠ pile locale du bureau** sur un seul jeu servi : `phytosanitary` = `2026.11.21.2` en production
  (construit sur le portable, dérogations lues par PyMuPDF + Haiku) contre `2026.11.07.1` en local. Les dérogations
  `authorized` datent donc du 21/11, pas du 07/11. (`agroedi` et `vine_varieties` existent en production seulement,
  `agroedi` est `stale`.)
- **Le bundle `fourmy` est déjà en production** (`_bundles/fourmy/`, assemblé le 2026-11-21, rien ne manque). Il
  contient `fertilizers`, `seeds`, `seed_varieties`, `phytosanitary`, `phytosanitary_prices`, `eu_market_prices`,
  `productions`, `taxonomy`, `units`, `agroedi`, `agricultural_pictures`, `protected_*_zones`. C'est un bundle suivi :
  il se refait seul dès que ces jeux sont mis en service.
- **#8** (`feature/ekylibre-flavor`) : un fichier, `resources/flavors/ekylibre.yml`, fusionnable sans conflit avec
  `origin/v2`, qui a 2 commits de plus (`a6010a5`, `91adb20`).
- **lexicon-rest-api #34** (`feature/records-endpoint`) : ouverte depuis le 2026-11-30.
- `main` a 50 commits de retard sur `v2`.

## 2. Décisions prises

| Question | Décision |
|---|---|
| Priorité | **Ekylibre 5.0 d'abord** (#8 puis #34), la collecte ensuite |
| Collecte hebdomadaire | **Reste manuelle** ; pas de runner serveur ni de planification pour l'instant |
| `main` | **On garde `v2` seule** comme branche de travail ; `main` sera fusionnée plus tard |
| Échéance | Pas de date pour Ekylibre ; **Fourmy attend des données à jour, dès que possible** |
| #34 | **Il ne reste que la relecture** |
| Poste qui fait foi | **Les deux** (bureau et portable), selon celui sur lequel on est |

**Tension à garder en tête** : « Ekylibre d'abord » et « Fourmy dès que possible » ne s'opposent pas tant que la
partie Ekylibre reste courte. #8 tient en un fichier et #34 n'attend qu'une relecture : elle doit tenir en une séance,
et la collecte suit aussitôt.

## 3. Exigences fonctionnelles

### R1 : Ekylibre 5.0 fusionné
- R1.1 : #8 est à jour de `origin/v2` (rebase ou fusion) avant d'être fusionnée dans `v2`.
- R1.2 : #34 est relue (code, tests, accès : `/records` ne sert que ce que le bundle `ekylibre` autorise), puis
  fusionnée par David.
- R1.3 : on sait si le bundle `ekylibre` doit être publié (local puis production) pour que #34 serve quelque chose,
  et quand il le sera (**question ouverte Q1**).
- R1.4 : une version de l'API qui contient `/records` est déployée, après accord explicite.

### R2 : Collecte relancée, Fourmy à jour
- R2.1 : le poste qui collecte est à jour de `origin/v2` (Haiku pour les dérogations, pas Mistral) et son image de
  runner est reconstruite.
- R2.2 : la routine « Chaque semaine » (`doc/datasources/intrants.md`) passe sur `fertilizers`, `seeds`,
  `phytosanitary_prices`, `fuel_prices`, `prices`, `phytosanitary`, `bsv`, d'abord en local puis en production
  après accord.
- R2.3 : après le `ship` en production, `_bundles/fourmy/state.json` porte un `assembled_at` postérieur et
  `missing` est vide.
- R2.4 : les dérogations terminées depuis le 21/11 ne sont plus `authorized`.
- R2.5 : six semaines de relevés de prix manquent (du 07/11 au 18/12) et ne peuvent pas être rattrapées.
  `Pricing` (prix mensuel) doit le supporter, et Fourmy doit le savoir (**Q2**).

### R3 : Collecte manuelle sur deux postes
Avec « les deux postes », l'état qui s'accumule doit être le même des deux côtés avant chaque collecte. Le code
garde en local :
- `raw/fertilizers/<date>/`, `raw/seeds/la_recolte_products/`, `raw/bsv/archive/` et
  `raw/phytosanitary/derogations/` (OCR et lectures déjà payées), jamais vidés ;
- `out/packages/<name>/` : `fertilizers` relit son dernier paquet (`PREVIOUS_PACKAGES`), `package` compare avec
  lui pour ne rien republier quand rien n'a changé, et `next_version` numérote `YYYY.MM.DD.N` à partir du seul
  dépôt local ;
- la pile locale : `publish --production` refuse une version qui n'y est pas en service.

Exigences :
- R3.1 : avant une collecte, on peut dire en une commande si ce poste a tout ce qu'a l'autre poste, ou la
  production (paquets en service, `raw/` cumulatif).
- R3.2 : un poste en retard peut rattraper l'autre (ou la production) sans perdre de relevés ni payer deux fois
  une lecture OCR ou LLM.
- R3.3 : deux postes ne peuvent pas publier deux paquets différents sous le même numéro de version.
- R3.4 : la routine documentée dit quoi faire en arrivant sur un poste (tirer `v2`, rattraper, collecter, ship).
- R3.5 (contrainte connue) : les paquets réservés (`scope :members`) ne passent pas par Claude (garde-fou données
  personnelles). Leur copie entre postes est lancée par David.

### R4 : Hygiène
- R4.1 : la note d'état et la ROADMAP sont corrigées (`fourmy` publié ; `cadastre_owners` et `rd_agri` en
  service).
- R4.2 : `./lexicon status --production` marche depuis le conteneur, ou la doc dit de le lancer depuis l'hôte
  (**Q3**).
- R4.3 : sur le poste, on décide du sort de `vendor/` non suivi, du conteneur `lexicon-api-dev` et des 10 Go de
  SIRENE brut.

## 4. Exigences non fonctionnelles
- Production toujours après la pile locale et un accord explicite. David commite lui-même.
- Aucune lecture OCR ou LLM n'est refaite sans besoin : les coûts Haiku et Opus sont payés une fois.
- Une collecte ratée laisse la version précédente en service (c'est déjà le cas côté serveur).
- Fusion de `v2` dans `main` : hors périmètre.

## 5. Critères d'acceptation
1. #8 et #34 sont fusionnées, l'API qui sert `/records` est en production, et un appel avec une clé
   `bundle:ekylibre` (ou ce que #34 exige) répond.
2. Les versions en production de `fertilizers`, `seeds`, `phytosanitary_prices`, `fuel_prices`, `prices`,
   `phytosanitary` et `bsv` sont datées du jour de la collecte ou plus tard.
3. `_bundles/fourmy/state.json` : assemblé après ce `ship`, `missing` vide.
4. Depuis l'un ou l'autre poste, une commande (ou une étape documentée) montre l'écart avec l'autre poste ou la
   production avant de collecter.
5. Une seconde collecte, faite depuis l'autre poste la semaine suivante, ne produit ni trou dans les relevés ni
   doublon de version.

## 6. Questions ouvertes
- **Q1** : faut-il publier le bundle `ekylibre` pour que `/records` serve quelque chose, ou ne lit-il que les
  tables géographiques déjà en service ?
- **Q2** : Fourmy doit-il être prévenu du trou dans les relevés de prix (07/11 → 18/12) ? Faut-il le montrer
  dans les données (par exemple, pas de prix mensuel inventé pour novembre et décembre) ?
- **Q3** : `status --production` depuis le conteneur : faut-il transmettre `SSH_AUTH_SOCK` au conteneur (wrapper et
  compose) ou se contenter de l'hôte ?
- **Q4** : synchroniser les postes au travers de la production (le serveur fait référence, chaque poste en tire ce
  qui lui manque) ou directement entre eux ? La première façon est la seule qui marche quand l'autre poste est éteint.
- **Q5** : sur quel poste se fait la prochaine collecte ? Le portable a peut-être des `raw/` (dérogations du 21/11)
  que le bureau n'a pas.

## 7. Suite
`/sc:design` pour R3 (synchroniser les postes) une fois Q4 tranchée. R1 et R2 ne demandent pas de conception :
`/sc:workflow` ou directement la relecture de #34.

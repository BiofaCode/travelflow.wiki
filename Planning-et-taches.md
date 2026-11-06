# Planning et tâches

Le planning détaillé est dans le Gantt (`GanttTravelFlow.xlsx`, à côté du
projet). Ici je résume où j'en suis et ce qu'il me reste à faire.

Projet commencé le 4 septembre 2026, rendu le 18 décembre 2026.
Dernière mise à jour : 30 octobre 2026.

## Où j'en suis

| Phase                                                                  | Période       | État           |
| ---------------------------------------------------------------------- | ------------- | -------------- |
| Cadrage et socle (maquettes, ERD, cahier des charges, init Vite + Git) | 4.9 – 11.9    | fini           |
| Découverte de React (layout, TripCard, Tailwind)                       | 11.9 – 18.9   | fini           |
| Backend et auth (Supabase, inscription, connexion, espace perso)       | 18.9 – 23.10  | fini           |
| État et CRUD (voyages, étapes par jour, recherche de lieux)            | 18.9 – 30.10  | fini           |
| Carte (marqueurs, trajet, clic sur la carte, Explorer)                 | 16.10 – 30.10 | fini           |
| Budget et finitions (budget, thème, responsive, optimisation, design)  | 16.10 – 27.11 | en cours       |
| Validation et rendu (tests, doc, démo)                                 | 23.10 – 18.12 | commencé (doc) |

La carte était prévue pour novembre dans le Gantt, je l'ai finie plus tôt.
Du coup j'ai pu commencer l'optimisation et le design en avance.

## Ce qui a changé par rapport au planning de départ

- J'ai pris Supabase au lieu de SQLite. Je n'ai pas de serveur à écrire,
  l'auth est déjà faite, et la sécurité se règle dans la base avec la RLS
  (voir [Base de données](Base-de-donnees)).
- J'ai enlevé la saisie des coordonnées à la main. Pour placer une étape, on
  clique sur la carte ou on choisit un lieu dans la liste, c'est beaucoup
  plus simple.
- J'ai ajouté des choses qui n'étaient pas dans le cahier des charges : la
  page d'accueil, l'autocomplétion, l'onglet Explorer (Wikipédia), le mode
  clair, dupliquer et imprimer un voyage, le nombre de voyageurs. Tout est
  décrit dans [Fonctionnalités](Fonctionnalites).

## Reste à faire

### Optimisation (30.10 – 13.11)

- [x] Découper le build (plus d'avertissement « chunk > 500 kB »)
- [x] Charger les pages secondaires seulement quand on y va (`lazy`)
- [x] Cache des appels aux APIs (`lib/cache.js`)
- [x] Supprimer les classes CSS qui ne servaient plus
- [ ] Vérifier dans l'onglet Réseau du navigateur qu'aucune requête n'est faite en double
- [ ] Passer Lighthouse (Chrome) avant / après et noter les scores ici

### Design et logo (6.11 – 27.11)

- [x] Logo TravelFlow (SVG) + favicon
- [x] Étape 1 : page d'un voyage façon Wanderlog
- [x] Étape 2 : la carte (fond OpenFreeMap, une couleur par jour, fiches, bouton « Recentrer »)
- [x] Voyage de démo pour la présentation (`supabase/demo-rome.sql`)
- [x] Étape 3 : dashboard et accueil avec de vraies photos
- [x] Étape 4 : formulaires (tuiles photo, sections, photo sur la connexion)
- [ ] Vérifier le mode clair partout
- [ ] États vides plus sympas (aucune étape, aucun lieu trouvé)
- [ ] Petites animations (ajout d'une étape, ouverture des listes)

### Tests et corrections (13.11 – 4.12)

- [ ] Parcours complet : inscription, créer un voyage, ajouter des étapes, budget, supprimer
- [ ] Tester sur un vrai téléphone, pas seulement le mode responsive
- [ ] Tester sur Chrome et Firefox
- [ ] Cas limites : voyage d'un seul jour, destination introuvable, pas de réseau
- [ ] Vérifier qu'un utilisateur ne voit jamais les voyages d'un autre (RLS)

### Documentation (jusqu'au 11.12)

- [x] README à jour
- [x] Wiki : toutes les pages
- [x] Captures d'écran dans le wiki
- [ ] Relire le wiki en entier une dernière fois

### Démo et soutenance (4.12 – 18.12)

- [ ] Compte de démo avec 2-3 voyages remplis (le voyage de Rome est déjà prêt)
- [ ] Scénario d'environ 5 minutes : créer un voyage en direct, ajouter des
      étapes depuis Explorer, montrer la carte et le budget, passer en mode clair
- [ ] Slides : objectif, stack, schéma de la base, difficultés, ce que j'ai appris
- [ ] Plan B si le réseau ne marche pas (captures ou vidéo)

## Idées s'il me reste du temps

- Partager un voyage en lecture seule
- Météo prévue pour les dates du voyage
- Export du planning en PDF (pour l'instant c'est l'impression du navigateur)
- Glisser-déposer pour changer l'ordre des étapes d'une journée

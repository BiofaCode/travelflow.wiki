# Fonctionnalités

## Routes

| Route | Page | Description |
|---|---|---|
| `/` | `Home.jsx` / `Dashboard.jsx` | Accueil public si pas connecté, sinon mes voyages |
| `/trips/new` | `NewTrip.jsx` | Création rapide d'un voyage |
| `/trips/:id` | `TripDetail.jsx` | Page d'un voyage : planning, explorer, budget, carte |
| `/trips/:id/edit` | `EditTrip.jsx` | Modifier un voyage |
| `/login` | `Login.jsx` | Connexion |
| `/signup` | `Signup.jsx` | Inscription |
| `*` | — | Page 404 « Page introuvable » |

Le détail de la connexion est dans [Authentification](Authentification),
les tables dans [Base de données](Base-de-donnees) et l'organisation du code
dans [Architecture](Architecture).

## Accueil public (`Home.jsx`)

![Accueil](captures/design-etape3-accueil.webp)

C'est ce qu'on voit sur `/` quand on n'est pas connecté. La mise en page
s'inspire de TripkyGo et de Wanderlog, mais les textes sont à moi.

- En haut, un grand titre et la barre de création (`home/SearchBar.jsx`).
- À droite, trois photos de destinations (Tokyo, Rome, Lisbonne) prises sur
  Wikipédia, avec une petite carte « étape » posée dessus
  (`home/HeroPhotos.jsx`). Si les photos ne chargent pas, il reste des
  dégradés de couleur.
- Plus bas, une fausse capture de l'appli (`home/AppPreview.jsx`) avec une
  mini carte et des étapes, dans le même style que la vraie page d'un
  voyage. Tout est fait en HTML et SVG.
- Ensuite les sections « fonctionnalités », « comment ça marche » et un
  bandeau final.
- Quand on n'est pas connecté, le bouton « Créer » de la barre envoie sur
  `/signup`. Quand on est connecté, il envoie sur
  `/trips/new?destination=Rome&debut=...&fin=...&voyageurs=2`.

## Mes voyages (`Dashboard.jsx`)

![Dashboard](captures/design-etape3-dashboard.webp)

- La requête est `select("*, steps(cout, latitude, longitude)").order("date_debut")`.
  Il n'y a pas de filtre sur `user_id` dans le code, la RLS s'en occupe.
- En haut, un grand bandeau avec le prochain voyage (ou celui en cours) :
  photo de la destination, compte à rebours, dates et un bouton pour
  l'ouvrir (`ProchainVoyage.jsx`).
- Trois chiffres : nombre de voyages, jours prévus, budget total.
- Une carte avec toutes les étapes de tous les voyages (`DashboardMap.jsx`,
  chargée en lazy), recadrée pour tout montrer.
- Une recherche sur le titre ou la destination (sans tenir compte des
  majuscules) et un tri par date, budget ou nom.
- Les voyages sont rangés en « À venir et en cours » et « Passés », en
  comparant `date_fin` avec la date du jour.
- Chaque voyage est une `TripCard` avec la photo de la destination, le titre
  posé dessus, les dates, le nombre d'étapes et de voyageurs, et la barre de
  budget. Les voyages terminés ont leur photo en noir et blanc.
- Sans aucun voyage, un message et un bouton pour créer le premier.

## Création rapide (`NewTrip.jsx`)

Il n'y a qu'une barre (`TripSearchBar.jsx`) avec la destination, les dates,
le nombre de voyageurs et le bouton « Créer ». C'est plus rapide que
l'ancien formulaire à 5 champs.

- La destination a une autocomplétion (`DestinationInput.jsx`, API Photon,
  voir [APIs externes](APIs-externes)). Elle marche au clavier avec les
  flèches, Entrée et Échap.
- La date de fin ne peut pas être avant la date de début (`min`).
- Le nombre de voyageurs se règle avec − et + entre 1 et 20
  (`VoyageursInput.jsx`).
- Le titre est généré (« Tokyo, Japon » donne « Voyage à Tokyo ») et le
  budget vaut 0. On peut les changer ensuite dans « Modifier ».
- Six destinations populaires sont proposées en tuiles avec leur photo
  (Rome, Tokyo, Lisbonne, New York, Barcelone, Munich). Cliquer sur une tuile
  remplit la destination.
- Les valeurs qui viennent de l'accueil sont relues avec `useSearchParams`.
- L'insert contient `user_id: user.id` (sinon la RLS refuse), puis
  `.select().single()` me rend l'id du voyage pour aller directement sur sa
  page.

## Page d'un voyage (`TripDetail.jsx`)

![Page d'un voyage](captures/design-etape2-fiche-sombre.webp)

La requête fait une jointure : `select("*, steps(*)").eq("id", id).single()`.

### Mise en page

Sur ordi, la page prend toute la largeur. Le planning est à gauche et la
carte occupe toute la hauteur à droite. Elle reste en place quand on descend
dans le planning. Sur mobile, tout est l'un sous l'autre : la photo et le
titre, puis la carte, puis le planning.

### En-tête

- Une photo de la destination en haut (`CouvertureVoyage.jsx`), avec la
  carte du titre qui passe un peu par-dessus.
- Le titre, la destination, les dates, le nombre de jours et de voyageurs.
- Un compte à rebours : « Départ dans 12 jours », « Départ demain »,
  « En cours – jour 3 sur 7 » ou « Terminé ».
- La barre de budget (`BudgetBar.jsx`), dépensé sur budget, en rouge si on
  dépasse.
- Le bouton « Modifier » et un menu « ... » (Dupliquer, Imprimer, Copier le
  lien, Supprimer).

En dessous, trois onglets qui restent collés en haut quand on scrolle.

### Onglet Planning

- Une pastille par jour du voyage, avec la couleur du jour sur la carte.
  Tous les jours sont là (`listerJours`), même ceux sans étape.
- Les étapes du jour sont triées par heure (celles sans heure à la fin),
  avec le sous-total du jour.
- Chaque étape (`StepItem.jsx`) a une épingle numérotée à gauche, la même
  que sur la carte, avec le même numéro. Ensuite viennent le titre, l'heure,
  le prix, les notes et la photo du lieu quand on la connaît. Une étape sans
  position a une épingle grise.
- Entre deux étapes, le temps de trajet estimé (« 8 min · 630 m », à pied ou
  en voiture), voir [Design et thème](Design-et-theme).
- Le formulaire `StepForm.jsx` demande le titre, le jour, l'heure, le coût
  (CHF), les notes et la position. En haut, il rappelle le jour choisi avec
  sa couleur.
  - Le titre propose des lieux proches pendant qu'on tape (Photon). En
    choisir un place aussi l'épingle.
  - La position se choisit en cliquant sur la carte. Il n'y a plus de
    latitude et longitude à taper.
  - Pour modifier une étape, c'est le même formulaire, avec un `update` au
    lieu d'un `insert`. Changer le jour déplace l'étape.
- Pour supprimer une étape : `window.confirm` puis `delete`.

### Onglet Explorer

- Des lieux à visiter autour de la destination, qui viennent de Wikipédia
  (`useLieux` et `lib/wikipedia.js`). Ils ne sont chargés que quand on ouvre
  l'onglet.
- Chaque lieu a une photo, un titre, une description et une catégorie.
- Des filtres par catégorie (musée, monument, religieux, nature, loisirs)
  avec le nombre de lieux.
- Une recherche par mot-clé (« temple », « voiture »...) dans un rayon de
  15 km.
- Les lieux apparaissent aussi sur la carte en points violets. Passer la
  souris sur un lieu grossit son point.
- « Ajouter » (ou « Ajouter au planning » dans la fiche de la carte) remplit
  le formulaire d'étape avec le titre, la description dans les notes et la
  position.
- Si le voyage n'a pas de destination, un message propose d'en ajouter une
  dans « Modifier ».

### Onglet Budget

- Trois chiffres : budget, dépensé, restant (`BudgetPanel.jsx`).
- Avec plusieurs voyageurs, le budget et les dépenses par personne.
- Les dépenses par jour en petites barres.
- Le top 5 des étapes les plus chères.

Tout est calculé à partir de `trip.steps`, déjà chargé. Il n'y a pas de
requête en plus, et ça se met à jour tout seul quand on ajoute une étape.

## Carte (`TripMap.jsx`)

- Le fond est une carte vectorielle OpenFreeMap dessinée par MapLibre
  (`FondCarte.jsx`) : style `liberty` en clair, `fiord` en sombre.
- Chaque jour a sa couleur (`lib/couleurs.js`). Les étapes du jour affiché
  sont des épingles numérotées reliées par un trait de cette couleur, dans
  l'ordre des heures. Les étapes des autres jours sont de petits ronds dans
  la couleur de leur jour.
- Un clic sur une épingle ouvre une fiche avec la photo du lieu, le numéro,
  l'heure, le titre, les notes et le prix.
- Le bouton « Recentrer » ramène sur les étapes du jour.
- La carte se recadre toute seule (`fitBounds`), mais seulement quand le
  jour ou le nombre de points change. Sinon elle bougerait à chaque clic.
- Sans étape placée, elle est centrée sur la destination (Nominatim).
- Un clic sur la carte choisit la position de la nouvelle étape (ou de celle
  qu'on modifie).

## Modifier, dupliquer, imprimer, partager

- Modifier (`EditTrip.jsx`) : la page montre la photo de la destination en
  haut, charge le voyage et remplit `TripForm`, découpé en trois sections
  (le voyage, les dates, voyageurs et budget). Le nombre de jours s'affiche
  sous les dates. Ensuite un `update` et retour sur la page du voyage. Elle
  vérifie que la fin est après le début et que le budget n'est pas
  négatif.
- Dupliquer : un nouveau voyage est créé avec les mêmes infos, puis toutes
  ses étapes sont copiées, et on arrive sur la copie.
- Imprimer : `window.print()`. L'écran normal est caché à l'impression
  (`print:hidden`) et une version imprimable, cachée à l'écran
  (`hidden print:block`), liste tout l'itinéraire jour par jour.
- Partager : « Copier le lien » copie l'adresse avec
  `navigator.clipboard.writeText` et affiche « Lien copié ! ». Le lien ne
  marche que pour le propriétaire (RLS), c'est surtout pratique pour
  soi-même.
- Supprimer : `window.confirm` puis `delete`. Les étapes partent avec
  (`on delete cascade`).

## Navigation (`Navbar.jsx`)

- Connecté : « Mes voyages », « Nouveau voyage », l'e-mail, le bouton
  « Créer » et le bouton de déconnexion.
- Pas connecté : « Accueil », « Inscription », « Connexion ».
- Le bouton pour passer en clair ou en sombre (`ThemeToggle.jsx`).
- Sur mobile, les mêmes liens dans un menu burger.

## Mode clair et sombre

![Dashboard en clair](captures/design-etape3-dashboard-clair.webp)

- Sombre par défaut, ou selon le réglage de l'ordinateur
  (`prefers-color-scheme`).
- Le choix est gardé dans le `localStorage`.
- Pas de flash au chargement grâce à un petit script dans `index.html`.
- La carte change aussi de style.

Le détail est dans [Design et thème](Design-et-theme).

## Responsive

- Pensé d'abord pour le téléphone, avec les préfixes Tailwind (`sm:`, `lg:`)
  pour les grands écrans.
- Page d'un voyage : une colonne sur mobile, planning et carte côte à côte à
  partir de `lg`.
- Menu burger sur mobile, panneau décoratif des pages de connexion caché.

## Autres petits détails

- Un spinner pendant les chargements (`Spinner.jsx`).
- Une page 404 avec un lien de retour.
- Les prix au format suisse (`formatCHF` : « 1 234.50 CHF »).
- Les heures affichées « 09:30 » au lieu de « 09:30:00 » (`formatHeure`).
- Les animations sont coupées si on l'a demandé dans son système
  (`prefers-reduced-motion`).

# Architecture

## Stack

React 19 avec Vite et Tailwind CSS v4 pour le front, Supabase pour l'auth et
la base (PostgreSQL). La carte utilise Leaflet / react-leaflet avec un fond
MapLibre. Le détail est sur la [page d'accueil](home).

## Dossiers

```
src/
  main.jsx        point d'entrée : BrowserRouter + AuthProvider autour de <App />
  App.jsx         les routes, la Navbar et le Footer
  index.css       Tailwind + thème clair/sombre + classes réutilisables
  pages/          un composant par écran
    Home.jsx        accueil public (pas connecté)
    Dashboard.jsx   mes voyages (connecté)
    NewTrip.jsx     création rapide d'un voyage
    TripDetail.jsx  page d'un voyage (planning, explorer, budget, carte)
    EditTrip.jsx    modifier un voyage
    Login.jsx, Signup.jsx
  components/     morceaux d'interface réutilisables
    Navbar, Footer, Logo, ThemeToggle, Spinner, RequireAuth, AuthVisuel
    TripCard, ProchainVoyage, TripForm, TripSearchBar, DestinationInput, VoyageursInput
    StepItem, StepForm, ExplorePanel, BudgetBar, BudgetPanel
    TripMap, DashboardMap, FondCarte, CouvertureVoyage, ImageFondu
  components/home/  morceaux de la page d'accueil
    SearchBar, AppPreview, HeroPhotos
  context/        authContext.js (createContext) + AuthContext.jsx (AuthProvider)
  hooks/          useAuth, useLieux, useTheme, usePhotoDestination
  lib/            supabaseClient, nominatim, photon, wikipedia,
                  cache, couleurs, dates, distance, format, leafletIcons
supabase/
  demo-rome.sql   voyage de démo à coller dans le SQL Editor
```

Au début j'avais un dossier `data/` avec des voyages écrits en dur pour
tester. Je l'ai supprimé quand tout est passé sur Supabase.

## Pourquoi cette séparation

- Un fichier dans `pages/` correspond à une route de `App.jsx`. Ce qui est
  dans `components/` sert à plusieurs endroits ou allège une page trop
  longue.
- Dans `lib/` il n'y a pas de React, juste des fonctions : appels aux APIs,
  formatage des dates et des prix, calcul de distance. C'est plus facile à
  relire et à tester à part.
- Dans `hooks/` je mets la logique avec des states que je veux sortir des
  composants. Par exemple `useLieux` charge les suggestions Wikipédia et
  `usePhotoDestination` cherche la photo d'une ville (utilisé à 4 endroits).
- `context/` et `hooks/` sont coupés en plusieurs fichiers à cause d'une
  règle eslint (`react-refresh/only-export-components`) : un fichier qui
  contient un composant ne doit exporter que des composants.

## Routes

Elles sont dans `App.jsx`, avec react-router-dom.

| Route | Composant | Protégée |
|---|---|---|
| `/` | `Home` si pas connecté, `Dashboard` si connecté | non |
| `/trips/new` | `NewTrip` | oui |
| `/trips/:id` | `TripDetail` | oui |
| `/trips/:id/edit` | `EditTrip` | oui |
| `/login` | `Login` | non |
| `/signup` | `Signup` | non |
| `*` | page 404 « Page introuvable » | non |

- Une page protégée est entourée de `<RequireAuth>`. Si on n'est pas
  connecté, on est renvoyé sur `/login` (voir
  [Authentification](Authentification)).
- Pour `/`, un petit composant `Accueil` dans `App.jsx` regarde `useAuth()`
  et affiche `Home` ou `Dashboard`.
- `/trips/:id` passe par un composant `PageVoyage` qui fait
  `<TripDetail key={id} />`. Sans cette `key`, en passant d'un voyage à un
  autre (après « Dupliquer » par exemple), React garderait le même
  composant avec les states de l'ancien voyage.
- La page d'un voyage prend toute la largeur de l'écran. `App.jsx` le sait
  avec `useMatch("/trips/:id")` et enlève alors le `max-w-7xl` du `<main>`.

## Chargement à la demande (lazy)

Leaflet et MapLibre sont lourds, et ils ne servent que sur la page d'un
voyage et sur la carte du dashboard. Je les charge donc seulement à ce
moment-là :

```js
// App.jsx
const TripDetail = lazy(() => import("./pages/TripDetail"));

// Dashboard.jsx
const DashboardMap = lazy(() => import("../components/DashboardMap"));
```

Les deux sont dans un `<Suspense>` qui affiche le `Spinner` pendant le
chargement. Login, Signup, NewTrip et EditTrip sont aussi en `lazy()`. Seuls
l'accueil et le Dashboard sont chargés tout de suite, parce que c'est la
première page qu'on voit.

## Découpage du build

Au début, Vite affichait un avertissement : un seul fichier JS de 512 ko.
J'ai fait un build avec `--sourcemap` pour regarder ce qu'il y avait dedans.
C'était surtout react-dom, Supabase et react-router, pas mon code. Dans
`vite.config.js` je mets chaque grosse librairie dans son propre fichier :

```js
build: {
  chunkSizeWarningLimit: 1300,
  rolldownOptions: {
    output: {
      codeSplitting: {
        groups: [
          { name: 'react', test: /node_modules[\\/](react|react-dom|scheduler)[\\/]/ },
          { name: 'router', test: /node_modules[\\/](react-router|react-router-dom)[\\/]/ },
          { name: 'supabase', test: /node_modules[\\/]@supabase[\\/]/ },
          { name: 'maplibre', test: /node_modules[\\/](maplibre-gl|@maplibre)[\\/]/ },
        ],
      },
    },
  },
},
```

| Fichier | Taille |
|---|---|
| mon code (`index-xxx.js`) | ~51 ko (avant : 512 ko, tout mélangé) |
| `react-xxx.js` | ~190 ko |
| `supabase-xxx.js` | ~215 ko |
| `router-xxx.js` | ~40 ko |
| `maplibre-xxx.js` | ~1,2 Mo, seulement sur les pages avec une carte |

Au premier chargement, le navigateur télécharge à peu près la même chose
qu'avant. Mais les librairies restent ensuite dans son cache : après une
mise à jour de l'appli, seul mon petit fichier change.

MapLibre fait 1,2 Mo à lui seul et ne se découpe pas. Comme il n'est chargé
qu'avec les cartes, j'ai monté la limite de l'avertissement
(`chunkSizeWarningLimit`) plutôt que de le laisser s'afficher à chaque
build.

## D'où viennent les données

```
Supabase (trips, steps)
      │  supabase.from(...).select / insert / update / delete
      ▼
pages/ (Dashboard, TripDetail, NewTrip, EditTrip)   <- les states sont ici
      │  props (données + fonctions onXxx)
      ▼
components/ (TripCard, StepItem, StepForm, TripMap, BudgetPanel...)
```

- Seules les pages parlent à Supabase. Les composants reçoivent les données
  en props et préviennent la page avec des fonctions (`onDelete`,
  `onSubmit`, `onMapClick`...).
- Je ne filtre jamais par `user_id` dans les requêtes. La RLS ne renvoie de
  toute façon que les lignes de l'utilisateur connecté (voir
  [Base de données](Base-de-donnees)).
- Après un ajout, une modification ou une suppression d'étape, `TripDetail`
  refait la requête (`refreshTrip`) au lieu de recharger la page.
- Les totaux, la liste des jours ou le jour affiché ne sont pas gardés dans
  des states. Ils sont recalculés à chaque rendu à partir de `trip` et
  `trip.steps`, donc tout se met à jour tout seul quand on ajoute une étape.
- Les APIs externes sont appelées depuis `lib/` (voir
  [APIs externes](APIs-externes)) :
  - `TripDetail` appelle `geocodeDestination` (Nominatim) pour centrer la carte ;
  - `useLieux` appelle `chercherLieux` (Wikipédia) pour l'onglet Explorer ;
  - `usePhotoDestination` appelle `photoDestination` (Wikipédia) pour les photos ;
  - `DestinationInput` appelle `suggererDestinations` (Photon) pour l'autocomplétion ;
  - `StepForm` appelle `suggererLieuxProches` (Photon) pour le titre d'une étape.

  Toutes passent par `avecCache` (`lib/cache.js`), donc la même question
  n'est posée qu'une fois.

## Les composants de TripDetail

```mermaid
graph TD
  App --> PageVoyage
  PageVoyage --> TripDetail
  TripDetail --> CouvertureVoyage
  TripDetail --> BudgetBar
  TripDetail --> Onglets{Onglet actif}
  Onglets -->|Planning| StepItem
  Onglets -->|Planning| StepForm
  Onglets -->|Explorer| ExplorePanel
  Onglets -->|Budget| BudgetPanel
  BudgetPanel --> BudgetBar2[BudgetBar]
  TripDetail --> TripMap
  TripMap --> FondCarte
  TripDetail --> useLieux[[useLieux]]
```

La même chose en texte, si le schéma ne s'affiche pas :

```
TripDetail
├── CouvertureVoyage (photo de la destination)
├── en-tête (titre, dates, voyageurs, menu ..., BudgetBar)
├── onglets
│   ├── Planning  -> barre des jours, StepItem (x n), StepForm
│   ├── Explorer  -> ExplorePanel (lieux de useLieux)
│   └── Budget    -> BudgetPanel -> BudgetBar
├── TripMap -> FondCarte (MapLibre), épingles, fiches, trajet du jour
└── version imprimable (cachée à l'écran)
```

Le state du formulaire d'étape (`newStep`) est dans `TripDetail` et pas dans
`StepForm`. La carte (quand on clique dessus) et Explorer (bouton
« Ajouter ») doivent aussi pouvoir le remplir.

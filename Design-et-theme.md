# Design et thème

## Inspiration

- TripkyGo pour la page d'accueil (grand titre, barre de création en pilule
  avec destination, dates et voyageurs) et pour la création rapide.
- Wanderlog pour la page d'un voyage, la carte et le dashboard : planning à
  gauche, carte à droite, étapes numérotées, grandes photos.

Je reprends des idées de mise en page, pas leurs images ni leurs textes. Les
photos viennent de Wikipédia (licence libre) et la fausse capture de
l'accueil (`home/AppPreview.jsx`) est faite à la main en HTML et SVG.

## Logo

![Logo](captures/logo.webp)

Une épingle de carte au bout d'un trajet en pointillés : « travel » pour le
lieu, « flow » pour le chemin. Le tout dans un carré arrondi avec le dégradé
rose-violet de l'appli.

- Je l'ai dessiné à la main en SVG (`components/Logo.jsx` et
  `public/favicon.svg`, c'est le même dessin). Pas d'image à charger, et il
  reste net à toutes les tailles, même en favicon de 16 px.
- Les points du trajet sont un trait avec `stroke-dasharray="0.1 3.4"` et
  `stroke-linecap="round"`. Chaque tiret fait 0,1 de long et le bout arrondi
  en fait un petit rond.
- Le dégradé SVG est retrouvé par son `id`. Comme le logo apparaît deux fois
  sur la page (navbar et footer), l'id vient de `useId()` pour être unique.
- `LogoIcone` (juste le carré) est exporté à part pour pouvoir le réutiliser.

## Refonte façon Wanderlog (journal)

Je voulais un design plus propre, inspiré de Wanderlog. Je l'ai fait petit à
petit, une étape à la fois, en vérifiant à chaque fois sur ordi, sur mobile,
en clair et en sombre. Pour les captures, j'ai lancé l'appli avec un faux
Supabase et des voyages de démo, sans toucher à la vraie base.

### Étape 1 : la page d'un voyage (30.10)

| Sombre | Clair |
|---|---|
| ![Page voyage sombre](captures/design-etape1-voyage-sombre.webp) | ![Page voyage clair](captures/design-etape1-voyage-clair.webp) |

<img src="captures/design-etape1-voyage-mobile.webp" alt="Page voyage sur mobile" width="260">

1. La carte prend toute la hauteur à droite sur ordi. Elle reste en place
   quand on descend dans le planning (`position: sticky`). La page prend
   toute la largeur de l'écran : pour elle seulement, `App.jsx` enlève le
   `max-w-7xl` (voir `useMatch`). Sur mobile, la carte est entre l'en-tête et
   le planning.
2. Une photo de la destination en haut (`CouvertureVoyage.jsx`), avec la
   carte du titre qui passe un peu dessus grâce à une marge négative
   (`-mt-16`). La photo vient de Wikipédia (voir
   [APIs externes](APIs-externes)) et apparaît en fondu une fois chargée.
   S'il n'y en a pas, un dégradé.
3. Les onglets Planning, Explorer et Budget sont soulignés au lieu d'être
   des boutons pleins, et restent collés sous la navbar quand on scrolle.
4. Les étapes sont des cartes (`StepItem.jsx`). À gauche, une épingle
   numérotée, la même que sur la carte avec le même numéro. Je ne compte que
   les étapes qui ont une position, une étape sans position a une épingle
   grise « – ». À droite, la photo du lieu quand je la connais. Entre deux
   étapes, le temps de trajet (« 8 min · 630 m »).
5. Le nouveau logo.

Le trajet est calculé sans API (`lib/distance.js`). C'est la distance à vol
d'oiseau avec la formule de haversine, qui voit la Terre comme une boule de
6371 km de rayon. Jusqu'à 2 km je compte à pied (4,5 km/h), au-delà en
voiture ou en transports (25 km/h en ville). C'est une estimation, et c'est
écrit dans l'info-bulle. Pour un vrai itinéraire il faudrait une API de
routage.

### Étape 2 : la carte (30.10)

| Clair, jour 1 | Sombre, fiche d'une étape |
|---|---|
| ![Carte en clair](captures/design-etape2-carte-clair.webp) | ![Fiche en sombre](captures/design-etape2-fiche-sombre.webp) |

<img src="captures/design-etape2-mobile.webp" alt="Carte sur mobile" width="260">

1. Un nouveau fond de carte proche de Google Maps : OpenFreeMap, une carte
   vectorielle dessinée par MapLibre. Elle est nette à tous les zooms,
   gratuite et sans clé. Style `liberty` en clair et `fiord` en sombre. Le
   détail, et pourquoi pas Google Maps, est dans
   [APIs externes](APIs-externes).
2. Une couleur par jour (`lib/couleurs.js`) : rose pour le jour 1, violet
   pour le jour 2, bleu pour le jour 3, etc. C'est la même couleur sur les
   épingles, le trajet, les ronds des autres jours, la pastille de la barre
   des jours et l'épingle de la liste.
3. Le trajet est un trait plein de la couleur du jour avec une bordure
   blanche, comme un itinéraire Google Maps. Avant c'étaient des pointillés
   roses.
4. Un clic sur une épingle ouvre une fiche : photo du lieu, numéro et heure,
   titre, notes, prix. Les suggestions de l'onglet Explorer ont la même
   fiche, avec le bouton « Ajouter au planning ».
5. Un bouton « Recentrer » en haut à droite ramène sur les étapes du jour
   quand on s'est baladé sur la carte.
6. Un voyage de démo, `supabase/demo-rome.sql` (4 jours à Rome, 16 étapes),
   pour présenter l'appli avec un voyage bien rempli.

### Étape 3 : le dashboard et l'accueil (30.10)

| Avant | Après |
|---|---|
| ![Dashboard avant](captures/design-etape3-dashboard-avant.webp) | ![Dashboard après](captures/design-etape3-dashboard.webp) |
| ![Accueil avant](captures/design-etape3-accueil-avant.webp) | ![Accueil après](captures/design-etape3-accueil.webp) |

<img src="captures/design-etape3-accueil-mobile.webp" alt="Accueil sur mobile" width="260">

1. Avant, toutes les cartes de voyage avaient le même genre de dégradé avec
   une grosse lettre. Maintenant chaque carte a la vraie photo de la
   destination, avec le titre écrit dessus en blanc. Un voile sombre en bas
   garde le texte lisible sur n'importe quelle photo. Les voyages terminés
   sont en noir et blanc (`grayscale`). Le dégradé reste si on n'a pas de
   photo.
2. Les infos d'une carte (dates, étapes, voyageurs) tiennent sur une ligne
   avec de petites icônes. Avant c'étaient des pastilles qui passaient sur
   deux lignes.
3. Un grand bandeau en haut du dashboard montre le prochain voyage, ou
   celui en cours : photo, compte à rebours, dates et bouton « Ouvrir le
   voyage » (`ProchainVoyage.jsx`).
4. Sur l'accueil, la carte dessinée en SVG est remplacée par trois vraies
   photos de destinations (Tokyo, Rome, Lisbonne) et une petite carte
   « étape » avec l'épingle de l'appli (`home/HeroPhotos.jsx`).
5. La fausse capture plus bas sur l'accueil reprend le nouveau style :
   épingles en goutte, une couleur par jour, trajet plein, temps de trajet.

Pour ne pas copier quatre fois le même code, la recherche de photo est dans
un hook, `usePhotoDestination(destination)`. Il est utilisé par la
couverture d'un voyage, les cartes, le bandeau et l'accueil. L'image qui
apparaît en fondu est devenue un petit composant à part, `ImageFondu.jsx`.

Petit piège rencontré : le bouton blanc du bandeau avait un texte
`text-slate-900`. En mode clair, l'échelle `slate` est inversée (voir plus
bas), donc le texte devenait blanc sur blanc. J'ai mis `text-black`, qui ne
change jamais.

### Étape 4 : les formulaires (30.10)

| Avant | Après |
|---|---|
| ![Nouveau voyage avant](captures/design-etape4-nouveau-avant.webp) | ![Nouveau voyage après](captures/design-etape4-nouveau.webp) |
| ![Modifier avant](captures/design-etape4-modifier-avant.webp) | ![Modifier après](captures/design-etape4-modifier.webp) |
| ![Connexion avant](captures/design-etape4-connexion-avant.webp) | ![Connexion après](captures/design-etape4-connexion.webp) |

| Inscription en clair | Nouveau voyage sur mobile |
|---|---|
| ![Inscription en clair](captures/design-etape4-inscription-clair.webp) | <img src="captures/design-etape4-nouveau-mobile.webp" alt="Nouveau voyage sur mobile" width="260"> |

1. Nouveau voyage : les destinations populaires étaient de simples pastilles
   de texte. Ce sont maintenant des tuiles avec la photo de la ville
   (`TuileDestination` dans `NewTrip.jsx`). La tuile choisie a un contour
   rose et une coche.
2. Modifier : la page reprend l'en-tête de la page d'un voyage, avec la
   photo de la destination en haut et l'icône qui passe dessus. J'avais
   d'abord mis le titre sur la photo aussi, mais sur une photo claire
   (la fontaine de Trevi) il devenait illisible, donc seule l'icône chevauche.
   La photo est celle de la destination enregistrée, pas celle qu'on est en
   train de taper, sinon il y aurait une recherche Wikipédia à chaque lettre.
3. Le formulaire de modification (`TripForm.jsx`) est découpé en trois
   sections avec une icône : « Le voyage », « Les dates », « Voyageurs et
   budget ». Sous les dates, le nombre de jours s'affiche (« 4 jours de
   voyage »), et « CHF » est écrit directement dans le champ du budget.
   J'ai d'abord utilisé `<fieldset>` et `<legend>`, mais le navigateur
   dessine la bordure au travers de la légende. De simples `<section>` avec
   un `<h2>` sont plus faciles à styler.
4. Connexion et inscription : le panneau de gauche était un dégradé avec un
   globe en SVG. C'est maintenant une grande photo (Barcelone pour la
   connexion, Lisbonne pour l'inscription) avec un voile rose-violet et le
   logo (`AuthVisuel.jsx`). Sans photo, le dégradé reste.
5. Ajouter une étape : le formulaire montre le jour choisi avec sa couleur
   sur la carte (« Jour 1 · mer. 18 nov. »), et « CHF » est aussi dans le
   champ du coût.

![Formulaire d'étape](captures/design-etape4-etape.webp)

Avec cette étape, la refonte façon Wanderlog est finie : page d'un voyage,
carte, dashboard, accueil et formulaires.

## Palette

| Rôle | Couleur Tailwind |
|---|---|
| Fond de page | `slate-950` (avec deux lueurs rose et violette en haut, dans `body`) |
| Cartes | `slate-900` (un peu transparent, avec du flou) |
| Bordures | `slate-800` |
| Texte principal | `slate-100` / `slate-50` |
| Texte secondaire | `slate-400` / `slate-500` |
| Accent (boutons, liens, prix) | `rose-500` |
| Accent 2 (dégradés, suggestions sur la carte) | `violet-500` |
| Succès / erreur | `emerald-400` / `red-400` |
| Jours sur la carte | 8 couleurs dans `lib/couleurs.js` |

La police est Plus Jakarta Sans (Google Fonts). Elle est chargée dans
`index.html` avec deux `<link rel="preconnect">` pour aller plus vite, et
appliquée sur `body` dans `index.css`.

Les icônes viennent de `lucide-react`.

## Classes réutilisables (`index.css`)

Au début, chaque input avait une dizaine de classes Tailwind copiées-collées
partout. Je les ai regroupées avec `@apply` dans `@layer components` :

| Classe | Pour quoi |
|---|---|
| `.card` | bloc arrondi (fond `slate-900/70`, bordure, ombre, flou) |
| `.label` | petit titre de champ en majuscules |
| `.input` | champ de formulaire (bordure rose au focus) |
| `.btn-primary` | bouton principal rose |
| `.btn-secondary` | bouton gris (Modifier, menu « ... ») |
| `.text-gradient` | texte en dégradé rose-violet (un mot dans un titre) |
| `.pill` | petit badge arrondi |
| `.section-title` | gros titre de section |

En dehors de `@layer components`, il y a aussi les classes de la carte :

| Classe | Pour quoi |
|---|---|
| `.carte-pin` | épingle en goutte avec le numéro de l'étape |
| `.carte-pin-sm` | la même en plus petit, pour la liste des étapes |
| `.carte-pin-gris` | épingle d'une étape sans position |
| `.popup-fiche` | fiche d'une étape sur la carte (photo collée aux bords) |

L'épingle est un carré arrondi sur trois coins, tourné de 45°, ce qui donne
une goutte. Le numéro est tourné dans l'autre sens pour rester droit. Sa
couleur est donnée en `style` par le code, puisqu'elle dépend du jour.

Exemple :

```jsx
<input className="input" />
<button className="btn-primary">Créer</button>
<h2>Lieux <span className="text-gradient">populaires</span> autour</h2>
```

Le reste (marges, grilles, tailles) est écrit directement en classes
Tailwind dans le JSX.

`index.css` adapte aussi Leaflet au thème. Les popups, les boutons + et − et
l'attribution utilisent les variables `slate`, donc ils suivent le mode
clair ou sombre.

## Mode clair : l'échelle slate inversée

Tout le site était écrit en sombre avec des classes `slate-*`
(`bg-slate-950`, `text-slate-100`...). Ajouter `dark:` sur chaque classe de
chaque composant aurait été énorme.

Avec Tailwind v4, chaque couleur est une variable CSS (`--color-slate-950`,
`--color-slate-100`...). En mode clair, j'inverse donc simplement l'échelle
dans `index.css` :

```css
:root.light {
  color-scheme: light;
  --color-slate-950: #f4f6fb; /* fond de page : devient clair */
  --color-slate-900: #ffffff; /* cartes : blanches */
  --color-slate-800: #e2e8f0; /* bordures */
  /* ... */
  --color-slate-400: #475569; /* texte secondaire */
  --color-slate-100: #0f172a; /* texte principal : devient foncé */
  --color-slate-50:  #020617;
}
```

Du coup `bg-slate-950` donne un fond foncé en sombre et un fond clair en
clair, sans toucher aux composants.

Quelques ajustements en plus :

- Les teintes 300 et 400 (`rose-400`, `red-400`, `emerald-400`...) sont
  faites pour du texte sur fond sombre et sont trop pâles sur du blanc. Je
  les fonce en mode clair.
- Le bloc violet de l'accueil (`violet-950` / `violet-900`) devient pastel.
- L'ombre noire des `.card` est remplacée par une ombre plus légère.
- Les `text-white` posés sur le fond de page devenaient blanc sur blanc. Je
  les ai remplacés par `text-slate-50`, qui s'inverse. Sur un bouton rose ou
  sur une photo, le texte reste en `text-white`.
- Pour la même raison, un texte sombre posé sur un fond blanc fixe doit être
  en `text-black` et pas en `text-slate-900`.
- `color-scheme: dark` ou `light` est nécessaire, sinon les champs natifs
  (date, heure, nombre) gardent des icônes illisibles.
- La carte change de style (`fiord` bleu nuit en sombre, `liberty` coloré en
  clair), voir [APIs externes](APIs-externes).

### Comment le thème est choisi

1. Un petit script dans `index.html` tourne avant React. Il lit
   `localStorage.theme`, sinon le réglage de l'ordinateur
   (`prefers-color-scheme`), et met la classe `light` sur `<html>`. Sans ça,
   on verrait un flash sombre au chargement.
2. `hooks/useTheme.js` lit cette classe avec `useSyncExternalStore` et un
   `MutationObserver`. Il y a deux boutons de thème (navbar et menu mobile)
   et comme ça ils sont toujours d'accord, alors qu'avec un `useState` dans
   chacun ils ne l'étaient pas.
3. `basculerTheme()` change la classe, met à jour la couleur de la barre du
   navigateur sur mobile (`<meta name="theme-color">`) et enregistre le
   choix dans le `localStorage` (dans un `try/catch`, parce que ça peut
   planter en navigation privée).
4. Le bouton lui-même est `components/ThemeToggle.jsx`.

## Responsive

- J'écris d'abord pour le téléphone : les classes sans préfixe sont pour le
  mobile, puis `sm:` (640 px) et `lg:` (1024 px) pour les écrans plus
  grands.
- Page d'un voyage : sur grand écran, une grille à deux colonnes
  (`lg:grid-cols-[minmax(0,1fr)_minmax(380px,45%)]`). La carte occupe les
  deux lignes de la grille et reste collée sous la navbar
  (`lg:sticky lg:top-16 lg:h-[calc(100vh-4rem)]`). Sur mobile il n'y a pas
  de grille, les blocs sont l'un sous l'autre et la carte fait 300 px de
  haut.
- La navbar met les liens au centre sur ordi et dans un menu burger sur
  mobile.
- `overflow-x-clip` sur la `<div>` de l'appli évite un scroll horizontal
  parasite. J'avais d'abord mis `overflow-x-hidden`, mais ça cassait le
  `sticky` (voir [Problèmes rencontrés](Problemes-rencontres)).

## Accessibilité (les bases)

- `aria-label` sur les boutons qui n'ont qu'une icône (supprimer, modifier,
  menu, thème).
- L'autocomplétion a `role="combobox"` et marche au clavier.
- Le focus est visible (anneau rose) sur les boutons et les champs.
- Les animations sont coupées si on l'a demandé dans son système
  (`prefers-reduced-motion`).
- Les photos décoratives ont `alt=""` et les blocs purement décoratifs
  `aria-hidden="true"`.
- En mode clair, `slate-500` est assez foncé pour rester lisible sur blanc.

## Impression

`print:hidden` cache l'écran normal, et un bloc `hidden print:block` (fond
blanc, texte noir) liste tout l'itinéraire jour par jour. Dans `index.css`,
`@media print` enlève le fond dégradé.

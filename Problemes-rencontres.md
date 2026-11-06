# Problèmes rencontrés

Les vrais problèmes que j'ai eus pendant le projet, et comment je les ai
réglés.

## Supabase / base de données

### `permission denied for table trips`

Ça m'est arrivé en créant le premier voyage. J'ai d'abord cru que c'était la
RLS, mais non : la RLS donne un autre message (« new row violates row-level
security policy »). Le rôle `authenticated` n'avait tout simplement pas le
droit de toucher à la table.

Il a fallu ajouter les GRANT à la main, y compris sur les séquences, parce
que `id` est généré automatiquement :

```sql
grant select, insert, update, delete on trips to authenticated;
grant select, insert, update, delete on steps to authenticated;
grant usage, select on sequence trips_id_seq to authenticated;
grant usage, select on sequence steps_id_seq to authenticated;
```

Ce que j'en retiens : le GRANT donne le droit sur la table en général, la
RLS choisit sur quelles lignes. Plus de détails dans
[Base de données](Base-de-donnees).

### Création refusée par la RLS

Mon insert ne contenait pas `user_id`, alors que la policy vérifie
`user_id = auth.uid()` (`with check`). J'ai ajouté `user_id: user.id` (avec
`useAuth()`) dans l'insert.

### Colonnes en snake_case

Mes fausses données du début utilisaient `dateDebut`, mais la base renvoie
`date_debut`. Supabase garde exactement les noms des colonnes, j'ai dû
adapter `TripCard.jsx`.

### Nombre d'étapes toujours à 0 sur le Dashboard

`select("*")` ne ramène pas les étapes d'un voyage. Il faut demander la
jointure : `select("*, steps(cout, latitude, longitude)")`. Elle passe par
la clé étrangère.

### Projet Supabase en pause

Après plusieurs jours sans ouvrir l'appli, plus rien ne chargeait : erreurs
réseau sur toutes les requêtes et connexion impossible. Sur le plan
gratuit, Supabase met le projet en pause quand il n'est pas utilisé pendant
un moment.

Il faut aller sur le dashboard Supabase et relancer le projet. Ça prend
quelques minutes et les données ne sont pas perdues. Je dois y penser avant
la soutenance.

### Colonne `voyageurs` manquante

Si le `alter table` n'a pas été lancé, la création d'un voyage plante.
`NewTrip.jsx` repère le mot « voyageurs » dans l'erreur et affiche « Il
manque la colonne voyageurs dans la base ».

## React / eslint

### `react-refresh/only-export-components`

Un fichier qui exporte un composant ne doit exporter que des composants,
sinon le rechargement à chaud de Vite ne marche plus. Mon `AuthContext.jsx`
exportait aussi `useAuth` et l'objet context. Je l'ai coupé en 3 fichiers
(`authContext.js`, `AuthContext.jsx`, `hooks/useAuth.js`), voir
[Authentification](Authentification).

### `react-hooks/set-state-in-effect`

La version 7 de eslint-plugin-react-hooks refuse deux choses :

- appeler depuis un `useEffect` une fonction du composant qui fait un
  `setState` ;
- faire un `setState` directement dans le corps de l'effet, même juste un
  `setX(null)` avant un `return`.

Voilà comment je m'en suis sorti :

- dans `TripDetail`, le chargement utilise un `fetchTrip` écrit dans
  l'effet, et un `refreshTrip` à part est appelé seulement après un ajout ou
  une suppression (un peu de code en double, mais c'est simple) ;
- pour le géocodage, un simple `return;` s'il n'y a rien à faire, et le
  `setState` seulement dans le `.then()` ;
- le jour affiché est calculé directement au lieu d'être corrigé dans un
  effet :

```js
const jourActif = jours.includes(jourChoisi) ? jourChoisi : jours[0];
```

### Hook appelé après un `return`

J'avais un `return` (voyage introuvable) placé avant un `useState`. Les hooks
doivent être appelés à chaque rendu, toujours dans le même ordre. Depuis, je
mets tous les hooks en haut du composant et les `return` après.

### Composant en minuscule

J'avais écrit `login` au lieu de `Login`. React ne le reconnaît pas comme un
composant et les hooks plantent avec une erreur pas très claire. Un
composant commence toujours par une majuscule.

### `useEffect` ne peut pas être `async`

J'écris une fonction `async` dans l'effet (`fetchTrips`) et je l'appelle
juste après.

### Destination `null` dans un input contrôlé

Les voyages créés avant l'ajout de la colonne ont `destination = null`.
Mettre `null` dans `value` rend l'input « non contrôlé » et React affiche un
avertissement. Dans `EditTrip.jsx` j'écris `data.destination || ""` (et
`data.voyageurs || 1`). Je fais pareil pour la latitude et la longitude dans
le formulaire d'étape, que je transforme en texte vide.

### Inputs qui deviennent non contrôlés après un ajout

L'objet qui remettait le formulaire d'étape à zéro n'avait pas les nouvelles
clés `latitude` et `longitude`. J'ai créé une constante `ETAPE_VIDE` avec
exactement les mêmes clés, utilisée au départ et à chaque remise à zéro.

### Anciens states gardés en changeant de voyage

Après « Dupliquer », j'arrive sur le nouveau voyage, mais React réutilise le
même `TripDetail` avec les states de l'ancien. J'ai mis
`<TripDetail key={id} />` dans `App.jsx` : avec une nouvelle `key`, React
recrée le composant.

### Recherche relancée en boucle

J'ai réutilisé `DestinationInput` pour le titre d'une étape, en lui passant
la fonction de recherche en prop (`rechercher`). La recherche repartait sans
arrêt : la fonction était recréée à chaque rendu de la page, donc l'effet
qui en dépend voyait une « nouvelle » fonction à chaque fois. Je l'ai mise
dans un `useCallback`, qui garde la même fonction tant que ses dépendances
ne changent pas.

### Renvoyé sur `/login` en rechargeant une page

Au rechargement, `user` vaut `null` le temps que Supabase réponde.
`RequireAuth` attend maintenant que `loading` soit `false` avant de décider.

## Dates

### Décalage d'un jour (UTC)

Une date « 2027-03-10 » sans heure est lue comme minuit UTC. Selon le
fuseau horaire, l'affichage ou les calculs pouvaient reculer d'un jour.

Je fais maintenant tout en UTC dans `lib/dates.js` (`timeZone: "UTC"` dans
`toLocaleDateString`, `setUTCDate`, `toISOString().slice(0, 10)`). Et les
dates au format « AAAA-MM-JJ » se comparent très bien comme du texte.

### Heures en « 09:30:00 »

Postgres renvoie aussi les secondes. `formatHeure` ne garde que « 09:30 »,
ce qui sert aussi à remplir l'input `time` quand on modifie une étape.

## Carte

### La carte ne s'affiche pas

Un `<MapContainer>` sans hauteur fait 0 pixel de haut. Il faut lui donner
une hauteur, en style ou en classe.

### Icônes de marqueurs cassées

Avec Vite, Leaflet ne trouve pas ses images de marqueurs par défaut.
`lib/leafletIcons.js` lui redonne les bonnes adresses avec
`L.Icon.Default.mergeOptions(...)`. Et sans `leaflet/dist/leaflet.css`
(importé dans `main.jsx`), les morceaux de la carte sont mal alignés.

### CARTO demande une clé

Les tuiles sombres de CARTO renvoyaient une image « API KEY REQUIRED ». Le
code HTTP était 200, donc je ne l'ai vu qu'en ouvrant l'image. Je suis
passé par OpenStreetMap avec un filtre CSS, puis par Esri, et maintenant
OpenFreeMap. Depuis, je vérifie qu'un service « gratuit » l'est vraiment
avant de m'en servir. Voir [APIs externes](APIs-externes).

### MapLibre : « Worker failed to load »

Avec le nouveau fond de carte, la carte restait vide avec cette erreur dans
la console. MapLibre fait une partie de son travail dans un Web Worker (un
script à part qui tourne en arrière-plan) et cherche ce fichier à côté de
son propre code. Mais Vite range le code ailleurs, donc le fichier n'y est
pas.

Je lui donne l'adresse moi-même :

```js
import { setWorkerUrl } from "maplibre-gl";
import workerUrl from "maplibre-gl/dist/maplibre-gl-worker.mjs?url";
setWorkerUrl(workerUrl);
```

Le `?url` demande à Vite de copier le fichier tel quel dans le build et de
me donner son adresse.

### Fiche blanche avec du texte blanc

Les fiches de la carte étaient blanches et le titre illisible. Mon CSS
mettait bien un fond sombre, mais le CSS de Leaflet est chargé après le mien
(la page d'un voyage est chargée en lazy). Quand deux règles ont la même
force, c'est la dernière qui gagne. J'ai écrit
`.leaflet-container .leaflet-popup-content-wrapper` au lieu de
`.leaflet-popup-content-wrapper` : le sélecteur est plus précis, donc il
gagne, peu importe l'ordre.

### Un logo à la place d'une photo

« Musées du Vatican » affichait le logo du musée, parce que c'est l'image
principale de sa page Wikipédia. J'avais déjà un filtre pour la photo de
couverture (seulement les `.jpg`, rien qui contienne « flag », « map »,
« logo »...). Je l'utilise maintenant aussi pour les lieux (`estUnePhoto`
dans `lib/wikipedia.js`).

Même genre de souci avec Rome, dont l'image principale est un montage de six
photos (`Collage_Rome.jpg`), moche en grand. J'ai ajouté « collage » et
« montage » au filtre, et c'est maintenant la photo du Wikipédia anglais
(la fontaine de Trevi) qui est prise.

### La carte bouge à chaque clic

Le recadrage automatique (`fitBounds`) se relançait à chaque rendu. Je ne
recadre plus que si le jour ou le nombre de points change.

## APIs

### Overpass instable

Je voulais m'en servir pour les suggestions de lieux, mais j'avais très
souvent des erreurs 406, 502 ou des timeouts (le serveur public est
saturé). Je l'ai remplacé par la recherche de Wikipédia.

### Wikipédia : lieux au hasard, coordonnées manquantes

- `geosearch` me donnait des arrêts de bus et des rues. Je suis passé à
  `nearcoord:` dans une recherche normale, qui classe par pertinence.
- `colimit` vaut 10 par défaut, donc la plupart des pages n'avaient pas de
  coordonnées. Avec `colimit: "max"` c'est réglé.
- Ma regex `tour` attrapait aussi « Tourisme ». Je l'ai changée en `tour\b`.
- Il n'y avait presque rien en français pour Tokyo, donc je cherche en
  français et en anglais.

### Nominatim renvoie du texte

`lat` et `lon` arrivent comme du texte, il faut `Number(...)`.

### Une requête par lettre tapée

Pour l'autocomplétion (Photon), j'attends 300 ms sans frappe avant de
chercher, et un `AbortController` annule les anciennes requêtes.

## Thème

### Champs date et heure illisibles en sombre

Il manquait `color-scheme: dark` sur `:root` (et `light` en mode clair).

### Flash sombre au chargement en mode clair

React démarre après le premier affichage de la page. Un petit script dans
`index.html` pose la classe `light` avant.

### Texte blanc sur blanc en mode clair

`text-white` ne s'inverse pas avec le thème. Sur le fond de page, j'utilise
`text-slate-50`. Et dans l'autre sens, un texte foncé sur un fond blanc fixe
doit être en `text-black`, pas en `text-slate-900` (ça m'est arrivé avec le
bouton du bandeau du dashboard). Voir [Design et thème](Design-et-theme).

### Deux boutons de thème pas synchronisés

Chaque bouton avait son propre `useState`. Maintenant ils lisent tous les
deux la classe de `<html>` avec `useSyncExternalStore` (`hooks/useTheme.js`).

## Design

### `position: sticky` qui ne marche pas

La carte (et la navbar) devaient rester en place quand on scrolle, mais
partaient avec la page. La cause était `overflow-x-hidden` sur la `<div>` qui
entoure toute l'appli. Un `overflow` autre que `visible` fait de l'élément
un « conteneur de défilement », et le sticky se colle à lui au lieu de la
fenêtre. Avec `overflow-x-clip`, ce qui dépasse est coupé sans créer de
conteneur de défilement.

### `useMatch("/trips/:id")` attrape aussi `/trips/new`

Je teste la route avec `useMatch` pour mettre la page d'un voyage en pleine
largeur. Mais pour `useMatch`, « new » est un `:id` comme un autre. Les
`<Routes>` font le bon choix (une route sans paramètre passe avant), mais
pas `useMatch`. Je teste donc aussi `useMatch("/trips/new")`.

### Numéros différents entre la liste et la carte

La carte ne numérote que les étapes qui ont une position, alors que la liste
les numérotait toutes. Une étape pouvait donc être « 3 » dans la liste et
« 2 » sur la carte. Maintenant la liste compte comme la carte, et les deux
utilisent la même fonction de tri (`trierParHeure`, dans `lib/dates.js`).

## Build

### « Some chunks are larger than 500 kB »

Vite affichait cet avertissement à chaque `npm run build`. Ce n'est pas une
erreur et l'appli marche, mais un gros fichier ralentit le premier
affichage.

Pour comprendre, j'ai fait un build avec `npx vite build --sourcemap`, puis
un petit script node qui lit le `.map` et additionne la taille par dossier
de `node_modules`. C'était react-dom, Supabase et react-router, pas mon
code.

Je les ai mis dans des fichiers séparés avec `codeSplitting.groups` dans
`vite.config.js`, et j'ai passé les pages secondaires en `lazy()` (voir
[Architecture](Architecture#découpage-du-build)). Attention, Vite 8 utilise
rolldown : l'option s'appelle `rolldownOptions` et il faut utiliser
`codeSplitting` (le message de Vite le dit), pas `manualChunks` comme dans
beaucoup de tutos.

L'avertissement est revenu avec MapLibre, qui fait 1,2 Mo à lui seul. Une
seule librairie ne se découpe pas. Elle a son propre fichier (groupe
`maplibre`) et n'est chargée que sur les pages avec une carte, donc j'ai
monté `chunkSizeWarningLimit` à 1300 kB, avec un commentaire qui explique
pourquoi.

## Divers

- Avec `type="email"`, si le texte n'a pas la forme d'un e-mail, le
  formulaire ne s'envoie pas, sans message. C'est la validation du
  navigateur, c'est normal.
- `<Route path>` et `<Link to>` doivent être identiques (`/trips/new` des
  deux côtés, pas `/trip/new` d'un côté).
- Il faut `e.preventDefault()` dans les `onSubmit`, sinon la page se
  recharge.

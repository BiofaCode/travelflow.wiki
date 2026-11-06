# APIs externes

Toutes les APIs que j'utilise sont gratuites et sans clé. Je les appelle
directement depuis le navigateur avec `fetch`, sans serveur à moi. Le code
est dans `src/lib/`.

Après l'histoire de CARTO (plus bas), j'ai pris l'habitude de tester une API
avec `curl` ou dans le navigateur avant de coder quoi que ce soit. Ça permet
de voir le vrai format de la réponse et de vérifier que c'est vraiment
gratuit.

| API | Fichier | Sert à |
|---|---|---|
| Nominatim | `lib/nominatim.js` | trouver les coordonnées de la destination |
| Photon | `lib/photon.js` | autocomplétion des destinations et des lieux |
| Wikipédia | `lib/wikipedia.js` | lieux à visiter (Explorer) et photos des villes |
| OpenFreeMap | `components/FondCarte.jsx` | fond de la carte |

## Nominatim (OpenStreetMap)

Nominatim me sert à géocoder la destination d'un voyage, par exemple
« Tokyo, Japon » en latitude et longitude. Ça donne le centre de la carte et
le point de départ des suggestions d'Explorer.

```
https://nominatim.openstreetmap.org/search?q=Rome&format=json&limit=1
```

- La fonction est `geocodeDestination(destination)`. Elle renvoie
  `{ lat, lon }` ou `null`.
- Elle est appelée dans un `useEffect` de `TripDetail.jsx` qui dépend
  seulement de `trip?.destination`. Sinon je regéocoderais à chaque ajout
  d'étape.
- Attention, `lat` et `lon` arrivent sous forme de texte, il faut
  `Number(...)`.

Nominatim demande au maximum 1 requête par seconde, et leurs règles
interdisent de s'en servir pour l'autocomplétion. Une requête quand on
ouvre un voyage, ça passe.

## Photon (komoot)

Photon propose des destinations pendant qu'on tape (« to » donne Tokyo,
Toronto, Toscane...). Lui aussi utilise les données OpenStreetMap, mais il
est fait exprès pour l'autocomplétion.

```
https://photon.komoot.io/api/?q=tokyo&limit=12&lang=fr&osm_tag=place
```

- `suggererDestinations(texte, signal)` renvoie au plus 6 résultats de la
  forme `{ id, nom, detail, type, lat, lon, label }`.
- `lang=fr` donne « Italie » au lieu de « Italia ».
- `osm_tag=place` ne garde que des lieux (pas de magasins ou de bureaux).
  Ensuite je ne garde que les villes, pays et régions, et j'ignore les
  quartiers et les lieux-dits.
- Tokyo est une « province » pour OpenStreetMap, mais Photon donne
  `type === "city"`, donc je le classe en ville.
- Photon renvoie parfois deux fois la même ville, j'enlève les doublons.
- C'est `DestinationInput.jsx` qui l'utilise. Il attend 300 ms sans frappe
  avant de chercher (`setTimeout`, et `clearTimeout` dans le nettoyage de
  l'effet), sinon il y aurait une requête par lettre. Un `AbortController`
  annule l'ancienne requête quand on retape, sinon une vieille réponse
  pourrait arriver après la nouvelle.

### Lieux proches

`lib/photon.js` contient aussi `suggererLieuxProches(texte, centre, signal)`.
Elle propose des lieux précis (musée, resto, monument...) autour de la
destination quand on tape le titre d'une étape :

```
https://photon.komoot.io/api/?q=colisee&lat=41.89&lon=12.49&limit=15&lang=fr
```

- Avec `lat` et `lon`, Photon met en avant ce qui est proche de ce point.
- J'ignore les routes, les zones, les frontières et les gares (`highway`,
  `landuse`, `railway`...), et tout ce qui est à plus de 50 km environ
  (sûrement une autre ville qui a le même nom).
- Chaque lieu reçoit un type (musee, monument, religieux, nature, resto,
  hotel, loisirs) d'après sa catégorie OpenStreetMap.

Dans `StepForm`, le champ Titre réutilise `DestinationInput` avec
`rechercher={chercherLieux}`. Avant qu'on tape, il propose les lieux
populaires de Wikipédia. Choisir un lieu remplit le titre et place
l'épingle sur la carte.

Photon est un serveur public de démo de komoot, sans garantie qu'il reste
disponible et sans quota officiel. Il faut l'utiliser raisonnablement, d'où
le délai de 300 ms.

## Wikipédia : lieux à visiter

L'onglet Explorer affiche les lieux connus autour de la destination, avec
une photo, une description et les coordonnées.

```
https://fr.wikipedia.org/w/api.php?action=query&generator=search
  &gsrsearch=nearcoord:10km,41.89,12.49&gsrlimit=50
  &prop=coordinates|pageimages|description&colimit=max
  &piprop=thumbnail|name&pithumbsize=400&pilimit=max
  &format=json&origin=*
```

- La fonction est `chercherLieux(lat, lon, motCle)` dans `lib/wikipedia.js`,
  appelée par le hook `useLieux`.
- `nearcoord:10km,lat,lon` cherche les pages autour du point, classées par
  pertinence. Les lieux connus sortent donc en premier.
- Avec un mot-clé, la recherche devient `temple nearcoord:15km,lat,lon`
  (rayon un peu plus grand).
- `origin=*` est obligatoire pour que le navigateur ait le droit d'appeler
  l'API (CORS).
- Sans `colimit=max`, les coordonnées ne sont renvoyées que pour 10 pages.
- Je filtre avec des regex. Je garde ce qui ressemble à un lieu (musée,
  église, parc, pont...) et j'enlève les clubs, batailles, gares,
  universités... Avec un mot-clé, je n'applique que le filtre qui enlève.
- La catégorie de chaque lieu (musee, religieux, loisirs, nature, monument)
  vient aussi de regex, d'abord sur la description, puis sur le titre.
- Je cherche en français et en anglais en même temps
  (`Promise.allSettled`, si une langue plante je garde l'autre). En
  français il n'y a presque rien pour Tokyo.
- Deux lieux à moins de 150 m environ sont sûrement le même endroit décrit
  dans les deux langues, j'en garde un seul.
- 30 lieux au maximum.
- L'image d'une page n'est pas toujours une photo (le logo des Musées du
  Vatican par exemple). Je garde seulement les `.jpg` dont le nom ne fait
  pas penser à un drapeau, une carte ou un logo (`estUnePhoto`).

Quelques tests : Rome donne 24 lieux, Lisbonne 13, Tokyo 7. Chercher
« voiture » à Munich donne le Musée BMW et le Deutsches Museum
Verkehrszentrum, « temple » à Tokyo donne Sensō-ji et Zōjō-ji.

Wikipédia n'est pas une base de lieux touristiques, donc il faut filtrer, et
parfois un lieu passe à travers ou manque. Il n'y a pas de clé, mais
Wikimedia demande de ne pas abuser. `useLieux` ne recharge rien si le centre
et le mot-clé n'ont pas changé.

## Wikipédia : photo d'une ville

`photoDestination(destination)` dans `lib/wikipedia.js` prend l'image
principale de la page Wikipédia de la ville (`prop=pageimages`,
`pithumbsize=1600`). Le hook `usePhotoDestination` l'utilise pour la
couverture d'un voyage, les cartes du dashboard, le bandeau « prochain
voyage » et les photos de l'accueil.

Pour certaines villes, cette image n'est pas une photo. Lisbonne, New York
et tous les pays ont un drapeau ou une carte, et Rome a un montage de six
petites photos. Je fais donc comme ça :

1. je garde seulement les `.jpg` dont le nom ne contient pas flag, drapeau,
   map, carte, blason, logo, collage, montage... (les drapeaux et les cartes
   sont en `.svg` ou `.png`, les photos en `.jpg`) ;
2. sinon je réessaie sur le Wikipédia anglais. Le titre anglais vient de
   `prop=langlinks`, dans la même requête. Lisbonne a un drapeau en
   français mais une vraie photo en anglais, et Rome a la fontaine de Trevi ;
3. sinon, sur la page d'un voyage, la photo d'un des lieux populaires du
   coin ;
4. sinon un dégradé de couleur.

Le résultat est gardé dans le `localStorage`. J'ai changé la clé en
`photo2:` quand j'ai ajouté « collage » au filtre, sinon les navigateurs
auraient gardé l'ancien montage de Rome. Les photos de Wikipédia sont sous
licence libre, c'est pour ça qu'il y a un petit « Photo : Wikipédia » dessus.

## Cache des réponses

`lib/cache.js` contient une seule fonction, `avecCache(cle, charger, persistant)`.

- Si la clé est déjà dans une `Map` en mémoire, elle renvoie le résultat
  directement, sans requête.
- Sinon elle appelle `charger()`, garde le résultat et le renvoie.
- Avec `persistant = true`, le résultat est aussi gardé dans le
  `localStorage` (préfixe `cache:`), donc il est encore là après un
  rechargement de la page.

| API | Clé | Persistant |
|---|---|---|
| Nominatim | `geo:` + destination en minuscules | oui (une ville ne bouge pas) |
| Photon destinations | `photon:` + texte | non |
| Photon lieux proches | `photon-lieux:` + centre + texte | non |
| Wikipédia lieux | `wiki:` + lat,lon + mot-clé | non |
| Wikipédia photo | `photo2:` + ville | oui |

Je ne garde que les réponses réussies. Si une requête plante ou est annulée
(parce que l'utilisateur continue à taper), rien n'est mis en cache et elle
sera refaite la prochaine fois. Les accès au `localStorage` sont dans un
`try/catch`, parce qu'il peut planter en navigation privée.

## Fond de carte : OpenFreeMap

C'est le fond de la carte, dans `components/FondCarte.jsx` (utilisé par
`TripMap` et `DashboardMap`).

```
https://tiles.openfreemap.org/styles/liberty   (mode clair)
https://tiles.openfreemap.org/styles/fiord     (mode sombre)
```

- C'est gratuit, sans clé et sans limite, avec les données OpenStreetMap.
  L'attribution (OpenFreeMap, OpenMapTiles, OpenStreetMap) est affichée en
  bas de la carte.
- Ce n'est pas une adresse d'images comme avant, mais un « style » : un
  fichier JSON qui dit comment dessiner les routes, l'eau, les parcs, les
  noms... Le navigateur dessine la carte lui-même avec MapLibre GL (en
  WebGL), donc elle reste nette à tous les zooms.
- Je garde Leaflet pour tout le reste. Le plugin
  `@maplibre/maplibre-gl-leaflet` ajoute simplement MapLibre comme une
  couche Leaflet.
- `liberty` ressemble à Google Maps (parcs verts, eau bleue, routes jaunes).
  En sombre, j'ai d'abord essayé `dark`, mais il était trop noir. `fiord`,
  bleu nuit, est plus lisible.

Wanderlog utilise Google Maps. Je ne l'ai pas pris parce qu'il faut une clé
liée à un compte de facturation avec une carte de crédit, et la clé serait
visible dans le front. OpenFreeMap donne un rendu proche sans tout ça.

### Ce que j'ai essayé avant

1. Les tuiles OpenStreetMap avec un filtre CSS pour les assombrir
   (`filter: invert(1) hue-rotate(180deg) ...`). Les couleurs étaient
   bizarres.
2. CARTO (`basemaps.cartocdn.com/dark_all/...`). En testant, j'ai vu qu'il
   renvoyait une image « API KEY REQUIRED » à la place de la carte. Abandonné.
3. Esri (`server.arcgisonline.com/...`), gardé jusqu'à l'étape 1 du
   design. Ça marchait, mais c'était flou entre deux zooms et assez terne.
4. OpenFreeMap avec MapLibre, ce que j'utilise maintenant.

## Overpass : abandonné

Au départ, les suggestions de lieux devaient venir d'Overpass API, qui
permet des requêtes sur toute la base OpenStreetMap (« tous les musées à
5 km »).

J'ai arrêté parce qu'en testant j'avais très souvent des erreurs 406, 502 ou
des timeouts. Le serveur public est saturé et je ne pouvais pas compter
dessus pour une démo.

Wikipédia répond de façon fiable, et en plus il classe les résultats par
pertinence (les lieux connus d'abord). Voir aussi
[Problèmes rencontrés](Problemes-rencontres).

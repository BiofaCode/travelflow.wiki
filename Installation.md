# Installation

Comment lancer TravelFlow en local.

## Ce qu'il faut

- Node.js (une version LTS récente) et npm
- Git
- Un compte Supabase gratuit avec un projet

## 1. Cloner le projet

```
git clone https://git.s2.rpn.ch/Fabio/travelflow.git
cd travelflow
```

## 2. Installer les dépendances

```
npm install
```

## 3. Créer le fichier `.env.local`

Il va à la racine du projet. Il n'est jamais commit, le `.gitignore` ignore
tous les fichiers `*.local`.

```
VITE_SUPABASE_URL=...
VITE_SUPABASE_PUBLISHABLE_KEY=...
```

Les deux valeurs sont sur le dashboard Supabase, dans Project Settings puis
Data API (l'URL du projet et la clé publishable).

- Le préfixe `VITE_` est obligatoire, sinon Vite ne donne pas la variable au
  code.
- La clé publishable peut être dans le front parce que les données sont
  protégées par la RLS. La clé `service_role`, elle, ne doit jamais s'y
  retrouver.
- Après avoir changé `.env.local`, il faut relancer `npm run dev`.

## 4. Créer les tables dans Supabase

Dans le SQL Editor de Supabase, lancer le SQL de la page
[Base de données](Base-de-donnees), dans cet ordre :

1. `create table trips` puis `create table steps`
2. les deux `alter table trips add column` (`destination` et `voyageurs`)
3. `enable row level security` et les deux policies
4. les GRANT (tables et séquences)

Sans les GRANT, Supabase répond `permission denied for table trips` (voir
[Problèmes rencontrés](Problemes-rencontres)).

Si la confirmation par e-mail est activée dans Supabase Auth, il faut
cliquer sur le lien reçu avant de pouvoir se connecter.

## 5. Ajouter le voyage de démo (optionnel)

`supabase/demo-rome.sql` crée un voyage « Week-end à Rome (démo) » de 4
jours avec 16 étapes. Il suffit de le coller dans le SQL Editor, de mettre
l'e-mail de son compte en haut du script et de cliquer sur Run. On peut le
relancer, il remplace l'ancien.

## 6. Lancer

```
npm run dev
```

Puis ouvrir l'adresse affichée (par défaut http://localhost:5173).

## Autres commandes

```
npm run build     # build de production dans dist/
npm run preview   # tester le build en local
npm run lint      # vérifier le code avec eslint
```

## Si ça ne marche pas

- Rien ne charge et la console montre des erreurs réseau vers Supabase : le
  projet est sûrement en pause (ça arrive sur le plan gratuit). Il faut le
  relancer depuis le dashboard.
- `permission denied` : il manque les GRANT.
- « Il manque la colonne voyageurs » : il faut lancer le `alter table` de
  `voyageurs`.
- Pas de suggestions dans Explorer ou pas d'autocomplétion : ces APIs sont
  publiques, il faut juste internet (voir [APIs externes](APIs-externes)).
- La carte reste grise : MapLibre a besoin de WebGL. Ça marche sur tous les
  navigateurs récents, sauf si l'accélération matérielle est désactivée.

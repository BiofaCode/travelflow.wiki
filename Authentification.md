# Authentification

Gérée entièrement par Supabase Auth (`auth.users`). Pas de mot de passe ni
session gérés à la main côté app.

## Inscription / connexion

| Page | Appel Supabase | Comportement |
|---|---|---|
| `Signup.jsx` | `supabase.auth.signUp({ email, password })` | Pas de redirection auto : un état `success` affiche "vérifie ta boîte mail" à la place du formulaire (confirmation email possible selon la config du projet) |
| `Login.jsx` | `supabase.auth.signInWithPassword({ email, password })` | Si `error` est `null`, `navigate("/")` vers le dashboard |

Les deux pages suivent le même schéma : inputs contrôlés (`value` +
`onChange` + `useState`), `error.message` affiché dans un state dédié si
Supabase renvoie une erreur, `e.preventDefault()` pour éviter le rechargement
natif du formulaire.

## Savoir qui est connecté partout dans l'app

Un Context React (`createContext`/`useContext`) évite de redemander "qui est
connecté" à chaque page. Séparé en 3 fichiers à cause d'une règle eslint
(`react-refresh/only-export-components` : un fichier avec un composant ne
doit exporter que des composants) :

- `context/authContext.js` : juste `createContext(null)`.
- `context/AuthContext.jsx` : le composant `AuthProvider`, contient toute la
  logique.
- `hooks/useAuth.js` : raccourci `useContext(AuthContext)`, utilisé partout
  via `const { user } = useAuth()`.

`AuthProvider` enveloppe `<App />` dans `main.jsx` (même logique que
`BrowserRouter`).

```js
useEffect(() => {
  // session déjà active au chargement (ex: page rechargée) ?
  supabase.auth.getSession().then(({ data: { session } }) => {
    setUser(session?.user ?? null);
    setLoading(false);
  });

  // login/logout/refresh... déclenchent cette fonction, user reste à jour partout
  const { data: listener } = supabase.auth.onAuthStateChange((_event, session) => {
    setUser(session?.user ?? null);
  });

  return () => listener.subscription.unsubscribe();
}, []);
```

- `user` vaut `null` si personne n'est connecté, sinon l'objet user Supabase
  (utilisé par ex. dans `Navbar.jsx` pour afficher l'email + bouton
  déconnexion, ou dans `NewTrip.jsx` pour poser `user_id` à la création).
- `supabase.auth.signOut()` (bouton dans `Navbar.jsx`) déconnecte ; pas
  besoin de remettre `user` à `null` à la main, `onAuthStateChange` le
  détecte tout seul.

## Où se fait vraiment la protection des données

Aucune route n'est bloquée côté front dans `App.jsx` (`/trips/:id`, etc.
sont toutes publiques niveau routing) : la protection réelle se fait au
niveau de la base, via les policies RLS sur `trips`/`steps` (voir
[Base de données](Base-de-donnees)). Un utilisateur non connecté qui appelle
l'API ne reçoit tout simplement aucune ligne.

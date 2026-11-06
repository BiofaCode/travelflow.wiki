# Authentification

Tout passe par Supabase Auth (table `auth.users`). Je ne gère aucun mot de
passe ni aucune session à la main dans l'appli.

## Inscription et connexion

| Page | Appel Supabase | Ce qui se passe |
|---|---|---|
| `Signup.jsx` | `supabase.auth.signUp({ email, password })` | Pas de redirection : le formulaire est remplacé par un message « vérifie ta boîte mail » (si la confirmation par e-mail est activée) |
| `Login.jsx` | `supabase.auth.signInWithPassword({ email, password })` | Si `error` est `null`, `navigate("/")` vers le dashboard |

Les deux pages sont faites pareil. Les inputs sont contrôlés (`value`,
`onChange` et un `useState`), le message d'erreur de Supabase s'affiche dans
un state à part, et `e.preventDefault()` empêche le navigateur de recharger
la page à l'envoi du formulaire. Un state `envoi` désactive le bouton
pendant l'appel.

Quand on est déjà connecté et qu'on va sur `/login` ou `/signup`, la page
fait `<Navigate to="/" replace />`. Il n'y a pas de raison de se reconnecter.

Sur grand écran, les deux pages ont à gauche une grande photo de
destination prise sur Wikipédia (`AuthVisuel.jsx`), cachée sur mobile.

## Savoir qui est connecté partout dans l'appli

J'utilise un Context React (`createContext` / `useContext`) pour ne pas
redemander à chaque page qui est connecté. Il est coupé en 3 fichiers à
cause d'une règle eslint (`react-refresh/only-export-components`, un fichier
avec un composant ne doit exporter que des composants) :

- `context/authContext.js` contient juste `createContext(null)` ;
- `context/AuthContext.jsx` contient le composant `AuthProvider` avec toute
  la logique ;
- `hooks/useAuth.js` est un raccourci pour `useContext(AuthContext)`. Partout
  ailleurs j'écris simplement `const { user, loading } = useAuth()`.

`AuthProvider` entoure `<App />` dans `main.jsx` (à l'intérieur de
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

Le provider donne deux valeurs, `user` et `loading`.

- `user` vaut `null` si personne n'est connecté, sinon c'est l'utilisateur
  Supabase. `Navbar.jsx` s'en sert pour afficher l'e-mail et le bouton de
  déconnexion, `NewTrip.jsx` pour remplir `user_id` à la création.
- `loading` reste à `true` tant que `getSession()` n'a pas répondu. C'est
  important parce qu'au rechargement d'une page, pendant un court moment, on
  ne sait pas encore si quelqu'un est connecté.

## Déconnexion

Le bouton est dans `Navbar.jsx` (en haut sur ordi et dans le menu mobile).
Il fait `await supabase.auth.signOut()` puis `navigate("/login")`. Je n'ai
pas besoin de remettre `user` à `null` moi-même, `onAuthStateChange` s'en
rend compte tout seul.

## Pages protégées avec RequireAuth

`components/RequireAuth.jsx` entoure les pages privées dans `App.jsx` :

```jsx
<Route path="/trips/:id" element={<RequireAuth><PageVoyage /></RequireAuth>} />
```

```js
export default function RequireAuth({ children }) {
  const { user, loading } = useAuth();
  if (loading) return <Spinner />;
  if (!user) return <Navigate to="/login" replace />;
  return children;
}
```

- Les pages protégées sont `/trips/new`, `/trips/:id` et `/trips/:id/edit`.
- Le `if (loading)` est indispensable. Sans lui, en rechargeant la page d'un
  voyage, `user` vaut encore `null` pendant une fraction de seconde et on
  serait renvoyé sur `/login` alors qu'on est connecté.
- Avec `replace`, la page protégée ne reste pas dans l'historique. Le bouton
  retour ne ramène donc pas en boucle dessus.

## Redirections

| Situation | Résultat |
|---|---|
| Pas connecté, va sur `/` | page d'accueil publique (`Home`) |
| Connecté, va sur `/` | `Dashboard` (mes voyages) |
| Pas connecté, va sur une page protégée | `/login` |
| Connecté, va sur `/login` ou `/signup` | `/` |
| Connexion réussie | `/` |
| Déconnexion | `/login` |
| Pas connecté, clique sur « Créer » dans la barre de l'accueil | `/signup` |

## Où les données sont vraiment protégées

`RequireAuth` sert surtout au confort, pour ne pas afficher une page vide.
La vraie protection est dans la base, avec les policies RLS sur `trips` et
`steps` (voir [Base de données](Base-de-donnees)). Même en appelant l'API
directement, un utilisateur ne reçoit que ses propres lignes, et quelqu'un
qui n'est pas connecté n'en reçoit aucune.

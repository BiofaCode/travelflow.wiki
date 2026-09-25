# Fonctionnalités

## Routes

| Route | Page | Description |
|---|---|---|
| `/` | `Dashboard.jsx` | Liste des voyages de l'utilisateur connecté |
| `/trips/new` | `NewTrip.jsx` | Création d'un voyage |
| `/trips/:id` | `TripDetail.jsx` | Détail d'un voyage + étapes par jour |
| `/trips/:id/edit` | `EditTrip.jsx` | Modification d'un voyage |
| `/login` | `Login.jsx` | Connexion |
| `/signup` | `Signup.jsx` | Inscription |
| `*` | — | Page 404 ("Page introuvable.") |

Voir [Authentification](Authentification) pour le détail connexion/session,
et [Base de données](Base-de-donnees) pour les tables `trips`/`steps`.

## Dashboard (liste des voyages)

- `supabase.from("trips").select("*")` : pas besoin de filtrer par
  `user_id` dans le code, la policy RLS le fait automatiquement (chacun ne
  reçoit que ses propres voyages).
- États `loading` (affiche "Chargement...") et `trips` (rempli une fois la
  réponse arrivée).
- Chaque voyage affiché via `TripCard.jsx` (`trips.map(...)`, `key={trip.id}`).

## Créer un voyage (`NewTrip.jsx`)

- Un seul state objet pour les 4 champs (`titre`, `date_debut`, `date_fin`,
  `budget_total`), mis à jour avec `{ ...form, [e.target.name]: e.target.value }`.
- `user_id: user.id` (via `useAuth()`) ajouté à la volée avant l'insert,
  sinon la policy RLS refuse la création (`with check` attend
  `user_id = auth.uid()`).
- `budget_total` reconverti en `Number(...)` avant l'envoi (un input renvoie
  toujours une string).

## Détail d'un voyage (`TripDetail.jsx`)

- Requête avec jointure en un seul appel :
  `supabase.from("trips").select("*, steps(*)").eq("id", id).single()`,
  possible grâce à la clé étrangère `steps.trip_id -> trips.id`.
- Étapes regroupées par jour : `[...new Set(trip.steps.map(s => s.jour))]`
  donne la liste des jours disponibles, un onglet par jour
  (`jourActif` en state), affichage filtré (`steps.filter(s => s.jour === jourActif)`)
  via `StepItem.jsx`.
- Bouton suppression : `window.confirm(...)` puis
  `supabase.from("trips").delete().eq("id", id)`. Les étapes du voyage
  partent automatiquement (`on delete cascade` sur `steps.trip_id`), pas de
  suppression manuelle nécessaire.
- Lien vers `/trips/:id/edit` pour modifier le voyage.

## Modifier un voyage (`EditTrip.jsx`)

- Charge le voyage existant (`select("*").eq("id", id).single()`) et
  pré-remplit le même formulaire que `NewTrip.jsx`.
- `form` vaut `null` tant que le chargement n'est pas terminé (affiche
  "Chargement...").
- Soumission : `supabase.from("trips").update({...}).eq("id", id)`, puis
  retour vers `/trips/:id`.

## Navigation (`Navbar.jsx`)

Affichage conditionnel selon `useAuth()` :
- Connecté : email de l'utilisateur + bouton "Déconnexion"
  (`supabase.auth.signOut()`).
- Non connecté : liens "Connexion" / "Inscription".

## Pas encore fait

- Carte des étapes (`latitude`/`longitude` déjà en base sur `steps`, pas
  encore affichées).
- Table `data/trips.js` (mock) : n'est plus utilisée nulle part, à
  supprimer.

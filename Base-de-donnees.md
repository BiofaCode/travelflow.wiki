# Base de données

PostgreSQL via Supabase. 3 tables, dont une gérée automatiquement par Supabase Auth.

```
auth.users ──< trips ──< steps
```

## auth.users

Gérée par Supabase, pas créée à la main. Contient email, mot de passe (hashé), etc.

## trips

| Colonne | Type | Notes |
|---|---|---|
| id | bigint | identity, clé primaire |
| user_id | uuid | référence auth.users(id), cascade |
| titre | text | |
| date_debut | date | |
| date_fin | date | |
| budget_total | numeric | |
| created_at | timestamptz | défaut now() |

## steps

| Colonne | Type | Notes |
|---|---|---|
| id | bigint | identity, clé primaire |
| trip_id | bigint | référence trips(id), cascade |
| jour | date | |
| heure | time | |
| titre | text | |
| notes | text | |
| cout | numeric | |
| latitude / longitude | double precision | pour la carte, pas encore utilisé |

## Sécurité (RLS)

Row Level Security activée sur les deux tables. Un utilisateur ne voit/modifie
que ses propres voyages (`trips.user_id = auth.uid()`), et pour `steps` la
policy remonte jusqu'au voyage parent via une sous-requête (pas de `user_id`
direct sur cette table).

Les GRANT (droits de base sur les tables/sequences pour le rôle
`authenticated`) doivent être configurés en plus de la RLS — les deux sont des
couches de sécurité différentes.

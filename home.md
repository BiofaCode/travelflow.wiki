# Wiki TravelFlow

TravelFlow est un planificateur de voyage que je fais en React pour le cours
de dev web (3e année). On crée un voyage avec une destination, des dates et
un nombre de voyageurs, puis on ajoute des étapes jour par jour. Les étapes
s'affichent sur une carte et le budget se calcule tout seul. L'appli propose
aussi des lieux à visiter autour de la destination.

![Page d'un voyage](captures/design-etape2-carte-clair.webp)

| Accueil | Mes voyages |
|---|---|
| ![Accueil](captures/design-etape3-accueil.webp) | ![Dashboard](captures/design-etape3-dashboard.webp) |

*(captures faites avec des voyages de démo)*

## Sommaire

- [Installation](Installation) : lancer le projet en local
- [Architecture](Architecture) : dossiers, routes, d'où viennent les données
- [Base de données](Base-de-donnees) : tables `trips` et `steps`, RLS, GRANT
- [Authentification](Authentification) : connexion, session, pages protégées
- [Fonctionnalités](Fonctionnalites) : ce que fait l'appli, écran par écran
- [APIs externes](APIs-externes) : Nominatim, Photon, Wikipédia, OpenFreeMap
- [Design et thème](Design-et-theme) : logo, refonte, couleurs, mode clair
- [Problèmes rencontrés](Problemes-rencontres) : les bugs que j'ai eus et comment je les ai réglés
- [Planning et tâches](Planning-et-taches) : où j'en suis, ce qui reste à faire

## Stack

| Partie | Outil |
|---|---|
| Front | React 19 + Vite |
| Style | Tailwind CSS v4 (plugin `@tailwindcss/vite`) |
| Navigation | react-router-dom v7 |
| Carte | Leaflet + react-leaflet, fond MapLibre (OpenFreeMap) |
| Icônes | lucide-react |
| Back-end | Supabase (auth + PostgreSQL) |
| APIs gratuites sans clé | Nominatim, Photon, Wikipédia |

Il n'y a pas de serveur à moi. Le front parle directement à Supabase, et
c'est la base elle-même qui protège les données grâce à la RLS.

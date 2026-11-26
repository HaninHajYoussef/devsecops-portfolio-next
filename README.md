# Portfolio DevSecOps – Next.js dockerisé

## Problème
Mon portfolio demandait une installation manuelle longue et fragile (Node, dépendances, API). Ce dépôt le rend reproductible avec Docker.

## Mon rôle
J'ai migré le portfolio vers Next.js, créé l'API Express et dockerisé le frontend et l'API avec Docker Compose.

## Technologies
Next.js, Node.js/Express, Docker, Docker Compose

## Fonctions principales
- Pages projets construites en composants Next.js
- API Express (dossier `api/`)
- Lancement de toute l'application avec une seule commande

## Installation
git clone https://github.com/HaninHajYoussef/devsecops-portfolio-next.git
cd devsecops-portfolio-next
cp .env.example .env
docker compose up -d

## Test
Ouvrir http://localhost:3000 : la page d'accueil du portfolio s'affiche.

## Captures
![Accueil](captures/portfolio.png)

## Notes
Les variables d'environnement sont décrites dans `.env.example` (aucun secret dans le dépôt).

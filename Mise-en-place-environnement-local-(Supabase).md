# Prérequis

- git
- docker-compose
- docker

# Déploiement local

## Get the code
git clone --depth 1 https://github.com/supabase/supabase

## Go to the docker folder
cd supabase/docker

## Copy the fake env vars
cp .env.example .env

# Gestion des credentials supabase en local

## Génération du JWT

https://supabase.com/docs/guides/self-hosting#api-keys

Dans le .env, remplacer les valeurs suivantes :
 - JWT secret
 - ANON_KEY
 - SERVICE_ROLE_KEY

Pour JWT, prendre celui généré par le lien

Pour cela, cliquer sur "Generate JWT", une fois pour ANON_KEY, une fois pour SERVICE_ROLE_KEY
et copier coller chaque token généré dans le fichier

Faire la même chose dans volumes/api/kong.yml

# Import du dump de prod

- Installer Postgres 15
- Télécharger l'export de la base sur Discord
- Se positionner dans le dossier où le fichier s'est téléchargé
- Dans un terminal: ``

# Démarrage de l'environnement local

docker compose up





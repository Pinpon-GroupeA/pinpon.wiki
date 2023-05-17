# Lancer l'application

TO DO


# Structure globale du projet

![structure](https://github.com/Pinpon-GroupeA/pinpon/assets/91788047/cbea686a-e4e6-40ee-83e6-2ff568a95c28)


# Structure de l'application React Native

|   Dossiers     |   Description    |
|---    |:-:    |
|   /app    |   Les pages de l'application    |
|   /components    |   Les composants des pages de l'application    |
|   /constants    |   Les constantes globales    |
|   /hooks    |   Hooks customisés utilisés   |
|   /stores    |   Stockage de l'état de l'aplication    |
|   /types    |   Types customisés utilisés    |
|   /utils    |   Fonctions pouvant être réutilisées    |


# Structure du back drone

|   Fichier    |   Description    |
|---    |:-:    |
|   drone_actions.py    |   toutes les actions réalisées par le drone    |
|    supabase_handler.py   |   communication avec supabase    |
|   utils.py    |   fonctions utilisées dans drone_actions.py et supabase_handler.py    |



# Installer l'environnement de développement

## Base de données

Utiliser https://app.supabase.com/ .
Créer une organisation.
Créer un projet.
Importer le dump (fichier dump.sql) dans la base de données avec la commande (depuis le dossier où se situe dump.sql) : 
```
psql -h [url database] -p 5432 -d postgres -U postgres < dump.sql
```
PS: l'url de la database est trouvable dans l'onglet database des paramètres.

## Application React Native

Cloner le projet github localement.
Installer yarn ou npm pour récupérer les dépendances du projet github.
Modifier le .env avec l'url et la clé anon de l'API (cf. paramètres sur le site).

## Back drone

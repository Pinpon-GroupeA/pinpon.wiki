# Lancer l'application

TO DO


# Structure globale du projet

![structure](https://github.com/Pinpon-GroupeA/pinpon/assets/91788047/cbea686a-e4e6-40ee-83e6-2ff568a95c28)


# Structure de l'application React Native

|   dossier     |   description    |
|---    |:-:    |
|   app    |   les pages de l'application    |
|   components    |   les composants des pages de l'application    |
|   constants    |   les constantes globales    |
|   hooks    |   hooks customisés utilisés   |
|   stores    |   stockage de l'état de l'aplication    |
|   types    |   types customisés utilisés    |
|   utils    |   fonctions pouvant être réutilisées    |


# Structure du back drone

|   fichier    |   description    |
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
> ⚠️ Installtion only works for ubuntu and java 11

1. Install QGroundControl: https://docs.qgroundcontrol.com/master/en/getting_started/download_and_install.html

2. Run `git clone https://github.com/PX4/PX4-Autopilot.git`

3. In a terminal run QGroundControl

4. Run `./PX4-Autopilot/Tools/setup/ubuntu.sh`

5. In a terminal
    * go to PX4-Autopilot folder
    * run this for init the simulation at ISITC location: 
        `export PX4_HOME_LON=-1.638537`
        `export PX4_HOME_LAT=48.115008`

6. Run `make px4_sitl jmavsim` (only work with java 11)

7. Run supabase_handler.py in BACK-DRONE

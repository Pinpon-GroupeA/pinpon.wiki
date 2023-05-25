# Lancer l'application

## Application avec les paramètres par défaut

1. Récupérer l'APK dans les releases du projet github : 
[releases](https://github.com/Pinpon-GroupeA/pinpon/releases)

2. Installer l'APK sur une tablette Android.

3. Lancer l'application.

## Modifier les paramètres (optionnel)

Modifier les environnements dans github : 
[env](https://github.com/Pinpon-GroupeA/pinpon/settings/environments)

## Build de l'application

Lancer un build de l'application (run workflow) en précisant dans le build (dernier paramètre) le supabase à utiliser : 
[build](https://github.com/Pinpon-GroupeA/pinpon/actions/workflows/build.yml)

## Lancer le drone

1. Lancer `git clone https://github.com/Pinpon-GroupeA/back-drone.git` sur la machine du drone

2. Lancer `pip install -r requirements.txt`

2. Lancer `supabase_handler.py`

# Structure globale du projet

![structure](https://github.com/Pinpon-GroupeA/pinpon/assets/91788047/cbea686a-e4e6-40ee-83e6-2ff568a95c28)

# Structure de l'application React Native

| Dossiers    |                Description                |
| ----------- | :---------------------------------------: |
| /app        |        Les pages de l'application         |
| /components | Les composants des pages de l'application |
| /constants  |          Les constantes globales          |
| /hooks      |         Hooks customisés utilisés         |
| /stores     |    Stockage de l'état de l'aplication     |
| /types      |         Types customisés utilisés         |
| /utils      |    Fonctions pouvant être réutilisées     |

# Structure du back drone

| Fichier             |                           Description                            |
| ------------------- | :--------------------------------------------------------------: |
| drone_actions.py    |            Toutes les actions réalisées par le drone             |
| supabase_handler.py |                   Communication avec supabase                    |
| utils.py            | Fonctions utilisées dans drone_actions.py et supabase_handler.py |

# Installer l'environnement de développement

## Base de données

1. Utiliser https://app.supabase.com/ .

2. Créer une organisation.

3. Créer un projet.

4. Importer le dump (fichier dump.sql) dans la base de données avec la commande (depuis le dossier où se situe dump.sql) :

```
psql -h [url database] -p 5432 -d postgres -U postgres < dump.sql
```

PS: l'url de la database est trouvable dans l'onglet database des paramètres.

## Application React Native

1. Cloner le projet github localement. `git clone https://github.com/Pinpon-GroupeA/pinpon.git`

2. Installer yarn ou npm pour récupérer les dépendances du projet github.

3. Modifier le .env avec l'url et la clé anon de l'API (cf. paramètres sur le site).


## Installation du simulateur du drone

> ⚠️ L'installation fonctionne seulement sur Ubuntu et java 11

1. Installer QGroundControl: https://docs.qgroundcontrol.com/master/en/getting_started/download_and_install.html

2. Lancer `git clone https://github.com/PX4/PX4-Autopilot.git`

3. Dans un terminal lancer QGroundControl

4. Lancer `./PX4-Autopilot/Tools/setup/ubuntu.sh`

5. Dans un terminal
    * Aller au dossier PX4-Autopilot
    * Lancer ceci pour initialiser le simulateur localisé à l'ISTIC : 
``` 
export PX4_HOME_LON=-1.638537 
export PX4_HOME_LAT=48.115008
```     

6. Lancer `make px4_sitl jmavsim` (fonctionne seulement avec java 11)
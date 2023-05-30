# Documentation fonctionnelle

## Maquette

<https://www.figma.com/file/27KwL8whDfLw1TfqyeDyaW/projet-pompier?type=design&node-id=0-1&t=XlteAiVPyVssebuV-0>

## 1. Générale

### 1.1. Page de connexion

#### 1.1.1. Maquette

![image](https://user-images.githubusercontent.com/47176899/234800100-1abe4177-23bd-427f-8b61-5a87c05f4975.png)

#### 1.1.2. Application

<img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/469de8fe-eab0-485d-a1a2-50bb490c2b64" alt="Login page" width="300" />

#### 1.1.3. Champs

| index | id          | libellé      | type   | description                                                                           | action    |
| ----- | ----------- | ------------ | ------ | ------------------------------------------------------------------------------------- | --------- |
| 1     | id          | identifiant  | texte  | (obligatoire) Champ texte permettant d'inscrire son identifiant afin de se connecter  | éditable  |
| 2     | pwd         | mot de passe | texte  | (obligatoire) Champ texte permettant d'inscrire son mot de passe afin de se connecter | éditable  |
| 3     | btn_connect | connexion    | bouton | Bouton permettant de se connecter à l'application                                     | cliquable |

#### 1.1.4. Fonctionnalités

| id      | champ actionable | type action | description                                                                        |
| ------- | ---------------- | ----------- | ---------------------------------------------------------------------------------- |
| connect | btn_connect      | clic        | Si identifiant et mot de passe correct, redirection sur "Page liste interventions" |

### 1.2.  Page liste interventions

#### 1.2.1. Maquette

![image](https://user-images.githubusercontent.com/47176899/235610608-fe7f0d54-9218-4079-9fda-58518d8f850b.png)

#### 1.2.2. Application

| COS | CODIS |
| ----- | ----|
| <img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/9af311b5-fd5a-4831-b8e8-6498e74771bf" alt="COS intervention list" width="300" /> | <img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/237d19c3-1d3d-4fe9-8efe-4e93a8d376f0" alt="CODIS intervention list" width="600" /> <img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/45e5be96-55bf-4818-bd3a-6302fde5dbd1" alt="CODIS intervention list with swipe" width="600" /> | 


#### 1.2.3. Champs

| index | id             | libellé         | type         | description                                                                                      | action    |
| ----- | -------------- | --------------- | ------------ | ------------------------------------------------------------------------------------------------ | --------- |
| 1     | voir_demandes  | Moyens Demandés | texte        | (Pour CODIS) Bouton permettant de voir toutes les demandes en cours                              | cliquable |
| 2     | lieu           | N/A             | texte        | Adresse ou coordonnée de l'intervention                                                          | N/A       |
| 3     | date           | N/A             | date         | Date de la création de l'intervention                                                            | N/A       |
| 4     | nb_demande     | N/A             | Nombre       | (Pour CODIS) Affiche une pastille avec le nombre de moyens demandés pour chaque intervention     | N/A       |
| 4     | statut         | N/A             | Texte        | Affiche le statut de l'intervention                                                              | N/A       |
| 5     | type_inter     | N/A             | liste(texte) | Type de l'intervention (INC=incendie (texte en rouge) ou SAP=secours à personne (texte en vert)) | N/A       |
| 6     | id             | N/A             | Texte        | Affiche l'id de l'intervention                                                                   | N/A       |
| 7     | btn_crea_inter | (+)             | bouton       | (Pour CODIS) bouton permettant de créer de nouvelles interventions                               | cliquable |

#### 1.2.4. Fonctionnalités

| id                   | champ actionnable                                    | type action | description                                                                                                                                                 |
| -------------------- | ---------------------------------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| direct_demandes      | voir_demandes                                        | clic        | En tant que CODIS, redirection vers "Page demandes page"                                                                                                      |
| direct_inter         | bloc(lieu, date, nb_demande, statut, type_inter, id) | clic        | Redirection vers "Page carte" pour COS et "Page moyens demandés" pour CODIS                                                                                   |
| crea_inter           | btn_crea_inter                                       | clic        | En tant que CODIS, affiche la modal de création d'intervention                                                                                              |
| mise_evid_inter      | nb_demande                                           | passif      | En tant que CODIS, pastille de notification s'affiche si l'intervention à fait au moins une demande                                                         |
| prio_inter           | bloc(lieu, date, nb_demande, statut, type_inter, id) | passif      | En tant que CODIS, les interventions avec le plus de demandes de moyens sont affichées en priorité, puis les interventions sont triées par date de création |
| direct_tous_demandes | voir_demandes                                        | clic        | En tant que CODIS, redirection vers "Page toutes demandes page"                                                                                               |

## 2. Côté COS

### 2.1. Page carte

#### 2.1.1. Maquette

![image](https://user-images.githubusercontent.com/47176899/234803132-e326665d-9e0b-4758-80b1-9307a46f99c9.png)

#### 2.1.2. Application

<img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/9e9fff24-6e56-4dfb-a835-566b2a23c29e" alt="COS map" width="600" />


#### 2.1.3. Champs

| index | id        | libellé           | type          | description                                    | action    |
| ----- | --------- | ----------------- | ------------- | ---------------------------------------------- | --------- |
| 1     | couleurs  | type :            | liste (image) | Affiche la liste des couleurs                  | cliquable |
| 2     | moyens    | Moyens :          | liste (image) | Affiche la liste des symboles pour les moyens  | cliquable |
| 3     | actions   | Zones d'actions : | liste (image) | Affiche la liste des symboles lié au CRM       | cliquable |
| 4     | sources   | Cible/Source :    | liste (image) | Affiche la liste des symboles pour les sources | cliquable |
| 5     | carte     | N/A               | Map           | Affiche la carte des opérations                | N/A       |
| 6     | btn_lines | N/A               | Bouton        | Bouton permettant de tracer des lignes         | cliquable |

#### 2.1.4. Fonctionnalités

| id               | champ actionable                         | type action   | description                                                                                                    |
| ---------------- | ---------------------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------- |
| affiche_couleurs | couleurs                                 | Clic          | Permet de sélectionner une couleur afin de désigner un type de problème                                        |
| place_symboles   | bloc(actions, sources, moyens), carte    | Clic          | Permet de sélectionner un symbole et de le déposer sur la carte, pour l'instant pas de couleur par défaut      |
| points_eau       | carte                                    | Passif        | La carte affiche sous forme de point bleu les accès d'eau                                                      |
| details_eau      | carte                                    | Clic          | Si clique sur un point bleu (accès d'eau) affiche les détails du point d'eau                                   |
| synchro          | carte                                    | Passif        | Lorsque 2 COS se connectent à la même intervention, les informations concernant la carte sont synchrones.      |
| synchro_symbole  | carte                                    | Passif        | Lorsqu'un COS accède à la carte, il récupère l'ensemble des symboles déjà placé concernant la situation        |
| suppr_moyen      | (actions ou sources ou moyens) sur carte | Clic          | Affiche une croix afin de supprimer un symbole sur la carte                                                    |
| draw_lines       | btn_lines                                | Clic          | Change le mode, afin de dessiner des lignes sur la carte ou non                                                |
| moyen_dispo      | moyens                                   | Passif        | Affiche les moyens accepté et non placé sur la carte                                                           |
| moyen_heure      | moyens                                   | Clic          | Affiche une modal permettant de modifier les heures du moyen                                                   |
| synchro_tableau  | moyens                                   | Passif        | Si modification des heures d'arrivée du moyen sur la carte, se mets à jour automatique sur le tableau des moyens |
| trait_plein      | moyens                                   | Passif        | Passe l'affichage du moyen de tireté en plein sur le moyen est arrivé sur site                                 |
| suppr_lines      | lines                                    | Clic          | Si clique sur les lignes dans la carte (grâce à btn_lines) permet de supprimer les lignes                        |
| maj_couleur      | couleurs                                 | Clic          | Mets à jour la couleur des moyens, actions et sources en fonction de la couleur choisi                         |

### 2.2. Page tableau des moyens

#### 2.2.1. Maquette

![image](https://user-images.githubusercontent.com/47176899/234804247-4fb5fbb9-0e0d-4bd7-9775-13f8cc56ae7c.png)

#### 2.2.2. Application

<img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/0264edaa-1faa-4e72-a896-9548b43c5b21" alt="Means table" width="600" />
<img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/d0631cc5-f627-4539-8091-69c423737eaa" alt="Time confirmation" width="600" />


#### 2.2.3. Champs

| index | id            | libellé             | type   | description                                                                         | action    |
| ----- | ------------- | ------------------- | ------ | ----------------------------------------------------------------------------------- | --------- |
| 1     | moyens        | moyens              | texte  | Affiche les moyens lié à l'intervention                                             | N/A       |
| 2     | demande       | demandé à           | texte  | Affiche l'heure de demande du moyen lié à l'intervention                            | N/A       |
| 3     | prevu         | prévu à             | texte  | Affiche l'heure d'arrivée prévu du moyen lié à l'intervention                       | N/A       |
| 4     | crm           | au CRM à            | texte  | Affiche l'heure d'arrivée au CRM du moyen lié à l'intervention                      | N/A       |
| 5     | secteur       | sur le secteur à    | texte  | Affiche l'heure d'arrivée au secteur du moyen lié à l'intervention                  | N/A       |
| 6     | dispo         | retour disponible à | texte  | Affiche l'heure de disponibilité du moyen lié à l'intervention                      | N/A       |
| 7     | action        | N/A                 | bouton | Bouton permettant de faire des actions en fonction du statut du moyen               | cliquable |
| 8     | demande_moyen | demande de moyens   | bouton | bouton affichant un popup permettant de faire une demande de moyens supplémentaires | cliquable |

#### 2.2.4. Fonctionnalités

| id             | champ actionable                                                  | type action | description                                                                                                         |
| -------------- | ----------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------- |
| direct_demande | demande_moyen                                                     | clic        | Redirection vers la modal "demande de moyens"                                                                       |
| suppr_demande  | action                                                            | clic        | Si le statut de la demande est "en attente" affiche une croix permettant d'annuler une demande en cours             |
| edit_demande   | action                                                            | clic        | Si le statut de la demande est "accepté" affiche un crayon permettant de modifier les dates (crm, secteur et dispo) |
| affich_table   | bloc(moyens, demande, prevu, crm, secteur, dispo, statut, action) | passif      | Affiche d'abord les moyens déployés sur un interventions puis les demandes supplémentaires                          |
| affich_demande | bloc(moyens, demande, prevu, crm, secteur, dispo, statut, action) | passif      | Affiche les moyens en attente d'une réponse du CODIS et les moyens acceptés                                         |

### 2.3. Page demandes de moyens

#### 2.3.1. Maquette

![image](https://user-images.githubusercontent.com/47176899/234804370-310a6f2d-0430-4baf-a7f2-83e87cbc35e2.png)

#### 2.3.3. Application

<img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/95395a77-daad-486a-90ff-88789102dbb1" alt="Means request" width="600" />

#### 2.3.3. Champs

| index | id        | libellé                                | type   | description                                                                                | action    |
| ----- | --------- | -------------------------------------- | ------ | ------------------------------------------------------------------------------------------ | --------- |
| 1     | VSAP      | Véhicule de secours aux publics (VSAP) | Texte  | Affiche le nombre de VSAP supplémentaires demandés                                         | N/A       |
| 2     | FTP       | Fourgon pompe-tonne (FTP)              | Texte  | Affiche le nombre de FTP supplémentaires demandés                                          | N/A       |
| 3     | VLCP      | VL Chef de projet (VLCP)               | Texte  | Affiche le nombre de VLCP supplémentaires demandés                                         | N/A       |
| 4     | btn_plus  | +                                      | Bouton | Bouton permettant d'ajouter une demande supplémentaire pour le véhicule souhaité           | cliquable |
| 5     | btn_moins | -                                      | Bouton | Bouton permettant d'enlever une demande supplémentaire pour le véhicule souhaité           | cliquable |
| 6     | btn_envoi | Envoyer                                | Bouton | Bouton permettant de confirmer toutes les demandes supplémentaires pour tous les véhicules | cliquable |

#### 2.3.4. Fonctionnalités

| id            | champ actionable | type action | description                                                          |
| ------------- | ---------------- | ----------- | -------------------------------------------------------------------- |
| ajout_demande | btn_plus         | clic        | Ajoute une demande supplémentaire pour le véhicule souhaité          |
| suppr_demande | btn_moins        | clic        | Enlève une demande supplémentaire pour le véhicule souhaité          |
| envoi_demande | btn_envoi        | clic        | Confirme toutes les demandes supplémentaires pour tous les véhicules |

### 2.4. Page drone

#### 2.4.1. Maquette

![image](https://user-images.githubusercontent.com/47176899/234804618-53e98f8d-c4c6-483c-8c10-0f72294e3ce2.png)

#### 2.4.2. Application

<img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/59eb101a-3906-4b1b-93a3-4797980365bb" alt="drone" width="600" />


#### 2.4.3. Champs

| index | id         | libellé | type   | description                                                               | action    |
| ----- | ---------- | ------- | ------ | ------------------------------------------------------------------------- | --------- |
| 1     | btn_drone  | N/A     | Bouton | Bouton permettant de contrôler le drone                                   | Cliquable |
| 2     | btn_trajet | N/A     | Bouton | Bouton permettant de faire le trajet que va effectuer le drone            | Cliquable |
| 3     | btn_type   | N/A     | Bouton | Bouton permettant de choisir de type de trajet du drone (ouvert ou fermé) | Cliquable |
| 4     | btn_suppr  | N/A     | Bouton | Bouton permettant de supprimer le trajet                                  | Cliquable |
| 5     | carte      | N/A     | Map    | Affiche la carte de l'opération                                           | N/A       |

#### 2.4.4. Fonctionnalités

| id              | champ actionable | type action | description                                                                                             |
| --------------- | ---------------- | ----------- | ------------------------------------------------------------------------------------------------------- |
| start_drone     | btn_drone        | Clic        | Démarre le drone et suit le trajet indiquer par l'utilisateur                                           |
| stop_drone      | btn_drone        | Clic        | Arrête le drone et le fait rentré au point de lancement                                                 |
| edit_trajet     | btn_trajet       | Clic        | Permet de passer en mode éditeur afin de tracer le trajet du drone                                      |
| disable_button  | btn_trajet       | Passif      | Désactive tous les autres bouton d'actions                                                              |
| edit_trajet_map | carte            | Clic        | Quand l'utilisateur est en mode éditeur clique sur la carte afin de mettre un marqueur à l'endroit indiqué |
| close_circuit   | btn_type         | Clic        | Permet de mettre le circuit du drone en mode "fermé"                                                    |
| open_circuit    | btn_type         | Clic        | Permet de mettre le circuit du drone en mode "ouvert"                                                   |
| suppr_circuit   | btn_suppr        | Clic        | Permet de supprimer la totalité du trajet                                                               |
| prend_img       | N/A              | Passif      | A chaque marqueur du trajet, le drone prends une photo                                                  |
| view_img        | marqueur         | Clic        | Redirection vers la page "galerie photo" pour voir les photos à l'endroit choisi                        |

### 2.5. Page galerie photo

#### 2.5.1. Maquette

![image](https://user-images.githubusercontent.com/47176899/234804723-bb0def17-cd2a-46eb-b7bf-323beea9a96d.png)

#### 2.5.2. Application

<img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/bf0fbd5b-39a9-49d7-a5b8-b8450bf757a8" alt="gallery" width="600" />

#### 2.5.3. Champs

| index | id       | libellé | type   | description                                                     | action    |
| ----- | -------- | ------- | ------ | --------------------------------------------------------------- | --------- |
| 1     | btn_back | N/A     | Bouton | Bouton permettant de revenir en arrière                         | Cliquable |
| 2     | img      | N/A     | Image  | Affiche une image prise à certaines coordonnées                 | N/A       |
| 3     | date     | N/A     | Texte  | Affiche sous l'image le jour et l'heure de la prise de la photo | N/A       |

#### 2.5.4. Fonctionnalités

| id   | champ actionnable| type action | description                                                      |
| ---- | ---------------- | ----------- | ---------------------------------------------------------------- |
| back | btn_back         | Clic        | Redirection à la page précédente, direction vers la page "Drone" |

### 2.6. Page vidéo

#### 2.6.1. Maquette

![image](https://user-images.githubusercontent.com/47176899/234804856-5a2e586d-518f-4eea-b215-54850fd3ec32.png)

#### 2.6.2. Application

<img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/ed177f16-215b-4dd6-98c4-24ab2d63a90a" alt="video" width="600" />

#### 2.6.3. Champs

| index | id    | libellé | type  | description                                     | action |
| ----- | ----- | ------- | ----- | ----------------------------------------------- | ------ |
| 1     | vidéo | N/A     | vidéo | Affichage vidéo de la caméra du drone en direct | N/A    |

#### 2.6.4. Fonctionnalités

| id           | champ actionnable| type action | description                              |
| ------------ | ---------------- | ----------- | ---------------------------------------- |
| direct_video | vidéo            | passif      | Affichage de la vidéo 1 image/5 secondes |

## 3. Côté CODIS

### 3.1. Page création d'intervention

#### 3.1.1. Maquette

![image](https://user-images.githubusercontent.com/47176899/234805333-6b8b91af-cbdd-4827-a3b3-b03bcc89f7e9.png)

#### 3.1.2. Application

| Intervention | Demande de moyens initiale |
| ----- | ----|
| <img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/e87d6d20-fe8c-40ae-8fab-48a95ba1ae11" alt="Intervention creation" width="300" /> | <img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/0d7be3cf-2e63-4ed5-be49-ae6a0974a96c" alt="Initial means request" width="300" /> |

#### 3.1.3. Champs

| index | id         | libellé        | type     | description                                                             | action         |
| ----- | ---------- | -------------- | -------- | ----------------------------------------------------------------------- | -------------- |
| 1     | dangers    | type de danger | Dropdown | Champ texte permettant sélectionner le type de danger de l'intervention | sélectionnable |
| 2     | rue        | rue            | Texte    | Champ texte permettant d'inscrire la rue de l'intervention              | éditable       |
| 3     | cp         | code postal    | Texte    | Champ texte permettant d'inscrire le code postal de l'intervention      | éditable       |
| 4     | ville      | ville          | Texte    | Champ texte permettant d'inscrire la ville de l'intervention            | éditable       |
| 5     | lat        | latitude       | Texte    | Champ texte permettant d'inscrire la latitude de l'intervention         | éditable       |
| 6     | long       | longitude      | Texte    | Champ texte permettant d'inscrire la longitude de l'intervention        | éditable       |
| 7     | btn_suiv   | suivant        | Bouton   | Bouton permettant créer une nouvelle intervention                       | cliquable      |
| 8     | btn_reinit | réinitialiser  | Bouton   | Bouton permettant réinitialiser tous les champs                         | cliquable      |

#### 3.1.4. Fonctionnalités

| id      | champ actionable | type action | description                                                                                       |
| ------- | ---------------- | ----------- | ------------------------------------------------------------------------------------------------- |
| suivant | btn_suiv         | clic        | Bouton permettant de valider la création d'une nouvelle intervention si le formulaire est complet |
| reinit  | btn_reinit       | clic        | Bouton permettant de réinitialiser le formulaire en vidant tous les champs texte                  |

### 3.2. Page moyens demandés

#### 3.2.1. Maquette

![image](https://user-images.githubusercontent.com/47176899/234805464-b3521d9b-d34b-40e9-883d-898969d74343.png)

#### 3.2.2. Application

<img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/39607ae4-cc10-48f9-900e-07ab819b95ef" alt="Requested means" width="600" />

#### 3.2.3. Champs

| index | id               | libellé | type   | description                                   | action    |
| ----- | ---------------- | ------- | ------ | --------------------------------------------- | --------- |
| 1     | address          | N/A     | Texte  | Affiche l'adresse de l'intervention           | N/A       |
| 2     | date             | N/A     | Texte  | Affiche la date de création de l'intervention | N/A       |
| 3     | mean_type        | N/A     | Texte  | Affiche le moyen demandé                      | N/A       |
| 4     | request_time     | N/A     | Texte  | Affiche l'heure de la demande                 | N/A       |
| 5     | CheckIcon_Button | N/A     | Bouton | Permet de valider la demande                  | Cliquable |
| 6     | CloseIcon_Button | N/A     | Bouton | Permet de refuser la demande                  | Cliquable |

#### 3.2.4. Fonctionnalités

| id       | champ actionable | type action | description                                               |
| -------- | ---------------- | ----------- | --------------------------------------------------------- |
| accepter | CheckIcon_Button | Clic        | Permet de valider la demande pour le véhicule en question |
| refuser  | CloseIcon_Button | Clic        | Permet de refuser la demande pour le véhicule en question |

### 3.3. Page tous moyens demandés

#### 3.3.1. Maquette

![image](https://user-images.githubusercontent.com/47176899/234805464-b3521d9b-d34b-40e9-883d-898969d74343.png)

#### 3.3.2. Application

<img src="https://github.com/Pinpon-GroupeA/pinpon/assets/44211215/5afaf034-ccb6-40dc-8fbb-60a17274b418" alt="All requested means" width="600" />

#### 3.3.3. Champs

| index | id               | libellé       | type   | description                                                 | action    |
| ----- | ---------------- | ------------- | ------ | ----------------------------------------------------------- | --------- |
| 1     | voir_inter       | Interventions | Texte  | Bouton permettant de voir toutes les interventions en cours | cliquable |
| 2     | address          | N/A           | Texte  | Affiche l'adresse de l'intervention                         | N/A       |
| 3     | date             | N/A           | Texte  | Affiche la date de création de l'intervention               | N/A       |
| 4     | mean_type        | N/A           | Texte  | Affiche le moyen demandé                                    | N/A       |
| 5     | request_time     | N/A           | Texte  | Affiche l'heure de la demande                               | N/A       |
| 6     | CheckIcon_Button | N/A           | Bouton | Permet de valider la demande                                | Cliquable |
| 7     | CloseIcon_Button | N/A           | Bouton | Permet de refuser la demande                                | Cliquable |

#### 3.3.4. Fonctionnalités

| id           | champ actionable   | type action | description                                                   |
| ------------ | ------------------ | ----------- | ------------------------------------------------------------- |
| affich_inter | bloc(adress, date) | Passif      | Affiche en priorité les interventions par la date de création |
| accepter     | CheckIcon_Button   | Clic        | Permet de valider la demande pour le véhicule en question     |
| refuser      | CloseIcon_Button   | Clic        | Permet de refuser la demande pour le véhicule en question     |
| direct_inter | voir_inter         | clic        | Redirection vers "Page liste interventions"                     |

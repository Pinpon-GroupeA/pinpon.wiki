# Documentation fonctionnelle

## 1. Générale
  
  ### 1.1. Page de connexion
#### 1.1.1. Maquette
![image](https://user-images.githubusercontent.com/47176899/234800100-1abe4177-23bd-427f-8b61-5a87c05f4975.png)
#### 1.1.2. Champs
| index | id   | libellé | type | description | action |
| ----- | ---- | ------- | ---- | ----------- | ------ |
| 1     | id          | identifiant | texte  | champ texte permettant d'inscrire son identifiant afin de se connecter | editable  |
| 2     | pwd         | mot de passe| texte  | champ texte permettant d'inscrire son mot de passe afin de se connecter| editable  |
| 3     | btn_connect | connexion   | bouton | bouton permettant de se connecter à l'application            | cliquable |
#### 1.1.3. Fonctionnalités
| id   | champ actionable  | type action | description |
| ---- | ----------------- | ----------- | ----------- |
| connect     | bloc(id, pwd) | clic     | Si identifiant et mot de passe correct, redirection sur "Page liste interventions"|

  ### 1.2.  Page liste interventions
#### 1.2.1. Maquette
![image](https://user-images.githubusercontent.com/47176899/235610608-fe7f0d54-9218-4079-9fda-58518d8f850b.png)
#### 1.2.2. Champs
| index | id   | libellé | type | description | action |
| ----- | ---- | ------- | ---- | ----------- | ------ |
| 1     | lieu       | N/A | texte        | adresse ou coordonnée de l'intervention | N/A       |
| 2     | type_inter | N/A | liste(texte) | type de l'intervention (INC=incendit (texte en rouge) ou SAP=secours à personne (texte en vert)) | N/A       |
| 3     | date       | N/A | date         | date de la création de l'intervention            | N/A       |
| 4     | btn_crea_inter | (+) | bouton   | (Pour CODIS) bouton permettant de créer de nouvelles interventions | cliquable |
#### 1.2.3. Fonctionnalités
| id   | champ actionnable | type action | description |
| ---- | ----------------- | ----------- | ----------- |
| direct_inter  | bloc(lieu, type_inter, date) | clic   | rediction vers "Page carte" pour COS et "Page moyens demandés" pour CODIS |
| crea_inter   | btn_crea_inter               | clic   | En tant que CODIS, affiche la modal de création d'intervention           |
| mise_evid_inter | bloc(lieu, type_inter, date) | passif | En tant que CODIS, les interventions avec des demandes en cours sont affiché en noir et celle sans demande en gris  |
| prio_inter | bloc(lieu, type_inter, date) | passif | En tant que CODIS, les interventions avec des demandes sont affichées en priorité   |

## 2. Côté COS

### 2.1. Page carte
#### 2.1.1. Maquette
![image](https://user-images.githubusercontent.com/47176899/234803132-e326665d-9e0b-4758-80b1-9307a46f99c9.png)
#### 2.1.2. Champs
| index | id   | libellé | type | description | action |
| ----- | ---- | ------- | ---- | ----------- | ------ |
| 1     | couleurs | type : |   liste (icon/png)   |      affiche la liste des couleurs     | cliquable     |
| 2     | crm |     N/A    |  liste (icon/png)    |   affiche la liste des symboles lié au CRM     | cliquable      |
| 2     | sources |     N/A    |  liste (icon/png)    |   affiche la liste des symboles pour les sources    | cliquable      |
| 2     | moyens |     N/A    |  liste (icon/png)    |   affiche la liste des symboles pour les moyens     | cliquable      |
| 3     | carte    |   N/A    |  map  |      affiche la carte des opérations       |    N/A    |

#### 2.1.3. Fonctionnalités
| id   | champ actionable  | type action | description |
| ---- | ----------------- | ----------- | ----------- |
|   2   |   couleurs            |   clic         |      Permet de sélectionner une couleur afin de désigner un type de problème |
|   3   |  bloc(crm,sources,moyens)         |    drag and drop        |      permet de sélectionner un symbole et de le déposer sur la carte, pour l'instant pas de couleur par défaut     |
|  4  |  carte         |    passive       | La carte affiche sous forme de point bleu les accès d'eau |
|   5   |  carte         |    passive       |   Lorsque 2 COS se connectent à la même intervention, les informations concernant la carte sont synchrones. (A VOIR, pour l'instant rafraîchissement pas prévu)   |
|   6  |  carte         |    passive       |   Lorsqu'un COS accède à la carte, il récupère l'ensemble des symboles déjà placé concernant la situation  |


### 2.2. Page informations (A compléter)

### 2.3. Page tableau des moyens
#### 2.3.1. Maquette
![image](https://user-images.githubusercontent.com/47176899/234804247-4fb5fbb9-0e0d-4bd7-9775-13f8cc56ae7c.png)
#### 2.3.2. Champs
| index | id   | libellé | type | description | action |
| ----- | ---- | ------- | ---- | ----------- | ------ |
| 1     | moyens   | moyens           | texte | Affiche les moyens lié à l'intervention            | N/A       |
| 2     | demande  | demandé à        | texte | Affiche l'heure de demande du moyen lié à l'intervention            | N/A       |
| 3     | prevu      | prévu à        | texte | Affiche l'heure d'arrivée prévu du moyen lié à l'intervention            | N/A       |
| 4     | crm      | au CRM à         | texte | Affiche l'heure d'arrivée au CRM du moyen lié à l'intervention            | N/A       |
| 5     | secteur  | sur le secteur à | texte | Affiche l'heure d'arrivée au secteur du moyen lié à l'intervention             | N/A       |
| 6     | dispo    | retour disponible à | texte  | Affiche l'heure de disponibilité du moyen lié à l'intervention            | N/A       |
| 7     | statut   | statut           | liste(texte) | Affiche le stattut de la demande lié à l'intervention (en attente, refusé, accepté)           | N/A       |
| 8     | action   | N/A              | bouton | Bouton permettant de faire des actions en fonction du statut du moyen            | cliquable       |
| 9     | demande_moyen  | demande de moyens | bouton     | bouton affichant un popup permettant de faire une demande de moyens supplémentaires            | cliquable       |
#### 2.3.3. Fonctionnalités
| id   | champ actionable  | type action | description | 
| ---- | ----------------- | ----------- | ----------- |
| direct_demande | demande_moyen | clic  | redirection vers la modal "demande de moyens" |
| suppr_demande  | action        | clic  | Si le statut de la demande est "en attente" affiche une croix permettant d'annuler une demande en cours |
| edit_demande   | action        | clic  | Si le statut de la demande est "accepté" affiche un crayon permettant de modifier les dates (crm, secteur et dispo)|
| edit_demande   | bloc(moyens,demande,prevu,crm,secteur,dispo,statut,action)        | passif | Si le statut de la demande est "refusé" grise toute la ligne de la demande |

### 2.4. Page demandes de moyens
#### 2.4.1. Maquette
![image](https://user-images.githubusercontent.com/47176899/234804370-310a6f2d-0430-4baf-a7f2-83e87cbc35e2.png)
#### 2.4.2. Champs
| index | id   | libellé | type | description | action |
| ----- | ---- | ------- | ---- | ----------- | ------ |
| 1     |      |         |      |             |        |
| 2     |      |         |      |             |        |
| 3     |      |         |      |             |        |
#### 2.4.3. Fonctionnalités
| id   | champ actionable  | type action | description |
| ---- | ----------------- | ----------- | ----------- |
|      |                   |             |             |
|      |                   |             |             |
|      |                   |             |             |

### 2.5. Page drone
#### 2.5.1. Maquette
![image](https://user-images.githubusercontent.com/47176899/234804618-53e98f8d-c4c6-483c-8c10-0f72294e3ce2.png)
#### 2.5.2. Champs
| index | id   | libellé | type | description | action |
| ----- | ---- | ------- | ---- | ----------- | ------ |
| 1     |      |         |      |             |        |
| 2     |      |         |      |             |        |
| 3     |      |         |      |             |        |
#### 2.5.3. Fonctionnalités
| id   | champ actionable  | type action | description |
| ---- | ----------------- | ----------- | ----------- |
|      |                   |             |             |
|      |                   |             |             |
|      |                   |             |             |

### 2.6. Page galerie photo
#### 2.6.1. Maquette
![image](https://user-images.githubusercontent.com/47176899/234804723-bb0def17-cd2a-46eb-b7bf-323beea9a96d.png)
#### 2.6.2. Champs
| index | id   | libellé | type | description | action |
| ----- | ---- | ------- | ---- | ----------- | ------ |
| 1     |      |         |      |             |        |
| 2     |      |         |      |             |        |
| 3     |      |         |      |             |        |
#### 2.6.3. Fonctionnalités
| id   | champ actionable  | type action | description |
| ---- | ----------------- | ----------- | ----------- |
|      |                   |             |             |
|      |                   |             |             |
|      |                   |             |             |

### 2.7. Page vidéo
#### 2.7.1. Maquette
![image](https://user-images.githubusercontent.com/47176899/234804856-5a2e586d-518f-4eea-b215-54850fd3ec32.png)
#### 2.7.2. Champs
| index | id   | libellé | type | description | action |
| ----- | ---- | ------- | ---- | ----------- | ------ |
| 1     |      |         |      |             |        |
| 2     |      |         |      |             |        |
| 3     |      |         |      |             |        |
#### 2.7.3. Fonctionnalités
| id   | champ actionable  | type action | description |
| ---- | ----------------- | ----------- | ----------- |
|      |                   |             |             |
|      |                   |             |             |
|      |                   |             |             |

## 3. Côté CODIS
### 3.1. Page création d'intervention
#### 3.1.1. Maquette
![image](https://user-images.githubusercontent.com/47176899/234805333-6b8b91af-cbdd-4827-a3b3-b03bcc89f7e9.png)
#### 3.1.2. Champs
| index | id   | libellé | type | description | action |
| ----- | ---- | ------- | ---- | ----------- | ------ |
| 1     |      |         |      |             |        |
| 2     |      |         |      |             |        |
| 3     |      |         |      |             |        |
#### 3.1.3. Fonctionnalités
| id   | champ actionable  | type action | description |
| ---- | ----------------- | ----------- | ----------- |
|      |                   |             |             |
|      |                   |             |             |
|      |                   |             |             |

### 3.2. Page moyens demandés
#### 3.2.1. Maquette
![image](https://user-images.githubusercontent.com/47176899/234805464-b3521d9b-d34b-40e9-883d-898969d74343.png)
#### 3.2.2. Champs
| index | id   | libellé | type | description | action |
| ----- | ---- | ------- | ---- | ----------- | ------ |
| 1     |      |         |      |             |        |
| 2     |      |         |      |             |        |
| 3     |      |         |      |             |        |
#### 3.2.3. Fonctionnalités
| id   | champ actionable  | type action | description |
| ---- | ----------------- | ----------- | ----------- |
|      |                   |             |             |
|      |                   |             |             |
|      |                   |             |             |


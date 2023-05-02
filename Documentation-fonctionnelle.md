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
| redirection    | bloc(lieu, type_inter, date) | clic   | rediction vers "Page carte" pour COS et "Page moyens demandés" pour CODIS |
|    | btn_crea_inter               | clic   | En tant que CODIS, affiche la modal de création d'intervention           |
| 3     | bloc(lieu, type_inter, date) | passif | En tant que CODIS, les interventions avec des demandes en cours sont affiché en noir et celle sans demande en gris  |
| 4     | bloc(lieu, type_inter, date) | passif | En tant que CODIS, les interventions avec des demandes sont affichées en priorité   |

## 2. Côté COS

### 2.1. Page carte
#### 2.1.1. Maquette
![image](https://user-images.githubusercontent.com/47176899/234803132-e326665d-9e0b-4758-80b1-9307a46f99c9.png)
#### 2.1.2. Champs
| index | id   | libellé | type | description | action |
| ----- | ---- | ------- | ---- | ----------- | ------ |
| 1     |  bloc couleurs type d'information    |   N/A      |   liste (icon/png)   |      affiche la liste des couleurs     |   N/A     |
| 2     | bloc liste symbole     |     N/A    |  liste (icon/png)    |   affiche la liste des type de symbole     |   N/A      |
| 3     | navigation bar     |    bar de navigation     | navigationBar     |     affiche l'ensemble des pages disponibles auquel on peut accéder    |    N/A    |
| 4     |   carte   |   carte    |  map  |      affiche la carte des opérations       |    N/A    |
| 3     |      |         |      |             |        |
#### 2.1.3. Fonctionnalités
| id   | champ actionable  | type action | description |
| ---- | ----------------- | ----------- | ----------- |
|   1   |      bar de navigation     |     click        |       Redirige vers les pages associées, respectivement la page carte (page par défaut), la page des moyens la page du drone et la page des vidéos. La page d'information n'existe pas pour le moment    |
|   2   |   bloc couleurs type d'information            |   click         |      Permet de sélectionner une couleur afin de désigner un type de problème |
|   3   |  bloc symbole         |    drag and drop        |      permet de sélectionner un symbole et de le déposer sur la carte, pour l'instant pas de couleur par défaut     |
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
| 1     |      |         |      |             |        |
| 2     |      |         |      |             |        |
| 3     |      |         |      |             |        |
#### 2.3.3. Fonctionnalités
| id   | champ actionable  | type action | description | 
| ---- | ----------------- | ----------- | ----------- |
|      |                   |             |             |
|      |                   |             |             |
|      |                   |             |             |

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


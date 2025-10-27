# Infos
## Membres du groupe
* Étudiant 1 — Decrème Matthieu (Ekss)
* Étudiant 2 — Ly Grégory (GraindeRiz)
* Étudiant 3 — Troch Stefan (ERROR_504)
* Étudiant 4 — Junion Benjamin (Boureym0)
# Sujet du groupe
Le projet Ephec Quest propose au joueur d’incarner un étudiant plongé dans une aventure textuelle à travers les bâtiments de la Haute École Ephec.
Sa mission : partir à la rencontre des professeurs légendaires de la section IT, résoudre leurs énigmes et percer les secrets du campus.
Chaque professeur représente une discipline (Programmation, Réseaux, Bases de données, etc.) et propose un défi ou une épreuve à surmonter.
Le ton du jeu se veut humoristique, immersif et légèrement parodique, tout en rendant hommage à la vie étudiante et à l’apprentissage.
***

# Validations individuelles
* [Validation Étudiant 1 – Decrème ](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Validation_Decreme)
* [Validation Étudiant 2 – Ly ](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Validation_Ly)
* [Validation Étudiant 3 – Troch ](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Validation_Troch)
* [Validation Étudiant 4 – Junion ](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Validation_Junion)

***

# Projet
## 1. Cahier des Charges

[Lien vers le cahier des charges](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Cahier-des-Charges)

Fournir le texte de la conversation réalisée avec le chatbot !
→ [Échange avec le bot](https://chatgpt.com/share/68f7a32c-a670-8003-8bdf-ed6cf05657a2)

***

## 2. Analyse et conception
### 2.1 Diagrammes de classes
(mettre l'uml)

### 2.2 EPIC / User stories
(mettre les epic et les User Stories)

### 2.3 Application obtenue
(mettre Application)
***

## 3. Ephec Quest
### 3.1 Context
(Contexte de l'histoire)

### 3.2 Map
(mettre la map)
# Liste des zones

## Carte

### place_de_l_ephec
- **Place de l'Ephec** (entrée avec le parking)  
  > NPC :  
  > Déplacement possible : [Parking](#parking), [Hall d'entrée](#hall_d_entree)

### hall_d_entree
- **Hall d'entrée**  
  > NPC :  
  > Déplacement possible : [Place de l'Ephec](#place_de_l_ephec), [Ancienne aile RDC](#ancienne_aile_rdc), [Nouvelle aile RDC](#nouvelle_aile_rdc)

### ancienne_aile_rdc
- **Ancienne aile RDC**  
  > NPC :  
  > Déplacement possible : [Toilettes](#toilettes), [Cafétéria](#cafeteria), [Escalier principal](#escalier_principal), [Hall d'entrée](#hall_d_entree), [Zone distributeur](#zone_distributeur), [Locaux RDC](#locaux_rdc), [Learning Lab](#learning_lab)

### nouvelle_aile_rdc
- **Nouvelle aile RDC**  
  > NPC :  
  > Déplacement possible : [LA01](#la01), [LA02](#la02), [Logette bois](#logette_bois), [Escalier secondaire](#escalier_secondaire), [Secrétariat](#secretariat), [Hall d'entrée](#hall_d_entree)

### locaux_rdc
- **Locaux RDC**  
  > NPC :  
  > Déplacement possible : [LR01](#lr01), [LR02](#lr02), [LR03](#lr03), [LR04](#lr04), [LR05](#lr05), [Ancienne aile RDC](#ancienne_aile_rdc)

### toilettes
- **Toilettes**  
  > NPC :  
  > Déplacement possible : [Ancienne aile RDC](#ancienne_aile_rdc)

### cafeteria
- **Cafétéria**  
  > NPC :  
  > Déplacement possible : [Ancienne aile RDC](#ancienne_aile_rdc)

### zone_distributeur
- **Zone distributeur**  
  > NPC :  
  > Déplacement possible : [Ancienne aile RDC](#ancienne_aile_rdc)

### learning_lab
- **Learning Lab**  
  > NPC :  
  > Déplacement possible : [Ancienne aile RDC](#ancienne_aile_rdc)

### la01
- **LA01**  
  > NPC :  
  > Déplacement possible : [Nouvelle aile RDC](#nouvelle_aile_rdc)

### la02
- **LA02**  
  > NPC :  
  > Déplacement possible : [Nouvelle aile RDC](#nouvelle_aile_rdc)

### logette_bois
- **Logette bois**  
  > NPC :  
  > Déplacement possible : [Nouvelle aile RDC](#nouvelle_aile_rdc)

### secretariat
- **Secrétariat**  
  > NPC :  
  > Déplacement possible : [Nouvelle aile RDC](#nouvelle_aile_rdc)

### escalier_principal
- **Escalier principal**  
  > NPC :  
  > Déplacement possible : [Ancienne aile RDC](#ancienne_aile_rdc), [Ancienne aile 1er étage](#ancienne_aile_1er_etage), [Ancienne aile 2e étage](#ancienne_aile_2e_etage)

### escalier_secondaire
- **Escalier secondaire**  
  > NPC :  
  > Déplacement possible : [Nouvelle aile 1er étage](#nouvelle_aile_1er_etage), [Nouvelle aile RDC](#nouvelle_aile_rdc)

### ancienne_aile_1er_etage
- **Ancienne aile 1er étage**  
  > NPC :  
  > Déplacement possible : [Salle des profs](#salle_des_profs), [Locaux 1er étage](#locaux_1er_etage), [Nouvelle aile 1er étage](#nouvelle_aile_1er_etage), [Escalier principal](#escalier_principal)

### ancienne_aile_2e_etage
- **Ancienne aile 2e étage**  
  > NPC :  
  > Déplacement possible : [Labos](#labos), [Locaux 2e étage](#locaux_2e_etage), [Escalier principal](#escalier_principal), [Creative Lab](#creative_lab)

### nouvelle_aile_1er_etage
- **Nouvelle aile 1er étage**  
  > NPC :  
  > Déplacement possible : [Ancienne aile 1er étage](#ancienne_aile_1er_etage), [Zone eau](#zone_eau), [L129](#l129), [L128](#l128), [Escalier secondaire](#escalier_secondaire)

### locaux_2e_etage
- **Locaux 2e étage**  
  > NPC :  
  > Déplacement possible : [L201](#l201), [L202](#l202), [L203](#l203), [L204](#l204), [L205](#l205), [Ancienne aile 2e étage](#ancienne_aile_2e_etage)

### locaux_1er_etage
- **Locaux 1er étage**  
  > NPC :  
  > Déplacement possible : [L101](#l101), [L102](#l102), [L103](#l103), [L104](#l104), [L105](#l105), [Ancienne aile 1er étage](#ancienne_aile_1er_etage)

### l101
- **L101**  
  > NPC :  
  > Déplacement possible : [Locaux 1er étage](#locaux_1er_etage)

### l102
- **L102**  
  > NPC :  
  > Déplacement possible : [Locaux 1er étage](#locaux_1er_etage)

### l103
- **L103**  
  > NPC :  
  > Déplacement possible : [Locaux 1er étage](#locaux_1er_etage)

### l104
- **L104**  
  > NPC :  
  > Déplacement possible : [Locaux 1er étage](#locaux_1er_etage)

### l105
- **L105**  
  > NPC :  
  > Déplacement possible : [Locaux 1er étage](#locaux_1er_etage)

### l201
- **L201**  
  > NPC :  
  > Déplacement possible : [Locaux 2e étage](#locaux_2e_etage)

### l202
- **L202**  
  > NPC :  
  > Déplacement possible : [Locaux 2e étage](#locaux_2e_etage)

### l203
- **L203**  
  > NPC :  
  > Déplacement possible : [Locaux 2e étage](#locaux_2e_etage)

### l204
- **L204**  
  > NPC :  
  > Déplacement possible : [Locaux 2e étage](#locaux_2e_etage)

### l205
- **L205**  
  > NPC :  
  > Déplacement possible : [Locaux 2e étage](#locaux_2e_etage)

### labos
- **Labos**  
  > NPC :  
  > Déplacement possible : [Ancienne aile 2e étage](#ancienne_aile_2e_etage)

### creative_lab
- **Creative Lab**  
  > NPC :  
  > Déplacement possible : [Ancienne aile 2e étage](#ancienne_aile_2e_etage)

### zone_eau
- **Zone eau**  
  > NPC :  
  > Déplacement possible : [Nouvelle aile 1er étage](#nouvelle_aile_1er_etage)

### l128
- **L128**  
  > NPC :  
  > Déplacement possible : [Nouvelle aile 1er étage](#nouvelle_aile_1er_etage)

### l129
- **L129**  
  > NPC :  
  > Déplacement possible : [Nouvelle aile 1er étage](#nouvelle_aile_1er_etage)

### salle_des_profs
- **Salle des profs**  
  > NPC :  
  > Déplacement possible : [Ancienne aile 1er étage](#ancienne_aile_1er_etage)

### lr01
- **LR01**  
  > NPC :  
  > Déplacement possible : [Locaux RDC](#locaux_rdc)

### lr02
- **LR02**  
  > NPC :  
  > Déplacement possible : [Locaux RDC](#locaux_rdc)

### lr03
- **LR03**  
  > NPC :  
  > Déplacement possible : [Locaux RDC](#locaux_rdc)

### lr04
- **LR04**  
  > NPC :  
  > Déplacement possible : [Locaux RDC](#locaux_rdc)

### lr05
- **LR05**  
  > NPC :  
  > Déplacement possible : [Locaux RDC](#locaux_rdc)

### parking
- **Parking**  
  > NPC :  
  > Déplacement possible : [Place de l'Ephec](#place_de_l_ephec)


### 3.3 Npc
(Mettre les différents npc)

### 3.4 Object

### 3.5 Sketch

### 3.6 Image du jeu

### 3.7 Arborescence
[Lien vers l'arborescence](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Tree-structure)

***

## 4. Patch Note
### 4.1 Beta
(tjr rien ducoup)

***

## 5. Méthodologie
### 5.1 Section projet 
* [Project]( https://github.com/users/EkssTV/projects/2)
### 5.1 Historique
* Lundi 20 Octobre
> Création du groupe et de l'idée
* Mardi 21 Octobre
> Mise en relation avec le Client et création du cahier des charges avec celui-ci 
> Prise en main des outils de codage et de liaison de dépot/clone (Pycharm, Git,GitHub)
> Début d'analyse algorithmique pour la création du jeu textuel
> Début d'écriture scénaristique
> Création du projet pour lister les tâches à effectuer (GitHub)
* Mercredi 22 Octobre
> Liaison du Github, git avec Pycharm pour toute l'équipe
> Création de l'arborescence du projet
> Prise en main de plusieurs outils GUI
> Avancement de l'écriture scénaristique
* Jeudi 23 Octobre
> Mise a jour du wiki gitHub
* Vendredi 24 Octobre
> [Ajout de la liste des Lieux du jeu](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Area)
* Samedi 25 Octobre
> Rédaction des points a l'ordre de la prochaine réunion d'équipe 
>> Etat des lieux de l'avancement + établissement d'un planning
>> Partage des différents ajouts de chacun 

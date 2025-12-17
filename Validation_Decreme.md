# Validation individuelle
### 🏗️ UNDER CONSTRUCTION !

Ce wiki n'est pas terminé !
***

## Nom de l’étudiant
Decreme Matthieu 
HE202579

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges
Quelles parties du cahier des charges avez-vous rédigées ?
Partie rédigée : 
[Présentation du client](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Cahier-des-Charges#pr%C3%A9sentation-du-client)
[Objectifs du client](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Cahier-des-Charges#objectifs-du-client)
[Présentation du projet](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Cahier-des-Charges#pr%C3%A9sentation-du-projet)
[Périmètre et limite](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Cahier-des-Charges#p%C3%A9rim%C3%A8tre-et-limites)
[Fonctionnalité attendues](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Cahier-des-Charges#fonctionnalit%C3%A9s-attendues)

***

## Concevoir et modéliser une solution sur base d’un cahier des charges
### 2. Séance 1 — Diagramme UML
[GUI + PLAYER + COMMAND_SCRIPT_MAGNAGER + LOADING_SAVES + SAVED_PLAYER + AREA_DEPLACEMENT + SPEAK_SCRIPT + FIGHT_SCRIPT +]
- [UML fait avec PlantUML](https://github.com/EkssTV/Team-Seconde-Sess/wiki/UML-%E2%80%90-Fini-%E2%80%90)


***

## Écrire une application Python, en suivant les bonnes pratiques de programmation
### 3. Séance 1 — Base OO
Principes orienté-objet : définir, instancier et utiliser.
→ Ajouter le lien GitHub correspondant.
#### Code écrit :

* [Gui](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/gui/gui_class.py)

* [Player](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/player/player_class.py)

* [Command_handler](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/command_script_magnager.py)

* [Saves_Loading](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/loading_saves.py)

* [List_of_saved_player](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/saved_player.py)

* [area_deplacement](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/area_deplacement.py)

* [speak_script](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/speak_script.py)

* [fight_script](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/fight_script.py)

* [exception](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/exeption_saved_player.py)
### 4. Séance 2 — @property
@property : utilisation des getters et setters.
→ [Player](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/player/player_class.py)

### 5. Séance 2 — Containers
Structures de données en Python (listes, dictionnaires, ensembles, tuples…).
→ [List_of_saved_player](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/saved_player.py)

### 6. Séance 2 — Exception
Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.
→ [Exeption](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/exeption_saved_player.py)
→ [saved_player](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/saved_player.py)


### 7. Séance 2 — Avancé
Utilisation d’au moins trois fonctionnalités parmi :

* expressions régulières => [Regex](https://github.com/EkssTV/Team-Seconde-Sess/blob/4670ca5a4f6f4171e75ecfbff3f6330ae7ed82a7/game/scripts/area_deplacement.py#L47)

* fonctions lambda => [List_of_saved_player](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/saved_player.py)

* décorateurs => [Ligne 104 et 114](https://github.com/EkssTV/Team-Seconde-Sess/blob/4375efbe2ed6ea865bd431f1db790a0ef6c71398/game/player/player_class.py#L104)

***

## Valider le code produit
### 8. Séance 3 — Spécifications et tests unitaires
Spécifications bien rédigées.
--Aide de l'IA pour la mise en page--
* [README PLAYER](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/player/README.md)
* [README GUI](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/gui/README.md)
* [README AREA DEPLACEMENT](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/README_area_deplacement.md)
* [README COMMAND SCRIPT MAGNAGER](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/README_command_script_magnager.md)
* [README LOADING SAVES](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/README_loading_saves.md)
* [README SAVED PALAYER](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/README_saved_player.md)

Tests unitaires pertinents.

* [test pour l'ajout d'un objet](https://github.com/EkssTV/Team-Seconde-Sess/blob/68aca807795e9d2c951f61b42ac980987b1f3871/test/test_player.py#L5)
* [test pour changer de area](https://github.com/EkssTV/Team-Seconde-Sess/blob/68aca807795e9d2c951f61b42ac980987b1f3871/test/test_player.py#L13)
* [test pour save](https://github.com/EkssTV/Team-Seconde-Sess/blob/68aca807795e9d2c951f61b42ac980987b1f3871/test/test_player.py#L21)
* [Test pour load](https://github.com/EkssTV/Team-Seconde-Sess/blob/68aca807795e9d2c951f61b42ac980987b1f3871/test/test_player.py#L43)
* [Test pour voir l'inv](https://github.com/EkssTV/Team-Seconde-Sess/blob/68aca807795e9d2c951f61b42ac980987b1f3871/test/test_player.py#L67)

***

## Comprendre et participer à l’organisation d’un projet informatique
### 9. Séance 3 — Participation

#### En pratique
- Développement de fonctionnalités clés : implémentation de 
> * [Gui](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/gui/gui_class.py)
> * [Player](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/player/player_class.py)
> * [Command_handler](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/command_script_magnager.py)
> * [Saves_Loading](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/loading_saves.py)
> * [List_of_saved_player](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/saved_player.py)
> * [area_deplacement](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/area_deplacement.py)
> * [speak_script](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/speak_script.py)
> * [exception](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/exeption_saved_player.py)
> * [fight_script](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/fight_script.py)

- Correction de bugs identifiés lors des tests internes  

- Amélioration de ma structure du code pour le rendre plus lisible et maintenable  

- Mise en place de bonnes pratiques (organisation des fichiers, commentaires)

#### Dans l’organisation
- Participation active aux réunions d’équipe et à la définition des priorités  
- Répartition claire des tâches via GitHub Project  
- Coordination avec les membres du groupe pour assurer une progression cohérente  

---
### 10. Séance 3 — Git
#### Format de noms de commits
Format inspiré de *Conventional Commits* :
- `Add …` — nouvelle fonctionnalité  
- `Update …` — correction de bug et mise à jour de fichier 


#### Nombre de commits
- **Nombre de commits** : 65  
- **Additions** : 2578 lignes ajoutées  
- **Suppressions** : 1117 lignes supprimées  

#### Utilisation de branches
- Une branche pour mes ajouts : Ekss'-branch
- Fusion via pull requests pour permettre la revue de code  
- Branche `origin/main` maintenue propre et stable

#### Autres éléments pertinents
- Résolution de conflits lors de merges  
- Historique vérifié régulièrement pour garder un projet propre  
- Respect des bonnes pratiques Git (commits fréquents, messages clairs, branches isolées,Wiki, GitHub Project)





## Bonus
Lister et expliquer, avec liens github, les éléments valorisants, par exemple:

* Quantité de travail exceptionnelle
> Cela est à vous de juger mais je trouve que ça l'est vis à vis du temps que j'ai passé a contribuer à ce projet
* Qualité du travail remarquable
> Cela est toujours à vous de juger mais je trouve que ça l'est
* Concepts avancés bien utilisés
* Réalisation particulièrement intéressante →  [Command_handler](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/command_script_magnager.py)

* Explications claires et structurées
> Cela est toujours à vous de juger mais je trouve que ça l'est avec les READsME ! 
* Description sous forme de User Story 
> C'est fait je pense bien !
Exemples supplémentaires possibles :
* Application communiquant via des sockets
* Application exploitant une base de données
* Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones
* Programmation concurrente
* Packaging complet d’une application (exécutable autonome)
* Mise en place d’un système de logs adéquat (historique fin de home
* Workflow collaboratif Git (branches parallèles)
> Chaqu'un a sa branche pour ne pas travailler sur la branche principale et certaines branches pour des grosses fonctionnalités.
* Automatisation d’étapes DevOps (CI/CD)
* Pipeline avec GitHub Actions
* Script automatisant des tâches système => [List_of_saved_player](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/saved_player.py)
> C'est un exemple mais tout les Areas,Npcs,Objects,Questions,... Ils sont gérés automatiquement
* ...
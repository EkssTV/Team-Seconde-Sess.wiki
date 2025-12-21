# Validation individuelle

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
[Périmètre et limites](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Cahier-des-Charges#p%C3%A9rim%C3%A8tre-et-limites)
[Fonctionnalités attendues](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Cahier-des-Charges#fonctionnalit%C3%A9s-attendues)

***

## Concevoir et modéliser une solution sur base d’un cahier des charges
### 2. Séance 1 — Diagramme UML
[GUI + PLAYER + COMMAND_SCRIPT_MAGNAGER + LOADING_SAVES + SAVED_PLAYER + AREA_DEPLACEMENT + SPEAK_SCRIPT + FIGHT_SCRIPT +]
- [UML fait avec PlantUML](https://github.com/EkssTV/Team-Seconde-Sess/wiki/UML-%E2%80%90-Fini-%E2%80%90)


***

## Écrire une application Python, en suivant les bonnes pratiques de programmation
### 3. Séance 1 — Base OO
Principes orientés-objet : définir, instancier et utiliser.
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

* [Exception](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/exeption_saved_player.py)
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
* [README SAVED PLAYER](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/README_saved_player.md)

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
> * [Exception](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/exeption_saved_player.py)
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
- **Nombre de commits** : 73  
- **Additions** : 2995 lignes ajoutées  
- **Suppressions** : 1413 lignes supprimées  

#### Utilisation de branches
- Une branche pour mes ajouts : Ekss'-branch
- Fusion via pull requests pour permettre la revue de code  
- Branche `origin/main` maintenue propre et stable

#### Autres éléments pertinents
- Résolution de conflits lors de merges  
- Historique vérifié régulièrement pour garder un projet propre  
- Respect des bonnes pratiques Git (commits fréquents, messages clairs, branches isolées,Wiki, GitHub Project)





## Bonus

* Quantité de travail exceptionnelle
> J’ai développé un nombre important de modules et de fonctionnalités, couvrant l’ensemble du fonctionnement du jeu : 
> interface graphique, gestion du joueur, système de commandes, sauvegardes, déplacements, dialogues, combats, exceptions personnalisées, etc.
> → Cela représente plus de 2995 lignes ajoutées, réparties sur de nombreux fichiers.

* Qualité du travail remarquable
> J’ai porté une attention particulière à :
> - la lisibilité du code
> - la modularité
> - la cohérence entre les modules
> - la documentation (READMEs complets pour la plupart des composants)
> → Le projet est structuré, maintenable et facile à comprendre pour un tiers.

* Concepts avancés bien utilisés
> J’ai intégré plusieurs concepts avancés de Python :
> - Expressions régulières pour valider les déplacements →
> [area_deplacement.py](https://github.com/EkssTV/Team-Seconde-Sess/blob/4670ca5a4f6f4171e75ecfbff3f6330ae7ed82a7/game/scripts/area_deplacement.py#L47)

> - Fonctions lambda pour trier et filtrer les sauvegardes →
> [saved_player.py](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/saved_player.py)

> - Décorateurs personnalisés pour sécuriser l’accès à certaines propriétés du joueur →
> [player_class.py](https://github.com/EkssTV/Team-Seconde-Sess/blob/4375efbe2ed6ea865bd431f1db790a0ef6c71398/game/player/player_class.py#L104)
> Ces fonctionnalités montrent une maîtrise avancée du langage.

* Réalisation particulièrement intéressante : Command Handler
> Le module Command_handler est une pièce centrale du projet :
> → Il interprète les commandes du joueur, les valide, les redirige vers les bons scripts, et gère les erreurs.
> → C’est un système extensible, robuste et facile à maintenir.
> Lien :
> [command_script_magnager.py](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/command_script_magnager.py)

* Explications claires et structurées
> La majorité des modules possède un README dédié, décrivant :
> - son rôle
> - son fonctionnement
> - ses méthodes
> - des exemples d’utilisation
> Cela facilite énormément la compréhension du projet par un correcteur ou un autre développeur.

* Description sous forme de User Stories
> Le cahier des charges inclut des descriptions orientées utilisateur, permettant de comprendre les besoins fonctionnels du client.
> → Cela montre une bonne compréhension de la méthodologie projet.

* Script automatisant des tâches système
> Le module List_of_saved_player automatise la gestion des sauvegardes :
> - création automatique des fichiers
> - chargement dynamique
> - tri des sauvegardes
> → Ce système évite toute manipulation manuelle et fiabilise l’expérience utilisateur.
> Lien :
> [saved_player.py](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/saved_player.py)

* Workflow collaboratif Git (branches parallèles)
> J’ai travaillé sur une branche dédiée (Ekss'-branch) pour éviter de polluer la branche principale.
> → Pull requests régulières
> → Résolution de conflits
> → Historique propre
> → Utilisation du GitHub Project pour organiser les tâches
> Cela montre une bonne maîtrise du travail collaboratif.
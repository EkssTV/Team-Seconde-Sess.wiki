# Validation individuelle

## Nom de l’étudiant
Ly, Grégory

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges
Quelles parties du cahier des charges avez-vous rédigées ?
Les avez-vous relues, complétées et corrigées ?
(Contenu et qualité suffisants.)
[Données, stockage et intégration](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Cahier-des-Charges#donn%C3%A9es-stockage-et-int%C3%A9gration)
[Livrables, planning et jalons du projet](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Cahier-des-Charges#livrables-planning-et-jalons-du-projet)
***

## Concevoir et modéliser une solution sur base d’un cahier des charges
### 2. Séance 1 — Diagramme UML
[AREA + AREA SCRIPTING]
- [UML fait avec PlantUML](https://github.com/EkssTV/Team-Seconde-Sess/wiki/UML-%E2%80%90-Fini-%E2%80%90)

***

## Écrire une application Python, en suivant les bonnes pratiques de programmation
### 3. Séance 1 — Base OO
Principes orienté-objet : définir, instancier et utiliser.
→ Ajouter le lien GitHub correspondant.

→[Définition de la class area](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/area/area_class.py)

→[Instanciation des areas](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/area/area_scripting.py)

→[Définition de la class ConsoleGui](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/console_main.py)

→[Implémentation dans la class Player](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/player/player_class.py)

→[Début code et logique de speak script](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/speak_script.py)


### 4. Séance 2 — @property
@property : utilisation des getters et setters.
→ Ajouter le lien GitHub correspondant.

[Définition de la class area getter et setter --> utilisation de property](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/area/area_class.py)

### 5. Séance 2 — Containers
Structures de données en Python (listes, dictionnaires, ensembles, tuples…).
→ Ajouter le lien GitHub correspondant.

[Instanciation des objets --> Utilisation de dictionnaires,listes](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/area/area_scripting.py)

[Utilisation du dictionnaire people](https://github.com/EkssTV/Team-Seconde-Sess/blob/d5ea2193232099cdc904ad21c08340cc7ac0a9ff/game/scripts/area_deplacement.py#L82)
[Ici également](https://github.com/EkssTV/Team-Seconde-Sess/blob/d5ea2193232099cdc904ad21c08340cc7ac0a9ff/game/scripts/area_deplacement.py#L38)

[Utilisation du dictionnaire world](https://github.com/EkssTV/Team-Seconde-Sess/blob/d5ea2193232099cdc904ad21c08340cc7ac0a9ff/game/scripts/area_deplacement.py#L89)
[Ici également](https://github.com/EkssTV/Team-Seconde-Sess/blob/d5ea2193232099cdc904ad21c08340cc7ac0a9ff/game/scripts/area_deplacement.py#L36)

### 6. Séance 2 — Exception
Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.
→ Ajouter le lien GitHub correspondant.

[class pour exception pour les chargements de CSV](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/area/exceptions.py)

[Exception pour les chargements de CSV](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/area/area_scripting.py)

[Exception pour les chargements de CSV](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/area_deplacement.py)

### 7. Séance 2 — Avancé
Utilisation d’au moins trois fonctionnalités parmi :

* [expressions régulières](https://github.com/EkssTV/Team-Seconde-Sess/blob/5a49af2fdaebc315563f7d103bc4e355748a27a1/game/area/area_class.py#L45)
* [filtres et maps](https://github.com/EkssTV/Team-Seconde-Sess/blob/5a49af2fdaebc315563f7d103bc4e355748a27a1/game/area/area_scripting.py#L65)
* [fonctions lambda](https://github.com/EkssTV/Team-Seconde-Sess/blob/5a49af2fdaebc315563f7d103bc4e355748a27a1/game/area/area_scripting.py#L65)

* générateurs (hors property)
* décorateurs
→ Ajouter trois liens GitHub correspondant.

***

## Valider le code produit
### 8. Séance 3 — Spécifications et tests unitaires
* [Première spécification bien rédigée](https://github.com/EkssTV/Team-Seconde-Sess/blob/d5ea2193232099cdc904ad21c08340cc7ac0a9ff/main.py#L1)
* [Deuxième spécification bien rédigée](https://github.com/EkssTV/Team-Seconde-Sess/blob/d5ea2193232099cdc904ad21c08340cc7ac0a9ff/console_main.py#L5)
* [Troisième spécification bien rédigée](https://github.com/EkssTV/Team-Seconde-Sess/blob/d5ea2193232099cdc904ad21c08340cc7ac0a9ff/game/area/area_class.py#L1)
* [Quatrième spécification bien rédigée](https://github.com/EkssTV/Team-Seconde-Sess/blob/d5ea2193232099cdc904ad21c08340cc7ac0a9ff/game/area/exceptions.py#L1)

* [Premier test unitaire pertinent](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/test/test_area_class.py)
* [Deuxième test unitaire pertinent](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/test/test_load_csv_area.py)

***

## Comprendre et participer à l’organisation d’un projet informatique
### 9. Séance 3 — Participation
Expliquer votre apport dans le projet 
en pratique
* Implémentation de fonctionnalités : 
> [tout le package Area](https://github.com/EkssTV/Team-Seconde-Sess/tree/origine/main/game/area)

> [Implémentation de la fonctionnalité de rencontre de npc LOOK et TALK](https://github.com/EkssTV/Team-Seconde-Sess/blob/86edcff02de5e7ea055063c9cdbd24e0c6f02e21/game/scripts/area_deplacement.py#L73)

> [Implémentation de la gestion de dialogue](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/speak_script.py)

> [Participation à l'évolution du moteur de jeu](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/command_script_magnager.py)

> Correction des fautes d'orthographes du projet

> [Correction du projet en implémentant la possibilité de jouer l'application en console](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/console_main.py)

* dans l’organisation

> Participation au fil rouge du jeu

> Réflexion autour du moteur de jeu

> Participation active aux réunions d’équipe et à la définition des priorités

> Motivation du groupe et gestion des conflits.

### 10. Séance 3 — Git
Expliquer votre usage de Git : 
Apport ciblé sur des fonctionnalités spécifiques

* format de noms de commits
> Respect des conventions, avec des messages clairs. Avec des erreurs (pas dans la bonne branche, push sans changer le commentaire)

* nombre de commits
> Nombre de commits : 24

> Additions : 1138 lignes ajoutées

> Suppressions : 450 lignes supprimées

* utilisation de branches
> une branche pour les ajouts grégory ly

> une branche pour la version console

> autres éléments pertinents
## Bonus
Lister et expliquer, avec liens github, les éléments valorisants, par exemple:

* Quantité de travail exceptionnelle
`Nous avons tous participés à ce projet et avons passé de nombreuses heures dessus. Nous avons été un peu trop ambitieux et n'avions pas la logique de programmation pour un jeu. Au final on s'en est bien sorti même si le produit ne ressemble pas à ce qu'un vrai jeu aurais pu être`
* Qualité du travail remarquable
> [Création d'un faux GUI qui joue le jeu en console](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/console_main.py)
`Malgré le fait que nous n'avions jamais appris à avoir la logique de programmation pour un jeu(comment fonctionne un jeu?), nous avons réussi à trouver la logique du moteur de jeu (entre autre grâce à Matthieu). Ce fut compliqué de suivre la cadence de Matthieu mais nous avons réussi au final à nous y adapter.`
> [Moteur de jeu](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/scripts/command_script_magnager.py)
* Concepts avancés bien utilisés
* Réalisation particulièrement intéressante → ajouter lien GitHub
* Explications claires et structurées
`Les docstring et pre et post sur mes codes + un fichier readme non standadisé.`
* Description sous forme de User Story
Exemples supplémentaires possibles :
* Application communiquant via des sockets
* Application exploitant une base de données
`Pas de base de données à proprement dit mais la gestion de fichier CSV. L'utilisation d'une base de donnée aurait pu être meilleure mais nous n'y avons pensé que trop tard.`
* Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones
* Programmation concurrente
* Packaging complet d’une application (exécutable autonome)
* Mise en place d’un système de logs adéquat
* Workflow collaboratif Git (branches parallèles)
`J'ai utilisé ma branche personnelle ainsi qu'une branche console pour l'ajout du jeu en console.`
* Automatisation d’étapes DevOps (CI/CD)
* Pipeline avec GitHub Actions
* Script automatisant des tâches système
* ...
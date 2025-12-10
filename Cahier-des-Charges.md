# Cahier des charges

Demande de Mr Ludo - 21 Octobre 2025

## Table des matières

[Cahier des charges 1](#_Toc211975729)

[1\. Table des matières 1](#_Toc211975730)

[2\. Présentation du client 3](#_Toc211975731)

[3\. Objectifs du client 4](#_Toc211975732)

[3.1. Les bénéfices attendus : 4](#_Toc211975733)

[4\. Présentation du projet 5](#_Toc211975734)

[5\. Périmètre et limites 6](#_Toc211975735)

[5.1. Périmètre du projet 6](#_Toc211975736)

[5.2. Limites du projet 6](#_Toc211975737)

[6\. Fonctionnalités attendues 7](#_Toc211975738)

[6.1. Fonctionnalités principales 7](#_Toc211975739)

[6.2. Fonctionnalités secondaires (optionnelles) 8](#_Toc211975740)

[7\. Contraintes techniques et ergonomique 9](#_Toc211975741)

[7.1. Contraintes techniques 9](#_Toc211975742)

[7.2. Contraintes humaines et organisationnelles 10](#_Toc211975743)

[7.3. Contraintes légales et éthiques 10](#_Toc211975744)

[8\. Données, stockage et intégration 11](#_Toc211975745)

[8.1. Types de données utilisées 11](#_Toc211975746)

[8.2. Stockage des données 11](#_Toc211975747)

[8.3. Intégration et gestion 11](#_Toc211975748)

[8.4. Sauvegarde et restauration 12](#_Toc211975749)

[9\. Livrables, planning et jalons du projet 13](#_Toc211975750)

[9.1. Livrables attendus 13](#_Toc211975751)

[9.2. Phasage du projet et échéances 14](#_Toc211975752)

[10\. Critères de validation / acceptation 16](#_Toc211975753)

[10.1. Validation fonctionnelle 16](#_Toc211975754)

[10.2. Validation technique 16](#_Toc211975755)

[10.3. Validation du code produit 16](#_Toc211975756)

[10.4. Validation organisationnelle 17](#_Toc211975757)

[10.5. Critères bonus (non obligatoires) 17](#_Toc211975758)

[10.6. Critères d'exclusion (malus) 17](#_Toc211975759)

[11\. Ressources et responsabilités 18](#_Toc211975760)

[11.1. Equipe Projet et répartition du travail 18](#_Toc211975761)

[11.2. Ressources techniques 18](#_Toc211975762)

[12\. Annexes 19](#_Toc211975763)

## Présentation du client

Monsieur **Maxime Ludo**, jeune entrepreneur passionné et développeur de jeux narratifs, souhaite concevoir un jeu vidéo textuel immersif, à la fois drôle et intelligent.  
Son objectif est de moderniser le concept des jeux d'aventure classiques en le reliant à un univers contemporain et familier. Il nous confie donc la mission de donner vie à son idée à travers un projet original et interactif : **Ephec Quest**.

## Objectifs du client

Le client souhaite développer un **jeu d'aventure textuel immersif**, jouable **hors ligne** et axé sur une **narration dynamique**.  
L'univers du jeu doit **évoluer selon les choix du joueur**, permettant à chaque partie d'être unique.  
Il désire une **interface minimaliste**, sans effets visuels complexes, pour concentrer toute l'expérience sur l'histoire, les dialogues et les choix.  
L'objectif global est de **stimuler l'imagination du joueur** et de recréer la profondeur narrative de jeux comme Zork (1977), tout en lui ajoutant une touche d'humour et de modernité.

### Les bénéfices attendus

- Une expérience ludique et originale au sein d'un univers connu (l'Ephec).
- Un projet créatif pouvant servir de base à d'autres expériences pédagogiques ou interactives.
- Une vitrine de savoir-faire en développement narratif et en conception de jeu textuel.

## Présentation du projet

Le projet **Ephec Quest** propose au joueur d'incarner un étudiant plongé dans une aventure textuelle à travers les bâtiments de la Haute École Ephec.  
Sa mission : partir à la rencontre des **professeurs légendaires de la section IT**, résoudre leurs énigmes et percer les secrets du campus.  
Chaque professeur représente une discipline (Programmation, Réseaux, Bases de données, etc.) et propose un défi ou une épreuve à surmonter.  
Le ton du jeu se veut **humoristique, immersif et légèrement parodique**, tout en rendant hommage à la vie étudiante et à l'apprentissage.

## Périmètre et limites

### Périmètre du projet

_Le projet_ **_Ephec Quest_** _couvre la conception et le développement d'un_ **_jeu d'aventure textuel_** _prenant place dans l'univers de la_ **_Haute École Ephec_**_.  
L'objectif principal est de créer une expérience immersive et humoristique accessible à tous les étudiants, centrée sur la_ **_découverte des professeurs mythiques de la section IT_** _à travers des quêtes, des dialogues et des énigmes._

_Le périmètre comprend :_

- _La_ **_création d'un scénario principal_** _et de quêtes secondaires inspirées de la vie étudiante à l'Ephec._
- _Le développement d'un_ **_moteur de jeu textuel_** _en Python (ou autre langage similaire)._
- _Une_ **_interface textuelle simple et intuitive_**_, fonctionnant en ligne de commande ou via une interface graphique minimaliste._
- _Un_ **_système de progression_** _basé sur des choix du joueur et des interactions avec les professeurs._
- _La_ **_sauvegarde de la progression_** _en local, sans connexion Internet requise._
- _Un ton_ **_humoristique et narratif_**_, fidèle à l'esprit de l'école et accessible à un public étudiant._

### Limites du projet

_Le projet_ **_n'inclura pas_** _:_

- _De graphismes avancés ou d'animations 3D._
- _De fonctionnalités en ligne (classements, multijoueur, synchronisation cloud, etc.)._
- _De génération automatique de dialogues via IA - les dialogues seront pré écrits et scénarisés._
- _De traduction multilingue dans la première version (le jeu sera uniquement en français)._
- _De compatibilité mobile complète (le jeu sera conçu pour PC uniquement au départ)._

_Le but est de concentrer les efforts sur_ **_l'écriture, la jouabilité et l'expérience narrative_**_, sans complexifier le développement par des fonctionnalités secondaires._

## Fonctionnalités attendues

### Fonctionnalités principales

#### Exploration narrative

- - Le joueur incarne un étudiant explorant les différents lieux du campus Ephec.
    - Chaque zone (cafétéria, salle serveur, bibliothèque, etc.) contient des descriptions, des objets interactifs et des personnages à rencontrer.
    - La navigation se fait via des **commandes textuelles** (ex. : _aller à la cafétéria_, _examiner la porte_, _parler au professeur_).

#### Système de dialogues interactifs

- - Les professeurs et personnages non-joueurs (PNJ) réagissent aux choix du joueur.
    - Plusieurs options de réponse sont proposées, menant à des **embranchements narratifs différents**.
    - Certaines interactions débloquent des objets ou des indices nécessaires à la progression.

#### Quêtes et progression

- - Le joueur reçoit des **quêtes principales** (rencontrer les professeurs légendaires) et des **défis secondaires** (résoudre des énigmes, collecter des items).
    - Un système de **progression par étapes** permettra d'accéder à de nouvelles zones au fur et à mesure de l'aventure.
    - L'avancement est sauvegardé automatiquement après chaque objectif atteint.

#### Système d'inventaire

- - Le joueur peut récupérer, examiner et utiliser des objets trouvés sur le campus (ex. : clé USB, badge, carte d'accès, etc.).
    - Chaque objet peut influencer certains dialogues ou débloquer des zones cachées.

#### Sauvegarde et chargement

- - La progression du joueur est enregistrée localement.
    - Le jeu peut être quitté et repris à tout moment sans perte de données.
    - Le format de sauvegarde sera simple (fichier texte ou JSON).

#### Humour et références

- - Le jeu intègre des **références internes à l'Ephec**, des **clins d'œil à la vie étudiante** et des **blagues légères** liées à l'informatique.
    - Chaque professeur aura une personnalité exagérée ou caricaturale, inspirée de ses domaines de compétence.

### Fonctionnalités secondaires (optionnelles)

- **Écran d'introduction et menu de démarrage** (nouvelle partie, continuer, quitter).
- **Petits mini-jeux textuels** intégrés à certaines quêtes (ex. : décoder un message, reconstituer une commande Python).
- **Éléments de scoring** : le joueur peut obtenir un titre selon sa manière de jouer (ex. _Maître du C_, _Hacker bienveillant_, _Diplômé légendaire_).
- **Mode "Easter eggs"** : interactions cachées, secrets ou références humoristiques à débloquer.
- **Extension future** : compatibilité avec une interface web légère ou un portage sur mobile.

## Contraintes techniques et ergonomique

### Contraintes techniques

- **Langage de programmation :**  
    Le jeu sera développé en **Python**, pour sa simplicité, sa lisibilité et la richesse de ses bibliothèques.  
    L'environnement Python permettra également d'assurer une compatibilité multiplateforme (Windows, macOS, Linux).
- **Interface utilisateur :**  
    L'interface sera **textuelle et simplifiée**, avec :
  - Des **boutons interactifs** pour les actions principales (déplacements, interactions, dialogues),
  - Un **champ textuel facultatif** permettant au joueur de saisir librement des commandes ou de découvrir des Easter eggs cachés.
- **Bibliothèques envisagées :**
  - **Tkinter** pour l'interface graphique.
  - **JSON** pour la gestion des données (sauvegardes, dialogues, quêtes, etc.).
  - **OS / pathlib** pour la gestion des fichiers et des sauvegardes locales.
- **Compatibilité :**
  - Fonctionnement **hors ligne** (aucune connexion Internet requise).
  - Optimisation pour **ordinateur de bureau ou portable** uniquement (pas de support mobile dans la première version).
  - Exécutable final prévu au format .exe ou .py exécutable via terminal.
- **Sauvegarde et stockage :**  
    Les données du joueur (progression, inventaire, choix effectués) seront sauvegardées localement dans un fichier texte ou JSON léger.

### Contraintes humaines et organisationnelles

- Le développement sera réalisé par une **équipe étudiante** (ou mixte avec encadrement du client).
- Le temps et les ressources étant limités, le jeu se concentrera sur un **prototype complet et jouable**, plutôt qu'un contenu massif.
- Les textes, dialogues et énigmes seront écrits **manuellement**, sans recours à l'intelligence artificielle générative, afin de conserver le ton et l'humour propres à l'univers Ephec.

### Contraintes légales et éthiques

- Le projet respectera les **droits d'auteur** et **l'image des professeurs** :
  - Les personnages seront **inspirés librement**, sans nom réel ni référence explicite.
  - Le ton restera **bienveillant, humoristique et respectueux**.
- Aucun contenu offensant, discriminatoire ou sensible ne sera intégré.
- Le jeu ne collectera **aucune donnée personnelle**.

## Données, stockage et intégration

### Types de données utilisées

_Le jeu manipulera plusieurs types de données structurées, organisées en fichiers_ **_CSV_** _afin d'assurer la flexibilité et la simplicité d'évolution du contenu._

_Les principales catégories de données seront :_

#### Données de scénario

_Contenant la narration, les dialogues, les choix possibles, les conséquences et les embranchements.  
Exemple de structure :_

<img width="896" height="1436" alt="image" src="https://github.com/user-attachments/assets/1a2b8826-f034-4f0c-a479-d726025e2fd2" />

#### Données de joueur

_Informations relatives à la progression, aux objets collectés et aux choix effectués.  
Exemple :_

<img width="2869" height="81" alt="image" src="https://github.com/user-attachments/assets/23b28acc-d721-485f-9e67-146d61cd111e" />

#### **Données d'inventaire :**

Liste des objets disponibles, leurs descriptions et leur usage potentiel.

### Stockage des données

- Les fichiers JSON seront stockés dans un **répertoire local du jeu** (ex. /data/ ou /saves/).
- Les fichiers CSV seront stockés dans chaque package correspondant a sa propre fonctionnalité.
- Chaque sauvegarde de partie sera enregistrée dans un fichier séparé portant le nom du joueur ou un identifiant unique.
- Le chargement et la sauvegarde seront effectués automatiquement à certains moments clés du jeu (début, fin de scène, sortie du jeu).
- Aucune donnée ne sera transmise à un serveur externe : tout sera **stocké localement**, garantissant la confidentialité du joueur.

### Intégration et gestion

- Le moteur du jeu lira dynamiquement les fichiers CSV pour construire les scènes, dialogues et interactions à la volée.
- L'utilisation des csv permettra au client (ou à de futurs contributeurs) de **modifier ou ajouter du contenu** (scènes, personnages, objets) **sans toucher au code source**.

### Sauvegarde et restauration

- Les sauvegardes seront effectuées via un **système JSON** au moment opportun.
- Un menu "Charger une partie" permettra au joueur de reprendre sa progression depuis la dernière sauvegarde.
- Les sauvegardes manuelles ou automatiques seront conservées dans un dossier local unique, identifiable et facilement accessible.

## Livrables, planning et jalons du projet

### Livrables attendus

Le projet _Ephec Quest_ aboutira à la production de plusieurs livrables répartis tout au long du développement.  
Chaque livrable répond à un objectif spécifique et sera soumis à validation à la fin de la phase correspondante.

#### Cahier des charges finalisé

- Document détaillant le besoin client, le contexte, les objectifs et les contraintes techniques.
- Sert de base de référence à toute la conception du jeu.
- Format : **document PDF + Github wiki (MarkDown)**.

#### Prototype fonctionnel (Alpha/MVP)

- Première version jouable du jeu textuel.
- Permet de tester la navigation entre les scènes et la lecture dynamique des fichiers JSON.
- Interface simple, sans fonctionnalités avancées.
- Format : **application locale (exécutable ou script Python)**.

#### Version Beta du jeu

- Version presque complète intégrant les principales fonctionnalités :
  - Moteur narratif stable.
  - Gestion des choix et transitions.
  - Interface utilisateur (boutons ou champ texte).
  - Système de sauvegarde et chargement via fichiers JSON.
- Livrée avec un dépôt Github structurer.
- Format : **application locale + fichiers sources**.

#### Version finale (1.0)

- Jeu complet, stable et testé.
- Inclut l'ensemble du scénario prévu, la gestion des choix complexes, et les corrections de bugs.
- Présentation soignée et ergonomique.
- Format : **application packagée**.

#### Documentation technique

- Décrit l'architecture du jeu, les classes principales, la logique du moteur narratif et la structure des fichiers JSON.
- Permet la maintenance, l'évolution ou la reprise du projet par un tiers.
- Format : **PDF + GitHub (MarkDown)**.

#### Guide User

- Fournit des instructions simples pour jouer, naviguer dans les menus et gérer les sauvegardes.
- Peut être intégré au jeu ou fourni en document séparé.
- Format : **PDF + GitHub (MarkDown)**.

#### Présentation Finale

- Démonstration orale du projet, devant le superviseur et les pairs.
- Présente les choix techniques, les difficultés rencontrées et les résultats obtenus.
- Support : **diaporama et démonstration directe**.

### Phasage du projet et échéances

Le projet _Ephec Quest_ suivra le calendrier officiel imposé par la direction du cours, réparti en plusieurs phases correspondant aux séances de travail. Chaque phase comporte des livrables précis, validés lors des séances prévues.

#### Phase 0 - Préparation (Semaine du 3 novembre)

- Validation du sujet _Ephec Quest_ et des membres du groupe.
- Présentation de l'idée générale et de la faisabilité du projet.
- Objectif : obtenir l'accord du superviseur avant de démarrer le développement.

#### Phase 1 - Séance 1 (Semaine du 10 novembre)

- Finalisation du **cahier des charges complet** (incluant les sections techniques, périmètre et contraintes).
- Réalisation des **diagrammes UML** (use case, classes principales, interactions).
- Définition du **MVP (Minimum Viable Product)** : une version minimale du moteur narratif.
- Objectif : disposer d'une base conceptuelle et structurelle solide avant le codage.

#### Phase 2 - Séance 2 (Semaine du 24 novembre)

- Mise en place du **moteur narratif** :
  - Lecture et interprétation des fichiers JSON.
  - Navigation entre les différentes scènes du jeu.
  - Gestion des choix et transitions.
- Première **démonstration technique** du moteur de jeu textuel.
- Objectif : disposer d'une version jouable (prototype Alpha).

#### Phase 3 - Séance 3 (Semaine du 8 décembre)

- Développement de l'**interface graphique** (ou interface textuelle enrichie selon le choix final).
- Implémentation de la **gestion des fichiers JSON** (sauvegarde et chargement de partie).
- Réalisation des premiers **tests unitaires** pour vérifier la stabilité du moteur.
- Mise en place du **dépôt Git** pour la gestion de version et la collaboration.
- Objectif : livrer une version Beta stable et testée du jeu.

#### Phase 4 - Séance 4 (Semaine du 15 décembre)

- Livraison du **jeu complet (version 1.0)**, intégrant toutes les fonctionnalités prévues.
- Présentation orale du projet devant le superviseur et le groupe.
- Fourniture des **documents livrables finaux** :
  - Documentation technique du code et du moteur JSON.
  - Guide utilisateur (manuel de jeu).
  - Rapport de tests et validation.
- Objectif : livrer un projet final fonctionnel, cohérent et conforme au cahier des charges.

## Critères de validation / acceptation

_Les critères de validation et d'acceptation définissent les conditions nécessaires pour considérer le projet Ephec Quest comme complet, fonctionnel et conforme aux attentes pédagogiques et techniques du client._

### Validation fonctionnelle

_Le jeu sera jugé conforme si :_

- _Le_ **_cahier des charges fonctionnel_** _est complet, relu et corrigé, avec un contenu cohérent et de qualité._
- _Le_ **_diagramme de classes_** _est conçu, clair et conforme à la modélisation définie dans le cahier des charges._
- _Le_ **_scénario principal_** _et les interactions du joueur sont cohérents avec les objectifs narratifs du projet._
- _Le jeu est_ **_jouable intégralement_** _sans erreurs bloquantes._

### Validation technique

_Le code Python devra démontrer la maîtrise des principes suivants :_

- **_Programmation orientée objet (POO)_** _: définition, instanciation et utilisation correctes de classes et objets._
- _Utilisation de la_ **_propriété @property_** _(getters et setters)._
- _Manipulation correcte des_ **_structures de données_** _(listes, dictionnaires, tuples, ensembles)._
- _Gestion d'_**_exceptions personnalisées_** _: création, lancement et capture à bon escient._
- _Mise en œuvre d'au moins_ **_trois fonctionnalités avancées_** _parmi :_
  - _Expressions régulières (re)_
  - _Fonctions de filtrage et de transformation (filter, map)_
  - _Fonctions lambda_
  - _Générateurs (hors property)_
  - _Décorateurs_

### Validation du code produit

_Le projet doit inclure :_

- **_Deux spécifications complètes et bien rédigées_**_, documentées sur le dépôt GitHub._
- **_Deux tests unitaires pertinents_** _validant le comportement des fonctionnalités principales._
- _Un_ **_lien GitHub_** _actif et fonctionnel contenant l'intégralité du code source, la documentation et l'historique des commits._

### Validation organisationnelle

_Chaque membre doit démontrer sa participation à l'organisation du projet :_

- _Contribution concrète au développement (parties de code, conception, tests)._
- _Participation à la gestion du projet via_ **_Git_** _:_
  - _Respect d'un format cohérent pour les_ **_commits_**_._
  - _Nombre suffisant de_ **_commits_** _démontrant une progression continue._
  - _Utilisation pertinente de_ **_branches_** _pour séparer les développements._

### Critères bonus (non obligatoires)

_Des points supplémentaires peuvent être attribués si :_

- _Le travail fourni est_ **_quantitativement et qualitativement supérieur_** _aux attentes._
- _Des_ **_concepts avancés_** _ont été utilisés (ex. : architecture MVC, gestion de logs, programmation concurrente, CI/CD, etc.)._
- _Le projet intègre des_ **_éléments techniques supplémentaires_**_, tels que :_
  - _Une base de données,_
  - _Des sockets,_
  - _Un pipeline GitHub Actions,_
  - _Un système de logs ou un exécutable complet._
- _Les_ **_présentations et explications_** _sont particulièrement claires et documentées._

### Critères d'exclusion (malus)

_Des points peuvent être retirés en cas de :_

- **_Non-respect des échéances_**_._
- **_Absences injustifiées_**_._
- **_Explications insuffisantes_** _ou compréhension incomplète du projet._
- **_Réalisation technique ou fonctionnelle insuffisante_**_._

## Ressources et responsabilités

### Equipe Projet et répartition du travail

L'équipe projet est composée de 4 membres travaillant de manière collaborative sur l'ensemble des taches du projet. Aucun réel rôle fixe n'est attribué, mais chaque membre contribue à plusieurs aspects selon ses compétences et disponibilités

La communication, la prise de décision et la répartition des taches se font de manière collective et agile

Membres :

- Decreme Matthieu
- Troch Stefan
- Ly Gregory
- Junion Benjamin

### Ressources techniques

- Langage de programmation : Python 3.13.5
- Environnement de développement : Pycharm
- Gestion de version : Git + GitHub
- Outils de communication : Discord
- Gestion de projet : GitHub
- Stockage de données : .json Locaux
- Documentation : GitHub

## Annexes

_Ajouter ici les maquettes, diagrammes, schémas, ou tout document complémentaire utile._
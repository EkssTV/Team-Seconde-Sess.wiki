

# Validation individuelle

***

## Nom de l’étudiant
Troch, Stefan

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges
Quelles parties du cahier des charges avez-vous rédigées ?
Les avez-vous relues, complétées et corrigées ?
[Fonctionnalité & contraintes techniques](https://github.com/EkssTV/Team-Seconde-Sess/wiki/Cahier-des-Charges#contraintes-techniques-et-ergonomique)

***

## Concevoir et modéliser une solution sur base d’un cahier des charges
### 2. Séance 1 — Diagramme UML

[NPC + NPC SCRIPTING + QUESTIONS + QUESTIONS SCRIPTING]
- [UML fait avec PlantUML](https://github.com/EkssTV/Team-Seconde-Sess/wiki/UML-%E2%80%90-Fini-%E2%80%90)


***

## Écrire une application Python, en suivant les bonnes pratiques de programmation
### 3. Séance 1 — Base OO

→ [création Class Question](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_class.py)

→ [Scripting_question](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_scripting.py)

→ [Questions_CSV](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_data.csv)

→ [création class NPC](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_class.py)

→ [question_logger](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_logger.py)

→ [scripting_NPC](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_scripting.py)

→ [NPC_CSV](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_data.csv)

→ [npc_logger] (https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_logger.py)

→ [object_logger](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/object/object_logger.py)

### 4. Séance 2 — @property
@property :permet de créer un **getter** et un **setter** pour contrôler l'accès à un attribut.
 dans le ficher question_class.py
```python 
    #Getter
    @property
    def correct_answer(self):
        return self._correct_answer
    #Setter
    @correct_answer.setter
    def correct_answer(self,value):
        if value == 0 or value > len(self.answers):
            raise ValueError("Indice de la réponse invalide")
        self._correct_answer = value
```
→ [question_class](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_class.py)

### 5. Séance 2 — Containers
Structures de données en Python (listes, dictionnaires, ensembles, tuples…).

→ [scripting_NPC](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_scripting.py)
```python
 try:
        with open(file_path,'r',encoding='utf-8') as file:
            reader =  csv.reader(file, delimiter=';')
            """Skip du header"""
            next(reader)

            """itérer sur chaque ligne du CSV, sert au debut si erreur de data dans le fichier"""
            for line_number, line in enumerate(reader, start=2):
                if len(line) != 6:
                    logger.warning(f"Ligne {line_number} ignorée, format incorrect : {line}")
                    continue

                idQuestion = []
                """Creer la liste des Questions. On split sur les ','"""
                if len(line[3]) == 1 :
                    idQuestion = [line[3]]
                else :
                    for x in line[3].split(','):
                        try:
                            x = x.strip()
                            x = int(x)
                            idQuestion.append(x)
                        except ValueError:
                            logger.error(f"ligne {line_number}, idQuestion {x} invalide")

                try:
                    npc = Npc(
                        id = line[0],
                        name = line[1],
                        description=line[2],
                        idQuestion=idQuestion,
                        role =line[4],
                        badge=int(line[5])
                    )


                    dico_npc[line[0]] = npc
                    logger.info(f'NPC [{npc.id}]{npc.name} à été créé avec succes')
                except InvalidNpcException as Invalid:
                    logger.error(f"la ligne {line_number} : Le NPC {Invalid} est incorrect")
    #Gestion des erreurs de fichiers introuvable --> fichier log
    except FileNotFoundError:
        logger.error(f"Fichier CSV introuvable : {file_path}")

    return dico_npc

```

→ [Scripting_question](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_scripting.py)


### 6. Séance 2 — Exception
Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.

J'ai créé des exceptions au niveau de la lecture des fichiers CSV, ceux-ci viennent s'inscrire dans un fichier log:
```python
    try:
        with open(file_path, 'r', encoding='utf-8') as file:
            reader = csv.reader(file, delimiter=';')
            next(reader)  # Ignorer l’en-tête

            for line_number, line in enumerate(reader, start=2):
                if len(line) != 4:
                    logger.warning(f"Ligne {line_number} ignorée, format incorrect : {line}")
                    continue
                try:

                    question_id = int(line[0])
                    question_text = line[1]
                    answers = line[2].split(',')
                    correct_answer = int(line[3])

                    questions = Question(
                        idQuestion=question_id,
                        question=question_text,
                        answers=answers,
                        correct_answer=correct_answer
                    )
                    dico_questions[question_id] = questions
                    logger.info(f"Question {question_id} chargéé avec success")
                except Exception as Error:
                    logger.error(f"Une erreur est survenue lors de la création de la question  à la {line_number}")
    except FileNotFoundError:
        logger.error("Fichier CSV introuvable : {file_path}")
```

→ [question_scripting](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_scripting.py)

→ [npc_scripting](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_scripting.py)



### 7. Séance 2 — Avancé
Utilisation d’au moins trois fonctionnalités parmi :


* filtres et maps
* fonctions lambda 
changer l'ordre des propositions de réponses.
```python
  def ask(self):
        """ Affiche la question et mélange les réponses. """

        good_answer_index = self.answers[self.correct_answer]           # On sauvegarde l'index de la bonne réponse avant le shuffle
        self.answers.sort(key=lambda x: random.random())
        self.correct_answer = self.answers.index(good_answer_index)
```
→ [Class_question](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_class.py)

* expressions régulières

→ [Scripting_question](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_scripting.py)

```python
 cleaned_answers = []  # Création d'une liste réponse

        for i in answers:
            cleaned_a = re.sub(r'^\s+|\s+$', '', i)         # Suppression des espaces devant et derrière avec REGEX
            cleaned_answers.append(cleaned_a)

        self.answers = cleaned_answers
```

→ [question_class](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_class.py)


* générateurs (hors property)

* décorateurs
```python
 # Setter
    @correct_answer.setter
    def correct_answer(self, value):
        """
        Définit l’index de la réponse correcte avec validation.

        Raises:
            ValueError : si l’index est invalide.
        """
        if value == 0 or value > len(self.answers):
            raise ValueError("Indice de la réponse invalide")
        self._correct_answer = value

```
→ [question_class](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_class.py)

→ Ajouter trois liens GitHub correspondant.

***

## Valider le code produit
### 8. Séance 3 — Spécifications et tests unitaires
Deux spécifications bien rédigées.
Dockstring rédigée par mes soins et revue par l'IA pour une meilleure clarté (utilisation de phrases courtes & concises )

→[question_class](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_class.py)

→[question_scripting](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_scripting.py)

→[npc_class](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_class.py)

→[npc_scipting](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_scripting.py)

Ajout de README.MD pour une meilleure explication de ce qui est attendu par chaque package

→[npc_README](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/README.md)

→[question_README](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/README.md)




Deux tests unitaires pertinents.

```python
# Charger le CSV et renvoyer un dictionnaire
def test_load_csv_npc():
    npcs = load_csv_npc()
    assert isinstance(npcs, dict)        # doit renvoyer un dict
    assert len(npcs) > 0                 # il doit y avoir au moins un NPC

```
→ [test_NPC](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/test/test_NPC.py)


```python
#Test de la méthode correct Answer

def test_verify_correct_answer():
    q1 = Question(
        idQuestion=1,
        question="La réponse est la Réponse 1",
        answers=["Réponse1","Réponse2","Réponse3","Réponse4"],
        correct_answer=1
    )
    # Je teste ça ( une fois false, une fois true) j'ai volontairement fait +1 car dans le CSV 1ere reponse =1
    assert q1.verify(1) is True

    assert q1.verify(2) is False
    assert q1.verify(3) is False
    assert q1.verify(4) is False

    # Test du setter correct_answer
    q1.correct_answer = 2
    assert q1.correct_answer == 2  # setter fonctionne

    # Setter doit lever ValueError si indice invalide
    with pytest.raises(ValueError):
        q1.correct_answer = 5  # trop grand

```

→ [test_questions](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/test/test_questions.py)

J'ai repris qu'une partie des fonctions de tests de ces deux fichiers. Ces fichiers sont très utiles !

***

## Comprendre et participer à l’organisation d’un projet informatique

# 9. Séance 3 — Participation
En pratique


Développement de différents packages : 

→ [Package Npc](https://github.com/EkssTV/Team-Seconde-Sess/tree/origine/main/game/npc)

→ [Package Questions](https://github.com/EkssTV/Team-Seconde-Sess/tree/origine/main/game/question)

Développement des différentes pages de tests liées :

→ [test_questions](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/test/test_questions.py)


→ [test_NPC](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/test/test_NPC.py)


ces packages comprennent des class, des fichiers scripting aninsi que des fichiers README.

Correction de bugs identifiés lors de le l'implémentation de ce packages dans le main.

Mise en place d'un systeme de log dans les packages NPC, Questions & objets.
[Questions_package](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_logger.py)
[NPC_package](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_logger.py)
[Object_package](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/object/object_logger.py)

Ils vont générer un dossier LOGS dans lequel chaque script aura son propre fichier.log





Amélioration de ma structure du code pour le rendre plus lisible et maintenable

Mise en place de bonnes pratiques (organisation des fichiers, commentaires)

Dans l’organisation

* Rédaction et planification de réunion.
* Suivi des taches et de l'avancement de chacun + Coordination des implémentations mixtes.
* Etablissement d'une organisation autour de l'avancement nécessaire du projet.

# 10. Séance 3 — Git

Format de noms de commits
Format inspiré de Conventional Commits :

Add — nouvelle fonctionnalité

Update — correction de bug et mise à jour de fichier


**Nombre de commits** : 56

**Additions** : 1308 lignes ajoutées

**Suppressions** : 457 lignes supprimées

Utilisation de branches

Une branche pour mes ajouts : [Erreur_504_branch](https://github.com/EkssTV/Team-Seconde-Sess/branches)

Fusion via pull request pour permettre la revue de code

Branche origine/main maintenue propre et stable

Autres éléments pertinents

Résolution de problèmes lors des chargements des fichiers CSV

Historique vérifié régulièrement pour garder un projet propre

Respect des bonnes pratiques Git (commit fréquents branches isolées, Wiki, GitHub Project)

## Bonus
Lister et expliquer, avec liens github, les éléments valorisants, par exemple:

* Quantité de travail exceptionnelle
`Nous avons fait un projet conséquent. Nous avons, je pense, vu un peu trop grand dés le départ. Mais nous y sommes arrivés! Nous avons créé un véritable jeu. Un début, un avancement complet, avec un systeme de sauvegarde, d'objets et même une fin !
Je pense que nous y avons tous passés des soirées / week-end. Difficile de quantifier le temps passé, mais nous avons commencé dés le congé de Toussaint et nous y avons tous travaillé entre une demi et une journée par semaine dessus.
Pour ma part j'ai développé 2 packages complets (les tests en plus ainsi qu'un système de log). Cela représente 1308 lignes de codes.
`

* Qualité du travail remarquable
`Le travail reprend une méthodologie assez proche de la réalité. 
Les scripts ont été pour la plus part optimisés, et j'ai pris pas mal de plaisir a implémenter des nouveautés au fur et a mesure de l'avancement de l'apprentissage qu'on faisait lors du cours théorique.
Chaque apport a demandé une série de tests ainsi qu'une vérification générale.
`


* Concepts avancés bien utilisés
`
Utilisation de classes, de décorateurs et de fonctions anonymes (lambda).
Le projet est correctement agencé et structuré en modules. Ce qui permet une bonne lisibilité et une évolutivité possible.
`

* Réalisation particulièrement intéressante


`Mise en place d’un système de logs permettant le suivi de l’exécution du programme, la détection des erreurs et le débogage efficace de l’application. `

```python
    try:
        with open(file_path, 'r', encoding='utf-8') as file:
            reader = csv.reader(file, delimiter=';')
            next(reader)  # Ignorer l’en-tête

            for line_number, line in enumerate(reader, start=2):
                if len(line) != 4:
                    logger.warning(f"Ligne {line_number} ignorée, format incorrect : {line}")
                    continue
                try:

                    question_id = int(line[0])
                    question_text = line[1]
                    answers = line[2].split(',')
                    correct_answer = int(line[3])

                    questions = Question(
                        idQuestion=question_id,
                        question=question_text,
                        answers=answers,
                        correct_answer=correct_answer
                    )
                    dico_questions[question_id] = questions
                    logger.info(f"Question {question_id} chargéé avec success")
                except Exception as Error:
                    logger.error(f"Une erreur est survenue lors de la création de la question  à la {line_number}")
    except FileNotFoundError:
        logger.error("Fichier CSV introuvable : {file_path}")

    return dico_questions
```
`et le script qui permet cela : `

```python
import os
import logging

LOG_DIR = os.path.join(os.path.dirname(os.path.dirname(os.path.dirname(__file__))),'logs')
os.makedirs(LOG_DIR,exist_ok=True)

logger = logging.getLogger('QUESTION')
logger.setLevel(logging.DEBUG)

formatter = logging.Formatter('%(asctime)s [%(levelname)s] [%(name)s] %(message)s')

debug_handler = logging.FileHandler(os.path.join(LOG_DIR,"Question_debug.log"),encoding='utf-8')
debug_handler.setLevel(logging.DEBUG)
debug_handler.setFormatter(formatter)

logger.addHandler(debug_handler)


```
[Package_questions](https://github.com/EkssTV/Team-Seconde-Sess/tree/origine/main/game/question)



` De manière générale, l'ensemble du projet a été bien pensé`

→ [Package Npc](https://github.com/EkssTV/Team-Seconde-Sess/tree/origine/main/game/npc)

* Explications claires et structurées
`Chaque script est commenté. Deplus chaque package possède un readme.`
* Description sous forme de User Story
`Nous avons pensé le projet autour de nos User Story en nous basant sur les demandes du client.`

Exemples supplémentaires possibles :
* Application communiquant via des sockets
* Application exploitant une base de données
  `Lors de l'avancement du projet nous y avons pensés mais trop tard (entre la séance 3 et 4) Nous avons donc préféré rester avec les CSV.`
* Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones
* Programmation concurrente
* Packaging complet d’une application (exécutable autonome)
* **Mise en place d’un système de logs adéquat**

`Mise en place d'un système de log dans les packages NPC, Questions & objets.`

[Questions_package](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_logger.py)

[NPC_package](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_logger.py)

[Object_package](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/object/object_logger.py)

* **Workflow collaboratif Git (branches parallèles)**
`j'ai utilisé ma propre branche.`
* Automatisation d’étapes DevOps (CI/CD)
* Pipeline avec GitHub Actions
* Script automatisant des tâches système
* ...
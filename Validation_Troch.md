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
À quelles parties du diagramme de classes avez-vous collaboré ?
[NPC + NPC SCRIPTING + QUESTIONS + QUESTIONS SCRIPTING](https://github.com/EkssTV/Team-Seconde-Sess/wiki/UML)

***

## Écrire une application Python, en suivant les bonnes pratiques de programmation
### 3. Séance 1 — Base OO

→ [création Class Question](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_class.py)

→ [Scripting_question](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_scripting.py)

→ [Questions_CSV](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_data.csv)

→ [création class NPC](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_class.py)

→ [scripting_NPC](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_scripting.py)

→ [NPC_CSV](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_data.csv)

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

→ [Scripting_question](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_scripting.py)


### 6. Séance 2 — Exception
Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.
J'ai créé des exceptions au niveau de la lecture des fichiers CSV:
```python
  try:
        with open(file_path,'r',encoding='utf-8') as file:
            reader = csv.reader(file, delimiter=';')
            next(reader)

            for line_number, line in enumerate(reader,start=2):
                if len(line) != 4:
                    print(f"Ligne {line_number} ignorée, format incorrect : {line}")
                    continue
                question_id = int(line[0])
                question_text = line[1]
                answers = line[2].split(',')  # transformer la chaîne en liste
                correct_answer = int(line[3])

                questions = Question(
                    idQuestion = question_id,
                    question = question_text,
                    answers=answers,
                    correct_answer=correct_answer
                )
                dico_questions[question_id] = questions
    except FileNotFoundError:
        print(f"Fichier CSV introuvable : {file_path}")
```

→ [question_scripting](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_scripting.py)

→ [npc_scripting](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/npc/npc_scripting.py)



### 7. Séance 2 — Avancé
Utilisation d’au moins trois fonctionnalités parmi :

* expressions régulières
* filtres et maps
* fonctions lambda 
changer l'ordre des propositions de réponses.
```python
 self.answers.sort(key=lambda x: random.random())

```
→ [Scripting_question](https://github.com/EkssTV/Team-Seconde-

Sess/blob/origine/main/game/question/question_scripting.py)

```python
self.answers = [re.sub(r'^\s+|\s+$', '', a) for a in answers]
```

→ [question_class](https://github.com/EkssTV/Team-Seconde-Sess/blob/origine/main/game/question/question_class.py)


* générateurs (hors property)
* décorateurs
→ Ajouter trois liens GitHub correspondant.

***

## Valider le code produit
### 8. Séance 3 — Spécifications et tests unitaires
Deux spécifications bien rédigées.
Deux tests unitaires pertinents.
→ Ajouter le lien GitHub correspondant.

***

## Comprendre et participer à l’organisation d’un projet informatique
### 9. Séance 3 — Participation
Expliquer votre apport dans le projet :

* en pratique
* dans l’organisation
### 10. Séance 3 — Git
Expliquer votre usage de Git :

* format de noms de commits
* nombre de commits
* utilisation de branches
* autres éléments pertinents
## Bonus
Lister et expliquer, avec liens github, les éléments valorisants, par exemple:

* Quantité de travail exceptionnelle
* Qualité du travail remarquable
* Concepts avancés bien utilisés
* Réalisation particulièrement intéressante → ajouter lien GitHub
* Explications claires et structurées
* Description sous forme de User Story
Exemples supplémentaires possibles :
* Application communiquant via des sockets
* Application exploitant une base de données
* Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones
* Programmation concurrente
* Packaging complet d’une application (exécutable autonome)
* Mise en place d’un système de logs adéquat
* Workflow collaboratif Git (branches parallèles)
* Automatisation d’étapes DevOps (CI/CD)
* Pipeline avec GitHub Actions
* Script automatisant des tâches système
* ...
# Tables et remarques pour l'implémentation de notes et du calcul de moyennes dans le Plafor

Ce fichier sert à se concorder sur ce qui est correct, dans le cadre de l'implémentation d'une fonctionnalité dans laquelle il sera possible de renseigner des notes pours ses tests, examens, moyennes, dans l'application de gestion de plans de formation Plafor.

N'hésitez pas à critiquer (objectivement) l'entièreté du contenu, et à le modifier.

Le temps verbal utilisé dans le texte qui suit est le présent, par simplicité.



# Notions

## Notes

Dans le système scolaire suisse (et dans ce projet), les notes sont échelonnées de `1` à `6`.

`1` est la pire note. `6` est la meilleure note.
Un seuil de réussite est défini à `4` (et au-dessus).

### Quelles notes ?

- **Modules**
    - Cours professionnels
    - Cours inter-entreprises

- **Compétences de base élargies**
    - Mathématiques
    - Anglais

- **Culture générale (ECG)**
    - Langue et communication*
    - Société*
    - Travail personnel d'appronfondissement (TPA)
    - Examen final

- **Travail pratique individuel (TPI)**

_*La distiction entre les deux matières peut être vague. Prévoir la possiblité de fusionner les champs ou de ne pas en remplir un des deux._

Cela concerne toutes les orientations.

### Pour qui ?

Pour tous les élèves suivant une formation professionnelle.

Les élèvent ayant une MATU sont dispensés des matières non-informatiques, et sont à différencier des élèves "standards".

## Moyennes

Les moyennes des matières sont soit calculées, soit renseignées.

- Pour l'informatique, les moyennes sont calculées à partir des notes des modules renseignées par l'apprenti.

- Pour les autres matières, les moyennes semestrielles sont renseignées par l'apprenti. Ces moyennes peuvent ne pas exister, dans le cas où une matière n'est pas enseignée durant la totalité de la formation.

Une moyenne insuffisante peut être **éliminatoire** selon la matière.

La méthode d'arrondissement de la moyenne diffère selon la matière.

### Poids des moyennes

Afin de former une note de CFC finale, les moyennes de chaque matière sont pondérées. La moyenne de ces moyennes donne la note de CFC.

En développement, pour un élève sans MATU, cela donne le tableau suivant.

Matière                      | Pondération (en %)
-----------------------------|-------------------
Compétences de base élargies | 10
Culture générale             | 20
Informatique*                | 30
Travail pratique individuel  | 40

_*L'informatique est divisée en cours professionnels et cours inter-entreprises, valant respectivement 80% et 20% de la moyenne de la matière._



# Liste des tables

Pour réaliser la base de données, il faut penser à son utilisation : les requêtes susceptibles d'être souvent utilisées, comme par exemple :

- Sélectionner toutes les notes des modules d'un utilisateur
- Sélectionner toutes les notes insuffisantes d'un utilisateur, toutes matières confondues.
- Sélectionner tous les modules inter-entreprises.
- ...



## module

La table module contient les modules enseignés durant la formation.
Un module est relié à un ou plusieurs plans de formation.

### Structure

Nom du champ  | Attributs
--------------|-----------------
id            | INT, UNSIGNED, A-I, PK
module_number | SMALLINT, UNSIGNED, NULL
official_name | TEXT, NULL
version       | ???, NULL
archive       | TIMESTAMP, NULL

### Données prédéfinies

Tous les modules existants.

### Remarques

Un module doit être unique.



## subject

La table subject contient les matières (sauf les modules) enseignées aux cours professionnels. 

Les matières enseignées sont : voir la section "Quelles notes ?".

### Structure

Nom du champ       | Attributs
-------------------|------------------
id                 | INT, UNSIGNED, A-I, PK
subject_name       | VARCHAR(50), NULL
subject_sem1_grade | DECIMAL(4,3)*, UNSIGNED, NULL
...                | ...
subject_sem8_grade | DECIMAL(4,3)*, UNSIGNED, NULL
archive            | TIMESTAMP, NULL

_*DECIMAL(4,3) signifie que le champ a une valeur entre -9.999 et 9.999. Il stocke un total de 4 chiffres, dont 3 après la virgule._

### Données prédéfinies

Les données à ajouter sont :
- Anglais
- Maths
- ECG
- Informatique ???

### Remarques

Les champs des moyennes doivent pouvoir être nuls, pour les matières n'étant pas enseignées durant les 4 ans.



## course_plan_subject

La table course_plan_subject établit une liaison entre une matière et un plan de formation attribué à un utilisateur. 

De plus, l'on peut indiquer la pondération de la moyenne de la matière à la moyenne du CFC, et si la matière est éliminatoire en cas de moyenne (de la matière) insuffisante.

### Structure

Nom du champ     | Attributs
-----------------|------------------
id               | INT, UNSIGNED, A-I, PK
fk_user_course   | INT, UNSIGNED, NULL, FK(user_course)
fk_subject       | INT, UNSIGNED, NULL, FK(subject)
subject_weight   | DECIMAL(2,1)*, UNSIGNED, NULL
is_eliminatory   | BOOL, NULL

_*DECIMAL(2,1) signifie que le champ a une valeur entre -9.9 et 9.9. Il stocke un total de 2 chiffres, dont 1 après la virgule._

### Données prédéfinies

Voir le tableau de la section "Poids des moyennes".

### Remarques

Aucune.



## course_plan_module

La table course_plan_module relie un module à un plan de formation.

De plus, l'on peut indiquer si le module est réalisé aux cours professionnels ou aux cours inter-entreprises.

### Structure

Nom du champ     | Attributs
-----------------|------------------
id               | INT, UNSIGNED, A-I, PK
fk_course_plan   | INT, UNSIGNED, NULL, FK(course_plan)
fk_module        | INT, UNSIGNED, NULL, FK(module)
is_school        | BOOL, NULL

### Données prédéfinies

Tous les modules existants.

### Remarques

Un module peut être lié à plusieurs plans de formations.



## user_course_module_grade

La table user_course_module_grade permet de renseigner la note obtenue à un module, quand l'examen a été passé (dernière occurence).

Il relie un plan de formation attribué à un utilisateur et un module.

### Structure

Nom du champ     | Attributs
-----------------|------------------
id               | INT, UNSIGNED, A-I, PK
fk_user_course   | INT, UNSIGNED, NULL, FK(user_course)
fk_module        | INT, UNSIGNED, NULL, FK(module)
grade            | DECIMAL(2,1)*, UNSIGNED, NULL
date_exam        | DATETIME, NULL
archive          | TIMESTAMP, NULL

_*DECIMAL(2,1) signifie que le champ a une valeur entre -9.9 et 9.9. Il stocke un total de 2 chiffres, dont 1 après la virgule._

### Données prédéfines

Aucune.

### Remarques

Aucune.



##

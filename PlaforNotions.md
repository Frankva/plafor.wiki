# Notions

Ce fichier définit les notions pour la construction de la base de données.



# Notes

Dans le système scolaire suisse, les notes sont échelonnées de `1` à `6`, avec un intervalle d'un demi-point (``0.5``) entre chauqe note.

`1` est la pire note. `6` est la meilleure note.
Un seuil de réussite est défini à `4` (et au-dessus).

## Liste exhaustive des notes

```text
[1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5, 5.5, 6]
```



# Domaine

Un domaine représente une catégorie dans laquelle plusieurs matières figurent.

Un domaine a un nom, un poids (sur la moyenne CFC), et peut être défini comme étant éliminatoire.
Un domaine éliminatoire fait échouer l'année scolaire, dans le cas où la moyenne de toutes les matières à l'intérieur de ce domaine est inférieure au seuil de réussite.



# Matière

Une matière représente une matière, ou branche, enseignée à l'école.

Une matière a un nom et est reliée à un domaine.

Une matière peut être un module. La matière sera dans ce cas reliée à un module, et au domaine "Informatique".



# Liste des domaines et matières

<details>
<summary>Domaines</summary>

- Compétences de base élargies
- Culture générale
- Informatique
- Maturité profesionnelle technique
- Travail pratique individuel

</details>

<details>
<summary>Matières</summary>

- Allemand
- Anglais
- Anglais technique
- ECG
- Économie et droit
- Français
- Histoire et institutions politiques
- Mathématiques
- Travail pratique individuel

</details>

<details>
<summary> Vue en arborescence </summary>

- **Compétences de base élargies**
    - Mathématiques
    - Anglais technique

- **Culture générale**
    - ECG
    - Travail personnel d'appronfondissement (TPA)
    - Examen final

- **Informatique** (Comporte les modules, pas de matières)

- **Maturité professionnelle technique**
    - Allemand
    - Anglais
    - Économie et droit
    - Français
    - Histoire et institutions politiques
    - Mathématiques

- **Travail pratique individuel (TPI)**
    - TPI

</details>



# Types d'apprentis

Trois types d'élèves peuvent exister : ceux qui effectuent une formation...

- Avec l’enseignement de la culture générale (avec ECG)
- Avec une dispense de l’enseignement de la culture générale (dispensé ECG)
- En maturité professionnelle intégrée (en MATU)

L'élève avec ECG suit les domaines : culture générale, compétences de base
élargies, informatique et travail pratique individuel.

L'élève dispensé ECG suit les domaines : compétences de base élargies,
informatique et travail pratique individuel.

L'élève en MATU suit les domaines : maturité professionnelle technique,
informatique et travail pratique individuel.



# Moyennes

Les moyennes des domaines sont calculées à partir des notes de chaque matière à l'intérieur. Chaque matière peut avoir un poids sur la moyenne du domaine.

Afin de former une note de CFC finale, la moyenne de chaque domaine est pondérée. La moyenne de ces moyennes donne la note de CFC.

En développement, pour un élève sans MATU, cela donne le tableau suivant.

Matière                      | Pondération (en %)
-----------------------------|-------------------
Compétences de base élargies | 10
Culture générale             | 20
Informatique*                | 30
Travail pratique individuel  | 40

_*L'informatique est divisée en cours professionnels et cours inter-entreprises, valant respectivement 80% et 20% de la moyenne de la matière._

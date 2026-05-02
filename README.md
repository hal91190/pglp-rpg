# Personnage de JdR
Le but de cet exercice est d'implémenter une bibliothèque de classes métier pour la gestion de personnages et d'équipes de jeu de rôle (JdR).

NOTE: Les règles détaillées peuvent être trouvées sur le web en [français](https://www.aidedd.org/regles/) et en [anglais](https://dnd.wizards.com/articles/features/basicrules).

## Personnage
Un personnage possède un nom ainsi que 6 [*caractéristiques*](https://www.aidedd.org/regles/caracteristiques/): _Force_, _Dextérité_, _Constitution_, _Intelligence_, _Sagesse_ et _Charisme_.

Chaque caractéristique est associée à une [*valeur de caractéristique*](https://www.aidedd.org/regles/caracteristiques/#modificateur) comprise entre 2 et 20.
Pour chaque *valeur de caractéristique*, un [*modificateur de caractéristique*](https://www.aidedd.org/regles/caracteristiques/#modificateur) est généré et est égal à _-4_ pour une valeur de _2 ou 3_, _-3_ pour une valeur de _4 ou 5_, …, _0_ pour une valeur de _10 ou 11_, …, _+5_ pour une valeur de _20_.

De plus, un personnage possède un certain nombre de *compétences* (_Acrobaties_, _Arcanes_, …) qui peuvent être différentes d'un personnage à l'autre et qui peuvent changer au cours du temps.
L'ensemble de toutes les compétences possibles est défini dans les règles du jeu.
Chaque compétence est associée à une caractéristique (_Acrobaties_ à _Dextérité_, _Arcanes_ à _Intelligence_, …).
Lorsqu'un personnage maîtrise une compétence, il peut ajouter son [*bonus de maîtrise*](https://www.aidedd.org/regles/caracteristiques/#maitrise) aux tests avec cette compétence.

### Initialisation des caractéristiques
Par défaut, le personnage doit avoir des valeurs de caractéristiques générées aléatoirement de la façon suivante.

Chaque caractéristique est générée en lançant 4 dés à 6 faces dont on conservera la somme des 3 plus élevées.
Par exemple, pour un tirage de _2, 3, 4, 5_, on obtiendra la valeur _12 = 5 + 4 + 3_.
Comme cette méthode peut générer des personnages très déséquilibrés, le processus devra être répété tant que la somme des valeurs de caractéristique n'est pas comprise entre 60 et 80.

Une alternative consistera à attribuer les valeurs _15, 14, 13, 12, 10, 8_ aux caractéristiques.

Dans les deux cas, un ordre de préférence des caractéristiques doit être défini pour le joueur, de sorte que les valeurs générées soient attribuées aux caractéristiques selon cet ordre.

Il doit aussi être possible d'attribuer une valeur spécifique à une caractéristique.

### Autres initialisations
On doit permettre de fixer le bonus de maîtrise du personnage (+2 par défaut).

## Équipe de personnages
On veut pouvoir structurer les personnages en équipes qui peuvent elles-même faire partie d'autres équipes (hiérarchie).
Une structure d’équipe ne doit pas contenir de cycles.

## Fonctionnalités
Pour un personnage, on veut pouvoir:
- récupérer, pour chaque caractéristique, sa valeur ainsi que son modificateur.
- effectuer un [*jet de caractéristique*](https://www.aidedd.org/regles/caracteristiques/#jets-de-carac).
À partir d'une caractéristique et d'un degré de difficulté, l'opération consiste à lancer 1 dé à 20 faces et à y ajouter le *modificateur de caractéristique*.
Si le résultat est supérieur ou égal au degré de difficulté, le test est réussi.
Si le résultat est inférieur au degré de difficulté, le test échoue.
- récupérer le bonus pour une compétence.
Ce bonus est égal à la somme du modificateur de caractéristique associé à la compétence et du bonus de maîtrise si la compétence est définie pour ce personnage.
Si le personnage ne maîtrise pas la compétence, le bonus de compétence est simplement égal au modificateur de caractéristique associé à la compétence.
- effectuer un *jet de compétence*.
À partir d'une compétence et d'un degré de difficulté, l'opération consiste à lancer 1 dé à 20 faces et à y ajouter la valeur du bonus de la compétence.
Si le résultat est supérieur ou égal au degré de difficulté, le test est réussi.
Si le résultat est inférieur au degré de difficulté, le test échoue.
- générer un fichier XML contenant les informations du personnage.
Ce fichier devra pouvoir être importé dans le [*Character Builder*](https://www.aidedd.org/dnd-builder/).

Pour une équipe, on veut pouvoir:
- récupérer la liste de tous les personnages qui font partie de l'équipe, y compris ceux qui font partie d'équipes imbriquées.
- effectuer un jet de compétence ou de caractéristique pour l'équipe.
Deux modes sont alors possibles: le mode *tous* et le mode *au moins un*.
Chacun des personnages de l'équipe effectue le jet, et on considère que le jet est réussi si, respectivement, *tous* ou *au moins un* des personnages réussit son jet.

## Marche à suivre
### Contraintes
* Produire des conceptions robustes, maintenables et extensibles
* Respecter les principes KISS, DRY, YAGNI, *Tell, Don’t Ask*/Loi de Demeter
* Respecter les principes SOLID
* Justifier toutes les décisions de conception en discutant les alternatives
* Éviter la sur-ingénierie
* Les invariants métier doivent être garantis par le modèle et non uniquement vérifiés lors de l’utilisation
* Utiliser l'anglais pour le code et les termes techniques, mais le français pour les explications et les commentaires

### Questions
Vous justifierez vos réponses en vous appuyant sur les principes de conception.
Les réponses devront être illustrées par des éléments concrets (diagramme, pseudo-code ou structure de classes).

Pour chacune des questions, après y avoir réfléchi et répondu, vous pourrez interroger une IA générative et comparer votre solution avec celle de l’IA en analysant les différences majeures, les points où l’IA est meilleure, les points où votre solution est meilleure, ainsi que les erreurs ou approximations de l’IA.
Pour les interactions avec l'IA, prenez garde au contexte et au prompt:
posez des questions précises, en fournissant un contexte suffisant (les contraintes ci-dessus par exemple) et en demandant des justifications détaillées.

1. Analyse du domaine
    1. Quelles sont les principaux concepts de l'énoncé?
        > Répondre ici
    2. Pour chaque concept majeur, quelles sont les responsabilités associées?
        > Répondre ici
    3. Quelles relations existent entre les différents concepts?
        > Répondre ici
2. Quelles abstractions (classe abstraite, Design Patterns, …) pourraient être utilisées pour modéliser les concepts et les relations identifiés?
Vous limiterez votre réponse à un nombre restreint d’abstractions pertinentes.
Pour chacune: pourquoi est-elle nécessaire? quelle alternative plus simple avez-vous envisagée? pourquoi ne pas l’avoir retenue?
    > Répondre ici
3. Critiquez votre proposition en termes de robustesse, maintenabilité et extensibilité.
Analysez votre proposition selon: respect des principes SOLID, points de rigidité potentiels, risques de sur-ingénierie, facilité d’évolution.
Identifiez au moins un point où votre conception pourrait poser problème dans un cas d’usage réaliste.
    > Répondre ici
4. Proposez une ébauche d'implémentation en Java en utilisant au mieux les structures du langage.
Vous développerez un ensemble de tests unitaires pour valider votre implémentation.
5. On souhaite pouvoir ajouter de nouvelles compétences.
Illustrez concrètement comment une nouvelle compétence serait ajoutée dans votre modèle tout en respectant OCP?
Sinon, quelle choix de conception pourrait-on envisager?
    > Répondre ici
 6. Les concepts de dé/*pool* de dés méritent-t-ils leurs propres abstractions?
 Discutez les avantages et inconvénients d’une telle approche en vous appuyant sur les principes de conception (SOLID, KISS, …).
 Quelle proposition feriez-vous pour découpler les mécanismes de génération de valeurs aléatoires du reste du modèle?
    > Répondre ici

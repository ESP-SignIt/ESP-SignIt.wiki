Un GitHub Project est un outil puissant pour organiser et suivre les tâches, les fonctionnalités et les correctifs dans un projet GitHub. Il offre une interface visuelle pour gérer les flux de travail, suivre les progrès et collaborer efficacement.

### Colonnes

Nous organisons le projet en utilisant des colonnes qui représentent les étapes du processus de développement. Voici une organisation typique des colonnes:

    Refinement : Cette colonne est utilisée pour les tâches qui nécessitent plus de détails ou de clarifications avant d'être planifiées ou travaillées. Les tâches peuvent être ajoutées ici lorsqu'elles sont encore vagues ou nécessitent une discussion supplémentaire.

    Backlog : La colonne Backlog est utilisée pour stocker toutes les tâches planifiées mais non encore attribuées pour le développement. Ces tâches sont prêtes à être travaillées mais n'ont pas encore été affectées à un membre de l'équipe.

    Ready : Les tâches qui sont prêtes à être travaillées sont déplacées dans cette colonne. Cela signifie que les détails sont clairs, et elles sont attribuées à un membre de l'équipe pour le développement.

    In Progress : Les tâches qui sont actuellement en cours de développement sont déplacées dans cette colonne. Cela indique que le travail est en cours et qu'un membre de l'équipe est activement engagé dessus.

    In Review : Après avoir terminé le développement, les tâches sont déplacées dans cette colonne pour être révisées par d'autres membres de l'équipe. Cela inclut souvent la revue de code, les tests et les validations.

    Done : Une fois qu'une tâche a été entièrement complétée et validée, elle est déplacée dans cette colonne pour indiquer qu'elle est terminée.

### Cartes

À l'intérieur de chaque colonne, nous utilisons des cartes pour représenter les tâches individuelles. Chaque carte représente une issue GitHub ou une pull request.

### Tâches

Pour les tâches qui n'ont pas encore été traitées, créer des cartes qui représentent les issues GitHub correspondantes. Possibilité également d'ajouter des descriptions et des labels pour plus de clarté.

### Pull Requests

Pour les pull requests en cours, créer des cartes qui représentent lesissues . Ces cartes doivent être déplacées dans les différentes colonnes en fonction de leur état .

### Flux de Travail

Utilisation de GitHub Project pour suivre le flux de travail des tâches :

    Ajouter des Tâches : Créez des nouvelles cartes dans la colonne "À Faire" pour chaque nouvelle tâche ou fonctionnalité.
    Attribuer des Tâches : Les membres de l'équipe peuvent se voir attribuer des tâches en déplaçant les cartes dans la colonne "En Cours".
    Revues de Code : Déplacez les cartes dans la colonne "En Attente de Relecture" lorsqu'une pull request est ouverte et en attente de revue.
    Tests : Déplacez les cartes dans la colonne "En Test" lorsqu'une pull request est prête à être testée.
    Fusionner les Pull Requests : Lorsqu'une pull request est approuvée et testée avec succès, fusionnez-la et déplacez la carte dans la colonne "Terminé".

## Norme de commit

La spécification Conventional Commits est une convention légère appliquée aux messages de commit. Elle propose un ensemble simple de règles permettant de créer un historique de commits explicite, ce qui facilite l'écriture d'outils automatisés basés sur cet historique. Cette convention s'aligne avec [SemVer](http://semver.org/) en décrivant les fonctionnalités, corrections et changements majeurs consignés dans les messages de commit.

La structure d’un message de commit doit être la suivante :

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Les mots clés ”DOIT” (“MUST”), “NE DOIT PAS” (“MUST NOT”), “REQUIS”
(“REQUIRED”), “NE DOIT” (“SHALL”), “NE DOIT PAS” (“SHALL NOT”), “NE DEVRAIT”
(“SHOULD”), “NE DEVRAIT PAS” (“SHOULD NOT”), “RECOMMANDÉ” (“RECOMMENDED”),
“PEUT” (“MAY”), et “FACULTATIF” (“OPTIONAL”) dans ce document doivent être interprétés
comme décrit dans RFC 2119.

```
1. Les commits DOIT être préfixés par un type, qui consiste en un nom, feature, fix, etc.,
suivi d’un côlon et d’un espace.
2. Le type feature DOIT être utilisé lorsqu’un commit ajoute une nouvelle fonctionnalité à
votre application. ou bibliothèque.
3. Le type fix DOIT être utilisé lorsqu’un commit représente un correctif pour votre
application.
4. Un scope facultative PEUT être fournie après un type. Un scope est une phrase décrivant
une section du code encadrée par des parenthèses, par exemple, fix (analyseur)):
5. Une description DOIT suivre immédiatement le préfixe type/scope. La description est une
brève description des modifications du code, par exemple, fix: bug feature loading screen.
6. Un texte plus long PEUT être fourni après la description courte, fournissant des
informations contextuelles supplémentaires sur les modifications du code. Le texte DOIT
commencer par une ligne vide après la description.
7. Un pied de page PEUT être fourni une ligne vierge après le texte (ou après la description si
le texte manque). Le pied de page DEVRAIT contenir des références de problèmes
supplémentaires concernant les modifications du code (telles que les problèmes qu’il
corrige, par exemple, Fixes #13).
8. Les changements de rupture DOIVENT être indiqués au tout début du pied de page ou de la
section du corps de texte d’un commit. Un changement radical DOIT être dans le texte en
majuscule BREAKING CHANGE, suivi de deux points et d’un espace.
9. Une description DOIT être fournie après le «BREAKING CHANGE:», décrivant la
modification de l’API, par exemple, BREAKING CHANGE: environment variables now take
precedence over config files
10.Le pied de page NE DOIT contenir que «BREAKING CHANGE», des liens externes, des
références de publication et d’autres méta-informations.
11.Des types autres que feature et fix PEUVENT être utilisés dans vos messages de
commit.
12.Tous les commits DOIVENT être rédigé en anglais.
```

source : [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#specification)

liens vers le [onboarding kit](https://github.com/EpitechMscProPromo2025/T-ESP-800-project_esp800-56335-TLS-SignIt/wiki/OnBoarding)

## Norme de branche

La structure de nomination de branche doit être la suivante :

```
<type>/<ref-ticket>
```

Les règles de nomination de branche sont les suivantes :

\<type\>: 
```
1. dev : Une nouvelle feature
2. fix : fix d'un bug
3. recherche : recherche / Veille
4. docs : seulement des changement de documentation
```
\<ref-ticket\>:
```
1. Référence du ticket crée via le Jira
```
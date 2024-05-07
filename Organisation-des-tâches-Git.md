## Organisation des Tâches Git

L'organisation des tâches Git est cruciale pour un développement efficace et collaboratif. Cette documentation décrit une approche standard pour organiser les tâches dans notre dépôt Git, en utilisant des branches et des issues GitHub.

### Branches Git

Nous utilisons les branches Git  pour isoler le travail en cours et pour permettre une gestion plus flexible des fonctionnalités, correctifs et autres tâches de développement.

### Branches Principales

    main: Branche principale du dépôt, toujours prête à être déployée en production. Ne doit pas contenir de code en cours de développement.
    develop : Branche de développement, où les fonctionnalités en cours de développement sont fusionnées. Cette branche peut être considérée comme une version de développement de l'application.

### Branches de Fonctionnalités

Pour chaque nouvelle fonctionnalité ou tâche de développement, une nouvelle branche doit être créée à partir de develop. Ces branches suivent généralement une convention de nommage claire pour identifier la fonctionnalité.

Exemple : feature/nouvelle-fonctionnalite

### Branches de Correctifs

Pour les correctifs de bugs ou autres ajustements, une branche spécifique est créée à partir de develop ou de la branche concernée. Ces branches peuvent suivre une convention de nommage similaire à celle des fonctionnalités.

Exemple : bugfix/correction-bug

### Issues GitHub

GitHub Issues est un outil de suivi des problèmes intégré dans GitHub. Il est utile pour documenter, discuter et suivre les tâches, les bogues et les améliorations du code.

### Création d'Issues

Chaque nouvelle fonctionnalité, correctif de bogue ou amélioration devrait être associé à une issue. Ces issues doivent être claires, concises et fournir des détails sur le problème à résoudre ou la fonctionnalité à implémenter.

### Association des Commits aux Issues

Chaque commit doit être associé à une issue GitHub. Cela facilite la traçabilité du code et permet de comprendre rapidement pourquoi un certain changement a été effectué.

### Utilisation des Labels

GitHub permet l'utilisation de labels pour organiser et filtrer les issues. Des labels peuvent être utilisés pour indiquer la priorité, le type de tâche, le statut, etc.

Exemple :

    bug : pour les problèmes signalés
    enhancement : pour les améliorations
    priority: high : pour les problèmes critiques
    status: in progress : pour les tâches en cours
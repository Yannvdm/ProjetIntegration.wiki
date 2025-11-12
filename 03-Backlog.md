> Vous pouvez choisir l'outil où écrire le backlog (Github project, Wiki, Excel, Asana, …) Nous vous conseillons Github Project ici.
> Il faut pouvoir y accéder directement depuis le wiki via un lien.
> Il faut être capable de parcourir aisément et dans l'ordre de priorité toutes les US du projet.
> Il est intéressant de commencer par découper d'abord en Epic (gros groupe de fonctionnalités liées à un concept)
> 
> A. Liste et description des différents types d'utilisateurs
> B. Liste des Epic imaginés
> C. Liste ordonnée par ordre de priorité de toutes les User stories imaginées
> 
> Au fur et à mesure, description suffisante des User Stories les plus prioritaire, avec une attention toute particulière pour les US personnelles. 
> Pour rappel :
> *** Bon découpage, triées, avec code unique approprié pour une US
> *** Titre clair et complet
> *** Epic auquel elle appartient
> *** Estimation de la valeur de la US pour le client
> *** Description claire et complète avec maquettes
> *** Liste des critères d'acceptation (definition of done) idéalement sous forme de scénarios
> Avant (voire pendant) le sprint planning meeting :
> *** Liste et analyse technique de ce qui est nécessaire à savoir pour bien réaliser la US comme attendu
> *** Décomposition de la US en sous-tâches techniques
> Pendant le sprint planning meeting :
> *** Estimation de la complexité de la US (en points, voire en heures)

L'outil dont nous nous servirons pour la gestion du backlog est GitHub Project, comme suggéré. Notre instance est disponible à l'adresse suivante : [ProjetIntegration · GitHub](https://github.com/users/Yannvdm/projects/1)

# A. Liste et description des différents types d'utilisateurs

**Membre de l'équipe participante**

Le type d'utilisateur principal du robot sera finalement nous-même car ce sera à deux de nos membres d'assurer le fonctionnement du robot lorsqu'il participera à un match.

Pour rappel, l'une des conditions principales de participation à ce concours est l'autonomie du robot. Tout ce que l'un de nos membres pourra faire de la machine et la démarrer en tirant un cordon de dámarrage. Une fois le robot actionné, il ne sera possible pour nos membres que d'appuyer sur le bouton d'arrêt d'urgence du robot pour désactiver ses systèmes.

Une autre chose que l'on doit être en mesure de faire relativement facilement est changer la source d'énergie du robot. Effectivement, le concours impose que ce robot soit en mesure d'avoir suffisammement d'autonomie que pour enchaîner trois matchs d'affilé, et ses organisateurs nous ont donc vivement recommandé de prévoir une seconde source d'énergie en cas de besoin.

**Jury d'homologation**

**Arbitre du match**

Lors d'un match, il est imposé que l'arbitre puisse facilement actionner le bouton d'arrêt d'urgence de l'appareil pour mettre fin à sa participation en cas de problème.

**Membre du jury**

# B. Liste des EPICs

- Epic 1 : Hardware et capteurs → Va regrouper toutes les fonctionnalités relatives au design (esthétique ou fonctionnel) du robot ;

- Epic 2 : Perception & Analyse  → Toutes les fonctionnalités qui permettent au robot de visualiser et percevoir son environnement ;

- Epic 3 : Comportement du Robot → Pour toutes les fonctionnalités relatives à l'algorithmie du robot, soit son intelligence, sa prise de décision et d'action ;

- Epic 4 : Communication & Interface → Concernera toute fonctionnalité qui interviendra dans la communication entre le robot et tout potentiel contrôleur externe à celui-ci (ex. Un ordinateur externe qui fait le traitement d'images pour le robot) ;

- Epic 5 : Déploiement & Hébergement → Relatif à tout ce qui permettra d'accéder à l'information diffusée par le robot, pour éventuellement visualiser son comportement.

- Epic 6 : Une simulation permettant de sélectionner différents paramètres afin d’aider à choisir la stratégie la plus adaptée pour le robot.

# C. Priorisation des User Stories

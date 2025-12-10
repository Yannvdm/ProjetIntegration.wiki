> A. Description textuelle complète permettant de BIEN comprendre l'objectif du projet
> A (suite). Maquettes ou schémas en support
> B. Objectif / valeur ajoutée du projet pour le client et par rapport au solutions existantes
> C. Liste des contraintes (techniques, financières, technologiques, utilisateurs, …)
 
# A. Objectif et description du projet

Notre projet consiste à concevoir un robot mobile autonome qui tend à participer à la compétition de robotique européenne. L’objectif du concours est de créer un robot capable de récupérer de petits objets (symbolisant des noisettes) disposés sur un plateau, puis de les déposer dans une zone cible. Ce scénario s’inspire du comportement d’un écureuil qui collecte ses noisettes pour les stocker avant l’hiver.

Le robot que nous développons repose sur une architecture à quatre roues motrices, garantissant stabilité et mobilité sur le plateau. Il utilise deux unités principales : un Raspberry Pi Pico W pour la gestion des capteurs et des actionneurs en temps réel, et un Raspberry Pi 3 pour le traitement plus complexe des données, notamment l’analyse d’image.

L’environnement de la compétition impose un terrain réglementé selon les dimensions fixées par Robotix Europe, que notre robot respectera scrupuleusement. Le système sera entièrement autonome, sans intervention humaine pendant la phase de compétition.

Pour assurer cette autonomie, le robot sera équipé :
- d’une caméra pour détecter et identifier les caisses colorées représentant les noisettes ;
- d’un capteur à ultrasons pour mesurer les distances et éviter les obstacles ;
- d’une série de capteurs infrarouge afin d’assurer un suivi de ligne sur le terrain et faciliter la navigation.

Bien que la stratégie finale ne soit pas encore fixée, notre objectif est de concevoir un robot polyvalent, capable de s’adapter à différents scénarios d’épreuve et de démontrer une autonomie complète dans la détection, la collecte et la dépose d’objets.

# B. Objectif / valeur ajoutée du projet

Même si ce robot n’a pas de vocation commerciale, sa valeur ajoutée réside avant tout dans sa **dimension pédagogique et technique**.  
Ce projet constitue une occasion concrète d’appliquer et de combiner plusieurs domaines d’ingénierie : **robotique embarquée**, **traitement de signaux** (notamment à partir d’une caméra et de capteurs), **programmation**, ainsi que **gestion de projet**.  

Il permet à l’équipe de se confronter à des problématiques réelles de robotique autonome : intégration matérielle et logicielle, acquisition et traitement de données, communication entre microcontrôleurs, et gestion des contraintes de performance et de fiabilité.  

Le projet représente également un **défi technique et personnel**, car il s’agit de la première réalisation de robot autonome pour l’équipe. Cette expérience favorise l’apprentissage par la pratique, le travail collaboratif entre les pôles **électronique** et **développement**, et développe des compétences transférables à d’autres domaines où la robotique et la vision artificielle sont déjà utilisées (logistique, robotique éducative, automatisation, etc.).


# C. Liste des contraintes techniques, financières et organisationnelles

Le projet est soumis à plusieurs contraintes issues à la fois du **règlement du concours Robotix Europe**, des **choix techniques**, et du **cadre académique** dans lequel il est réalisé.

### Contraintes techniques
- Le robot doit respecter les **dimensions et caractéristiques physiques** imposées par le règlement officiel du concours (taille, poids, zone de déplacement, etc.).
- L’alimentation du système se fait exclusivement par **batterie**, et la **tension interne** ne peut pas dépasser **48 V** en courant continu ou alternatif (en crête).
- Le robot doit fonctionner de manière **entièrement autonome** durant l’épreuve : **aucun contrôle à distance** n’est autorisé.  
  Cependant, une **interface web** a été ajoutée à des fins pédagogiques, permettant d’afficher certaines informations de diagnostic (état, capteurs, etc.).
- Les composants utilisés sont en grande partie **libres**, bien que certaines contraintes matérielles puissent être imposées par le règlement du concours.
- Le robot repose sur deux unités principales : un **Raspberry Pi Pico W** et un **Raspberry Pi 3**, ce qui impose des **limitations en termes de puissance de calcul** et de **mémoire disponible**.
- Le développement logiciel se fait majoritairement en **MicroPython**, ce qui nécessite une optimisation du code pour garantir la réactivité du système.

### Contraintes financières
- Le budget du projet doit être **le plus réduit possible**.  
  L’équipe privilégie donc la **récupération et la réutilisation de matériel existant**, notamment une base roulante (châssis, moteurs et roues) fournie par un enseignant.
- Les achats supplémentaires sont limités aux composants indispensables (capteurs, cartes électroniques ou pièces mécaniques spécifiques).

### Contraintes organisationnelles
- Le projet est réalisé dans le cadre du cours **Projet d’intégration**, avec une **échéance académique** avant la date du concours officiel (avril).  
- Le travail est mené en **équipe**, mais les membres ne peuvent pas toujours travailler simultanément sur le robot, ce qui impose une **planification rigoureuse** et une **coordination des tâches** entre les pôles **électronique** et **développement**.


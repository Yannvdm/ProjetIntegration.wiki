> Quelles automatisations avez-vous mis en place ? Au niveau déploiement, test, etc… ?
> Quels outils utiles avez-vous utilisés pour gérer votre projet ? Comment ?
> (En lien avec le cours de gestion de projet.)

---

# 12. DevOps CI/CD & Outils

Cette section détaille les outils de gestion utilisés pour orchestrer le projet ainsi que les pipelines d'automatisation mis en place pour assurer la qualité du code.

## 🛠 Outils de Gestion de Projet

Pour organiser le travail de l'équipe et suivre la méthodologie Agile, nous avons utilisé les outils suivants :

* **GitHub Projects (Tableau de bord central) :**
* **Usage :** Nous l'avons utilisé comme outil principal pour centraliser toutes les tâches et les User Stories.
* **Méthode :** Cela nous a permis d'avoir une vue d'ensemble sur l'avancement (Kanban) et de lier directement les tickets aux contributions de code.


* **Système de Priorisation :**
* **Usage :** Classification des tâches pour gérer les urgences.
* **Méthode :** Nous avons adopté un code de priorité allant de **P0 (Urgent)** à **P3**, ce qui nous a aidés à décider quelles fonctionnalités développer en premier lors de la planification.


* **Discord :**
* **Usage :** Outil de communication synchrone pour l'équipe.
* **Méthode :** Utilisé pour les échanges quotidiens (stand-ups virtuels), le partage d'idées informel et la planification rapide en cas de blocage.


* **Réunions Hebdomadaires :**
* Nous avons imposé un minimum d'une réunion par semaine pour faire le point sur l'avancement, identifier les blocages et redéfinir les objectifs.



## 🚀 Automatisations et CI/CD (DevOps)

Nous avons mis en place une rigueur au niveau de la gestion du code via Git pour automatiser la validation et garantir la stabilité.

### 1. Stratégie de Gestion du Code (Git Flow simplifié)

* **Branches de Fonctionnalité :** Nous avons automatisé notre flux de travail en isolant chaque nouvelle fonctionnalité. Une branche est créée spécifiquement pour chaque nouvelle feature, ce qui permet le **travail parallèle** sans perturber la branche principale.

### 2. Tests et Validation (CI - Intégration Continue)

* **Barrière à la fusion (Merge Gate) :** Une automatisation procédurale a été mise en place : la fusion vers la branche `main` ne peut se faire **uniquement après la réussite des tests**. Cela empêche le déploiement de code cassé sur l'environnement principal.

### 3. Qualité et Stabilité du Code

* **SonarQube :**
* **Usage :** Outil d'analyse statique du code.
* **Automatisation :** SonarQube est utilisé pour assurer un environnement sain. Il nous aide à minimiser les conflits et à détecter les problèmes de stabilité ("Code Smells", bugs potentiels) avant qu'ils ne deviennent critiques.



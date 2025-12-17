> Réflexions, analyses et actions dans le cadre du cours de Mme Hecquet.


Rapport d'Analyse RSE : Robot Autonome de Tri et de Logistique
Projet : Robot Mobile Autonome (Raspberry Pi + Pico W + IA) Objet : Analyse des impacts Environnementaux, Sociaux et Économiques.

1. Introduction
Ce projet consiste en la conception d'un robot autonome capable de naviguer, de détecter des obstacles et d'identifier via l'intelligence artificielle différents types de charges (caisses de couleurs, nids). Au-delà de l'aspect technique, ce prototype s'inscrit dans une démarche RSE visant à démontrer comment la robotique peut servir des objectifs durables.

2. Dimension Environnementale (Planet)
Comment le robot contribue à la préservation de l'environnement.

A. Automatisation du Tri des Déchets (Gestion des flux)
Le cœur de l'intelligence du robot repose sur un modèle Teachable Machine capable de distinguer des objets (Caisse Jaune/Bleue vs Caisse Noire).

Application RSE : Cette fonctionnalité simule une chaîne de tri sélectif automatisée. En distinguant les couleurs (ex: Jaune = Recyclable, Noire = Déchet ultime), le robot réduit les erreurs de tri humaines et optimise la valorisation des déchets.

Impact : Amélioration du taux de recyclage et réduction de l'empreinte carbone liée au traitement des déchets mal triés.

B. Efficacité Énergétique (Green IT)
L'architecture matérielle et logicielle a été pensée pour la sobriété :

Architecture Hybride : Utilisation d'un microcontrôleur basse consommation (Raspberry Pi Pico W) pour la motricité, ne sollicitant le processeur plus puissant (Raspberry Pi 3) que pour l'analyse d'image.

Optimisation du Code : Le code implémente des fonctions de mise en veille (time.sleep) et d'arrêt des moteurs (stop_moteurs) dès que le robot est inactif ou en pause (ex: détection du "Nid"), évitant le gaspillage d'énergie.

3. Dimension Sociale et Sociétale (People)
Comment le robot améliore les conditions de vie et de travail.

A. Réduction de la Pénibilité au Travail
Dans un scénario industriel, ce robot est conçu pour le transport de charges (les "caisses").

Sécurité et Santé : Il prend en charge les tâches répétitives et le port de charges lourdes, réduisant ainsi les risques de TMS (Troubles Musculo-Squelettiques) pour les opérateurs humains.

Sécurité Active : Grâce à ses capteurs ultrasons et son code de gestion d'urgence (dist < 20), le robot s'arrête et recule face à un obstacle, garantissant la sécurité des personnes évoluant autour de lui.

B. Éducation et Accessibilité Technologique
Le projet utilise des technologies Open Source et abordables (Python, MQTT, Raspberry Pi).

Formation : Ce robot sert d'outil pédagogique pour former aux métiers de demain (IA, Robotique, IoT), favorisant l'inclusion numérique.

Transparence : L'interface Web de log permet de visualiser en temps réel les décisions du robot, rendant l'IA "explicable" et non "boîte noire", un enjeu éthique majeur de l'IA moderne.

4. Dimension Économique et Technique (Prosperity)
Comment le robot assure une viabilité économique et technique durable.

A. Conception Modulaire et Réparabilité
Contrairement aux robots industriels monolithiques, ce prototype est modulaire :

Lutte contre l'obsolescence : Si le module de vision (Raspberry Pi) tombe en panne, le module moteur (Pico) fonctionne toujours. Chaque pièce (moteurs, drivers, capteurs) est standard et remplaçable individuellement à faible coût.

Durabilité : Cette approche favorise la maintenance plutôt que le remplacement complet du robot.
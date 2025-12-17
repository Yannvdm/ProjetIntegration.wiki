> Indique quelle est la "US perso" (celle réalisée entièrement seul)  de chaque étudiant, avec un lien vers le backlog.
> Liens vers Teams des Vidéos personnelles de présentation des US perso (à remettre à mi-projet, peut être enregistrée simplement avec Teams), avec :
> 
> - 1) une démo de la US qui fonctionne dans le projet
> 
> - 2) la US bien décrite dans le backlog
> 
> - 3. les tâches de la US dans le gestionnaire de tâches
> 
> - 4. les commits liés à la US dans le gestionnaire de code
> 
> - 5. Une explication technique détaillée du fonctionnement de la US 
>      (selon les cas : schémas techniques, fonctionnement et code frontend et backend, api utilisée, utilisation base de données, logique réseau, configuration, etc…)
> 
> - 6. ce qui a été mis en place pour tester

| Étudiant          | US personnelle          | Lien vers l'US                                                                                                         |
| ----------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| DEVIS Xavier      | Suivi des lignes        | https://github.com/users/Yannvdm/projects/1/views/1?pane=issue&itemId=131767305&issue=Yannvdm%7CProjetIntegration%7C6  |
| HENRARD Quentin   |      Préhension d'objet                   |        /                                                                                                                |
| ROBERT Charles    | Communication pico      | https://github.com/Yannvdm/ProjetIntegration/issues/26  |
| VANDERMEULEN Yann | Algorithme de détection | https://github.com/users/Yannvdm/projects/1/views/1?pane=issue&itemId=131770002&issue=Yannvdm%7CProjetIntegration%7C12 |
| WILLEMS Julien    |                         | https://github.com/users/Yannvdm/projects/1/views/1?filterQuery=bouton&pane=issue&itemId=129894798&issue=Yannvdm%7CProjetIntegration%7C1 et https://github.com/users/Yannvdm/projects/1/views/1?filterQuery=son&pane=issue&itemId=138815249                                                                                                                      |
# US Reconnaissance Visuelle - Yann Vandermeulen

[Lien Vidéo Demo Pratique](https://youtu.be/gK6w9xENYS4?si=wsQN5wyTRqwLE6Eg)

[Lien Vidéo Demo 2 Backlog, Tests, ... ](https://youtu.be/AscOZy4k_c8)


## Explication
Le robot doit être capable de pouvoir différencier des boites de différentes couleurs, les reconnaitre avec un taux élevé de fiabilité et de pouvoir prendre des décisions par la suite.

## Matériel utilisé :
* Raspberry pi 3 b V2 : Utilisé pour exécuter le modèle de reconnaissance d'image et pour envoyer les requêtes MQTT au pico w
* Pi Pico W : Utilisé pour recevoir les instructions du Raspberry Pi et les appliquer
* Caméra USB 1080p : Utilisée pour la vision du robot, connectée au Raspberry Pi 3

## Analyse du Système de Reconnaissance Visuelle (Frontend & Backend)

Le système se compose de deux parties clés communiquant via MQTT

---

### 1. Frontend : Le Module de Vision (`detect_caisse.py`)

L'intelligence embarquée, exécutée sur le **Raspberry Pi**, responsable de la détection et de la réaction en temps réel.

#### Fonctionnement

* **Acquisition et Prétraitement** :
    * Le script utilise **OpenCV** pour lire les images de la caméra.
    * L'image est crucialement **convertie de BGR à RGB** (pour corriger les couleurs), **redimensionnée** à 224x224, puis **normalisée** (mise à l'échelle de -1 à 1) pour être correctement interprétée par le modèle.
* **Inférence (Détection)** :
    * L'image préparée est analysée par le modèle **TensorFlow Lite** (`.tflite`).
    * Le modèle retourne un score de **probabilité** élevé pour la classe détectée (ex: "Caisse noire").
* **Action et Communication** :
    * Si la confiance est suffisante, le script déclenche des actions robotiques spécifiques (ex: envoi de "stop" sur `robot/command`).
    * Le label de détection est **publié** sur le topic MQTT `robot/vision` pour notifier le reste du système.

---

### 2. Backend : Le Serveur de Supervision (`server.py`)

Ce module, basé sur le framework **Flask**, sert d'interface de contrôle et de tableau de bord, centralisant l'information.

#### Fonctionnement

* **Écoute MQTT** :
    * Le serveur exécute un client MQTT qui est **abonné** aux topics `robot/vision` et `robot/status`.
    * Lorsqu'un message de détection est reçu, il met à jour la variable d'état interne (`vision_label`).
* **API Web (Flask)** :
    * Il maintient un **état partagé** et sécurisé de toutes les variables du robot (distance, état du moteur, `vision_label`).
    * L'endpoint `/status` est la principale voie de communication : il est interrogé par l'interface web pour **récupérer** l'état complet au format **JSON**.
* **Contrôle à Distance** :
    * Les endpoints `/start` et `/stop` servent de passerelle : lorsqu'un utilisateur y accède (via l'interface web), le serveur **publie** immédiatement la commande correspondante sur le topic MQTT `robot/command`, permettant ainsi le contrôle externe du robot.



# us Charles - Simulation 

https://ephec.sharepoint.com/:v:/r/sites/2025T3042Projetdintgration2-G01-RobotCompagnie/Documents%20partages/G01-RobotCompagnie/Vid%C3%A9os-US-perso/[Charles_ROBERT_US_PERSO_2(AMELIORER).mp4](https://ephec.sharepoint.com/:v:/r/sites/2025T3042Projetdintgration2-G01-RobotCompagnie/Documents%20partages/G01-RobotCompagnie/Vid%C3%A9os-US-perso/Charles_ROBERT_US_PERSO_2(AMELIORER).mp4?csf=1&web=1&e=QAyzgP)?csf=1&web=1&e=QAyzgP




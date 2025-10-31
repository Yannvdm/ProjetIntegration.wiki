> Expliquer clairement quels sont les aspects "intégration" dans votre projet et quelles sont les compétences de la formation impliquées.

Pour pouvoir mener à bien notre projet, nous devons faire appel à plusieurs compétences vues au cours durant ces dernières années. Notre robot devant tendre à la participation du concours "Eurobot" doit pouvoir réaliser multiples taches qui font toutes appel à plusieurs branche de l'informatique. Le robot doit être capable d'interagir avec son environnement, de pouvoir reconnaitre certains motifs ou objets, communiquer avec plusieurs éléments électroniques et faire des décisions autonomes en temps réel.

**Liste des différentes intégrations pour les compétences de notre robot** :

### Électronique
 
Notre robot étant doté de capteurs infra-rouge et à ultrasons, de moteurs électriques, d'une batterie, d'un pont en H, d'un pont diviseur de tension, d'une caméra embarquée et d'un câblage assez conséquent, l'électronique est une partie intégrante de notre projet. Nous jonglons entre nouveautés d'apprentissage pour ce qui touche aux batteries et au pont en H et entre acquis des années précédentes comme par exemple l'application du pont diviseur de tension vu en théorie, la lecture et compréhension des datasheets pour les nouveaux composants, le câblage et l'utilisation du pi pico W.

### Réseaux/Admin

Nous avons trois appareils principaux qui communiquent ensemble pour ce projet : 
- **PC** pour afficher les logs et autres informations sur l'état du robot
- **Rasperry Pi 3** qui est considéré comme le "cerveau" du robot. Tournant sous **linux**, celui-ci gère la reconnaissance visuelle et les prises de décision du Robot
- **Rasperry pi pico W 2022** qui est responsable de la partie "action" du robot, celui qui va exécuter des **actions** selon la prise de décision du Rasperry pi 3
Pour que ces appareils puissent s'échanger des informations, nous utilisons un hotspot sur le pc pour rallier les deux Rasperry sur un même réseaux et pouvoir s'échanger des requêtes. L'IP du Raspberry a été définie comme ip statique dans ses config files, vu au cours d'admin réseaux.

### Développement

La partie développement est présente un peu partout dans le projet, des fichiers de comportement du serveur Raspberry Pi 3 (server.py) définissent les requêtes envoyées au pico et permet d'envoyer et d'afficher les logs sur le PC via une page web. Le fichier "main.py" qui est rédigé aussi en python définit les comportements du Robot grâce à des fonctions et une boucle principale. La reconnaissance visuelle utilise également un fichier python pour interagir avec opencv et gérer le modèle de reconnaissance d'objets.


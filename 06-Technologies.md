# 6. Technologies

## Architecture générale

Ce projet repose sur une architecture à deux couches principales.

La première couche embarquée comprend un microcontrôleur Raspberry Pi Pico W chargé du contrôle des moteurs, de la lecture des capteurs (ultrason et infrarouge) et de la communication.  
La deuxième couche, constituée d’un Raspberry Pi 3B, héberge un serveur Flask qui permet d’afficher les informations du robot et de le piloter via une page web dynamique.  

Les deux systèmes communiquent via le protocole MQTT sur un réseau Wi-Fi local partagé (hotspot mobile).  
Le système d’alimentation est séparé : la batterie LiPo 5S alimente les moteurs via un pont en H, tandis qu’une powerbank USB alimente les deux Raspberry.

---

## Microcontrôleur embarqué – Raspberry Pi Pico W

Le Raspberry Pi Pico W gère les deux groupes de moteurs (gauche et droite) à travers un pont en H L298N, lit les capteurs et communique les données au Raspberry Pi 3B via MQTT. Il est programmé en MicroPython.

Avantages :  
- Connectivité Wi-Fi intégrée, adaptée au protocole MQTT  
- Consommation faible et encombrement réduit  
- Programmation simple en MicroPython  


Alternatives envisageables

| Technologie | Description | Pourquoi non retenue |
|--------------|--------------|----------------------|
| Arduino | Plateforme simple et stable | Pas de Wi-Fi intégré, mémoire limitée |



---

## Ordinateur embarqué – Raspberry Pi 3B

Le Raspberry Pi 3B héberge le serveur Flask, gère la logique de communication MQTT (via Paho MQTT) et exécute le traitement d’image avec OpenCV. Il assure la partie haut-niveau du système et la supervision.

Avantages :  
- Puissance suffisante pour Flask et OpenCV  
- Compatibilité directe avec Python et MQTT  
- Coût réduit et consommation faible  


Alternatives envisageables

| Technologie | Description | Pourquoi non retenue |
|--------------|--------------|----------------------|
| Raspberry Pi 4+ | Plus performant | coût plus élevés |
| PC portable externe | Très puissant | Non embarquable sur le robot |


---

## Communication – MQTT via Paho MQTT

Le protocole MQTT (Message Queuing Telemetry Transport) gère la communication entre le Pico W et le Raspberry Pi 3B. Les deux appareils se connectent au même hotspot Wi-Fi.  
Le broker MQTT est intégré au code Flask via la bibliothèque Paho MQTT, sans serveur externe.

Avantages :  
- Léger et adapté à l’IoT  
- Architecture publish/subscribe asynchrone  
- Faible latence sur réseau local  
- Facile à implémenter en Python  

Alternatives envisageables

| Technologie | Description | Pourquoi non retenue |
|--------------|--------------|----------------------|
| HTTP REST | Simple à comprendre | Moins réactif pour un robot |
| WebSocket | Communication bidirectionnelle | Mise en œuvre plus complexe |



---

## Contrôle moteur – Pont en H L298N

Un seul pont en H L298N pilote deux groupes de moteurs : ceux de gauche et ceux de droite. Chaque canal du module contrôle un groupe de moteurs. Le Pico W envoie des signaux PWM pour gérer la vitesse et le sens de rotation.

Avantages :  
- Facile à câbler et à intégrer  
- Compatible avec les signaux 3,3 V du Pico W  
- Adapté à la commande de deux moteurs par canal  




---

## Capteurs

| Capteur | Rôle | Technologie | Justification | Alternatives |
|----------|------|-------------|----------------|---------------|
| HC-SR04 (ultrason) | Détection d’obstacles et murs | Mesure de distance par écho | Bon rapport précision/prix, facile à interfacer | LiDAR |
| Infrarouge | Suivi de ligne | Réflexion lumineuse | Simple, efficace pour Robotix | Capteur couleur TCS3200 |
| Caméra USB | Vision et IA | Traitement OpenCV | Compatible avec le Pi 3B, aucun driver requis | Pi Camera |


---

## Interface web – Flask

L’interface web est développée avec Flask, un micro-framework Python. Elle affiche en temps réel l’état du robot (avancer, reculer, tourner, arrêt), la distance mesurée par le capteur ultrason et permet d’envoyer des commandes (démarrage et arrêt).  
Elle est construite en HTML et JavaScript simples, sans frameworks externes.

Avantages :  
- Léger et facile à héberger sur Raspberry Pi  
- Intégration directe avec Python et MQTT  
- Suffisant pour une interface de supervision simple  

Alternatives envisageables

| Technologie | Description | Pourquoi non retenue |
|--------------|--------------|----------------------|
| Node.js + Express | Serveur rapide et flexible | Imposerait un autre langage, c'est plus lourd |
| Streamlit | Interface Python orientée data | Trop limité pour le contrôle robotique |


---

## Vision et IA – OpenCV

Le traitement d’image est assuré par OpenCV sur la caméra USB. Il est utilisé pour l’analyse visuelle, notamment le suivi de ligne et la détection d’objets simples.

Avantages :  
- Compatible avec Raspberry Pi et Python  
- Communauté active et nombreux exemples libres  
- Bonne performance pour du traitement léger en temps réel  

Alternatives envisageables

| Technologie | Description | Pourquoi non retenue |
|--------------|--------------|----------------------|
| TensorFlow Lite | Framework IA optimisé | Trop lourd pour le Pi 3B |





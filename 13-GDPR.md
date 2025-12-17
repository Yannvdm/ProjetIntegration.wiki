> Les réflexions et les mesures mises en place dans le contexte du GDPR. (En lien notamment avec le cours de droit.)


---

# 13. GDPR et Aspects Juridiques

Cette section justifie l'absence de collecte de données personnelles dans le cadre du projet robotique, en analysant spécifiquement les capteurs embarqués.

## Analyse des Capteurs et Données

Conformément au principe de **minimisation des données**, notre robot n'embarque que les capteurs strictement nécessaires à sa navigation autonome. Nous avons analysé l'impact de chaque capteur au regard du RGPD :

### 1. La Caméra (Privacy by Design)

L'utilisation d'une caméra pourrait soulever des questions de droit à l'image, mais nous avons éliminé ce risque par une contrainte physique :

* **Orientation stricte :** La caméra est fixée avec une orientation **exclusivement vers le sol**.
* **Champ de vision limité :** Son champ de vision est restreint à la zone de jeu (le tapis/la piste). Elle ne peut techniquement pas capter de visages, de silhouettes humaines ou de signes distinctifs de personnes aux alentours.
* **Traitement éphémère :** Le flux vidéo est traité en temps réel par le microcontrôleur pour détecter des contrastes (lignes) ou des couleurs. Aucune image n'est sauvegardée ni transmise à un serveur distant.

### 2. Capteurs de Télémétrie (Infrarouges et Ultrasons)

Le robot utilise des capteurs infrarouges (suivi de ligne) et un capteur ultrason (détection d'obstacle/mur).

* **Nature des données :** Ces capteurs ne mesurent que des **grandeurs physiques brutes** (distance en centimètres, réflectivité du sol).
* **Analyse juridique :** Ces données sont purement environnementales. Elles ne permettent, ni directement ni indirectement, d'identifier une personne physique. Elles sortent donc totalement du champ d'application du RGPD.

## Conclusion : "Out of Scope"

Le robot fonctionne en **circuit fermé**. Il n'y a :

1. Pas de stockage de données (hormis les logs techniques temporaires de navigation).
2. Pas d'identification d'utilisateurs.
3. Pas de captation de données biométriques ou visages.

En conséquence, le projet respecte intégralement la législation sur la vie privée, non pas par des procédures complexes de consentement, mais par **l'absence totale de surface d'exposition** aux données personnelles.



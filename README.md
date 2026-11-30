# Sésame

Quel animal est rentré à la maison et lequel est sorti ? Sésame est un prototype Android qui présente cette information sur un seul écran. La démonstration utilise deux animaux fictifs, Rex et Mina, avec les statuts « Entrée » et « Sortie ». Ces données sont définies dans l’application.

## Parcours dans l’application

L’application s’ouvre sur la connexion. Depuis cet écran, on peut aussi créer un compte ou demander un code de réinitialisation par courriel. Après la connexion, l’accueil affiche les animaux dans une liste horizontale. Toucher la fiche d’un animal affiche son nom.

## Lancer le projet

1. Ouvrir le dépôt dans Android Studio et laisser Gradle synchroniser le projet avec le SDK Android 34.
2. Sélectionner un émulateur Android 9 (API 28) ou ultérieur, puis lancer le module `app`.
3. Pour tester les parcours de compte, démarrer une API compatible sur le port 8000 de la machine hôte. L’émulateur la contacte à l’adresse `http://10.0.2.2:8000`. Ce dépôt contient le client Android ; le serveur doit être fourni séparément. Utiliser un compte de test pour les essais locaux.

Le client est écrit en Java, avec des vues XML et Retrofit pour les appels réseau. Pour explorer le projet, commencer par [l’écran d’accueil et ses données de démonstration](app/src/main/java/com/example/sesameapplication/fragment_home.java) ou par [les routes de l’API de compte](app/src/main/java/reseau_api/InterfaceServer.java).

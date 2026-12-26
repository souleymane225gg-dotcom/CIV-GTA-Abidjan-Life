CIV GTA : ABIDJAN LIFE — PROJET ANDROID V14
================================================

Ce dossier est un projet Android Studio prêt à compiler via GitHub Actions.
Il contient le jeu HTML V13 dans les assets de l'application.

CE QUI A ÉTÉ FAIT
-----------------
1. L'HTML du jeu est embarqué dans l'application : il n'est plus hébergé sur ship.page.
2. L'application ouvre le jeu en plein écran paysage dans une WebView Android.
3. JavaScript, stockage local et accélération matérielle sont activés.
4. Les reflets cubiques coûteux sont désactivés pour limiter la charge GPU.
5. La résolution de rendu est plafonnée à 1,25x et l'anisotropie à 2.
6. Le code affiche une erreur plus explicite si WebGL 2 n'est pas disponible.
7. Une action GitHub compile l'APK et le publie dans les artefacts du workflow.

À SAVOIR
--------
- Ce ZIP est le CODE SOURCE du projet Android, pas un APK déjà compilé.
- Le premier lancement du jeu nécessite Internet car Three.js est encore chargé
  depuis le CDN jsDelivr. Une fois Three.js chargé, la scène est construite localement.
- Le téléphone doit prendre en charge WebGL 2 via Android System WebView.
- L'APK ne contourne pas une incompatibilité GPU/WebGL : l'application embarque
  une WebView Android et active l'accélération matérielle.
- La compilation doit être faite sur GitHub Actions ou Android Studio.

COMPILER SANS PC AVEC GITHUB
----------------------------
1. Ouvre https://github.com/ et connecte-toi.
2. Crée un nouveau dépôt (repository), par exemple civ-gta-abidjan-life.
3. Décompresse ce ZIP. Envoie le CONTENU du dossier dans le dépôt GitHub
   (les dossiers app, .github, et les fichiers build.gradle, settings.gradle,
   gradle.properties doivent être à la racine du dépôt).
4. Ouvre l'onglet Actions.
5. Choisis "Construire CIV GTA APK" puis "Run workflow".
6. Attends la fin du travail (statut vert).
7. Ouvre l'exécution terminée, descends à Artifacts et télécharge
   CIV-GTA-Abidjan-Life-APK.
8. Décompresse l'artefact : app-debug.apk est le fichier à installer.

SI L'APK NE DÉMARRE PAS
----------------------
- Mets à jour Android System WebView et Google Chrome dans Play Store.
- Désactive temporairement l'économie d'énergie.
- Vérifie que le téléphone est connecté à Internet au premier lancement.
- Envoie une capture de l'écran ou les logs de l'action GitHub pour corriger l'erreur.

Projet indépendant, inspiré de l'ambiance d'Abidjan.

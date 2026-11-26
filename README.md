# CardsAloud

Application Android qui lit à voix haute, en français et hors ligne, la carte à jouer présentée à la caméra : le téléphone est posé sur un support, objectif vers le bas, et chaque carte glissée dessous est dite une fois. Pensée pour une personne très malvoyante : tout est utilisable sans lire l'écran.

La reconnaissance des cartes et la voix ne touchent jamais le réseau ; rien n'est envoyé ni collecté. Le réseau ne sert qu'à une chose : mettre l'appli à jour (voir « Mises à jour »).

<p align="center">
  <img src="captures/choix-du-jeu.png" width="240" alt="Écran « Quel jeu ? » : un gros bouton jaune par jeu, Les Cinq Rois, Level 8, Jeu classique, Tarot, Skyjo, puis « Autre jeu »">
  &nbsp;&nbsp;
  <img src="captures/reglages.png" width="240" alt="Écran Réglages : vitesse de la voix lente, normale ou rapide, volume de la voix normal ou fort, vibration oui ou non, et accès aux réglages de la voix du téléphone">
</p>

- **Choisir le jeu** : Les Cinq Rois, Level 8, jeu classique, tarot, Skyjo, ou un autre jeu. Un appui court dit le nom du jeu, un appui long le choisit ; le choix est gardé pour les fois suivantes.
- **Lire** : la carte posée sous le téléphone, dans le cadre, est dite une fois (« Roi de cœur », « 7 jaune », « Atout 15 ») et écrite en très gros, et le téléphone vibre. Retirée puis reposée, elle est redite.
- **Répéter** : le gros bouton jaune en bas, ou l'une des touches de volume, redit la dernière carte.
- **Calibrer** : une fois par jeu, un proche capture les cartes réelles depuis l'écran « Calibrer » pour que la lecture soit sûre.
- **Réglages** : vitesse de la voix, voix forte, vibration.

L'appli utilise la voix française hors ligne du téléphone : l'installer une fois (Paramètres → Système → Langues et saisie → Synthèse vocale → installer les données vocales en français). Ensuite, le réseau ne sert plus qu'aux mises à jour de l'appli.

## Installer

Sur le téléphone Android, toucher ce lien :

**[Télécharger la dernière version](https://github.com/FrancoisPellet/cardsaloud-releases/releases/latest/download/cardsaloud.apk)**

Au premier téléchargement, Android demande d'autoriser l'installation depuis le navigateur : accepter, puis ouvrir le fichier. Au premier lancement, autoriser la caméra.

## Mises à jour

Depuis la version 0.3.0, l'appli se met à jour toute seule : quand elle est ouverte, au plus une fois par jour, elle regarde s'il existe une version plus récente ici et, s'il y en a une, la télécharge **en Wi-Fi**. Sans Wi-Fi, elle la propose et c'est l'utilisateur qui décide (ci-dessous).

- **Android 12 et plus** : la mise à jour s'installe sans rien demander, quand l'appli est mise de côté en dehors d'une partie. Au lancement suivant, l'appli dit « L’appli a été mise à jour, version… » à la place de « Prêt ».
- **Android 8 à 11**, ou quand Android demande une confirmation : l'appli dit « Une mise à jour est prête, version… » et un bouton bleu « Mettre à jour » apparaît en haut de l'écran « Quel jeu ? » : appui court pour entendre la version, appui long pour installer, puis confirmer dans la fenêtre d'Android.
- **Une fois, après l'installation** : autoriser l'appli à installer des applis inconnues (Paramètres → Applis → Accès spécial → Installer des applis inconnues → CardsAloud). Sans cela, Android demande une confirmation à chaque mise à jour.
- **Sans Wi-Fi**, depuis la version 0.4.0 : l'appli dit, par exemple, « Une mise à jour est disponible, version 0 point 4 point 0, 59 mégaoctets à télécharger sans Wi-Fi. » et le bouton bleu « Mettre à jour (0.4.0, 59 Mo) » apparaît sur l'écran « Quel jeu ? » : appui court pour entendre la version et le poids, appui long pour la télécharger sur la connexion du moment. Ne pas répondre vaut refus : l'appli n'en reparle pas avant six heures. Une fois téléchargée, la suite est la même qu'en Wi-Fi, et l'appli dit quand c'est fini ou si le téléchargement a échoué.

Une version antérieure à 0.3.0 ne sait pas se mettre à jour : la réinstaller une fois avec le lien ci-dessus. Ce lien donne toujours la dernière version, pour qui préfère installer à la main.

Ce dépôt ne contient que les APK publiés ; le code source est privé.

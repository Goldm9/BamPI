<img src="screenshots/icon.png" alt="BamPI icon" width="96">

# BamPI

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · **Français** · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

BamPI pilote plusieurs imprimantes Bambu Lab depuis un seul endroit, sur votre propre réseau. Un petit serveur tourne sur un Raspberry Pi. Vous l’utilisez depuis un ordinateur Windows ou un téléphone Android.

Les imprimantes fonctionnent en mode LAN Only avec Developer Mode activé. BamPI n’utilise pas le cloud de Bambu Lab.

BamPI est un programme indépendant. Il n’est ni créé, ni approuvé, ni pris en charge par Bambu Lab.

**Télécharger:** [Windows (BamPI-Setup.exe)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI-Setup.exe) · [Android (BamPI.apk)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI.apk)

![Printers page](screenshots/fr/printers.png)

> Les captures montrent la démo intégrée. Les imprimantes, les fichiers, les clés et les personnes y sont inventés, et la caméra affiche une image de test.

## Sommaire

- [Ce qu’il vous faut](#ce-quil-vous-faut)
- [Imprimantes](#imprimantes)
- [Caméra](#caméra)
- [Fichiers](#fichiers)
- [Lancer une impression](#lancer-une-impression)
- [File](#file)
- [Commandes et coût](#commandes-et-coût)
- [Statistiques](#statistiques)
- [Historique](#historique)
- [Énergie](#énergie)
- [Entretien](#entretien)
- [Stockage](#stockage)
- [Ajouter une imprimante](#ajouter-une-imprimante)
- [Paramètres](#paramètres)
- [Application Android](#application-android)
- [Installation](#installation)
- [Ce qui a été testé](#ce-qui-a-été-testé)
- [Responsabilité](#responsabilité)
- [Limites](#limites)
- [Confidentialité](#confidentialité)
- [Soutenir](#soutenir)
- [Licence](#licence)

## Ce qu’il vous faut

- Un Raspberry Pi 3, 4 ou 5 et une carte SD de 16 Go ou plus.
- Un ordinateur Windows 64 bits, pour préparer la carte et utiliser le programme.
- Des imprimantes Bambu Lab sur le même réseau, avec LAN Only et Developer Mode activés.
- Une clé USB sur le Raspberry Pi est conseillée pour les fichiers d’impression. Sans elle, 4 Go de la carte SD sont utilisés.
- Des fichiers découpés dans Bambu Studio et exportés en `.gcode.3mf`.

BamPI connaît ces modèles : X1, X1 Carbon, X1E, P1P, P1S, P2S, A1, A1 mini, H2D, H2D Pro, H2S, H2C et X2D. Voir [Ce qui a été testé](#ce-qui-a-été-testé).

## Imprimantes

La première page affiche une carte par imprimante. On y voit :

- l’état : impression, pause, libre ou problème ;
- la progression en pourcentage, le temps restant et la couche actuelle ;
- le nom du fichier et la personne qui a lancé l’impression ;
- les températures de la buse, du plateau et de l’enceinte, si l’imprimante les transmet ;
- le filament de chaque emplacement AMS ou de la bobine externe, avec sa couleur ;
- la consommation électrique estimée ;
- une photo de la caméra de l’imprimante.

Depuis la carte, vous pouvez mettre en pause, reprendre et arrêter une impression. Quand elle est finie, retirez la pièce et appuyez sur **Plateau libéré**. D’ici là, la file n’envoie rien de nouveau à cette imprimante.

Les filtres au-dessus des cartes n’affichent que les imprimantes qui impriment, sont libres, ont un problème ou un AMS incomplet. Chaque imprimante a aussi un journal : ce que le serveur a fait et ce que l’imprimante a répondu.

<img src="screenshots/fr/printer-card.png" alt="Printer card" width="360">

## Caméra

La carte affiche une photo du plateau, que vous pouvez actualiser. Appuyez sur **Direct** pour voir la vidéo au même endroit.

Plusieurs caméras peuvent être en direct à la fois : par défaut 2 sur un Raspberry Pi 3 et 4 sur les modèles plus récents. Cela se change dans les paramètres. Sur les séries X1, P2, H2 et X2, LAN liveview doit être activé sur l’imprimante.

<img src="screenshots/fr/camera.png" alt="Live camera" width="360">

## Fichiers

Les fichiers d’impression sont stockés sur le Raspberry Pi. Vous pouvez :

- glisser des fichiers `.gcode.3mf` dans la fenêtre ou les choisir ;
- envoyer des fichiers depuis l’Explorateur Windows : clic droit, **Envoyer vers**, **BamPI** ;
- créer et renommer des dossiers, et déplacer des fichiers entre eux ;
- voir pour chaque fichier l’image, le modèle d’imprimante, la taille de buse, le filament, la durée et le poids.

![Files page](screenshots/fr/files.png)

## Lancer une impression

Pour chaque fichier, vous choisissez :

- une imprimante précise, ou n’importe quelle imprimante libre du bon modèle ;
- le nombre de copies ;
- si l’AMS est utilisé ;
- une commande, si les pièces en font partie ;
- le départ : dans la file, maintenant, ou à une date et une heure données.

BamPI vérifie d’abord le fichier. Un fichier prévu pour un autre modèle ou une autre taille de buse n’est pas envoyé à l’imprimante. Le type et la couleur du filament du fichier sont associés aux emplacements AMS.

![Setting a start time](screenshots/fr/start-time.png)

## File

La file donne chaque tâche à la première imprimante libre qui convient : bon modèle, bonne buse, filament chargé et plateau libéré. Vous pouvez monter et descendre les tâches, les annuler ou changer leur heure de départ. Si une tâche attend, la file indique pourquoi.

Si une impression est prévue à une certaine heure et que l’imprimante n’est pas prête, le serveur attend encore 10 minutes. Ensuite, la tâche est marquée « Non lancée », avec la raison.

Pour retirer une imprimante de la file, appuyez sur **Retirer de la file** sur sa carte. La file ne lui envoie alors plus rien de nouveau, mais une impression en cours continue. Les tâches pour n’importe quelle imprimante libre vont aux autres, et celles prévues pour elle seule attendent. Vous pouvez toujours y lancer une impression à la main. **Remettre dans la file** la remet en service.

<img src="screenshots/fr/out-of-queue.png" alt="Printer taken out of the queue" width="360">

![Queue page](screenshots/fr/queue.png)

## Commandes et coût

Une commande regroupe des impressions qui vont ensemble, par exemple 60 supports de téléphone. BamPI compte les pièces finies, le temps, le filament, l’électricité et le coût, pour toute la commande et par pièce. Les impressions ratées sont comprises dans le coût.

Vous indiquez la devise, le prix de l’électricité et le prix au kilogramme de chaque type de filament.

![Orders page](screenshots/fr/orders.png)

## Statistiques

Impressions terminées et interrompues, temps, filament, électricité et coût, au total et par imprimante. Vous pouvez choisir 7 jours, 30 jours, un an ou toute la période.

![Statistics page](screenshots/fr/stats.png)

## Historique

La liste de toutes les impressions avec le fichier, l’imprimante, le début, la fin, le résultat, le filament, la personne qui l’a lancée, l’électricité et le coût. Vous pouvez chercher par nom de fichier et filtrer par imprimante, utilisateur et période.

Les impressions lancées depuis Bambu Studio y figurent aussi, mais sans le poids du filament.

![Print history page](screenshots/fr/history.png)

## Énergie

Cette page aide quand beaucoup d’imprimantes partagent une ligne électrique faible. Elle montre la puissance et le courant estimés en ce moment, le maximum possible et la charge de chacune des trois phases.

Vous choisissez la phase de chaque imprimante et une règle sur deux pour chaque phase :

- **Auto** : indiquez les ampères du disjoncteur. La file ne lance l’imprimante suivante que si sa chauffe est possible. 20 % sont gardés en réserve.
- **Manuel** : fixez une pause en minutes entre les départs.

Les imprimantes ne transmettent pas les watts : ce sont des estimations d’après l’état de l’imprimante et le tableau publié par Bambu Lab. BamPI ne voit pas les autres appareils de la ligne et ne remplace pas une protection électrique.

![Power page](screenshots/fr/power.png)

## Entretien

BamPI compte les heures d’impression de chaque imprimante et indique quand nettoyer, lubrifier ou vérifier quelque chose. Après le travail, appuyez sur **Fait** et le compte repart. Un administrateur peut modifier les intervalles et saisir les heures imprimées avant l’installation de BamPI.

![Maintenance page](screenshots/fr/maintenance.png)

<img src="screenshots/fr/maintenance-intervals.png" alt="Maintenance intervals" width="420">

## Stockage

Vous voyez ici les clés USB du Raspberry Pi et l’espace libre. Vous choisissez laquelle contient les fichiers d’impression et laquelle contient la base de données, et vous pouvez retirer une clé sans risque.

Si la clé de la base de données est retirée, vous pouvez toujours piloter les imprimantes.

![Storage page](screenshots/fr/storage.png)

## Ajouter une imprimante

BamPI cherche les imprimantes sur le réseau et affiche celles qu’il trouve. Il ne reste qu’à saisir l’Access Code. Vous pouvez aussi tout saisir à la main : nom, modèle, adresse IP, numéro de série et Access Code. Ces données figurent sur l’écran de l’imprimante.

Si une imprimante reçoit une nouvelle adresse IP, le serveur la retrouve grâce à son numéro de série.

![Add printer page](screenshots/fr/add-printer.png)

## Paramètres

- **Langue** : anglais, ukrainien, allemand, français, espagnol, italien, polonais et russe.
- **Utilisateurs** : un administrateur peut tout faire. Un opérateur travaille avec les fichiers, la file, les commandes et les impressions, mais ne modifie pas les imprimantes, les utilisateurs, les prix ni le stockage.
- **Caméras** : combien peuvent être en direct à la fois.
- **Sauvegarde** : enregistrer imprimantes, utilisateurs, file, historique, commandes et paramètres dans un seul fichier, et les restaurer. Les fichiers d’impression n’y sont pas. La sauvegarde contient les Access Codes des imprimantes, gardez-la donc en lieu sûr.
- **Réseau** : voir comment le Raspberry Pi est connecté et ajouter un autre réseau Wi-Fi. Un câble réseau fonctionne sans réglage.
- **Accès à distance** : se connecter hors de chez vous avec Tailscale. Il vous faut votre propre compte Tailscale.
- **Mise à jour du serveur** : le programme Windows peut mettre à jour le serveur du Raspberry Pi. Si la nouvelle version ne démarre pas, le Pi revient à la précédente.

![Settings page](screenshots/fr/settings.png)

![Backup, cameras and network](screenshots/fr/settings-backup-network.png)

## Application Android

L’application a les mêmes pages que le programme Windows, sauf la mise à jour du serveur. Vous pouvez aussi partager un fichier avec BamPI depuis une autre application. Quand le serveur a une version plus récente, l’application propose de l’installer.

![Android app](screenshots/fr/android.png)

## Installation

1. Téléchargez `BamPI-Setup.exe` depuis la page [Releases](../../releases) et ouvrez-le. Le programme n’est pas signé, Windows peut donc afficher un avertissement. Choisissez **Informations complémentaires**, puis **Exécuter quand même**.
2. Choisissez une langue. Pour regarder d’abord, ouvrez la démo. Elle fonctionne sans Raspberry Pi et sans imprimantes.
3. Préparez la carte SD. L’installateur télécharge Raspberry Pi OS depuis le site officiel et l’écrit sur la carte avec vos réglages. **Tout le contenu de la carte choisie est effacé.**
4. Mettez la carte dans le Raspberry Pi et allumez-le. Le premier démarrage a besoin d’Internet et prend plusieurs minutes.
5. Installez BamPI sur l’ordinateur avec le même installateur et connectez-vous avec le nom et le mot de passe choisis. Vous pouvez choisir le dossier et décider si un raccourci est créé sur le bureau.
6. Ajoutez vos imprimantes.
7. Pour Android, ouvrez l’adresse du Raspberry Pi dans le navigateur du téléphone et téléchargez l’application, ou prenez `BamPI.apk` sur la page Releases.

![Installer, first page](screenshots/fr/installer.png)

![Installer, settings for the Raspberry Pi](screenshots/fr/installer-settings.png)

![Installer, BamPI on the computer](screenshots/fr/installer-app.png)

## Ce qui a été testé

BamPI est un programme récent. Lisez ceci avant de compter dessus.

- L’impression depuis le serveur, l’association des couleurs de filament et l’état de fin ont été vérifiés sur une vraie X2D avec un Raspberry Pi 3.
- Les autres modèles sont pris en charge d’après le protocole documenté et connu de la communauté, mais n’ont pas été vérifiés sur de vraies imprimantes.
- Les Raspberry Pi 4 et 5 n’ont pas encore été vérifiés.

Si quelque chose ne marche pas avec votre imprimante, écrivez sur la page [Issues](../../issues).

## Responsabilité

L’auteur a testé BamPI sur sa propre imprimante. Vous utilisez BamPI à vos propres risques : l’auteur n’est pas responsable des dommages causés à vos imprimantes.

## Limites

- Seuls les fichiers `.gcode.3mf` sont acceptés. BamPI ne découpe pas les modèles.
- Les imprimantes sans LAN Only et Developer Mode ne peuvent pas être pilotées.
- Un Raspberry Pi 3 Model B ne fonctionne qu’en Wi-Fi 2,4 GHz.
- Un réseau Wi-Fi uniquement en WPA3 n’est pas pris en charge. Utilisez WPA2 ou WPA2/WPA3.
- La connexion entre le programme et le serveur n’est pas chiffrée. N’ouvrez pas le serveur à Internet. Utilisez Tailscale pour l’accès de l’extérieur.

## Confidentialité

BamPI ne contient pas de publicité et ne collecte aucune statistique sur vous. Les données des imprimantes, les Access Codes et l’historique restent sur votre Raspberry Pi. Internet sert à télécharger le système et ses composants à l’installation, à vérifier l’heure, et à Tailscale si vous l’activez.

## Soutenir

BamPI est gratuit. S’il vous est utile, vous pouvez soutenir l’auteur sur [Ko-fi](https://ko-fi.com/bampi). L’entrée **Soutenir** du menu ouvre la même page. Aucune fonction n’en dépend.

## Licence

BamPI peut être téléchargé et utilisé gratuitement. Le code source n’est pas publié. Il est interdit de copier, de modifier ou de vendre BamPI sans l’autorisation de l’auteur.

BamPI utilise des bibliothèques d’autres projets, qui gardent leurs propres licences. Voir [la liste et les textes des licences](licenses/third-party-licenses.txt).

Bambu Lab, Bambu Studio et les noms des imprimantes sont des marques de leurs propriétaires. Ils ne servent ici qu’à indiquer avec quelles imprimantes BamPI fonctionne.

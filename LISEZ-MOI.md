# Kabego hors connexion : mode d'emploi

Ce dossier contient Kabego sous forme d'application installable (PWA), comme Boozo.
Le testeur a besoin d'internet **une seule fois**, pour l'installer. Ensuite Kabego s'ouvre et fonctionne **sans internet**, comme une vraie application, avec son icône (le poisson) sur l'écran d'accueil.

Fichiers : `index.html` (l'application, polices comprises), `sw.js` (garde l'application dans le téléphone), `manifest.webmanifest` et les icônes. Ne renommez rien.

## 1. Mettre Kabego en ligne (une seule fois, gratuit)

Avec le même compte GitHub que Boozo (ngwenavoicepress) :
1. Sur github.com, créez un nouveau dépôt **public** nommé `kabego`.
2. « Add file » → « Upload files » : déposez **tous les fichiers de ce dossier** (pas le dossier lui-même), puis « Commit changes ».
3. « Settings » → « Pages » → Source : « Deploy from a branch », branche `main`, dossier `/ (root)` → « Save ».
4. Après une ou deux minutes, Kabego est à l'adresse : `https://ngwenavoicepress.github.io/kabego/`

C'est ce lien que vous envoyez aux testeurs. Le bouton de partage de Kabego donnera automatiquement cette nouvelle adresse.

## 2. Installer Kabego sur le téléphone du testeur

1. Avec un peu d'internet (données, wifi d'un ami, cybercafé), ouvrir le lien dans **Chrome**.
2. Attendre que la page soit affichée en entier.
3. Menu ⋮ → « Ajouter à l'écran d'accueil » ou « Installer l'application ».
4. Désormais, ouvrir Kabego avec son icône : il marche sans internet.

Conseil : couper les données et rouvrir Kabego devant le testeur pour lui montrer que ça marche.

## 3. Garder les dépenses déjà notées dans l'ancienne version

L'ancienne version (lien claude.ai) et la nouvelle ne partagent pas leurs données. Pour les transférer :
1. Dans l'ancienne version : « Exporter une sauvegarde » (si le fichier ne s'enregistre pas, le texte s'affiche : le copier dans une note et l'enregistrer comme fichier `.json`).
2. Dans la nouvelle version installée : « Importer une sauvegarde » et choisir ce fichier.

## 4. Points à savoir

- Les données restent dans le téléphone. Faire une sauvegarde régulièrement reste important.
- Ne pas « vider les données de Chrome » : cela effacerait les dépenses.
- La période d'essai est conservée : fin le 31 janvier 2027 (début 1er novembre 2026, 3 mois).
- Pour une mise à jour : remplacer les fichiers sur GitHub et changer le nom `CACHE` dans `sw.js` (ex. `kabego-v2-...`). Les téléphones prennent la mise à jour la prochaine fois qu'ils ont internet.
- Plus tard, à partir de ce lien, le site pwabuilder.com peut fabriquer un fichier Android (APK) qu'on partage par Xender, ShareIt ou Bluetooth, sans internet du tout.

# Ma carte de visite

Application pour téléphone : on saisit ses informations, l'app crée la carte de visite et son QR code,
que l'on ajoute ensuite dans Apple Wallet.

Créée pour le Pr Mamour GUEYE, Université Cheikh Anta Diop de Dakar.

> Les informations restent **sur le téléphone** (aucun serveur, aucun compte). Si l'on efface les données
> du navigateur, il faut les saisir à nouveau.

## Contenu de l'application

| Onglet | Rôle |
|---|---|
| **Ma carte** | La carte avec photo, coordonnées, réseaux sociaux et QR code. Touchez le QR pour l'afficher en plein écran. |
| **Modifier** | Photo, titre, nom, fonction, organisation, présentation, téléphones (mobile, bureau, fax), emails, réseaux sociaux et liens, site, adresse, couleur. |

Fonctions principales :
- **QR complet** (coordonnées et jusqu'à 4 réseaux) ou **QR léger** (plus facile à lire en petit).
- **Enregistrer le QR code dans Photos**, pour l'ajouter dans Apple Wallet.
- **Mettre dans Apple Wallet** : le guide pas à pas.
- **Envoyer ma fiche contact (.vcf)** par WhatsApp, e-mail ou AirDrop, avec la photo.
- Réseaux reconnus : LinkedIn, Instagram, Facebook, WhatsApp, X, TikTok, YouTube, Telegram, ORCID,
  Google Scholar, ResearchGate, prise de rendez-vous, et tout autre lien avec son libellé.
- Fonctionne hors ligne une fois installée sur l'écran d'accueil.

## Fichiers à déposer

```
index.html             l'application
manifest.webmanifest   nom et icône de l'app
sw.js                  fonctionnement hors ligne
icon-180.png, icon-192.png, icon-512.png
.nojekyll              facultatif (fichier vide, souvent masqué sur l'ordinateur)
README.md              ce document
```

## Mise en ligne sur GitHub Pages

1. Sur [github.com](https://github.com) : **New repository**, nom proposé `ma-carte`, visibilité **Public**
   (GitHub Pages est gratuit pour les dépôts publics), **Create repository**.
2. **Add file → Upload files** : déposez tous les fichiers du dossier dézippé, puis **Commit changes**.
3. **Settings → Pages** : *Deploy from a branch*, branche **main**, dossier **/ (root)**, **Save**.
4. Attendez 1 à 2 minutes. Le lien a la forme `https://<identifiant>.github.io/ma-carte/`.

Le dépôt est public mais il ne contient **aucune donnée personnelle** : chacun saisit ses informations sur
son propre téléphone. Le même lien peut donc servir à vos collègues.

## Installer sur le téléphone

- **iPhone (Safari)** : ouvrez le lien, touchez **Partager**, puis **Sur l'écran d'accueil**.
- **Android (Chrome)** : ouvrez le lien, menu **⋮**, puis **Ajouter à l'écran d'accueil** (ou **Installer l'application**).

## Mettre la carte dans Apple Wallet

1. Dans l'app, touchez **Enregistrer le QR code dans Photos**, puis **Enregistrer l'image**.
2. Ouvrez **Cartes** (Wallet), touchez **+** et créez une carte en ajoutant le QR code depuis Photos.
3. Pour la montrer : double-clic sur le bouton latéral, ouvrez la carte, faites scanner le QR code.

Si Wallet ne lit pas le QR code, choisissez **QR léger** dans l'app et recommencez.

## Mettre à jour

Redéposez `index.html` (et les autres fichiers si besoin) sous le même nom avec **Add file → Upload files**.
Les informations déjà saisies sur les téléphones sont conservées.

## Variante en ligne de commande

```bash
git init && git add . && git commit -m "Version 1.0"
git branch -M main
git remote add origin https://github.com/<identifiant>/ma-carte.git
git push -u origin main
```

## Limites

- Un téléphone ne peut pas servir de puce NFC pour un autre téléphone. Pour le « toucher pour partager »,
  collez un autocollant NFC (NTAG215) au dos du téléphone, écrit avec l'app gratuite *NFC Tools*.
- Une photo ne tient pas dans un QR code : elle est incluse dans le fichier .vcf.
- La carte Wallet créée à partir du QR code est une copie : si vous changez vos informations, recréez-la.

## Historique des versions

- **1.0** (2 décembre 2026) : première version.

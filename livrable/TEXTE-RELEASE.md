# WerbMarkDown 2.9.2 – Logos et images des README

Lecteur et éditeur Markdown, convertisseur HTML et assembleur de documents PDF ou Markdown, pour Windows et Linux. Lecteur et éditeur de fiches sur Android.

## Nouveautés
- **Images écrites en HTML** (Windows, Linux et Android) : les logos et images insérés avec `<img src="…">`, fréquents dans les README, s'affichent, avec leur taille et leur centrage. Ils figurent aussi dans les PDF.
- **Sécurité** : une image placée sur un partage réseau (`\\serveur\…`) n'est plus chargée à l'ouverture d'un document, car cela contactait ce serveur. Mise à jour conseillée à tous.

Si vous venez d'une version antérieure à la 2.9.1, vous gagnez aussi le tri des fiches par ordre conseillé (`ordre: 10` dans l'en-tête YAML). Toutes les nouveautés sont dans le [journal des versions](https://github.com/werbhat/WerbMarkDown-Tauri/blob/main/CHANGELOG.md).

## Télécharger
Deux éditions, avec les mêmes fonctions :
- **light** : la plus légère (environ 6 Mo) ;
- **voix** : ajoute la lecture à voix haute, en français et en anglais (17 à 23 Mo, plus 326 Mo à télécharger une seule fois depuis l'application).

| Système | Édition light | Édition voix |
|---|---|---|
| Windows 10 et 11 (64 bits) | `WerbMarkDown-light-v2.9.2.zip` | `WerbMarkDown-voix-v2.9.2.zip` |
| Debian 12, Ubuntu 24.04 et plus récents (64 bits) | `WerbMarkDown-light-linux-v2.9.2.deb` | `WerbMarkDown-voix-linux-v2.9.2.deb` |
| Autre Linux 64 bits avec WebKitGTK 4.1 | `WerbMarkDown-light-linux-v2.9.2.tar.gz` | `WerbMarkDown-voix-linux-v2.9.2.tar.gz` |
| Android 7 et plus récents (téléphones 64 bits) | `WerbMarkDown-light-android-arm64-v2.9.2.apk` | – |

**Windows** : extrayez le zip, puis lancez `WerbMarkDown.exe`. Aucune installation n'est nécessaire.
L'application n'est pas signée : si Windows affiche « Windows a protégé votre ordinateur », cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».

**Linux** : `sudo apt install ./WerbMarkDown-light-linux-v2.9.2.deb` (ou `voix` ; une seule des deux éditions à la fois)

**Android** : ouvrez le fichier `.apk` sur le téléphone et autorisez l'installation depuis cette source si Android le demande. Le convertisseur et l'assembleur n'y sont pas encore.
Android refuse l'accès à la racine du téléphone et au dossier « Téléchargements » : placez vos fiches dans un dossier à elles, par exemple dans « Documents ».

## Vérifier le téléchargement
Comparez l'empreinte de votre fichier avec celle de `SHA256SUMS.txt`.
- Windows (PowerShell) : `Get-FileHash .\WerbMarkDown-light-v2.9.2.zip`
- Linux : `sha256sum --ignore-missing -c SHA256SUMS.txt`

Les licences des composants utilisés sont dans `LICENCES-tierces.txt`.

Développé par @WerbHat

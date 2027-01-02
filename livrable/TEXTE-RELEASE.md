# WerbMarkDown 2.9.1 – Vos fiches dans l'ordre conseillé

Lecteur et éditeur Markdown, convertisseur HTML et assembleur de documents PDF ou Markdown, pour Windows et Linux. Lecteur et éditeur de fiches sur Android.

## Nouveautés
- **Tri par ordre conseillé** (Windows, Linux et Android) : ajoutez `ordre: 10` dans l'en-tête YAML de vos fiches, et le panneau des dossiers les range dans l'ordre de lecture que vous avez choisi. La liste « Trier par » permet de revenir au tri par nom ; elle apparaît dès qu'une fiche a un ordre.
- **Sécurité** : un document dont l'en-tête YAML est piégé ne ferme plus l'application. Mise à jour conseillée à tous.

Nouveau aussi pour Windows et Linux si vous venez de la 2.6.0 : chaque niveau de dossier a sa couleur. Toutes les nouveautés sont dans le [journal des versions](https://github.com/werbhat/WerbMarkDown-Tauri/blob/main/CHANGELOG.md).

## Télécharger
Deux éditions, avec les mêmes fonctions :
- **light** : la plus légère (environ 6 Mo) ;
- **voix** : ajoute la lecture à voix haute, en français et en anglais (17 à 23 Mo, plus 326 Mo à télécharger une seule fois depuis l'application).

| Système | Édition light | Édition voix |
|---|---|---|
| Windows 10 et 11 (64 bits) | `WerbMarkDown-light-v2.9.1.zip` | `WerbMarkDown-voix-v2.9.1.zip` |
| Debian 12, Ubuntu 24.04 et plus récents (64 bits) | `WerbMarkDown-light-linux-v2.9.1.deb` | `WerbMarkDown-voix-linux-v2.9.1.deb` |
| Autre Linux 64 bits avec WebKitGTK 4.1 | `WerbMarkDown-light-linux-v2.9.1.tar.gz` | `WerbMarkDown-voix-linux-v2.9.1.tar.gz` |
| Android 7 et plus récents (téléphones 64 bits) | `WerbMarkDown-light-android-arm64-v2.9.1.apk` | – |

**Windows** : extrayez le zip, puis lancez `WerbMarkDown.exe`. Aucune installation n'est nécessaire.
L'application n'est pas signée : si Windows affiche « Windows a protégé votre ordinateur », cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».

**Linux** : `sudo apt install ./WerbMarkDown-light-linux-v2.9.1.deb` (ou `voix` ; une seule des deux éditions à la fois)

**Android** : ouvrez le fichier `.apk` sur le téléphone et autorisez l'installation depuis cette source si Android le demande. Le convertisseur et l'assembleur n'y sont pas encore.
Android refuse l'accès à la racine du téléphone et au dossier « Téléchargements » : placez vos fiches dans un dossier à elles, par exemple dans « Documents ».

## Vérifier le téléchargement
Comparez l'empreinte de votre fichier avec celle de `SHA256SUMS.txt`.
- Windows (PowerShell) : `Get-FileHash .\WerbMarkDown-light-v2.9.1.zip`
- Linux : `sha256sum --ignore-missing -c SHA256SUMS.txt`

Les licences des composants utilisés sont dans `LICENCES-tierces.txt`.

Développé par @WerbHat

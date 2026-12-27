# WerbMarkDown 2.6.0 – Aide intégrée, dossiers et édition avancée

Lecteur et éditeur Markdown, convertisseur HTML et assembleur de documents PDF ou Markdown, pour Windows et Linux.

## Nouveautés
- **Aide intégrée** : bouton « ? Aide » ou F1, avec recherche.
- **Édition avancée** : le bouton « Aa » ouvre un ruban de mise en forme qui insère les balises Markdown.
- **Dossiers** : navigation dans les documents d'un dossier et de ses sous-dossiers, recherche par nom et par contenu.
- **Favoris et espaces** : retrouvez vos documents et vos dossiers de travail.
- **Version Linux**.

## Télécharger
| Système | Fichier |
|---|---|
| Windows 10 et 11 (64 bits) | `WerbMarkDown-light-v2.6.0.zip` |
| Debian 12, Ubuntu 24.04 et plus récents (64 bits) | `WerbMarkDown-light-linux-v2.6.0.deb` |
| Autre Linux 64 bits avec WebKitGTK 4.1 | `WerbMarkDown-light-linux-v2.6.0.tar.gz` |

**Windows** : extrayez le zip, puis lancez `WerbMarkDown.exe`. Aucune installation n'est nécessaire.
L'application n'est pas signée : si Windows affiche « Windows a protégé votre ordinateur », cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».

**Linux** : `sudo apt install ./WerbMarkDown-light-linux-v2.6.0.deb`

## Vérifier le téléchargement
Comparez l'empreinte de votre fichier avec celle de `SHA256SUMS.txt`.
- Windows (PowerShell) : `Get-FileHash .\WerbMarkDown-light-v2.6.0.zip`
- Linux : `sha256sum --ignore-missing -c SHA256SUMS.txt`

Les licences des composants utilisés sont dans `LICENCES-tierces.txt`.

Développé par @WerbHat

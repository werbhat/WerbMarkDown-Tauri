# WerbMarkDown

Lecteur et éditeur Markdown, convertisseur HTML et assembleur de documents, pour Windows et Linux. Lecteur et éditeur de fiches sur Android (prototype).
Développé par @WerbHat.

## Télécharger

Version 2.9.1 pour Windows, Linux et Android.

Deux éditions, avec les mêmes fonctions :
- **light** : la plus légère (environ 6 Mo) ;
- **voix** : ajoute la lecture à voix haute, en français et en anglais (17 à 23 Mo, plus 326 Mo à télécharger une seule fois depuis l'application).

| Système | Édition light | Édition voix |
|---|---|---|
| Windows 10 et 11 (64 bits) | [WerbMarkDown-light-v2.9.1.zip](livrable/WerbMarkDown-light-v2.9.1.zip) | [WerbMarkDown-voix-v2.9.1.zip](livrable/WerbMarkDown-voix-v2.9.1.zip) |
| Debian 12, Ubuntu 24.04 et plus récents (64 bits) | [WerbMarkDown-light-linux-v2.9.1.deb](livrable/WerbMarkDown-light-linux-v2.9.1.deb) | [WerbMarkDown-voix-linux-v2.9.1.deb](livrable/WerbMarkDown-voix-linux-v2.9.1.deb) |
| Autre Linux 64 bits avec WebKitGTK 4.1 | [WerbMarkDown-light-linux-v2.9.1.tar.gz](livrable/WerbMarkDown-light-linux-v2.9.1.tar.gz) | [WerbMarkDown-voix-linux-v2.9.1.tar.gz](livrable/WerbMarkDown-voix-linux-v2.9.1.tar.gz) |
| Android 7 et plus récents (téléphones 64 bits), prototype | [WerbMarkDown-light-android-arm64-v2.9.1.apk](livrable/WerbMarkDown-light-android-arm64-v2.9.1.apk) | – |

Sur la page du fichier, cliquez sur le bouton de téléchargement (« Download raw file »).

## Installer

### Windows
1. Extrayez le zip dans le dossier de votre choix.
2. Lancez `WerbMarkDown.exe`. Aucune installation n'est nécessaire. Pour l'édition voix, gardez tous les fichiers du dossier ensemble.

L'application n'est pas signée. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».

Si la fenêtre ne s'ouvre pas sous Windows 10, installez [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/), le composant d'affichage gratuit de Microsoft. Il est déjà présent dans Windows 11.

### Linux
- **Paquet** : `sudo apt install ./WerbMarkDown-light-linux-v2.9.1.deb` (ou `voix`), puis ouvrez « WerbMarkDown » depuis le menu. Une seule des deux éditions peut être installée à la fois.
- **Archive** : extrayez-la, puis lancez `./werbmarkdown`.

### Android
1. Ouvrez le fichier `.apk` sur le téléphone. Si Android le demande, autorisez l'installation depuis cette source.
2. Touchez « Ouvrir un dossier » et choisissez celui de vos fiches. Il revient à chaque lancement.

Android refuse l'accès à la racine du téléphone et au dossier « Téléchargements » : placez vos fiches dans un dossier à elles, par exemple dans « Documents ».

L'application Android permet de lire, écrire, chercher, imprimer et suivre les liens entre fiches. Le convertisseur, l'assembleur, les espaces de travail et la voix n'y sont pas encore.

## Ce que fait WerbMarkDown

- **Lire** : onglets, sommaire, thèmes clairs et sombres, code coloré, diagrammes Mermaid et formules.
- **Écrire** : aperçu en direct, et ruban de mise en forme (bouton « Aa ») qui insère les balises Markdown à votre place.
- **S'organiser** : navigation dans vos dossiers, avec une couleur par niveau, tri par nom ou par ordre conseillé, recherche par nom et par contenu, favoris et espaces de travail.
- **Convertir** : une page web ou un fichier HTML devient un document Markdown.
- **Assembler** : plusieurs documents Markdown, HTML, PDF et images réunis en un seul PDF ou un seul Markdown.
- **Imprimer** ou exporter en PDF.
- **Écouter** (édition voix) : lecture à voix haute, avec choix de la voix et de la vitesse.

Appuyez sur **F1** pour ouvrir l'aide : prise en main, syntaxe Markdown et raccourcis clavier.

Pour un PDF assemblé fidèle, avec les diagrammes, il faut Edge ou Chrome (ou Chromium sous Linux, hors version « snap »). Sinon, la mise en page est simplifiée.

## Vie privée

Vos documents restent sur votre appareil. L'application ne se connecte à Internet que si vous lui demandez de convertir une page web ou, dans l'édition voix, de télécharger la voix. Les images distantes d'un document ne sont pas chargées, et la lecture à voix haute se fait entièrement sur votre ordinateur.

## Vérifier le téléchargement

Comparez l'empreinte de votre fichier avec celle de [SHA256SUMS.txt](livrable/SHA256SUMS.txt) :
- Windows (PowerShell) : `Get-FileHash .\WerbMarkDown-light-v2.9.1.zip`
- Linux : `sha256sum --ignore-missing -c SHA256SUMS.txt`

## En savoir plus

- [Nouveautés de chaque version](CHANGELOG.md)
- [Licences des composants utilisés](livrable/LICENCES-tierces.txt)
- [Inventaire des composants](sbom/) (SBOM, format CycloneDX)

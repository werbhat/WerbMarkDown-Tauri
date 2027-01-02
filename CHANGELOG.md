# Journal des versions – WerbMarkDown

Développé par @WerbHat

Numérotation `MAJEURE.MINEURE.CORRECTIF` : correctif = défaut réparé, mineure = nouvelle fonction, majeure = changement incompatible.
Le numéro se change à un seul endroit : `version` dans `[workspace.package]` du `Cargo.toml` racine.

## 2.9.2 – 2027-01-02
- Corrigé : les images locales écrites en HTML (`<img src="logo.png">`, `<picture>`) s'affichent, dans le lecteur comme dans les PDF.
- Corrigé : `align` (gauche, centre, droite) est suivi sur les paragraphes, titres et blocs ; une image dont seule la hauteur est donnée la respecte.
- Sécurité : une image désignée par un partage réseau (`\\serveur\…`) n'est plus chargée, car l'ouvrir contactait ce serveur.

## 2.9.1 – 2027-01-02
- Sécurité : un document à l'entête YAML piégé (imbrication extrême, alias multipliés) ne ferme plus l'application quand on l'ouvre.
  Son entête est affiché comme du texte ordinaire.

## 2.9.0 – 2027-01-02
- Panneau des dossiers, sur ordinateur et Android : tri par « ordre conseillé », lu dans le champ `ordre` de l'entête YAML (entier de 1 à 999999).
  Le choix « Trier par » (ordre conseillé ou nom) est mémorisé, et n'apparaît que si un document a un ordre.
- Les ordres sont lus après l'affichage, sans le retarder : seuls les 16 premiers Ko de chaque document le sont.

## 2.8.0 – 2026-12-29
- Android : ouverture d'un dossier de fiches (coffre), retrouvé à chaque lancement. Volet avec sous-dossiers en couleur, recherche dans les noms et les textes,
  création d'une fiche dans un dossier, favoris, liens entre fiches, liens `[[Page]]` et images voisines.
- Windows et Linux : aucun changement visible.

## 2.7.0 – 2026-12-29
- Panneau des dossiers : un fond de couleur par niveau de dossier et de sous-dossier, dans tous les thèmes.

## 2.6.0 – 2026-12-27
- Aide intégrée (bouton « ? Aide » ou F1) : rubriques par fonction, syntaxe Markdown, raccourcis, avec recherche. Elle s'ouvre sur le module affiché.
- F1 ouvre désormais l'aide ; « À propos » reste accessible par le logo.

## 2.5.0 – 2026-12-27
- Version Linux (x86_64) des deux éditions : paquet `.deb` et archive `.tar.gz`, avec leur inventaire des composants.
- Logo toujours le plus à gauche de la barre ; choix du module jamais rogné.
- Linux : PDF par Edge, Chrome ou Chromium ; fichiers de travail dans le dossier de cache personnel ; liens `file:///` corrigés.

## 2.4.1 – 2026-12-27
- Sécurité : un PDF piégé (objets imbriqués à l'excès, RUSTSEC-2026-0187) ne ferme plus l'application ; il est ignoré et signalé (lopdf 0.48).
- Mermaid 13.0.0 (sans DOMPurify, étiquettes en texte SVG : nouvel aspect des diagrammes) et KaTeX 0.19.4.
- Inventaire des composants (SBOM CycloneDX) joint aux archives ; licence de KaTeX ajoutée.

## 2.4.0 – 2026-12-27
- Édition avancée (bouton « Aa » ou Ctrl+Maj+E) : ruban de mise en forme au-dessus du document. Titres, styles de caractères, listes, liens, tableaux,
  encadrés, code, diagrammes, formules, notes… Le bouton insère les balises et sélectionne le texte à remplacer, ou met en forme la sélection.
- Raccourcis dans la zone de saisie : Ctrl+G gras, Ctrl+I italique, Ctrl+K lien.

## 2.3.0 – 2026-12-27
- Nouveau document Markdown (Ctrl+N, accueil, ou « + » sur un dossier) : ouvert directement en édition ; un fichier existant n'est jamais écrasé.
- Favoris : étoile sur les documents (Ctrl+D pour le document affiché), liste dans le panneau des dossiers et sur l'accueil.

## 2.2.0 – 2026-12-27
- Lecteur : ouverture d'un dossier, avec l'arborescence de ses documents Markdown et texte (sous-dossiers compris).
- Recherche par nom et dans le contenu des documents, sans tenir compte des accents ni des majuscules, avec extrait du passage.
- Espaces : un ou plusieurs dossiers et les onglets ouverts, enregistrés sous un nom et rouverts depuis l'accueil ou le panneau.

## 2.1.0 – 2026-12-27
- Diagrammes Mermaid, blocs de code colorés avec étiquette du langage, entête YAML en fiche repliable.
- Markdown étendu : formules, surlignage, indices et exposants, listes de définitions, notes en ligne, identifiants de titre,
  `[TOC]`, encadrés, emojis, options des blocs de code, liens `[[Page]]`.
- PDF assemblés rendus par Edge ou Chrome (même aspect que le lecteur), avec repli sur la mise en page intégrée.
- Version affichée sur l'accueil, dans « À propos » (logo ou F1), dans les propriétés de l'exécutable et des PDF.
- Corrigé : alignement des colonnes, liens des notes de bas de page, adresses nues, textes coupés dans les diagrammes, structure des PDF fusionnés.

## 2.0.0 – 2026-12-26
- Réécriture en Rust / Tauri 2 : lecteur à onglets, éditeur en double volet, images base64, thèmes, convertisseur HTML, assembleur.
- Deux éditions : light, et avec lecture à voix haute.

## 1.0.0 – 2026-12-20
- Version Electron d'origine (projet `WerbMarkDown`, figé).

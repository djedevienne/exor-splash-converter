<img src="logo.svg" width="64" alt="">

# EXOR Splash Converter

Outil web qui convertit une image en fichier de démarrage (*splash screen*) pour pupitres EXOR.

Dépose une image, elle est redimensionnée en **430 × 207 px**, encodée en **RGB565** derrière l'en-tête EXOR, et exportée en `splash.bin` accompagné de son fichier de contrôle `splash.bin.md5`.

## Fonctionnalités

- Formats acceptés : **BMP, SVG, PNG, JPG** (sélection ou glisser-déposer)
- Les SVG sont dessinés directement à la taille maximale (rendu net, sans pixellisation)
- Choix de la **couleur de fond** (noir, blanc ou personnalisée) pour remplir le tour de l'image et ses zones transparentes
- Aperçu du rendu réel tel qu'il s'affichera sur le pupitre (couleurs RGB565)
- Affichage de la taille source, de la taille placée et du **MD5**
- Tout le traitement se fait **dans le navigateur** : aucune image n'est envoyée sur un serveur

## Utilisation

**[Télécharger la dernière version](https://github.com/djedevienne/exor-splash-converter/releases/latest)** : un seul fichier HTML, sans installation.

Ouvre `index.html` dans un navigateur récent (Chrome ou Edge recommandés).
Dans ces navigateurs, les deux fichiers (`splash.bin` et `splash.bin.md5`) sont téléchargés
directement, avec la possibilité de choisir le dossier d'export.

## Hébergement (GitHub Pages)

Le dépôt peut être servi directement : dans **Settings → Pages**, choisir la branche
`main` et le dossier racine. L'appli sera accessible à l'URL fournie par GitHub Pages.

---

Développé par [JJ](https://github.com/djedevienne).

*Outil indépendant, non affilié à EXOR International. EXOR est une marque de son propriétaire.*

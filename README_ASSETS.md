# PitichaMerge — rapport d’intégration des assets

Planches sources : `_dev/originals/sheet_1.png`, `_dev/originals/sheet_2.png` (non chargées par le jeu).

| Contrôle | Résultat |
|---|---|
| Sprites détectés (hors flèches de chaîne) | 343 |
| Flèches « → » de chaînes ignorées | 91 |
| Sprites découpés et exportés en PNG | 345 (342 + 3 pièces séparées de la véranda) |
| PNG avec vrai canal alpha, bords transparents, aucun sprite coupé | 100 % des fichiers du registre (vérifié par script) |
| Doublons entre les deux planches (même objet) | 73, conservés à part dans `_dev/duplicates/` (la version la plus grande est gardée) |
| Sprites uniques au registre | 269 + 8 générateurs = 277 |
| À vérifier à la main (`public/assets/_review/`) | 3 |
| Entrées du registre sans fichier | 0 |
| Clés explicites dans ART_IDS | 95 |

Répartition : accessories 14, beds 8, buildings 1, cat_expressions 14, cats 18, crafting 17, decorations 13, events 11, food 24, furniture 21, generators 8, grooming 17, outdoor 16, plants 21, resources 10, rooms 7, toys 9, ui 48.

Limites connues : les chaînes de fusion, la plupart des décors et les cartes de navigation ont été relues visuellement ;
les visages, bulles et petites icônes ont été contrôlés par script (alpha, bords) mais pas un par un.
Les 7 niveaux du jeu viennent des chaînes de la planche 1 (nourriture, jouets, couchages, toilettage).
Les 8 générateurs réutilisent des sprites existants (copiés dans `generators/`) car les planches n’en contiennent pas.

## Utilisation
- Dans le jeu statique : `ART` (dans `index.html`) lie un sprite à chaque objet ; si une image manque, l’emoji ou le SVG provisoire s’affiche.
- Avec Vite : déplacer `public/` à la racine du projet et `setAssetBase('')` ; `src/data/assetRegistry.ts` expose `getAsset(id)`, `assetUrl(id)`, `chainOf('food')`, `preloadAssets([...])`, `findMissingAssets()`.
- Viewer : ouvrir `dev/assets/index.html` (via GitHub Pages : `/dev/assets/`).

## Extension « La Grande Ronronnerie »

La chaîne **Chatons** et les cinq nouveaux compagnons réutilisent des portraits déjà présents dans `public/assets/cats/`. Les ajouter n’a nécessité ni nouvelle planche source ni modification du registre d’assets. Les planches originales restent utiles si l’on veut redécouper ou remplacer les sprites, mais pas pour lancer le jeu.

Le décor de jardin fourni est exporté en `public/assets/backgrounds/piticha-garden.jpg`. La planche d’icônes a été découpée en six PNG transparents et remplace les icônes des onglets sous `public/assets/ui/nav_*.png`.

## Audit du checkout

283 PNG, 277 entrées au registre, 95 clés ART_IDS. En incluant les portraits et alias ajoutés au lancement, le jeu référence 103 chemins PNG distincts. 174 chemins du registre restent en réserve. Aucun fichier référencé ne manque. La comparaison SHA-256 trouve 8 paires strictement identiques. Les copies des générateurs conservent leur chemin public.

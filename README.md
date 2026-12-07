# PitichaMerge — La Grande Ronronnerie

**Cat Paradise** est un jeu de fusion et de rénovation jouable dans un navigateur. Cette version reste un site statique : aucune installation ni dépendance de build n’est nécessaire.

## Jouer

<https://guyfacteur.github.io/PitichaMerge/>

Pour lancer le jeu localement, ouvrir `index.html` dans un navigateur.

## Cette mise à jour

- Une chaîne de fusion **Chatons** en sept paliers débloque Mochi, Plume, Nox, Biscotte et Moka. Les six chats déjà présents et leurs sauvegardes sont conservés.
- L’album suit les onze chats, récompense la famille des cinq nouveaux compagnons, puis offre une récompense supplémentaire pour la collection complète.
- Les six pièces annoncent leurs conditions et appliquent leurs bonus aux ronrons, à l’énergie, aux caresses, aux cadeaux, aux événements ou aux combos.
- Les fusions affichent leur résultat possible ; une réserve d’un emplacement aide à libérer le plateau.
- Les quêtes quotidiennes existantes sont complétées par des objectifs hebdomadaires suivis par les actions réelles.
- Le contrat d’événement se renouvelle chaque jour pendant l’événement de trois jours.
- Le thème brun sombre, les animations et les sons du navigateur se règlent dans les options.
- Chaque fusion à partir du cinquième maillon d’un combo a 5 % de chance de faire tomber un objet bonus.
- Le jardin illustré sert de fond de page et la navigation utilise les six icônes fournies.

## Progression et sauvegarde

La partie est enregistrée dans le stockage local du navigateur. La migration vers le nouveau format conserve la progression déjà présente. Les fonctions d’export, d’import et de nouvelle partie avec confirmation restent disponibles. Les sauvegardes ne sont pas synchronisées entre appareils ou navigateurs.

## Fichiers

- `index.html` : jeu, interface et logique de progression.
- `public/assets/` : sprites du jeu et registre JSON.
- `src/data/assetRegistry.ts` : registre typé utile pour une future version Vite.
- `dev/assets/` : viewer pour parcourir les sprites et les chaînes de fusion.
- `README_ASSETS.md` : rapport d’intégration et limites connues des assets.

Les planches originales mentionnées dans le rapport d’assets ne sont pas nécessaires pour jouer ; elles ne sont pas incluses dans cette livraison.

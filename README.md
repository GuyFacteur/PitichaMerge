# PitichaMerge

**Cat Paradise** est un jeu de fusion jouable dans un navigateur. Cette première version est un site statique : aucun serveur ni installation de dépendances n’est nécessaire.

## Jouer

Une fois GitHub Pages activé, le jeu sera disponible à l’adresse :

<https://guyfacteur.github.io/PitichaMerge/>

Pour le lancer localement, ouvrir `index.html` dans un navigateur.

## Progression

La partie est enregistrée dans le stockage local du navigateur. Les sauvegardes ne sont pas synchronisées entre appareils ou navigateurs.

## Contenu

- `index.html` : jeu complet, interface en français.
- `public/assets/` : sprites du jeu et registre JSON.
- `src/data/assetRegistry.ts` : registre typé utile pour une future version Vite.
- `dev/assets/` : viewer pour parcourir les sprites et les chaînes de fusion.
- `README_ASSETS.md` : rapport d’intégration et limites connues des assets.

Les planches originales mentionnées dans le rapport d’assets ne sont pas nécessaires pour jouer ; elles ne sont pas incluses dans cette livraison.

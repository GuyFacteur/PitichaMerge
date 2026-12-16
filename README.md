# PitichaMerge — La Grande Ronronnerie

**Cat Paradise** est un jeu de fusion et de rénovation jouable dans un navigateur. Cette version reste un site statique : aucune installation ni dépendance de build n’est nécessaire.

## Jouer

<https://guyfacteur.github.io/PitichaMerge/>

Pour lancer le jeu localement, ouvrir `index.html` dans un navigateur.

Sur téléphone, ouvrir le lien dans le navigateur puis choisir « Ajouter à l’écran d’accueil » pour installer PitichaMerge avec son icône.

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

La progression reste enregistrée dans le navigateur et le jeu reste jouable hors ligne. Après confirmation de l’e-mail et connexion, la partie est synchronisée dans le projet Supabase PitichaMerge. Si la partie locale et la partie cloud divergent, le joueur choisit laquelle garder ; l’autre copie est conservée sur l’appareil. L’export, l’import, la migration des anciennes sauvegardes et la nouvelle partie avec confirmation restent disponibles. La table game_saves n’expose que les sauvegardes du compte connecté grâce à la sécurité RLS.

Pour les e-mails de confirmation, régler dans Supabase Auth → URL Configuration :

- Site URL : https://guyfacteur.github.io/PitichaMerge/
- Additional Redirect URL : https://guyfacteur.github.io/PitichaMerge/

Le projet utilise uniquement la clé publique Supabase côté navigateur ; la table est protégée par RLS. La clé service_role ne doit jamais être ajoutée au site.

## Fichiers

- `index.html` : jeu, interface et logique de progression.
- `public/assets/` : sprites du jeu et registre JSON.
- `src/data/assetRegistry.ts` : registre typé utile pour une future version Vite.
- `dev/assets/` : viewer pour parcourir les sprites et les chaînes de fusion.
- `README_ASSETS.md` : rapport d’intégration et limites connues des assets.

Les planches originales mentionnées dans le rapport d’assets ne sont pas nécessaires pour jouer ; elles ne sont pas incluses dans cette livraison.

## Générateurs et sprites

Jardin, cuisine, atelier et panier à linge arrivent aux niveaux 5 à 8. Le cadenas individuel protège la position du générateur.

283 PNG, 277 entrées au registre, 95 clés ART_IDS. En incluant les portraits et alias ajoutés au lancement, le jeu référence 103 chemins PNG distincts. 174 chemins du registre restent en réserve. Aucun fichier référencé ne manque. La comparaison SHA-256 trouve 8 paires strictement identiques.

## Refonte · La Grande Ronronnerie

- Le plateau et les commandes partagent le même écran. Toucher un objet ouvre sa recette, avec les sprites d’origine et un raccourci vers le générateur sans production automatique.
- L’Atelier des pattes offre deux améliorations (niveaux 2 et 5), pour fusionner à la demande jusqu’à une ou trois paires libres. Les quantités requises par les commandes, y compris le contrat événementiel, restent réservées. Les fusions d’atelier comptent pour la progression mais ne déclenchent pas de combo automatique.
- Un chat du refuge laisse chaque jour un petit mot à débloquer par quatre fusions et une commande. Les mots restent dans la boîte aux lettres.
- Les sauvegardes de la version actuelle conservent leur clé et leur format ; trois champs optionnels complètent la progression. Pour héberger un aperçu indépendant, utiliser PREVIEW=true et retirer le script Supabase : aucune session ni sauvegarde de production n’est utilisée.

### À la lueur des lanternes
Le décor peint du refuge est optimisé en WebP. Les styles dans lueur.css habillent également le plateau, le carnet de recettes, la boîte aux lettres et les pages secondaires. Les coûts, recettes et sauvegardes ne sont pas modifiés.

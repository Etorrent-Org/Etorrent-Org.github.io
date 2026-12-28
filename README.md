# 7-sens.fr — applications indépendantes

Source du site public **7-sens.fr**.

## Positionnement

Des applications pour la musique et la création visuelle, avec une identité graphite et japonaise Zen Glass.

- **Visual AI Studio** : [dépôt public](https://github.com/Etorrent-Org/visual-ai-studio), MIT.
- **Infographic Lab** : [dépôt public](https://github.com/Etorrent-Org/infographic-lab), MIT.
- **Music Desk** : version autonome en conception.
- **Vinyl Desk** : version autonome en conception.

La page historique [IA Art Studio](https://7-sens.fr/ia-art-studio/) reste accessible, ainsi que sa redirection Free (https://ia-art.7-sens.fr/). Les autres pages existantes ne sont pas modifiées par la refonte de l'accueil.

## Structure active

- `index.html` : accueil 7-sens.fr ;
- `assets/zen-glass/site.css` : styles spécifiques de la vitrine ;
- `assets/zen-glass/apps.webp` : illustrations originales des quatre univers ;
- `assets/zen-glass/hero.webp` : illustration originale de l'accueil ;
- `ia-art-studio/` : page historique et redirection Free ;
- `cv/` : CV existant ;
- `sitemap.xml` : URLs publiques.

Les illustrations représentent les univers des applications, pas des captures d'écran. Aucun code du dépôt privé du design system n'est nécessaire au fonctionnement de la vitrine.

## Publication

Le workflow existant `.github/workflows/deploy-ovh.yml` publie sur OVH dans `www/` après fusion sur `main` ; une modification de `index.html` ou `assets/**` le déclenche. Les identifiants OVH restent dans les secrets GitHub Actions.

Utiliser une branche dédiée et une pull request ; vérifier les liens, images et le rendu sur ordinateur et mobile avant fusion. En cas de retour arrière, faire un revert du changement via une nouvelle pull request, sans réécrire l'historique.

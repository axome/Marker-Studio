# Marker Lab

Prototype Axome : un mini-jeu « testeur de feutres peinture ». On arrive directement dans le lab : un monstre en papier plié aux oreilles de lapin, à colorier en 3D au feutre peinture (pointes PC-1M à PC-17K, peinture qui s'épuise, secouer pour recharger, bavures, panier de feutres, rejouer, partage d'image).

Page statique, sans build : `index.html`, `vendor/three.min.js` (Three.js r128, MIT), `dessine.mp3` (frottement de la pointe, joué en boucle pendant le dessin) `secoue.mp3` (claquements de bille, un par coup de secousse) et `canard.stl` (canard du décor, 600 triangles).

## Lancer en local

```sh
python3 -m http.server 8000
```

Puis http://localhost:8000

## À savoir

- Teintes approchées, à remplacer par le nuancier officiel (`COLORS` dans `index.html`).
- Le lien de partage et le bouton « Où les trouver » sont des placeholders.
- Démo publiée via GitHub Pages (branche `main`, racine).

# Curling 3D avec three.js

Projet d'**Info3B** (Licence 2 Informatique, Université de Bourgogne, 2025-2026), réalisé en
binôme : une **mène de curling** (5 lancers par équipe) en WebGL avec [three.js](https://threejs.org/) (r95).

**[▶ Jouer dans le navigateur](https://majinzizou.github.io/L2-Info3B-Curling/)** (rien à installer)

<p align="center">
  <img src="docs/captures/maison.jpg" width="820" alt="La maison avec des pierres rouges et bleues, et le tableau des scores">
</p>

## Le jeu

Deux équipes, **rouge** et **bleue**, lancent chacune leur tour (10 lancers au total).
Avant chaque lancer, on règle la trajectoire dans le panneau en haut à droite, puis on clique
sur **« Lancer la pierre »**. La caméra suit alors la pierre, et deux balais frottent la glace devant elle.

| Type de trajectoire | Réglages |
| --- | --- |
| **Rectiligne** (`straight`) | distance (10 à 45) et angle (−4° à 4°, au-delà la pierre sort de la piste) ; une sphère orange montre le point d'arrivée |
| **Courbe** (`curved`) | trois points de contrôle déplaçables (X, Z), affichés en vert, et le point d'arrivée en orange |

<p align="center">
  <img src="docs/captures/lancer.jpg" width="820" alt="Lancer en trajectoire courbe, avec les balais et les points de contrôle">
</p>

- **Collisions** : une pierre qui en touche une autre la pousse (rebond amorti sur plusieurs images) ;
  une pierre qui sort de la piste est retirée du jeu.
- **Score** : on regarde les pierres dans la maison (rayon 1,83). L'équipe qui a la pierre la
  plus proche du centre marque 1 point par pierre plus proche que la meilleure pierre adverse.
  Le score est recalculé après chaque lancer à partir de la position des pierres ; le tableau
  garde l'historique et le résultat de la mène s'affiche après le 10e lancer.
- **Caméra** : trois points de vue prédéfinis (piste, maison, lancer) ; à la souris,
  on tourne autour de la scène, on zoome et on se déplace (OrbitControls).

## Modélisation

- **Pierres** : trois surfaces de révolution (`LatheGeometry`) dont les profils sont des courbes
  de Bézier (cubique, quadratique, cubique) **raccordées G¹**, puis un cylindre et une poignée
  (cylindre et pavé). La surface du milieu est plus claire que les deux autres, et le dessus
  et la poignée prennent la couleur de l'équipe.
- **Trajectoire courbe** : un chemin (`CurvePath`) de trois courbes de Bézier
  (quadratique, cubique, quadratique). Les points de jonction sont calculés comme des milieux, et les
  points voisins sont placés sur la même tangente, ce qui garde la courbe lisse (continuité G¹)
  quand on déplace les points de contrôle.
- **Balais** : manche (cylindre), tête (pavé) et 40 poils (cônes) ; pendant le lancer, ils se
  placent de part et d'autre de la trajectoire grâce à sa tangente et oscillent en décalé.
- **Piste et maison** : plan de glace, bordures, lignes, et cercles concentriques pour la maison.

## Lancer le projet

Le plus simple est la [version en ligne](https://majinzizou.github.io/L2-Info3B-Curling/).
En local, il n'y a rien à installer : il suffit de servir le dossier.

```bash
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Organisation

```
index.html        page du jeu (panneaux d'informations et de scores)
css/style.css     mise en forme des panneaux
js/               code du jeu, un fichier par élément
libs/             three.js r95, OrbitControls, dat.GUI
docs/captures/    captures d'écran
```

| Fichier | Rôle |
| --- | --- |
| `scene.js` | scène, caméra, rendu, lumières, contrôles |
| `piste.js`, `maison.js` | piste de glace et cible |
| `pierre.js` | modélisation des pierres (surfaces de révolution) |
| `balai.js` | modélisation des balais |
| `trajectoire.js` | trajectoires rectiligne et courbe (Bézier), points de contrôle |
| `animation.js` | lancer, déplacement de la pierre, caméra qui suit, balais |
| `collision.js` | collisions entre pierres et avec les bordures |
| `score.js` | calcul du score, tableau, équipe en tête |
| `gui.js` | panneau de réglages (dat.GUI) |
| `variables.js`, `init.js` | état global du jeu et démarrage |

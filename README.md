# TD-Python-AICE-Les-toits-au-soleil
# Bâtiments ensoleillés

Résolution en Python d’un exercice consistant à déterminer le nombre de toits ensoleillés lorsque la lumière arrive depuis l’Ouest.

## Énoncé

On dispose d’une matrice représentant un plateau vu du dessus.

Chaque nombre représente la hauteur d’un bâtiment :

- `0` représente une case vide ;
- une valeur comprise entre `1` et `100` représente la hauteur d’un bâtiment ;
- les bâtiments sont éclairés depuis l’Ouest ;
- un bâtiment peut faire de l’ombre aux bâtiments situés à sa droite ;
- un toit est considéré comme ensoleillé si le rayon lumineux le touche exactement ;
- seuls les bâtiments non vides sont comptabilisés.

La matrice peut être rectangulaire et respecter les contraintes suivantes :

- entre `1` et `100` lignes ;
- entre `1` et `100` colonnes ;
- hauteur de chaque case comprise entre `0` et `100`.

## Exemple

```python
board = [
    [4, 1, 1, 2],
    [0, 3, 1, 1],
    [2, 2, 0, 1],
]

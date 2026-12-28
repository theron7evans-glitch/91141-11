# Giant Doors 1.2.0 (Minecraft 1.21.1, Fabric, Java 21)

Pas encore compilé ni testé en jeu.

## Compiler
Windows : `gradlew.bat build` ; Linux/macOS : `./gradlew build`.
JAR : `build/libs/giant-doors-1.2.0.jar`.

## Installer
Fabric Loader 1.21.1, puis dans `mods/` : ce JAR et Fabric API 1.21.1.

## Utiliser (mode Créatif)
1. Construire la porte. `/giantdoors give` (opérateur) ou onglet Giant Doors.
2. Door Selector, clic dans le vide : choisir 90°, 45° fin ou 45° plein.
3. Clic droit sur un coin puis sur l'opposé : les blocs sont AJOUTÉS à la sélection.
4. Block Picker : clic droit pour ajouter ou retirer des blocs.
5. Block Picker, accroupi + clic droit : créer la porte, l'interface s'ouvre.
6. Associer les contrôleurs, alimenter en Redstone.

Modifier une porte : ouvrir son interface (porte fermée), « Modifier les blocs », retoucher, valider au Block Picker.
Annuler (la porte reste inchangée) : accroupi + clic au Selector, ou clic gauche au Block Picker.

## 45°
La largeur compte les colonnes en diagonale (10 colonnes = environ 14 blocs de long).
Fin : les blocs se touchent par les arêtes. Plein : un bloc de plus entre deux colonnes.

## Limites de taille
`config/giantdoors.properties` (défauts : max_blocks=20000, max_dimension=384).
Un fichier déjà créé garde ses anciennes valeurs (2000 / 64) : le modifier ou le supprimer.
Les très grandes portes créent une entité par bloc pendant le mouvement : risque de ralentissements.

## Nouveautés 1.1.0
- Plusieurs contrôleurs par porte : « Associer des contrôleurs », cliquer sur chacun, accroupi + clic pour finir.
- Block Picker : clic droit pour ajouter ou retirer un bloc, accroupi + clic droit pour créer la porte, clic gauche pour annuler.

## Limites connues
- 45° plein, largeur 3 : le battant ne pivote que dans un sens (inverser le sens).
- Les battants pivotent de 90° uniquement.
- Épaisseur d'une porte à battants : au plus la moitié de sa largeur.
- Vertical et coulissant : l'espace d'arrivée doit être vide (prévoir une cavité).
- Pendant le mouvement, la porte n'a pas de collision.
- Coffres, panneaux, bannières et têtes sont invisibles pendant le mouvement (contenu conservé).
- Sable, gravier et blocs indestructibles sont refusés.
- Arrêt brutal (crash) pendant une animation : faire une sauvegarde du monde avant les tests.

## À tester
- [ ] Les trois modes, ouverture puis fermeture
- [ ] Porte de largeur impaire et d'épaisseur 2 ou plus
- [ ] Escaliers et dalles orientés après rotation
- [ ] Coffre rempli dans la porte
- [ ] Bouton et plaque : une seule action par appui
- [ ] Quitter puis rouvrir le monde, porte ouverte et en mouvement
- [ ] Multijoueur

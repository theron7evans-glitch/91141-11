# 1.2.0

## Modifications
- Orientation 45° : rectangle diagonal (fin ou plein), battant et coulissant adaptés ; vertical inchangé.
- Sélection unique : Door Selector et Block Picker modifient la même liste, sauvegardée par joueur dans le monde.
- CHANGEMENT DE COMPORTEMENT : le 2e clic du Selector ne crée plus la porte, il remplit la sélection ;
  la validation se fait au Block Picker (nécessaire pour pouvoir retoucher avant création).
- Interface : bouton d'orientation, « Modifier les blocs », libellés de sens pour les diagonales.
- Aperçu : contour de chaque bloc (remplace les particules).
- Ajout de /giantdoors give (absente de l'archive d'origine).
- Limites par défaut : 20000 blocs, 384 par côté, distance 384.
- Compilation automatique GitHub Actions (.github/workflows/build.yml).

## Tests réellement effectués
- tests/run.sh : géométrie 45° (largeurs 1 à 40), 4 diagonales, rotation, pivot d'animation, coulissant,
  vertical, aller-retour de sauvegarde, et comparaison à 90° avec l'ancienne classe Door.
  Utilise des substituts des classes Minecraft.
- Analyse syntaxique javac du mod, clés de langue fr/en.

## Non effectués
Compilation Gradle, lancement de Minecraft, tous les tests en jeu (création, outils, aperçu,
animations, contrôleurs, redstone, redémarrage, multijoueur). Aucun JAR fourni.

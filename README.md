# La Ruche Infinie

Un jeu incrémental (idle game) sur le thème des abeilles, en un seul fichier HTML, sans dépendance. Ouvrez `index.html` dans un navigateur pour jouer.

## Progression

Le jeu est conçu pour durer des jours, avec plusieurs boucles de prestige. Sur une simulation sans fleurs dorées ni jardin (3 clics par seconde pendant 2 h, puis aucun clic) : 1 million de gouttes en ~25 min, 1 milliard en ~2 h, 1 000 milliards en ~15 h, et la production augmente encore au-delà de 60 h.

## Mécaniques

- **Récolte manuelle** : cliquez sur le rayon. Les améliorations des ouvrières et la série « Mille antennes » renforcent les clics, et la série « Toucher de miel » ajoute 1 % de la production par seconde à chaque clic.
- **Colonie** : 18 bâtiments, de l'abeille ouvrière à la ruche-monde. Prix +15 % par achat ; achat ×1/×10/×100/Max et vente (remboursement de 25 %).
- **Améliorations** (plus de 300) :
  - 13 paliers par bâtiment (×2 à 1, 5, 25, 50, 100… 500 exemplaires) ;
  - « Mille antennes » : +0,1 par bâtiment non-ouvrière pour les ouvrières et les clics, puis ×5, ×10, ×20… ;
  - alliances des butineuses : bâtiment ×2 et butineuses +1 % par bâtiment de ce type ;
  - 30 variétés de miel (+5 à +10 % de production) ;
  - nourrices : convertissent le nectar des succès en production ;
  - améliorations des fleurs dorées.
- **Succès et nectar** : 240 succès, chacun donne 4 % de nectar. Les 8 améliorations « Nourrices » multiplient la production selon le nectar.
- **Fleurs dorées** : nectar chanceux, frénésie (×7), floraison (+10 % par bâtiment d'un type), ruée sucrée (clics ×777), méga frénésie (production ×777 pendant 15 s, rare), cascade de nectar, tempête de fleurs, cristal de miel. Les effets se cumulent.
- **Cristaux de miel** (dès 1 milliard récolté) : un toutes les 3 h, même hors ligne. Ils servent à monter les bâtiments de niveau (+1 % par niveau).
- **Jardin** (Champ de lavande niveau 1) : 11 plantes à découvrir par croisement de plantes voisines, chacune avec son effet (production, clics, fleurs dorées, prix), et une mauvaise herbe à arracher. Le jardin s'agrandit avec le niveau du Champ de lavande.
- **Essaimage** (prestige) : gelée royale = racine cubique du miel total / 1 milliard. Chaque gelée donne +1 % de production à vie. Il y a 20 trésors royaux en arbre (clics, départ rapide, hors ligne, réductions, jardin, cristaux, abeille gardienne…).

## Sauvegarde

Sauvegarde automatique toutes les 10 s dans le navigateur, progression hors ligne (25 % pendant 6 h de base, jusqu'à 100 % pendant 72 h avec les trésors royaux), export et import par code, notation scientifique en option.

## Mode admin (tests)

Un onglet « Admin » caché s'affiche si l'on touche ou clique 7 fois de suite (en moins de 3 secondes) le titre « La Ruche Infinie », ce qui marche aussi sur téléphone. On peut aussi taper `ruche-admin` au clavier (hors champ de texte) ou ajouter `#admin` à l'adresse de la page. Il propose :

- clic automatique (1 à 50 clics par seconde) ;
- achat automatique des améliorations (les moins chères d'abord) ;
- achat automatique des bâtiments : l'automate simule l'achat de chaque bâtiment pour mesurer le vrai gain de production (bonus de Mille antennes et des alliances compris), vise celui qui a le meilleur score (temps pour réunir le prix + temps de remboursement), et achète au passage tout bâtiment qui coûte moins de 1 % de cet objectif, pour qu'aucun ne soit laissé de côté ;
- capture automatique des fleurs dorées ;
- accélération du temps (×1, ×10, ×100, ×1000) ;
- raccourcis : +1 h de production, faire apparaître une fleur dorée, déclencher une méga frénésie, +10 cristaux, +100 gelées royales.

Une partie où ces outils ont servi est marquée « Partie de test » dans les statistiques. Le jeu tourne entièrement dans le navigateur : ce mode est caché, pas protégé, et quelqu'un qui lit le code peut le trouver.

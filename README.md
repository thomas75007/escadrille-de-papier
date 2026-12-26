# Escadrille de papier

Mini-jeu de bataille d'avions en papier, vu de dessus, dans une salle de classe. Tout le jeu tient dans `index.html`, sans installation ni compilation. Seul le duel contre un ami utilise un second fichier, `vendor/peerjs.min.js`.

Jouer en ligne : https://thomas75007.github.io/escadrille-de-papier/

## Lancer le jeu

Ouvrir `index.html` dans un navigateur récent, sur ordinateur ou téléphone. Une connexion sert uniquement à charger les polices Google Fonts ; sans elle, le jeu utilise des polices de remplacement.

## Modes

- **Escadrilles** : des vagues d'ennemis, avec un boss en origami toutes les cinq vagues : la Grue, la Grenouille, le Crabe, la Pieuvre et le Dragon. Après la vague 25, ils reviennent plus forts en mode sans fin. La liste des boss vaincus se consulte depuis l'accueil. On peut reprendre au début du dernier groupe de cinq vagues atteint (1, 6, 11, 16, 21…) ou recommencer à la première.
- **Duel contre un as** : un contre un en vol libre face à cinq as (Citron, Flamant, Piment, Carreau, Le Major). Battre un as débloque le suivant.
- **Duel contre un ami** : un contre un entre deux téléphones, avec un pseudo et un code de partie. Trois rounds, un point par avion abattu, round décisif en cas d'égalité. Toutes les armes sont débloquées, avec 2 crayons et 1 bombe par round.

## Commandes

| Action | Tactile | Clavier |
|---|---|---|
| Piloter | Glisser le doigt | Flèches ou ZQSD |
| Changer d'arme | Boutons du bas | 1, 2, 3 |
| Bombe à encre | Bouton Bombe | Espace |
| Pause | Bouton pause | P ou Échap |
| Son | Bouton son | M |

Le tir est automatique. La souris permet aussi de piloter.

## Armes

Les points se cumulent dans les deux modes et débloquent les armes.

| Arme | Déblocage | Effet |
|---|---|---|
| Trombones | Dès le début | Tir rapide, munitions illimitées |
| Boulettes | 1 500 points | Tir en éventail |
| Crayons | 4 000 points | Tête chercheuse, 3 au départ, 6 au maximum ; enlève 55 % de la résistance d'un as en duel et 55 points en mode Escadrilles |
| Bombe à encre | 8 000 points | Efface les tirs ennemis, aveugle l'as en duel |

Un tir ennemi suffit à détruire un crayon en vol, sauf les tirs de boss, qu'il traverse. En duel, les obstacles l'arrêtent aussi. Carreau peut lancer un crayon par duel, Le Major deux.

## Modifier les réglages

Dans le script de `index.html` :

- `LOCKS` : seuils de déblocage des armes
- `WEAPONS` : cadence et munitions maximales
- `FOES` : ennemis et boss du mode Escadrilles (attaques des boss dans `act`, dessins dans `facets`)
- `ACES` : adversaires du mode Duel contre un as
- `MAPS` : obstacles de chaque arène
- `RES` et `PEN` : résistance des joueurs et vol des crayons dans le duel contre un ami

## Essai du Dragon

Ajouter `?test=dragon` à l'adresse mène directement au dernier boss, sans effet sur la progression. `GAP` règle la largeur de la brèche dans son souffle.

## Sauvegarde

La progression est enregistrée dans le navigateur (`localStorage`). Elle ne suit pas d'un appareil à l'autre.

## Duel contre un ami : connexion

Les téléphones communiquent en direct grâce à [PeerJS](https://peerjs.com) 1.5.5 (licence MIT, copie dans `vendor/`). Son serveur public sert à la mise en relation. Chaque téléphone décide des coups qu'il reçoit : le mode est prévu pour jouer entre amis, sans protection contre la triche.

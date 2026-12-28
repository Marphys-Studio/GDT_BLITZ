<p align="center"><img src="assets/logo.png" alt="Logo de GDT Blitz" width="140"></p>

# GDT Blitz

**La guerre de territoires en version rapide, jouée entre amis sur la carte d'un continent : Europe, Afrique, Amériques, Asie ou Moyen-Orient, ou sur celle de la Lorraine.**

GDT Blitz est un jeu de stratégie multijoueur de 2 à 6 joueurs, par Marphys Studio. Un PC sert de table de jeu : il affiche la carte et arbitre la partie, sans jouer. Chaque joueur prend son téléphone, scanne un QR code et dirige son pays depuis le navigateur. Il n'y a rien à installer.

<p align="center"><img src="assets/partie-hote.png" alt="Écran de l'hôte en pleine partie : la carte de l'Europe partagée entre quatre pays, des provinces malades, un nuage de gaz, la liste des joueurs et la régie" width="800"></p>

## Une partie

1. L'hôte ouvre un salon et choisit la taille de la carte : simple (environ 100 provinces) ou détaillée (environ 300).
2. Les joueurs rejoignent avec le QR code, le lien ou le code du salon, choisissent leur nom de pays, leur couleur et leur avatar.
3. Les joueurs votent pour la carte ; une égalité se joue à la roulette. Puis une roue tire l'ordre de passage. Chacun fonde sa capitale sur une province libre.
4. À chaque tour, on dépense ses points de moral pour s'étendre, attaquer, bâtir ou soigner, jusqu'à la victoire.

Une partie de test en accéléré, un instantané par tour, comme le jeu la montre à la fin. En orange à points rouges, la Bobinite ; en vert pâle, les nuages de gaz ; en gris, les zones bombardées :

<p align="center"><img src="assets/timelapse.gif" alt="Timelapse d'une partie à quatre pays : de quatre capitales au tour 0 jusqu'à l'hégémonie du pays jaune au tour 38" width="600"></p>

<p align="center">
  <img src="assets/partie-telephone.png" alt="Vue d'un joueur sur téléphone : la carte et les actions du tour" width="260">
  &nbsp;
  <img src="assets/points-roulette.png" alt="Points roulette : les points et les bonus de chaque pays, avant de choisir une cible" width="260">
  &nbsp;
  <img src="assets/evenement.png" alt="La Bobinite se déclare : l'annonce avec son image, et les provinces malades en orange sur la carte" width="260">
</p>

## Ce qu'on y trouve

- **Des combats à la roulette**, une part par point de chaque camp, avec infrastructures militaires, percées et contre-attaques. « Points roulette » montre ses chances avant d'attaquer.
- **La chute des capitales** : une roue décide si le pays vaincu se rend et cède une partie de son territoire. Plus une capitale tombe souvent, plus le pays est prêt à céder.
- **Des événements mondiaux** : Âge d'Or, Guerre Totale, Crise Diplomatique, révoltes et révolutions.
- **Des maladies** : la Bobinite gagne les provinces de proche en proche, et l'on se soigne entre alliés. La Marcolite arrive par bateau, affaiblit tout un pays et passe par les pactes, jusqu'à la quarantaine.

  <img src="assets/bobinite.png" alt="La Bobinite : une tête orange à lunettes, encadrée de rouge" width="90"> &nbsp; <img src="assets/marcolite.png" alt="La Marcolite : une carte des routes commerciales de l'Atlantique" width="90">

- **L'ère nucléaire** : des bombes imprécises, des zones inhabitables qui se résorbent avec le temps, et des nuages de gaz que le vent pousse sur la carte.
- **La diplomatie** : pactes d'armistice, trahisons, capitulation, et le Palais du Soucieux où l'on vote la paix.
- **Le Lore**, un salon de discussion où les pays écrivent l'histoire de la guerre pendant la partie.
- **Le mode chaos** : tous les événements dès le premier tour.
- **Un palmarès** en fin de partie : 50 distinctions, la moitié sérieuses, la moitié pour rire. La plus difficile de chaque pays s'affiche en premier.
- **Le film et la carte de la guerre** : un timelapse à exporter en vidéo, avec les maladies et les nuages de gaz, et une carte des provinces qui ont le plus changé de mains.
- **Un classement général** : victoires, points et records de toutes les parties, avec un pseudo protégé par un code.
- **Des conseils aux nouveaux joueurs**, affichés une seule fois, au moment où ils servent.

<p align="center"><img src="assets/salon.png" alt="Le salon avant la partie : la carte détaillée, le code du salon, le QR code et le mode chaos" width="800"></p>

<p align="center"><img src="assets/heatmap.png" alt="Carte de fin de partie : du jaune au noir, le nombre de fois où chaque province a changé de mains" width="600"></p>

## Comment gagner

La guerre peut finir de quatre façons. Quand aucun pays ne gagne d'un coup, les points décident : provinces tenues à la fin, moyenne sur la partie, capitales détruites, capitulations reçues, survie, et le Panthéon pour le pays le plus décoré. Les cartes ci-dessous sont des exemples reconstitués à partir d'une partie de test.

| | |
|:---:|:---:|
| **Hégémonie** : un pays tient 60 % des provinces habitables. | **Décimation** : tous les autres pays sont tombés. |
| <img src="assets/fin-hegemony.png" alt="Fin par hégémonie : un pays rouge couvre l'essentiel de l'Europe" width="400"> | <img src="assets/fin-decimation.png" alt="Fin par décimation : toute la carte est rouge" width="400"> |
| **Armistice** : l'hôte arrête la guerre, ou toutes les nations signent la paix au Palais du Soucieux. Les points décident. | **Anéantissement** : plus aucun pays debout, la guerre nucléaire a tout rasé. Les points décident. |
| <img src="assets/fin-armistice.png" alt="Fin par armistice : trois pays se partagent encore la carte" width="400"> | <img src="assets/fin-annihilation.png" alt="Fin par anéantissement : des zones nucléaires grises et des terres vides" width="400"> |

## Les règles

Les règles complètes sont dans [REGLES.md](REGLES.md).

## Le code

Le code source du jeu n'est pas public. Ce dépôt présente le jeu et ses règles.

## Crédits

- Régions de la carte : © EuroGeographics pour les limites administratives, d'après Eurostat GISCO (NUTS 1 à 3).
- Communes de Lorraine : IGN, via geo.api.gouv.fr ; ses rivières : BD Topage, Sandre. Licence Ouverte.
- Provinces d'Afrique, des Amériques, d'Asie, du Moyen-Orient, d'Ukraine, de Biélorussie, de Moldavie, de Bosnie-Herzégovine et du Kosovo, et fond de carte : Natural Earth, domaine public.
- Jeu et visuels : Marphys Studio. Tous droits réservés.

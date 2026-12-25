# YOURI · Quantum Shift 7.6

Un jeu d'arcade en pixel art pour une ou deux personnes. Le jeu, les graphismes, les polices et le son tiennent dans `index.html`. Aucun paquet à installer, aucune compilation à faire.

## Jouer

- Sur ordinateur, ouvrir `index.html` dans le navigateur. Sur iPhone, utiliser le lien du site dans Safari.
- Utiliser les flèches, ZQSD ou WASD pour se déplacer. Espace valide et déclenche l'élan. Le premier lancement inclut un tutoriel.
- Sur téléphone, utiliser le joystick ou les flèches tactiles. Dans les labyrinthes, maintenir la direction du virage un peu avant l’ouverture. Si le geste arrive juste après, la boule se recentre sur le passage demandé. À deux, les commandes apparaissent au départ.
- Si le double de Youri apparaît dans un labyrinthe, attrape-le pour gagner 5 % de vitesse jusqu'à la fin de la partie. En duo, un seul joueur doit l'attraper pour en faire profiter les deux.
- Pendant les deux vagues de FPEU, esquive les messages et tapote deux à trois fois par seconde, même pendant la recharge. Utilise Espace, Entrée pour le deuxième joueur, A ou Croix à la manette, ou le bouton TAPOTE sur téléphone. La résistance est commune. À zéro, il faut recommencer la vague. Chaque onde se recharge toute seule. Quand elle est prête, le prochain appui étourdit les doubles proches marqués par des coins dorés.
- Chaque navigateur garde sa propre progression et les meilleurs scores par difficulté, en solo et en duo. Les données restent sur cet appareil. La version statique ne propose ni réservation de pseudo ni classement partagé.

## Héberger avec GitHub Pages

1. Placer les fichiers décompressés à la racine de la branche `main` du dépôt. Garder le nom `index.html` et le fichier vide `.nojekyll`.
2. Dans **Settings → Pages**, sous **Build and deployment**, sélectionner **Deploy from a branch**.
3. Choisir **main** et **/(root)** puis **Save**. Le lien affiché par GitHub Pages ouvre le jeu.
4. Pour mettre à jour le jeu, remplacer `index.html` sur la même branche. Garder la même adresse permet de retrouver les sauvegardes du navigateur.

Avant une publication publique, vérifier que les prénoms, les souvenirs et les extraits sonores peuvent être partagés avec le public visé. Les fonctions de test accessibles par pseudo font partie du jeu et n'accordent aucun droit sur le dépôt.

[Documentation GitHub Pages](https://docs.github.com/fr/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Sources du quiz

- [Téléportation quantique, IBM Quantum Learning](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/entanglement-in-action/quantum-teleportation)
- [Oscillateur harmonique, Pieter Kok](https://phys.libretexts.org/Bookshelves/Quantum_Mechanics/Advanced_Quantum_Mechanics_%28Kok%29/13%3A_The_Schrodinger_Equation/13.5%3A_The_Simple_Harmonic_Oscillator)
- [Hydrogène et orbitales, OpenStax](https://phys.libretexts.org/Bookshelves/University_Physics/University_Physics_%28OpenStax%29/University_Physics_III_-_Optics_and_Modern_Physics_%28OpenStax%29/08%3A_Atomic_Structure/8.0A%3A_8.A%3A_Atomic_Structure_%28Answers%29)
- [Puits infini, UC Davis](https://phys.libretexts.org/Courses/University_of_California_Davis/UCD%3A_Physics_9D__Modern_Physics/8%3A_One-Dimensional_Models/8.2%3A_Particle-in-a-Box%2C_Part_2)
- [Inégalité de Bell et borne de Tsirelson, Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/bell-theorem/)

Les crédits et mentions de licence des extraits vocaux sont conservés dans le HTML.

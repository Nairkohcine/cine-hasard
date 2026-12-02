**Ciné-Hasard**

Une roulette de loto vintage qui tire au hasard un film de ta watchlist Letterboxd. Quand tu ne sais pas quoi regarder, laisse le hasard choisir.

Essayer le site : https://nairkohcine.github.io/cine-hasard/

**Comment ça marche ?**

Importe ta watchlist Letterboxd (voir ci-dessous).

Clique sur Tirer un film : la roulette tourne, une boule tombe et s'ouvre, et un ticket de ciné sort avec le titre et l'année du film.

Clique sur Voir sur Letterboxd pour ouvrir la fiche du film, ou sur Relancer si le film ne te tente pas.

**Exporter sa watchlist depuis Letterboxd :**

Connecte-toi sur letterboxd.com.
Ouvre Settings → Data (onglet Import & Export), ou va directement sur https://letterboxd.com/settings/data/.
Clique sur Export Your Data : un fichier .zip se télécharge.
Décompresse-le et repère le fichier watchlist.csv.
Sur Ciné-Hasard, clique sur Ma watchlist, puis choisis watchlist.csv ou colle son contenu, et clique sur Enregistrer.
Tu peux aussi coller simplement une liste de titres, un par ligne, avec l'année entre parenthèses si tu veux, par exemple Perfect Days (2023).

**Vie privée :**

Ta watchlist reste dans ton navigateur (stockage local). Elle n'est envoyée nulle part et n'apparaît pas dans ce dépôt. Chaque visiteur importe sa propre liste.

**Langues :**

Français, English, Español, Deutsch, Italiano, Português, 日本語 et العربية (écriture de droite à gauche comprise). Le sélecteur de langue se trouve en haut de la page.

Pour ajouter une langue, il suffit de copier un bloc de traduction dans les objets L et H du fichier index.html et de traduire les textes.

**Technique :**

Une seule page HTML, sans framework ni étape de compilation : HTML, CSS et JavaScript dans index.html. Les polices Limelight et Courier Prime (licence SIL OFL) sont chargées depuis Google Fonts. Si elles ne se chargent pas, le site utilise des polices de secours.

Pour le publier toi-même, copie index.html et og-image.png dans un dépôt GitHub et active GitHub Pages (Settings → Pages → branche main, dossier / (root)).

**Mention :**

Ciné-Hasard est un site indépendant, non affilié à Letterboxd. Letterboxd est une marque de ses propriétaires respectifs.

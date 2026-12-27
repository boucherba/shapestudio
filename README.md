# 🎨 ShapeStudio

![ShapeStudio — atelier de dessin vectoriel](assets/preview.png)

**[🚀 Ouvrir gratuitement ShapeStudio](https://boucherba.github.io/shapestudio/)**

**ShapeStudio** est un logiciel de dessin vectoriel en ligne, gratuit, conçu pour créer des illustrations manuellement à partir de formes géométriques simples.

Il permet de composer des personnages, des véhicules, des animaux, des objets, des pictogrammes et des illustrations cartoon en assemblant, modifiant et superposant des formes.

L'application est réalisée en **HTML, CSS, JavaScript et SVG**, fonctionne directement dans le navigateur et ne nécessite ni serveur applicatif, ni base de données, ni installation de bibliothèque.

> **Vous êtes l'artiste.** ShapeStudio ne génère pas d'images par intelligence artificielle et ne propose pas de dessins préfabriqués imposés. Chaque illustration commence sur une toile vierge.

## ✨ Fonctionnalités principales

| Fonctionnalité | Description |
| --- | --- |
| 🖊️ Dessin géométrique | 12 outils de création : rectangle, carré, rectangle arrondi, cercle, ellipse, triangle, polygone, ligne, courbe, forme libre, étoile et cœur. |
| 🎨 Styles | Remplissage, contour, palette personnalisable, épaisseur, opacité et arrondi. |
| 📐 Transformations | Déplacement, redimensionnement, rotation et valeurs numériques précises. |
| 🧩 Composition | Sélection multiple, duplication, suppression, calques, superposition et alignement. |
| 🔍 Plan de travail | Grille, aimantation, zoom, déplacement de la vue et dimensions du document. |
| ↩️ Historique | Annuler, rétablir, copier et coller avec les raccourcis clavier. |
| 💾 Projets | Sauvegarde locale, téléchargement et réouverture des fichiers projet JSON. |
| 📤 Export | PNG avec fond transparent ou coloré, échelle réglable et SVG vectoriel. |
| 📱 Interface responsive | Adaptation aux ordinateurs, tablettes et smartphones. |
| 🌐 Partage | Métadonnées Open Graph et bannière pour les aperçus de liens Discord et les réseaux compatibles. |
| 🔒 Fonctionnement local | Sans compte, sans base de données, sans génération d'images par IA. |

## Sommaire

- [Installation rapide](#installation-rapide)
- [Interface](#interface)
- [Outils de dessin](#outils-de-dessin)
- [Personnalisation des formes](#personnalisation-des-formes)
- [Transformation et sélection](#transformation-et-sélection)
- [Calques, superposition et alignement](#calques-superposition-et-alignement)
- [Navigation sur la toile](#navigation-sur-la-toile)
- [Historique et raccourcis](#historique-et-raccourcis)
- [Enregistrement et ouverture des projets](#enregistrement-et-ouverture-des-projets)
- [Exportation PNG et SVG](#exportation-png-et-svg)
- [Exemple de création manuelle](#exemple-de-création-manuelle)
- [Utilisation sur tablette et smartphone](#utilisation-sur-tablette-et-smartphone)
- [Publication sur GitHub Pages](#publication-sur-github-pages)
- [Organisation du projet](#organisation-du-projet)
- [Aperçu de partage](#aperçu-de-partage-discord-et-réseaux-sociaux)
- [Confidentialité et limites](#confidentialité-et-limites)
- [Dépannage](#dépannage)

## Installation rapide

1. Décompressez l'archive ShapeStudio.
2. Placez les fichiers extraits dans un même dossier.
3. Ouvrez `index.html` dans un navigateur moderne.
4. Commencez à dessiner.

Aucun gestionnaire de paquets, aucune commande de compilation et aucun abonnement ne sont nécessaires. Les fichiers peuvent aussi être hébergés sur un site statique, notamment GitHub Pages.

## Interface

L'interface en français est organisée autour de la création.

| Zone | Description |
| --- | --- |
| Barre supérieure | Nom du dessin, annulation, rétablissement, enregistrement et export. |
| Barre d'outils | Sélection, déplacement de la vue et outils de création des formes. |
| Plan de travail | Grande toile blanche sur laquelle les formes sont dessinées et sélectionnées. |
| Panneau Propriétés | Couleurs, contour, transparence, arrondi, dimensions, position, rotation, alignement et ordre. |
| Palette | Couleurs prédéfinies, vives ou pastel, avec possibilité de choisir une couleur personnalisée. |
| Calques | Liste des formes du dessin, de la plus proche à la plus éloignée. |
| Barre inférieure | État de l'éditeur, nombre de formes et commandes de zoom. |
| Section Document | Taille du plan de travail, couleur de fond et ouverture d'un fichier projet. |

Le design est destiné à rester clair, ludique et agréable, tout en laissant la plus grande place possible à l'illustration.

## Outils de dessin

ShapeStudio propose douze outils de création et deux outils de manipulation.

| Outil | Fonction | Raccourci |
| --- | --- | --- |
| Sélection | Sélectionner, déplacer et transformer une forme. | V |
| Main | Déplacer la vue sans déplacer les formes. | H |
| Rectangle | Dessiner un rectangle à angles droits, modifiables ensuite. | R |
| Carré | Dessiner un carré aux proportions égales. | Q |
| Arrondi | Dessiner un rectangle aux coins arrondis. | U |
| Cercle | Dessiner un cercle en conservant ses proportions. | C |
| Ellipse | Dessiner une forme ovale. | E |
| Triangle | Dessiner un triangle. | T |
| Polygone | Dessiner un polygone régulier, avec un nombre de côtés réglable de 3 à 20. | P |
| Ligne | Dessiner une ligne droite. | L |
| Courbe | Dessiner une courbe et ajuster sa courbure. | B |
| Forme libre | Tracer un chemin à main levée avec la souris, le doigt ou un stylet. | F |
| Étoile | Dessiner une étoile à cinq branches. | S |
| Cœur | Dessiner une forme en cœur. | — |

### Créer une forme

1. Choisissez un outil de dessin.
2. Cliquez sur la toile pour créer une forme de taille prédéfinie, ou faites glisser le pointeur pour définir ses dimensions.
3. Relâchez le pointeur. La nouvelle forme est sélectionnée automatiquement.
4. Modifiez la forme dans le panneau Propriétés ou à l'aide des poignées de sélection.

Maintenir **Maj** pendant le tracé permet de contraindre les proportions de plusieurs outils, notamment les rectangles et les ellipses.

L'outil **Forme libre** capture un tracé continu. Pour obtenir une forme fermée pouvant être remplie, rapprochez la fin du tracé de son point de départ. Un tracé ouvert est créé sans remplissage.

## Personnalisation des formes

Une forme peut être modifiée à tout moment sans être pixellisée.

### Couleur de remplissage

Le remplissage correspond à la couleur intérieure de la forme.

- Cliquez sur le sélecteur de couleur pour choisir une couleur personnalisée.
- Utilisez la palette prédéfinie pour appliquer rapidement une couleur.
- Cliquez sur le bouton **∅** pour retirer le remplissage et conserver uniquement le contour.

### Contour

Le contour définit la ligne qui entoure une forme.

- Sélectionnez une couleur de contour.
- Réglez son épaisseur de **0 à 80 px**.
- Retirez le contour avec le bouton **∅**.

Les réglages par défaut utilisent un contour sombre de 4 px et un remplissage orangé pastel. Ces valeurs sont personnalisables.

**Conseil cartoon :** combinez des contours noirs ou très foncés de 3 à 6 px avec des couleurs pastel et quelques couleurs vives.

### Palette de couleurs

La palette propose seize couleurs prédéfinies : blanc, noir, jaunes, roses, violets, verts, bleus et autres teintes pastel.

Le bouton situé près du libellé Palette permet de choisir si les couleurs de la palette s'appliquent au **remplissage** ou au **contour**.

### Opacité

Le curseur d'opacité permet de régler la transparence d'une forme de **0 à 100 %**.

- 100 % : forme entièrement visible.
- 50 % : forme semi-transparente.
- 0 % : forme invisible, mais toujours présente dans les calques.

Cette fonctionnalité permet notamment d'ajouter des vitres semi-transparentes, des reflets ou des ombres plates.

### Coins arrondis

Le réglage Arrondi permet d'adoucir les angles des rectangles, carrés et rectangles arrondis.

La valeur peut être comprise entre 0 et 500 px ; l'arrondi effectivement dessiné est limité par la taille de la forme.

### Réglages spécifiques

- **Polygone :** sélectionnez le nombre de côtés (de 3 à 20).
- **Courbe :** ajustez la courbure pour modifier la direction et l'amplitude de la ligne.

Les réglages proposés sans sélection servent de style de départ pour les nouvelles formes, sous réserve des paramètres propres à l'outil choisi. Les couleurs, le contour et l'opacité peuvent aussi être appliqués à plusieurs formes sélectionnées.

## Transformation et sélection

### Sélectionner

Choisissez l'outil Sélection, puis cliquez sur une forme ou sur son entrée dans la liste des calques.

Sur ordinateur, maintenez **Maj** pour sélectionner ou désélectionner plusieurs formes.

### Déplacer

Faites glisser une forme sélectionnée avec la souris ou le doigt. Vous pouvez également saisir les coordonnées X et Y dans le panneau Transformation.

Les coordonnées X et Y correspondent au **centre de la forme** dans l'espace du plan de travail.

Avec les flèches du clavier, déplacez la sélection de 1 px à la fois, ou de 10 px en maintenant Maj.

### Redimensionner

Utilisez les poignées situées autour de la forme sélectionnée.

- Les poignées d'angle ajustent la largeur et la hauteur.
- Les poignées latérales ajustent un seul axe.
- Maintenez Maj pour conserver les proportions d'une forme pendant le redimensionnement.
- Les champs L et H permettent de saisir précisément la largeur et la hauteur.

Les carrés et les cercles conservent leurs proportions.

### Faire pivoter

Utilisez la poignée de rotation située au-dessus de la sélection, ou renseignez un angle précis en degrés dans le champ Rotation.

Maintenir Maj pendant la rotation permet d'utiliser des pas de 15°.

### Dupliquer, copier et supprimer

- **Dupliquer** : crée une copie légèrement décalée, avec les mêmes propriétés.
- **Copier / Coller** : copies internes à l'éditeur, accessibles par les raccourcis clavier.
- **Supprimer** : retire la sélection du document.

Le déplacement, la duplication, la suppression et les changements d'apparence peuvent être appliqués à plusieurs formes. Les poignées de taille et de rotation ainsi que les champs géométriques concernent une forme sélectionnée individuellement.

## Calques, superposition et alignement

### Gérer la superposition

Chaque forme constitue un élément distinct dans la liste des calques. L'ordre des calques détermine quelles formes apparaissent devant ou derrière les autres.

| Commande | Effet |
| --- | --- |
| Tout devant | Place les formes sélectionnées au-dessus des autres. |
| Avancer | Remonte les formes sélectionnées d'un niveau. |
| Reculer | Descend les formes sélectionnées d'un niveau. |
| Tout derrière | Place les formes sélectionnées sous les autres. |

Ces commandes sont particulièrement utiles pour assembler un personnage, un véhicule ou un objet composé de plusieurs éléments.

### Aligner les formes

Les commandes d'alignement permettent d'aligner sur :

- le bord gauche ;
- le centre horizontal ;
- le bord droit ;
- le bord supérieur ;
- le centre vertical ;
- le bord inférieur.

Une forme seule s'aligne par rapport au plan de travail. Plusieurs formes sélectionnées s'alignent par rapport à la zone occupée par l'ensemble de la sélection.

## Navigation sur la toile

### Taille du document

La taille initiale du document est de **960 × 640 px**.

Dans la section Document, réglez la largeur et la hauteur entre **100 et 4 000 px**.

Choisissez aussi la couleur du fond du plan de travail. Elle pourra être conservée lors de l'exportation.

### Zoom

Les boutons + et − ainsi que le curseur règlent le zoom entre **10 et 250 %**.

- Cliquez sur le pourcentage pour revenir à 100 %.
- Utilisez le bouton d'ajustement à l'écran pour centrer le plan de travail à une taille adaptée.
- Sur ordinateur, Ctrl/⌘ + molette permet de zoomer autour du pointeur.
- Sur écran tactile, effectuez un geste de pincement à deux doigts.

Le zoom modifie uniquement l'affichage, pas les dimensions réelles du dessin.

### Déplacement du plan de travail

Choisissez l'outil Main et faites glisser la toile pour changer la zone visible.

Sur ordinateur, vous pouvez également maintenir Espace pendant le glisser-déposer ou utiliser la molette pour déplacer la vue.

### Grille et aimantation

- **Grille** : affiche ou masque une grille de repères de 20 px.
- **Aimantation** : accroche la création et le déplacement des formes aux coordonnées de la grille, même si celle-ci est masquée.

La grille est un repère de travail : elle n'apparaît pas dans les images exportées.

## Historique et raccourcis

L'éditeur conserve jusqu'à **150 états** dans l'historique de la session.

| Commande | Windows / Linux | macOS |
| --- | --- | --- |
| Annuler | Ctrl + Z | ⌘ + Z |
| Rétablir | Ctrl + Maj + Z ou Ctrl + Y | ⌘ + Maj + Z ou ⌘ + Y |
| Copier | Ctrl + C | ⌘ + C |
| Coller | Ctrl + V | ⌘ + V |
| Dupliquer | Ctrl + D | ⌘ + D |
| Tout sélectionner | Ctrl + A | ⌘ + A |
| Enregistrer | Ctrl + S | ⌘ + S |
| Supprimer | Suppr ou Retour arrière | Suppr ou Retour arrière |
| Désélectionner / outil Sélection | Échap | Échap |
| Déplacer la sélection | Flèches | Flèches |
| Déplacer de 10 px | Maj + flèches | Maj + flèches |
| Déplacer la vue | Espace + glisser | Espace + glisser |

Les raccourcis de dessin sont disponibles dans le tableau des outils. Le bouton **Aide** de l'application rappelle les commandes principales.

L'historique est conservé pendant la session courante ; il n'est pas enregistré dans le fichier projet.

## Enregistrement et ouverture des projets

### Enregistrer un dessin

1. Donnez un nom au dessin (barre supérieure sur grand écran).
2. Cliquez sur **Enregistrer**.
3. Si le stockage local est disponible, le dessin devient le dernier projet enregistré dans ce navigateur.
4. Un fichier projet portant l'extension `.shapestudio.json` est également téléchargé.

Le fichier projet contient les formes, leurs positions, leurs dimensions, leurs rotations, leurs couleurs et les paramètres du document. Il permet de continuer à modifier l'illustration ultérieurement.

ShapeStudio ne dispose pas d'une sauvegarde distante ni d'une synchronisation automatique entre appareils. Pensez à enregistrer régulièrement.

### Restaurer le dernier dessin

En rouvrant l'application dans le même navigateur et à la même adresse, le dernier projet sauvegardé est chargé automatiquement lorsque le stockage local est accessible.

### Ouvrir un autre projet

1. Ouvrez la section Document.
2. Cliquez sur **Ouvrir un projet**.
3. Sélectionnez votre fichier `.shapestudio.json` ou un fichier JSON compatible.
4. Le dessin est chargé avec ses éléments modifiables.

Conservez ces fichiers de projet pour sauvegarder vos illustrations ou les transférer vers un autre appareil.

### Nouveau dessin

Cliquez sur l'icône de nouveau document dans le panneau Propriétés. Le document revient à une toile vierge. Un avertissement est prévu lorsque le dessin courant contient des formes.

## Exportation PNG et SVG

Le bouton **Exporter** ouvre les options d'exportation.

| Format | Utilisation | Caractéristiques |
| --- | --- | --- |
| PNG | Partage, web, impression selon la résolution, insertion dans des documents. | Image matricielle, résolution réglable, transparence possible. |
| SVG | Illustration vectorielle, icônes, logos, édition ultérieure dans un logiciel SVG. | Formes vectorielles, agrandissement sans perte de qualité. |
| JSON (Enregistrer) | Continuer à modifier le dessin dans ShapeStudio. | Fichier de projet éditable ; ce n'est pas un format d'image. |

### Exporter en PNG

1. Cliquez sur Exporter.
2. Sélectionnez **PNG**.
3. Cochez Fond transparent pour ne pas inclure le fond, ou décochez cette option pour conserver la couleur du document.
4. Sélectionnez une échelle :
   - **1×** : taille du document.
   - **2×** : dimensions doublées.
   - **3×** : dimensions triplées.
5. Cliquez sur Télécharger.

Exemple : un document de 960 × 640 px exporté en 2× produit une image de 1 920 × 1 280 px.

Pour éviter d'épuiser la mémoire du navigateur, les exports PNG sont limités à 48 millions de pixels. Si votre image dépasse cette taille, réduisez son échelle.

### Exporter en SVG

1. Cliquez sur Exporter.
2. Sélectionnez **SVG**.
3. Choisissez un fond transparent ou coloré.
4. Cliquez sur Télécharger.

Le fichier SVG ne contient ni grille de travail ni poignées de sélection. Les formes sont représentées par des éléments vectoriels.

Le fichier SVG peut être consulté dans un navigateur et ouvert dans un éditeur vectoriel compatible. Pour reprendre le projet dans ShapeStudio, utilisez plutôt le fichier JSON : l'import direct d'un SVG externe n'est pas pris en charge.

## Exemple de création manuelle

### Dessiner une petite voiture cartoon

Voici une méthode possible, sans dessin préfabriqué :

1. Dessinez un rectangle arrondi pour la carrosserie.
2. Choisissez une couleur vive, par exemple un rouge ou un jaune.
3. Créez un second rectangle arrondi pour la partie supérieure de la voiture.
4. Ajoutez deux cercles sombres pour les roues.
5. Dupliquez deux petits cercles plus clairs pour les enjoliveurs.
6. Ajoutez des rectangles arrondis bleus pour les vitres.
7. Utilisez des ellipses ou de petits cercles pour les phares.
8. Réglez l'ordre des calques afin que les roues, vitres et phares se superposent correctement.
9. Harmonisez l'épaisseur des contours, les couleurs et les proportions.
10. Enregistrez le projet, puis exportez-le en PNG ou SVG.

Ce tutoriel est une suggestion d'utilisation. ShapeStudio ne dessine aucun de ces éléments automatiquement : créez et ajustez chaque forme vous-même.

## Utilisation sur tablette et smartphone

ShapeStudio est conçu avec une interface responsive et des interactions compatibles avec les pointeurs tactiles.

- La barre d'outils devient horizontale et peut défiler latéralement sur petit écran.
- Le bouton de réglages de la barre supérieure ouvre le panneau Propriétés.
- La création, la sélection, le déplacement et les poignées de transformation s'utilisent au doigt ou au stylet.
- La vue peut être déplacée avec l'outil Main et agrandie ou réduite à deux doigts.
- Les commandes de duplication, suppression, alignement et superposition restent disponibles dans le panneau Propriétés.

Les sélections multiples et certains raccourcis nécessitent un clavier. Un ordinateur ou une tablette avec un écran suffisamment large est recommandé pour les illustrations complexes. La compatibilité avec tous les modèles d'appareils et navigateurs n'a pas été vérifiée individuellement.

## Publication sur GitHub Pages

ShapeStudio est un site statique, conçu pour être publié gratuitement sur GitHub Pages depuis un dépôt public.

### Méthode sans ligne de commande

1. Connectez-vous à GitHub : <https://github.com>.
2. Créez un nouveau dépôt public nommé `shapestudio`.
3. Décompressez l'archive du projet sur votre ordinateur.
4. Importez les fichiers `index.html`, `style.css`, `app.js` et le présent fichier README **à la racine du dépôt**. Ne téléversez pas uniquement l'archive ZIP.
5. Dans le dépôt, ouvrez **Settings**, puis **Pages**.
6. Dans Build and deployment, choisissez **Deploy from a branch**.
7. Sélectionnez la branche `main` et le dossier `/ (root)`.
8. Cliquez sur Save.
9. Attendez la fin du déploiement. GitHub indiquera l'adresse de votre site.

Adresse habituelle d'un site de projet :

```text
https://VOTRE-NOM.github.io/shapestudio/
```

Remplacez VOTRE-NOM par votre véritable identifiant GitHub.

### Mettre à jour ShapeStudio

Remplacez les fichiers concernés dans le dépôt GitHub et enregistrez le changement avec un commit. GitHub Pages redéploiera la version publiée.

Pour la procédure officielle de publication, consultez la [documentation GitHub Pages](https://docs.github.com/pages).

## Organisation du projet

Conservez cette organisation des fichiers :

```text
shapestudio/
├── index.html    # Structure de l'éditeur, menus et panneaux
├── style.css     # Apparence, mise en page et adaptation aux écrans
├── app.js        # Outils et manipulations SVG, historique, sauvegarde et export
├── README.md     # Documentation du projet
└── assets/       # Image et source SVG de l’aperçu de partage
    ├── preview.png
    └── preview.svg
```

### Technologies

- **HTML5** : structure de l'interface et éléments de formulaire.
- **CSS** : présentation, mise en page responsive et états des commandes.
- **JavaScript natif** : interactions, gestion du document et des formes, historique et raccourcis.
- **SVG** : affichage vectoriel, formes, courbes et transformations.
- **LocalStorage** : sauvegarde du dernier projet sur le navigateur, lorsque disponible.
- **Canvas** : conversion du dessin vectoriel en image PNG au moment de l'export.
- **JSON** : format de sauvegarde des projets.

Aucune bibliothèque externe n'est nécessaire au fonctionnement du projet.

## Confidentialité et limites

- Toutes les opérations de dessin, d'édition et d'export ont lieu dans le navigateur.
- Le code de ShapeStudio n'envoie pas les illustrations à un serveur.
- Les fichiers enregistrés et exportés restent sous le contrôle de l'utilisateur.
- Le dernier projet sauvegardé est propre au navigateur et à l'adresse du site. Il peut être perdu si les données du site sont effacées ou si le stockage local est indisponible.
- Il n'existe pas de compte utilisateur, de stockage cloud, de collaboration en temps réel ni de génération automatique d'images.
- Cette version permet de modifier les formes dans leur ensemble. Elle ne propose pas d'édition individuelle des nœuds vectoriels, de groupement persistant ou d'import de fichiers SVG externes.
- Le site peut fonctionner hors ligne une fois les fichiers téléchargés ; il ne s'agit pas d'une application installable de type PWA.

## Dépannage

| Problème | Solution |
| --- | --- |
| Le site apparaît sans style ou les outils ne réagissent pas. | Vérifiez que les trois fichiers principaux sont présents dans le même dossier et que JavaScript est activé. |
| Le dessin est hors de la zone visible. | Cliquez sur Ajuster à l'écran ou utilisez les outils de zoom et de déplacement de la vue. |
| Une forme est invisible. | Sélectionnez-la dans les calques et contrôlez son opacité, son remplissage, son contour et son ordre. |
| Les coordonnées sont arrondies lors du déplacement. | Désactivez l'aimantation si vous souhaitez un positionnement libre. |
| Le dernier dessin ne réapparaît pas. | Vérifiez que vous êtes sur la même adresse et dans le même navigateur. Ouvrez le fichier projet JSON sauvegardé. |
| Le PNG est trop grand. | Réduisez l'échelle d'export ou les dimensions du document. |
| Le panneau Propriétés a disparu sur mobile. | Ouvrez-le avec le bouton de réglages de la barre supérieure. |
| GitHub Pages affiche une erreur 404. | Vérifiez que le déploiement est terminé, que la branche et le dossier choisis sont corrects et que le fichier index.html est à leur racine. |

## Aperçu de partage (Discord et réseaux sociaux)

Le site comprend des métadonnées Open Graph et Twitter Card définies directement dans le fichier HTML. Lorsqu'un service prend en charge les aperçus de liens, il peut afficher le titre, la description et une image en plus de l'adresse du site.

- **Titre :** ShapeStudio — Crée tes illustrations vectorielles
- **URL :** https://boucherba.github.io/shapestudio/
- **Image :** `assets/preview.png` (PNG 1200 × 630 px)
- **Couleur du thème :** violet `#7254DA`

Pour activer l'aperçu sur GitHub Pages :

1. Mettre à jour `index.html` dans le dépôt et importer le dossier `assets/` avec son fichier `preview.png`.
2. Attendre la fin du déploiement GitHub Pages.
3. Vérifier que l'image est accessible directement à l'adresse https://boucherba.github.io/shapestudio/assets/preview.png.
4. Partager le lien du site dans un nouveau message Discord. Les aperçus automatiques doivent être autorisés dans le salon et dans les paramètres du client.
5. Si un ancien aperçu est conservé en cache, attendre son renouvellement ou essayer un lien avec un paramètre, par exemple `https://boucherba.github.io/shapestudio/?v=2`. Cette astuce peut aider mais ne garantit pas la purge du cache Discord.

Si le nom du compte ou du dépôt GitHub change, modifier les URL absolues des balises Open Graph, Twitter Card et canonical. L'image de partage n'est ni insérée dans la toile ni exportée avec les illustrations.

---

**ShapeStudio — Créez une illustration, une forme à la fois.**

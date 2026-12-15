<p align="center">
  <img src="https://raw.githubusercontent.com/iramat/iramat-devices/main/img/mopt.jpeg"
       alt="Microscopie optique"
       width="400">
  <br>
  <em>Microscopie optique — IRAMAT</em>
</p>

# Préparation des échantillons

Dégauchissage par aplanissement de l'échantillon. Pour avoir un échantillon bien plan, on met l'échantillon sur un morceau de pastilline, le tout sur une lame et on presse **(ne pas aller jusqu'au bout avec la presse)**

<p align="center">
  <img src="https://raw.githubusercontent.com/iramat/iramat-devices/main/img/mopt_preparation_schema_1.jpeg"
       alt="Dégauchissage"
       width="400">
  <br>
  <em>Schéma pour l'aplanissement/dégauchissement d'un échantillon</em>
</p>

## Matériel

- Ethanol et Acétone: pour nettoyer les traces de Plastiline de la plaque en Plexiglass
- Plastiline: sert de tampon entre l'échantillon et la plaque en Plexiglass
- papier Kimtech: à insérer entre la surface de l'échantillon et le dégauchisseur
- plaque en Plexiglass: mobile elle sert de support à l'échantillon

<p align="center">
  <img src="https://raw.githubusercontent.com/iramat/iramat-devices/main/img/mopt_preparation_1.jpeg"
       alt="Dégauchissage"
       width="400">
  <br>
  <em>matériel pour la préparation de l'échantillon. Ethanol et Acétone (en bleu), Plastiline (en jaune), papier Kimtech (en vert), plaque en Plexiglass (en rose), dégauchisseurs (en rouge)</em>
</p>

# Ordinateur PC

Nom d'utilisateur et mot de passe sont indiqués sur la tour du PC

# Microscope

## Début

-   Enlever la housse du microscope
-   Mettre sous tension les 2 boîtiers blancs « control box » et « SMC 2009 »
-   A l'aide du raccourci sur le bureau, lancer ZEN Core 3.3 + OK
-   Clic sur « maintenance » + « select active camera » et attendre (s'affiche « initializing hardware ») puis calibrate now **(ne rien
    toucher avant la fin de l'opération)** : « calibrate finished » + « Axiocam305 » + OK
-   Retour à l'icône maison + « Free mode »


## Mise en place d'une image

-   A l'aide de la manivelle, mettre la tourelle en position suffisamment haute
-   Placer l'échantillon sous l'objectif du microscope
-   Se mettre à cheval entre le métal et la CPC et faire le réglage grossier avec la manivelle de la tourelle **toujours au X5 afin de ne pas cogner** jusqu'à obtenir une image nette de l'échantillon **[§ grossissements](#grossissements)**
-   Le réglage plus fin ne se fait pas avec la manivelle de la tourelle mais avec les 2 molettes noires en dessous : en cours de manip, on n'utilise que ces 2 molettes
-   Différents modes des images : sur la molette des objectifs, on trouve les numéros 1, 2 et 3 **[§ filtres](#filtres)**
- Le polariseur permet de voir le relief et c'est bienvenu après une attaque métallo
- Molette noire de droite : change l'angle d'incidence de la lumière
- Après avoir utilisé le polariseur : penser à quitter le « 3 » et à remettre en HD
- A titre d'exemple : 15% d'intensité pour la puissance de la lampe et 14 ms de temps d'exposition pour un métal poli

## Acquisitions

### Clichés de détails

-   « 2D-acquisition » (permet de prendre des détails)
-   « intensity » (c'est la luminosité) ou bien on utilise les 2 boutons à côté des molettes noires **[§ plateforme](#plateforme)**
-   « snap » pour prendre les clichés de détails : l'échelle se met automatiquement sur la photo
-   Dans un premier temps, la photo n'est pas automatiquement sauvegardée : on clique droit sur la petite photo correspondante à droite de l'écran + « save as » en respectant l'arborescence imposée (voir fiche des consignes pour sauvegarder qui se trouve à côté du microscope)
-   Format d'enregistrement : Alex conseille `JPEG`. Pour un traitement d'images, Alex conseille `TIF`
-   Mesures à partir des images : cliquer sur icône ligne -> 1^er^ clic : point d'origine de la mesure, 2eme clic : point d'arrivée de
    la mesure et pour éloigner la notation de la mesure, cliquer une 3eme fois
-   **Dans la mesure du possible, éviter de toucher aux histogrammes de couleur (laisser les histogrammes d'origine)**
-   Si la luminosité change entre ce que l'on repère et la photo prise (c'est un problème récurrent, revenir dans le chemin de lumière dans
    l'onglet qui se présente ainsi à gauche de l'image : 
<br><img width="150" alt="image" src="https://github.com/user-attachments/assets/4fc90ec3-582d-4c9e-8e2c-7d25aa407c60" /><br>
« light pass editing » puis revenir sur « settings1 » et en cliquant sur la lampe, décocher « settings » et ainsi on reprend la main
-   Option pour réajuster la planéité : icône avec 3 petites piles
    surmontées d'un A (à gauche de l'écran)
-   Option du « Z stack » : prendre 2 coins opposés de l'image. Se mettre au 1^er^ point + « set » puis se mettre sur le 2^ème^ point (en diagonale) + « set » : le pas se met ainsi que le nombre de clichés.
-   L'image se reconstitue et c'est mieux de prendre plusieurs images à fort grossissement qu'une seule image

### Mosaïques

#### Définition de la mosaïque

-   Icône en forme de quadrillage à gauche de l'écran + « Tile setup » + « Delete » (supprime la mosaïque précédente)
-   Se mettre aux extrémités (ne pas beaucoup dépasser) par exemple prendre un point de départ (par exemple en haut à gauche) -- valider avec « start with current position » -- faire le tour de l'échantillon avec le joystick pour être sûr qu'on prend tout, se rendre au point final (par exemple en bas à droite). Valider avec « extend to current position »

#### Ajustement de la MAP

-   Dans le menu « Focus Correction »
-   Se mettre à différents points de la mosaïque et corriger le Z à chaque fois si ce n'est pas complétement plan
-   Prendre quelques points (pas trop non plus) et voir ce que cela donne en MAP : ne pas hésiter à grossir la MAP + « add point » quand
    la MAP nous convient
-   Si c'est trop galère pour faire la MAP, repasser à la presse pour augmenter la planéité
-   Vérifier la MAP des points sélectionnés en faisant « verify support points » et si OK lancer la mosaïque avec « Start »
-   Pour sauver la mosaïque : le format jpeg peut parfois planter, alors dans ce cas essayer le format « bigtiff »

#### Fin de manip

-   Couper le programme en 1^er^
-   Eteindre les 2 boitiers blancs
-   Ordinateur reste allumé, juste couper les écrans
-   Remettre la housse du microscope

# Plateforme

manivelle de la tourelle (proche de l'ordinateur) et molettes (sous la plateforme)

<p align="center">
  <img src="https://raw.githubusercontent.com/iramat/iramat-devices/main/img/mopt_pltf_ordi_1.jpeg"
       alt="Microscopie optique"
       width="400">
  <br>
  <em>Plateforme motorisée et contrôleurs (en bleu)</em>
</p>

# Système optique

## Grossissements

<p align="center">
  <img src="https://raw.githubusercontent.com/iramat/iramat-devices/main/img/mopt_filtres_polarizer_1.jpeg"
       alt="Microscopie optique"
       width="400">
  <br>
  <em>Grossissements (en jaune)</em>
</p>


| magnitude| description |
| --- | --- |
| x5 |  |
| x10|  |
| x20|  |
| x50|  |
| x100|  |

## type d'objectifs

## ouverture numérique

## oculaires

## revolver

# lumière

## type

## source

réfléchie

## système contrôle

## filtres
> filtres lumineux, technique éclairage


Dans le porte filtre du condenseur (sous la platine) ou dans le trajet lumineux.

| numéro | nom court | nom long | description |
| --- | --- | --- | --- |
| 1 | BF | _BrightField_, Champ clair | Généralement choisi |
| 2 | DF | _DarkField_, Champ sombre, Champ foncé | Intéressant pour observer certains minéraux |
| 3 | Pol | _Polarizer_, polarisation | pour utiliser le polariseur, il faut en + utiliser la molette en dessous (sous les numéros 1,2,3) -> cette molette est sur HD par défaut et pour le polariseur, c'est C |
| 4 | DIC |  | |

<p align="center">
  <img src="https://raw.githubusercontent.com/iramat/iramat-devices/main/img/mopt_filtres_polarizer_1.jpeg"
       alt="Microscopie optique"
       width="400">
  <br>
  <em>Filtres (en bleu)</em>
</p>

# Detector

## Caméra

Axiocam 305 color

| Caractéristique | Valeur |
| --- | --- |
| Type de capteur | CMOS |
| Taille physique de capteur | 8.5 x 7.1mm |
| Format du capteur | diagonale 11.1mm, soit 2/3" |
| Taille de capteur | 5 Megapixels, 2464 hauteur x 2056 largeur |
| Cadence d'images maximum | 36 fps |
| Taille du pixel | 3.45 µm x 3.45 µm |
| Interface optique | C-Mount (17.5mm) |
| Adaptateurs possibles | 0.5x, 0.63x, 1.0x |
| Gamme spectrale | Approx. 400 nm à 700 nm |
| Modes couleur | RVB et NB |
| Digitalisation | 8 et 12 bit/pixel |
| Capacité maximale du puits | 10500 $e^-$ |
| Bruit de lecture | 2.2 $e^-$ |


## Software

Zeiss Zen Core v 3.3

### Connectivité

# Actuator

## Software

Zeiss Zen Core

# Résultats

## Nommer les images

Par convention<sup><a href="#fn-1" id="ref-1">1</a></sup>, et pour faciliter la mise en routine des traitements et de l'interopérabilité, les suffixes des mosaïques se font comme suit

| suffixe | description |
| --- | --- |
| `_unet `| avant attaque |
| `_nita `| après attaque Nital |
| `_obff `| après attaque Öberhoffer |

La liste complète des suffixes est disponible sur le site web <a href="https://iramat.github.io/iramat-apps/imagery/lod/#suffixes" target="_blank">iramat-apps</a>

# Autre documentation

- https://github.com/iramat/iramat-devices/tree/main/docs/mopt

---

<a id="fn-1">1.</a> résultat de la <a href="https://github.com/orgs/iramat/discussions/59" target="_blank">Discussion 59</a> [↩](#ref-1)



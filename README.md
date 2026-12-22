# ParkVision

Détection des places de parking libres et occupées dans une vidéo de drone, avec **Python** et **OpenCV**.

Le programme analyse une vidéo 4K d'un parking vu du dessus, retrouve tout seul les places, corrige le tremblement du drone et suit l'état de chaque place en temps réel. Il génère aussi une vidéo annotée.

![Résultat annoté](images/hero_annotee.png)

## Pourquoi ce projet ?

- Trouver une place dans un grand parking fait perdre du temps.
- Un capteur par place coûte cher (câbles, travaux, entretien). Une seule caméra peut en surveiller des centaines.
- Un simple seuil clignote dès qu'il y a une ombre, une voiture noire ou un piéton.
- Objectif : un résultat fiable avec OpenCV seul, sans deep learning ni carte graphique.

## Les 4 états d'une place

| État | Couleur | Signification |
| --- | --- | --- |
| `FREE` | Vert | Place vide |
| `FILLING` | Orange | Une voiture entre dans la place |
| `OCCUPIED` | Rouge | Place occupée |
| `LEAVING` | Cyan | Une voiture quitte la place |

## Caractéristiques

- **Calibration automatique** : 354 places trouvées en environ 150 ms, sans clic.
- **Stabilisation du drone** : corrélation de phase (`cv2.phaseCorrelate`), jusqu'à 18 px de dérive corrigés.
- **Machine à 4 états avec hystérésis** (seuils 0,16 et 0,32) : pas de clignotement.
- **Filtre anti-piéton** : un objet étroit (chariot, piéton) ne déclenche pas de fausse alerte.
- **Vidéo annotée** en 1280 × 720 (H.264) avec compteurs, légende et journal des événements.
- **Modes bonus** : lecture en direct et éditeur de places à la souris.

## Langage et bibliothèques

| Outil | Rôle |
| --- | --- |
| Python 3.13 | Langage du projet |
| OpenCV 5.1 | Vidéo, filtres, stabilisation, dessin du HUD |
| NumPy 2.3 | Calculs sur les images et les scores |
| Matplotlib 3.10 | Graphiques et visualisation |
| Jupyter / IPython | Notebook et lecteur vidéo |

## Les étapes du projet

1. **Inspection de la vidéo** : taille, FPS, mesure de la dérive du drone.
2. **Calibration** : filtre Top-Hat sur le canal bleu pour isoler les lignes blanches, autocorrélation pour la taille d'une place, exclusion des îlots béton et zones jaunes.
3. **Prétraitement** : réduction à 1600 px, niveaux de gris, flou, contraste local, filtre médian, dilatation.
4. **Score et états** : score entre 0 et 1 par place, lissé sur 9 images, puis machine à états.
5. **Affichage et export** : HUD dessiné sur chaque image et export de la vidéo.

### Calibration : 354 places détectées

![Calibration](images/calibration.png)

### Pipeline OpenCV et distribution des scores

![Pipeline](images/pipeline.png)

### Vérification sur plusieurs images

![Validation](images/validation.png)

### Transitions détectées : avant, pendant, après

![Transitions](images/transitions.png)

## Résultats

| Mesure | Valeur |
| --- | --- |
| Vidéo | 3700 × 2082, 30 FPS, 849 images (28,3 s) |
| Places détectées | 354 |
| Vitesse de traitement | environ 28,7 images par seconde (CPU) |
| Occupation moyenne | 66,6 % |
| Événements confirmés | 7 (2 remplissages, 5 libérations) |
| Fausses alertes | 0 |

![Courbes](images/courbes.png)

Journal des événements :

| Temps | Place | Événement |
| --- | --- | --- |
| 1,50 s | #134 | Libération |
| 5,47 s | #249 | Libération |
| 6,63 s | #95 | Remplissage |
| 7,70 s | #312 | Libération |
| 15,43 s | #246 | Libération |
| 24,83 s | #104 | Libération |
| 28,20 s | #13 | Remplissage |

## Structure du projet

```text
ParkVision/
├── ParkVision.ipynb        Notebook (tout le code)
├── images/                 Images du README
└── videos/
    ├── carPark.mp4         Vidéo source 4K
    └── carParkImg.jpg      Image fixe du parking
```

La vidéo annotée `videos/carPark_annotated.mp4` est générée par le notebook (elle n'est pas dans le dépôt à cause de sa taille).

## Utilisation

```bash
pip install opencv-python numpy matplotlib jupyter ipykernel
```

1. Ouvrir le dossier dans VS Code.
2. Ouvrir `ParkVision.ipynb` et choisir le noyau Python.
3. Cliquer sur **Exécuter tout** (environ 80 secondes).

Pour la lecture en direct, mettre `RUN_LIVE = True` dans la partie 10. Touches : Espace (pause), D (debug), + / - (seuil), R (recommencer), Q (quitter).

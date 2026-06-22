[![Co-UDlabs](https://img.shields.io/badge/Project:-CoUDlabs-blue.svg)](https://co-udlabs.eu/)
[![License](https://img.shields.io/badge/License:-Academic-brightgreen.svg)](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/LICENSE)
[![Citation](https://img.shields.io/badge/Acknowledgement:-Cite-yellow)](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/CITATION.cff)
[![DOI](https://zenodo.org/badge/614934863.svg)](https://zenodo.org/badge/latestdoi/614934863)


# Détection de Défauts dans les Égouts

Ce dépôt Python se concentre sur le traitement d'images CCTV de conduites d'égout et propose plusieurs fonctionnalités : détection automatique de défauts, calibration de caméra et estimation de la taille des défauts. Le projet utilise le modèle Ultralytics YOLO v8 pour la détection de défauts et fournit des modules de calibration de caméra via les méthodes « Checkerboard » et « Box ». Il offre également une estimation de la taille des objets en s'appuyant sur un objet de référence dans la vidéo.

## Structure

Le dépôt est organisé comme suit :

```
sewer_defects/
├── cloudlabs/
│ ├── data/
│ ├── examples/
│ │ ├── camera_calibration_examples/
│ │ │ ├── calib_box.ipynb
│ │ │ └── calib_checkerboard.ipynb
│ │ ├── defect_detection_examples/
│ │ │ ├── check_data.ipynb
│ │ │ ├── check_data.py
│ │ │ ├── prepare_data.ipynb
│ │ │ ├── prepare_data.py
│ │ │ ├── train_and_test.ipynb
│ │ │ └── detect_unseen.ipynb
│ │ ├── object_size_estimation_examples/
│ │ │ ├── object_size.ipynb
│ │ │ └── object_size.py
| ├── src/
│ | ├── defect_detection/
│ │ | ├── init.py
│ │ | ├── check_data.py
│ │ | ├── prepare_data.py
│ │ | ├── model_training.py
│ │ | └── prediction.py
│ | ├── camera_calibration/
│ | │ ├── init.py
│ | │ ├── calib_box.py
│ | │ └── calib_checkerboard.py
│ | ├── object_size_estimation/
│ | ├── init.py
│ | ├── distance_and_size.py
│ | └── object_size.py
| └── trained_models/
├── ultralytics/
| ├── assets/
| ├── models/
| ├── yolo/
| ├── tracker/
| ├── hub/
| └── nn/
├── init.py
├── requirements.txt
├── setup.py
└── LICENSE
```


## Fonctionnalités

### 1. Détection de Défauts

<img src="coudlabs/sewer_defects.gif" alt="Sewer Defects Detection" width="245" align="right">

Le projet utilise le modèle YOLO v8 d'Ultralytics pour détecter les défauts dans les conduites d'égout (voir la documentation YOLO [ici](https://github.com/ultralytics/ultralytics)). Le modèle suit les étapes suivantes :

1.1. **Collecte et étiquetage des données**. Collectez des images de défauts dans les conduites d'égout et étiquetez-les avec [YoloLabel](https://github.com/developer0hye/Yolo_Label). [Cette vidéo](https://drive.google.com/file/d/1CTeDLK8DkOE8SMFm0joFSnadAJ92aY35/view?usp=drive_link) montre comment utiliser YoloLabel pour étiqueter les défauts dans des images CCTV.
Créez un dossier sur votre ordinateur (par exemple `data` ou `sewer defects data`) et stockez les images étiquetées avec leurs fichiers de labels dans un sous-dossier nommé `labelled_images`.

1.2. **Vérification des labels**. Vérifiez les données avec le notebook [`check_data.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/check_data.ipynb) ou l'interface graphique [`check_data.py`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/check_data.py) dans le dossier `coudlabs/examples/defect_detection_examples`. Une version exécutable (.exe) est disponible [ici](https://drive.google.com/file/d/1L_W1-QtmBmi7BljkhNeRFYMS9lJUhPvv/view?usp=drive_link).

1.3. **Préparation des données**. Préparez les données pour l'entraînement du modèle avec le notebook [`prepare_data.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/prepare_data.ipynb) ou l'interface graphique [`prepare_data.py`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/prepare_data.py) dans le dossier `coudlabs/examples/defect_detection_examples`. Une version .exe est disponible à ce [lien](https://drive.google.com/file/d/1UYIqswJ--HOyypuYpIfMdGgno7c0WlsV/view?usp=drive_link). Ce processus divise les données en sous-ensembles d'entraînement, de validation et de test, et les copie dans le dossier [`data`](https://github.com/ehsankazemi47/sewer_defects/tree/coudlabs/coudlabs/data) sous `cloudlabs`. Modifiez ensuite le fichier [`data.yaml`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/data/data.yaml) dans le dossier `coudlabs/data`. Le modèle YOLO lira ce fichier pour l'entraînement et la validation. Vous devez y définir le chemin vers le jeu de données et lister les noms des labels dans le même ordre que celui utilisé à l'étape 1.1. Les labels de la version actuelle du modèle sont : `ObsPlc`, `ObsDep`, `ObsRot`, `Jnt`, `Crk`, `DmgHol`, `DmgSev` et `Cor`, désignant respectivement Obstacle - bouchon, Obstacle - dépôt, Obstacle - racine, Joint, Fissure, Dommage - trou, Dommage - sévère (déformé, effondré) et Corrosion.

1.4. **Entraînement et test**. Entraînez et testez le modèle avec le notebook [`train_and_test.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/train_and_test.ipynb) dans le dossier `coudlabs/examples/defect_detection_examples`. Les résultats d'entraînement et les poids du modèle seront sauvegardés sous `cloudlabs/trained_models`.

1.5. **Prédiction**. Pour détecter des défauts sur de nouvelles images, utilisez le notebook [`detect_unseen.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/detect_unseen.ipynb) dans le dossier `coudlabs/examples/defect_detection_examples`.

### 2. Calibration de Caméra

Le projet propose deux méthodes de calibration de caméra : Checkerboard et Box. Ces méthodes sont utiles lorsque les caractéristiques de la caméra — notamment la longueur focale — sont inconnues.

2.1. **Méthode Checkerboard**. Pour calibrer la caméra à partir d'une image de damier, utilisez le notebook [`calib_checkerboard.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/camera_calibration_examples/calib_checkerboard.ipynb) dans le dossier `coudlabs/examples/camera_calibration_examples`. Ce code gère aussi bien les vidéos que les groupes d'images. Le damier doit se déplacer dans différentes directions et/ou à différentes distances de la caméra.

2.2. **Méthode Box**. Pour calibrer la caméra à partir d'un objet de taille connue (comme un joint), étiquetez l'objet sur des images prises à différentes distances, puis utilisez le notebook [`calib_box.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/camera_calibration_examples/calib_box.ipynb) dans le dossier `coudlabs/examples/camera_calibration_examples`.

Ces modèles de calibration peuvent être appliqués à des vidéos ou à des groupes d'images fixes. Les sorties incluent la matrice de calibration à partir de laquelle la longueur focale peut être obtenue.

### 3. Estimation de la Taille des Objets

Le projet fournit des modules pour mesurer la taille d'un objet dans une vidéo. Cette fonctionnalité est utile pour associer les défauts détectés à des classifications standard en fonction de leur taille et de leur position.

Pour mesurer la taille d'un objet, suivez ces étapes :

3.1. **Caractéristiques de la caméra**. Calibrez la caméra (si la longueur focale est inconnue) à l'aide d'une des méthodes de la section précédente, selon la disponibilité d'une image de damier.

3.2. **Estimation de la taille via un objet de référence**. Utilisez le notebook [`object_size.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/object_size_estimation_examples/object_size.ipynb) ou l'interface graphique [`object_size.py`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/object_size_estimation_examples/object_size.py) dans le dossier `coudlabs/examples/object_size_estimation_examples` pour estimer la taille d'un objet à partir d'un objet de référence de taille connue (par exemple un joint). Cette fonctionnalité nécessite la longueur focale de la caméra et un objet de référence dans la vidéo. Une version .exe est également disponible à ce [lien](https://drive.google.com/file/d/1eyXLkkjrj9-Flr6CQTzy-hC2Ya4rijXf/view?usp=drive_link).


## Utilisation

### 1. Détection de Défauts

Pour utiliser la détection de défauts, suivez ces étapes (vous pouvez utiliser le jeu d'images étiquetées disponible à ce [lien](https://drive.google.com/drive/u/1/folders/1N3M5Ud39WPRZuprVbn3ed1W-14b-XKLi). Il s'agit d'un petit jeu de données fourni à titre de démonstration — ne vous attendez pas à des résultats d'entraînement précis avec ces données) :

1. Clonez le dépôt sur votre machine locale.
2. Installez les dépendances listées dans le fichier [`requirements.txt`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/requirements.txt).
3. Accédez au dossier `sewer_defects/examples/defect_detection_examples`.
4. Ouvrez le notebook [`check_data.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/check_data.ipynb) ou lancez une des interfaces graphiques ([`check_data.py`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/check_data.py) ou [`check_data.exe`](https://drive.google.com/file/d/1L_W1-QtmBmi7BljkhNeRFYMS9lJUhPvv/view?usp=drive_link)).
   - Affiche les images étiquetées avec leurs boîtes englobantes pour vérifier la qualité des données.
   - **Entrée** : Chemin vers les données.
   - **Sortie** : Visualisation des images étiquetées avec boîtes englobantes.

5. Une fois les données vérifiées, ouvrez le notebook [`prepare_data.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/prepare_data.ipynb) ou lancez une des interfaces graphiques ([`prepare_data.py`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/prepare_data.py) ou [`prepare_data.exe`](https://drive.google.com/file/d/1UYIqswJ--HOyypuYpIfMdGgno7c0WlsV/view?usp=drive_link)).
   - Divise les données en sous-ensembles d'entraînement, de validation et de test, et les copie dans le dossier `data` sous `cloudlabs`.
   - Modifiez le fichier `data.yaml` dans le dossier `data` selon votre jeu de données.
   - **Entrée** : Chemin vers les données et ratio de découpage.
   - **Sortie** : Données divisées en sous-ensembles dans le dossier `data`.

6. Pour entraîner et tester le modèle, ouvrez le notebook [`train_and_test.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/train_and_test.ipynb).
   - Suivez les instructions du notebook pour entraîner le modèle et évaluer ses performances sur le jeu de test.
   - **Entrée** :
     - Nom du modèle pré-entraîné, ex. `yolov8l.pt`.
     - Arguments de la fonction d'entraînement YOLO, ex. `epochs` et `imgsz`.
     - Chemin vers le fichier YAML du jeu de données (ex. `coudlabs/data/data.yaml`).
   - **Sortie** : Statistiques des données, résultats d'entraînement et poids du modèle sauvegardés sous `cloudlabs/trained_models`.

7. Pour détecter des défauts sur de nouvelles images, ouvrez le notebook [`detect_unseen.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/defect_detection_examples/detect_unseen.ipynb).
   - Définissez les chemins vers le modèle entraîné et les nouvelles images, puis exécutez le notebook.
   - **Entrée** :
     - `model_path` : Chemin vers le fichier du modèle entraîné (ex. `cloudlabs/trained_models/model_2023-06-09-11-36-49/weights/best.pt`).
     - `image_folder` : Chemin vers le dossier contenant les nouvelles images (ex. `path/to/unseen/images`).
   - **Sortie** : Visualisation des défauts détectés avec les scores de confiance.

### 2. Calibration de Caméra

Pour calibrer la caméra avec les méthodes fournies, suivez ces étapes :

1. Collectez des images ou vidéos pour la calibration.
2. Accédez au dossier `sewer_defects/examples/camera_calibration_examples`.
3. Pour calibrer avec une image de damier, ouvrez le notebook [`calib_checkerboard.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/camera_calibration_examples/calib_checkerboard.ipynb).
   - Suivez les instructions pas à pas pour obtenir la matrice de calibration.
   - **Entrée** : Chemin vers l'image ; dimensions du damier ; taille réelle d'un carré.
   - **Sortie** : Matrice de calibration incluant la longueur focale.
   - Vous pouvez utiliser les données disponibles à ce [lien](https://drive.google.com/drive/folders/1Jd_tokxHcx2B3DwX9wiGJ3UBnIxShind?usp=drive_link) pour tester.

4. Pour calibrer avec un objet étiqueté de taille connue (comme un joint), ouvrez le notebook [`calib_box.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/camera_calibration_examples/calib_box.ipynb).
   - Suivez les instructions pour obtenir la matrice de calibration.
   - **Entrée** : Chemin vers l'image ; largeur et hauteur de l'objet.
   - **Sortie** : Matrice de calibration incluant la longueur focale.
   - Vous pouvez utiliser les données disponibles à ce [lien](https://drive.google.com/drive/u/1/folders/1QI4C71A9831hVXz8YHqBPtTgtgactjVV) pour tester.

### 3. Estimation de la Taille des Objets

Pour estimer la taille d'un objet, suivez ces étapes :

1. Assurez-vous que la caméra a été calibrée (checkerboard ou box). Si la longueur focale est inconnue, suivez les étapes de calibration ci-dessus.
2. Le modèle ne peut estimer la taille d'un objet que dans une vidéo (séquence d'images) où un objet de référence (ex. un joint) est également présent — car un problème 3D est résolu en 2D.
3. Accédez au dossier `sewer_defects/examples/object_size_estimation_examples`.
4. Ouvrez le notebook [`object_size.ipynb`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/object_size_estimation_examples/object_size.ipynb) ou lancez une des interfaces graphiques ([`object_size.py`](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/coudlabs/examples/object_size_estimation_examples/object_size.py) ou [`object_size.exe`](https://drive.google.com/file/d/1eyXLkkjrj9-Flr6CQTzy-hC2Ya4rijXf/view?usp=drive_link)).
   - Modifiez les chemins vers les paramètres de calibration et la vidéo contenant l'objet de référence.
   - **Entrée** :
     - Chemin vers les données.
     - Longueur focale de la caméra.
     - Taille réelle de l'objet de référence (ex. diamètre de la conduite comme hauteur d'un joint).
   - **Sortie** : Taille estimée de l'objet.
   - Vous pouvez utiliser les données disponibles à ce [lien](https://drive.google.com/drive/u/1/folders/1U2gcpszOSbs0goN-ymdrUqw5MvOlxQTJ) pour tester.

Notez que pour chaque fonctionnalité, des fichiers et configurations supplémentaires peuvent nécessiter des ajustements selon votre jeu de données et vos besoins spécifiques.


## Données

Quelques exemples de données sont disponibles dans ce [dossier Google Drive](https://drive.google.com/drive/u/1/folders/1BoLSWbCj6WimaW4-Wca3CPkpgW5HJUqH) à des fins de test et d'expérimentation. Les images étiquetées constituent un petit échantillon et ne permettront pas d'obtenir des résultats précis pour l'entraînement du modèle. Ces données sont librement utilisables ; tant que vous citez ce projet, il n'y a aucun problème de droits d'auteur (voir la [licence du projet](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/LICENSE)).


## Licence

Ce projet est sous licence [Co-UDlabs Project](https://co-udlabs.eu/). Les utilisateurs sont autorisés à utiliser, modifier et distribuer les codes et les données à des fins personnelles, éducatives ou commerciales, en citant ce dépôt ([citation](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/CITATION.cff)). La licence complète est disponible [ici](https://github.com/ehsankazemi47/sewer_defects/blob/coudlabs/LICENSE).

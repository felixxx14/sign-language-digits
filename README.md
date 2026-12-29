# Reconnaissance des chiffres en langue des signes

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/felixxx14/sign-language-digits/blob/main/Projet_signes.ipynb)

Classifieur de vision par ordinateur qui reconnaît les chiffres de 0 à 9 à partir d'images de mains. Il combine deux approches : les points de repère de la main (MediaPipe) et un réseau convolutif (CNN).

Projet académique réalisé en binôme à l'ESIEE Paris, avril – mai 2026.

## Résultats

| Modèle | Précision (accuracy) | Images de test |
| --- | --- | --- |
| CNN seul | **88,3 %** | 3 000 |
| MediaPipe + réseau de neurones | **93,7 %** | 1 502 (images où une main est détectée) |
| Hybride | 93,6 % (à réévaluer, voir [Limites](#limites)) | 3 000 |

## Fonctionnement

```mermaid
flowchart LR
    A[Image de main] --> B{Main détectée<br/>par MediaPipe ?}
    B -- Oui --> C[21 points de repère<br/>puis réseau de neurones]
    B -- Oui --> D[Recadrage de la main<br/>puis CNN]
    B -- Non --> E[Image entière<br/>puis CNN]
    C --> F[Somme des probabilités]
    D --> F
    F --> G[Chiffre prédit]
    E --> G
```

- **MediaPipe + réseau de neurones :** 63 coordonnées par main (21 points en x, y, z), deux couches denses avec batch normalization et dropout.
- **CNN :** trois blocs de convolution sur des images 28×28 en niveaux de gris, entraînés avec augmentation de données (rotation, décalage, cisaillement, zoom).
- **Hybride :** addition des probabilités des deux modèles si une main est détectée, CNN seul sinon.

## Données

15 000 images issues du jeu [Sign Language for Numbers](https://www.kaggle.com/datasets/muhammadkhalid/sign-language-for-numbers) (Kaggle). Elles ne sont pas stockées dans ce dépôt : le notebook les télécharge avec l'API Kaggle.

## Lancer le projet

1. Ouvrir le notebook avec le bouton Colab en haut de la page.
2. Créer un token Kaggle (Settings → API → Create New Token).
3. Ajouter `KAGGLE_USERNAME` et `KAGGLE_KEY` dans les secrets Colab.
4. Exécuter les cellules dans l'ordre.

## Limites

- **Évaluation de l'hybride :** les deux modèles ont été entraînés sur des découpages différents. Une partie des images de test de l'hybride a donc servi à entraîner le modèle MediaPipe, ce qui rend son score optimiste. Un découpage commun est nécessaire pour une mesure fiable.
- **Détection :** MediaPipe repère une main sur 7 509 des 15 000 images.
- **Généralisation :** les images sont peu variées (fonds et mains similaires), donc les performances seront plus faibles sur des photos réelles.

## Technologies

Python, TensorFlow/Keras, MediaPipe, OpenCV, scikit-learn, Pandas, Google Colab

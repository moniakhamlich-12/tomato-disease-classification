# Tomato Disease Classification

## Présentation du projet

Ce projet consiste à classifier les maladies des feuilles de tomate à l'aide du Deep Learning.

Nous avons comparé deux modèles :
- **CNN from Scratch** : un réseau de neurones convolutif construit à partir de zéro.
- **MobileNetV2** : un modèle pré-entraîné sur ImageNet, adapté à notre problème de classification.

## Dataset

Nous avons utilisé le dataset **PlantVillage**, qui contient 16 011 images réparties en 10 classes.

Les images sont redimensionnées en 224 × 224 pixels et divisées en trois ensembles :
- Training : 12 808 images
- Validation : 1 601 images
- Test : 1 602 images

Le dataset est téléchargé automatiquement à l'aide de KaggleHub lors de l'exécution du Notebook.

## Résultats

| Modèle | Accuracy | F1-score Macro |
|---|---:|---:|
| CNN | 94.13 % | 0.9317 |
| MobileNetV2 | 95.94 % | 0.9506 |

MobileNetV2 a obtenu les meilleurs résultats globaux sur notre jeu de test.

## Technologies utilisées

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn
- KaggleHub
- Google Colab

## Exécution du projet

1. Ouvrir le Notebook avec Google Colab.
2. Exécuter les cellules dans l'ordre.
3. Le dataset sera téléchargé automatiquement.
4. Entraîner les modèles et consulter les résultats.

## Auteurs

- Mouna Khamlych
- Hiba Lasri

**Encadrant :** Pr. Nabil Mrani

**Établissement :** EST Meknès  
**Filière :** Intelligence Artificielle et Technologies Émergentes  
**Année universitaire :** 2026–2027

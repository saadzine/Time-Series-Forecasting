# Prévision de Séries Temporelles - Météo de Rabat

Ce projet de fin d'année (PFA - EMSI 2024/2025) porte sur la **prévision de séries temporelles** appliquée aux données météorologiques de la ville de Rabat, au Maroc. 

L'objectif principal est de prédire la température en comparant les performances de trois approches de modélisation différentes :
- **ARIMA** : Modèle statistique classique.
- **LSTM** : Réseau de neurones récurrent profond (Deep Learning).
- **Prophet** : Modèle développé par Meta (Facebook) optimisé pour les séries temporelles avec saisonnalité.

## Auteurs
- Zine Saad
- Belbsir Adnane

**Encadré par :** M. Idriss Barbarra

## Structure du projet

```
├── Code/          # Notebook Jupyter (Colab / local)
├── Picture/       # Graphiques et captures d'écran
├── rapport_pfa.tex
├── RAP.pdf
└── PPT.pptx
```

## Exécution

1. Ouvrir `Code/PFA_Prevision_Temperature_Rabat_Colab.ipynb` dans Jupyter ou Google Colab.
2. Placer `Code/Rabat weather.csv` au même emplacement que dans le notebook (ou l’uploader sur Colab).

## Dépendances

`pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels`, `pmdarima`, `tensorflow`, `prophet`, `scikit-learn`

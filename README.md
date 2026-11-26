<p align="center"><img src="docs/banner.png" alt="Projets IA & machine learning" width="100%"></p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-0B1A4A?style=flat-square&logo=python&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-0B1A4A?style=flat-square&logo=scikitlearn&logoColor=white">
  <img alt="TensorFlow / Keras" src="https://img.shields.io/badge/TensorFlow%20/%20Keras-0B1A4A?style=flat-square&logo=tensorflow&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-0B1A4A?style=flat-square&logo=pandas&logoColor=white">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-0B1A4A?style=flat-square&logo=jupyter&logoColor=white">
  <img alt="PM4Py" src="https://img.shields.io/badge/PM4Py-0B1A4A?style=flat-square">
</p>

# Projets IA & Machine Learning

**Franck Nankeng** · Chef de projet Data & IA · [LinkedIn](https://www.linkedin.com/in/franck-nankeng-51b43b297/)

Sept projets exécutés de bout en bout en Python : régression, classification, apprentissage non supervisé,
grande dimension, deep learning et process mining. Chaque notebook part d'une question métier, justifie ses
choix par une mesure et se termine par des conclusions chiffrées et leurs limites.

| # | Projet | Ce qu'il démontre | Résultat clé |
|---|---|---|---|
| 01 | [Dépistage du diabète](notebooks/01_depistage_diabete_classification.ipynb) | Classification supervisée, pipeline sans fuite de données, réglage du seuil de décision | AUC 0,837 ; rappel porté de 70 % à 77 % pour un usage de dépistage |
| 02 | [Segmentation et ACP](notebooks/02_segmentation_kmeans_acp.ipynb) | K-Means, analyse en composantes principales, effet de la normalisation | 97,1 % → 96,8 % d'exactitude avec 40 variables au lieu de 64 |
| 03 | [Réseau dense contre CNN](notebooks/03_deep_learning_ann_vs_cnn.ipynb) | Deep learning (Keras), test de robustesse, augmentation de données | Sur images décalées d'un pixel : 48 % (dense), 71 % (CNN), 98 % (CNN augmenté) |
| 04 | [Process mining d'un cycle achats](notebooks/04_process_mining_audit_p2p.ipynb) | PM4Py, conformance checking, note d'audit | 618 commandes déviantes, 11,73 M€ exposés (données simulées) · [dépôt dédié](https://github.com/Nganou1/process-mining-achats) |
| 05 | [Estimation du prix des logements](notebooks/05_estimation_prix_immobilier_regression.ipynb) | Régression sur 12 219 ventes réelles (DVF), découpage temporel, fourchette de prix calibrée, règle d'automatisation | Erreur médiane de 13,4 % (29,9 % pour la régression linéaire simple) ; 68 % des biens estimés à ±20 % |
| 06 | [Tumeurs cérébrales en grande dimension](notebooks/06_tumeurs_cerebrales_grande_dimension.ipynb) | 54 675 gènes pour 130 patients, sélection de variables sans fuite, effet de lot, validation croisée répétée | Exactitude équilibrée de 95,6 % avec 1 000 gènes ; la fuite de données double le score d'un modèle sans signal |
| 07 | [Contrôle qualité visuel par CNN](notebooks/07_controle_qualite_cnn.ipynb) | Vision par ordinateur sur 7 348 photos d'usine, augmentation de données, seuil orienté défauts, Grad-CAM | 453 défauts sur 453 détectés et aucune fausse alerte sur 715 pièces de test (AUC 1,000) ; le réseau dense plafonne à 0,839 |

## En images

<table>
  <tr>
    <td width="50%" valign="top"><a href="notebooks/01_depistage_diabete_classification.ipynb"><img src="docs/apercu-diabete.gif" alt="Dépistage du diabète" width="100%"></a><br><b>01 · Dépistage du diabète</b></td>
    <td width="50%" valign="top"><a href="notebooks/02_segmentation_kmeans_acp.ipynb"><img src="docs/apercu-acp.gif" alt="Segmentation et ACP" width="100%"></a><br><b>02 · Segmentation et ACP</b></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="notebooks/03_deep_learning_ann_vs_cnn.ipynb"><img src="docs/apercu-cnn.gif" alt="Réseau dense contre CNN" width="100%"></a><br><b>03 · Réseau dense contre CNN</b></td>
    <td width="50%" valign="top"><a href="https://github.com/Nganou1/process-mining-achats"><img src="https://github.com/Nganou1/process-mining-achats/raw/main/out/04_synthese_audit.png" alt="Process mining" width="100%"></a><br><b>04 · Process mining d'un cycle achats</b></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="notebooks/05_estimation_prix_immobilier_regression.ipynb"><img src="docs/apercu-immobilier.png" alt="Estimation du prix des logements" width="100%"></a><br><b>05 · Estimation du prix des logements</b></td>
    <td width="50%" valign="top"><a href="notebooks/06_tumeurs_cerebrales_grande_dimension.ipynb"><img src="docs/apercu-tumeurs.png" alt="Tumeurs cérébrales" width="100%"></a><br><b>06 · Tumeurs cérébrales en grande dimension</b></td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top"><a href="notebooks/07_controle_qualite_cnn.ipynb"><img src="docs/apercu-controle-qualite.png" alt="Contrôle qualité visuel par CNN" width="70%"></a><br><b>07 · Contrôle qualité visuel par CNN</b></td>
  </tr>
</table>

## English summary

Seven end-to-end Python projects: diabetes screening with threshold tuning for recall, unsupervised
segmentation and PCA, a dense-vs-convolutional network robustness study, process mining of a simulated
purchase-to-pay cycle with an audit memo, automated valuation of 12,219 real home sales with calibrated price
intervals, brain tumour classification from 54,675 genes with leakage-free gene selection, and visual quality
inspection of factory castings with a CNN and Grad-CAM. Each notebook starts from a business question and ends
with measured conclusions and limits.

## Lancer les notebooks

```bash
python -m venv .venv && source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Les notebooks 01 à 03 lisent leurs données dans `data/` ou les chargent depuis scikit-learn.
Le notebook 04 génère son propre journal d'événements simulé ; il nécessite Graphviz pour l'export des schémas.
Les notebooks 05 à 07 utilisent des jeux de données publics trop volumineux pour le dépôt : les télécharger
et les placer dans `data/` comme indiqué ci-dessous. Le notebook 07 entraîne un CNN en une dizaine de minutes
sur un processeur à deux cœurs.

## Données

- `data/diabetes.csv` : Pima Indians Diabetes Database (National Institute of Diabetes and Digestive and Kidney Diseases).
- `data/salaires.csv` : petit jeu pédagogique âge / salaire.
- Chiffres manuscrits : `sklearn.datasets.load_digits` (1 797 images de 8 × 8 pixels).
- `data/dvf/78.csv.gz` : Demandes de valeurs foncières géolocalisées, Yvelines, 2024 (DGFiP, Etalab, Licence Ouverte),
  [téléchargement](https://files.data.gouv.fr/geo-dvf/latest/csv/2024/departements/78.csv.gz).
- `data/Brain_GSE50161.csv` : série GEO GSE50161, normalisée par la base CuMiDa,
  [Kaggle « Brain cancer gene expression - CuMiDa »](https://www.kaggle.com/datasets/brunogrisci/brain-cancer-gene-expression-cumida).
- `data/casting/` (sous-dossiers `train` et `test`) : photos de roues de pompe de fonderie,
  [Kaggle « casting product image data for quality inspection »](https://www.kaggle.com/datasets/ravirajsinh45/real-life-industrial-dataset-of-casting-product).

## Origine

Les projets 01 à 03 et 05 à 07 partent d'exercices du cours d'intelligence artificielle du Pr Mohamed Youssfi.
Je les ai restructurés et approfondis : questions métier, protocoles d'évaluation, expériences supplémentaires
(réglage du seuil, effet de l'échelle, test de robustesse, augmentation de données, fuite de données, fourchettes
calibrées) et conclusions. Pour la régression et le CNN, j'ai remplacé les données d'exercice par des données
réelles : ventes immobilières publiques et photos prises en usine.

---

### Autres projets

| [**Groupe Orvane**](https://github.com/Nganou1/orvane-powerbi) | [**Horizon_Contrat**](https://github.com/Nganou1/horizon-contrat-excel) | [**Process mining achats**](https://github.com/Nganou1/process-mining-achats) |
|---|---|---|
| Power BI · 143 mesures DAX · RLS | Excel expert · Power Pivot · VBA | Python · PM4Py · audit SI |

[Tous mes dépôts](https://github.com/Nganou1?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/franck-nankeng-51b43b297/)

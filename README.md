# 🔢 Classification de chiffres manuscrits (MNIST)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white) ![Licence](https://img.shields.io/badge/licence-Apache--2.0-green)

Comparaison de modèles de classification d'images sur MNIST (réseaux de neurones, SVM, K plus proches voisins), avec visualisations et évaluation.

| | |
|---|---|
| **Données** | MNIST, images 28×28 en niveaux de gris |
| **Résultat** | jusqu'à environ **96 %** de précision en validation (voir le notebook) |
| **Contenu** | `MNIST_computer_vision_High_Accuracy.ipynb` |

## Lancer le projet

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow jupyter
jupyter notebook MNIST_computer_vision_High_Accuracy.ipynb
```

---

## Détails du projet


Ce projet est une implémentation de modèles de vision par ordinateur pour la classification d’images manuscrites issues du dataset **MNIST**, souvent considéré comme le “Hello World” du machine learning en vision.

## 📌 Description du projet

Ce projet est destiné à ceux qui :
- Ont une première expérience avec **Python ou R**
- Connaissent les bases de l’apprentissage automatique
- Souhaitent découvrir la **vision par ordinateur**

Ce notebook permet de s’initier à des techniques classiques telles que les **réseaux de neurones**, **SVM**, ou **K plus proches voisins (K-NN)** sur un jeu de données standard avec des caractéristiques pré-extraites.

---

## 🧾 Détails sur la compétition

> La base de données **MNIST (Modified National Institute of Standards and Technology)** contient des images de chiffres manuscrits (0 à 9) et est utilisée comme référence pour comparer les performances des algorithmes de classification.

Dans cette tâche, l’objectif est de prédire le chiffre correct à partir d’une image (en niveaux de gris, 28x28 pixels).

### 📚 Objectifs pédagogiques

- Maîtriser les bases de la **vision par ordinateur**
- Implémenter des modèles de **classification supervisée**
- Comparer la performance de différents algorithmes : régression, réseaux de neurones, SVM, K-NN, etc.

---

## 📂 Contenu du dépôt

- `MNIST_computer_vision_High_Accuracy.ipynb` : Notebook principal contenant le code complet, les visualisations et l’entraînement du modèle.
- `README.md` : Fichier explicatif du projet.


---

## 🚀 Instructions pour exécuter

1. **Cloner le dépôt** :
   ```bash
   git clone https://github.com/votre-utilisateur/nom-du-repo.git
   cd nom-du-repo

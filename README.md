# 🧠 GAN sur MNIST — Projet Fouille de Données

> Implémentation d'un Generative Adversarial Network (GAN) appliqué au dataset MNIST  
> Module Fouille de données · 2 LIG · ISG Bizerte · 2025-2026

---

## 📌 Description

Ce projet implémente un GAN (Generative Adversarial Network) from scratch en PyTorch.  
Le modèle apprend à générer des chiffres manuscrits réalistes à partir d'un vecteur de bruit aléatoire,  
en s'entraînant sur le dataset MNIST.

---

## 🏗️ Architecture

### Générateur G
| Couche | Détail |
|---|---|
| Entrée | Bruit z ∈ ℝ¹⁰⁰ — N(0,1) |
| Couche 1 | Linear(100→256) + LeakyReLU + BatchNorm |
| Couche 2 | Linear(256→512) + LeakyReLU + BatchNorm |
| Couche 3 | Linear(512→1024) + LeakyReLU + BatchNorm |
| Sortie | Linear(1024→784) + Tanh → reshape (1,28,28) |

### Discriminateur D
| Couche | Détail |
|---|---|
| Entrée | Image aplatie → 784 valeurs |
| Couche 1 | Linear(784→512) + LeakyReLU + Dropout(0.3) |
| Couche 2 | Linear(512→256) + LeakyReLU + Dropout(0.3) |
| Sortie | Linear(256→1) + Sigmoid → probabilité [0,1] |

---

## ⚙️ Paramètres d'entraînement

| Paramètre | Valeur |
|---|---|
| Optimiseur | Adam (G et D) |
| Learning rate | 0.0002 |
| Betas | (0.5, 0.999) |
| Fonction de perte | BCELoss |
| Batch size | 128 |
| Époques | 50 |
| Dataset | MNIST — 10 000 images (train) |

---

## 📊 Résultats

| Métrique | Valeur | Interprétation |
|---|---|---|
| Score D (fausses images) | 0.477 | Idéal = 0.5 ✅ |
| Diversité (écart-type) | 0.585 | Pas de mode collapse ✅ |
| Perte finale D | 0.669 | ≈ ln(2) = 0.693 ✅ |
| Différence test | 0.044 | Bonne généralisation ✅ |

---

## 🚀 Installation et utilisation

```bash
# Cloner le repo
git clone https://github.com/Hamed-Hafaiedh/gan-mnist.git
cd gan-mnist

# Installer les dépendances
pip install torch torchvision matplotlib numpy

# Lancer le notebook
jupyter notebook gan_mnist.ipynb
```

---

## 📁 Structure du projet

---

## 🛠️ Technologies utilisées

![Python](https://img.shields.io/badge/Python-3.10-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-yellow)

---

## 👨‍🎓 Auteur

**Hamed** — Étudiant en Management Information Systems (Business Intelligence)  
Institut Supérieur de Gestion de Bizerte, Tunisie
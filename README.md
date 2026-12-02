# Deep Learning – Modèles génératifs avec PyTorch

## 1. Présentation du TP

Ce tp a pour objectif de découvrir et de mettre en pratique différents modèles génératifs en utilisant **PyTorch**.

Le travail est organisé autour de trois architectures :
- **Autoencoder (AE)** : reconstruction des images à partir d'une représentation latente.
- **Variational Autoencoder (VAE)** : apprentissage d'un espace latent probabiliste permettant également de générer de nouvelles images.
- **Generative Adversarial Network (GAN)** : génération d'images à travers une compétition entre deux réseaux neuronaux.

## 2. Environnement et outils

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Kaggle Notebooks
- GPU NVIDIA Tesla T4

## 3. Datasets utilisés

| Modèle | Dataset | Description |
|---|---|---|
| AE | MNIST | Images de chiffres manuscrits |
| VAE | MNIST | Images de chiffres manuscrits |
| GAN | Abstract Art Gallery | Images de peintures abstraites |

Pour le GAN, les images ont été redimensionnées en 64 × 64 pixels, converties en RGB et normalisées entre -1 et 1. Le dataset contient 2 872 images.

## 4. Travail réalisé

### 4.1 Autoencoder (AE)

L'Autoencoder est composé de deux parties :
- Un encodeur qui transforme l'image en une représentation latente.
- Un décodeur qui reconstruit l'image à partir de cette représentation.

L'objectif est de minimiser l'erreur entre l'image originale et l'image reconstruite.

**Résultats :**
- MSE d'entraînement : 0.005270
- MSE de test : 0.005353

### 4.2 Variational Autoencoder (VAE)

Le VAE apprend un espace latent probabiliste à partir duquel il est possible de reconstruire et de générer des images.

Sa fonction de perte combine :
- La perte de reconstruction.
- La divergence KL, qui régularise l'espace latent.

**Résultats :**
- Dimension latente : 32
- Perte totale de test : 102.8612
- Perte de reconstruction : 83.0728
- Divergence KL : 19.7884
- Visualisation de l'espace latent avec PCA : 22.92 % de variance expliquée.

### 4.3 Generative Adversarial Network (GAN)

Le GAN repose sur deux réseaux qui s'entraînent simultanément :

- **Générateur** : produit des images à partir d'un bruit aléatoire.
- **Discriminateur** : distingue les images réelles des images générées.

Un DCGAN a été implémenté avec PyTorch et entraîné pendant 50 époques.

**Paramètres principaux :**
- Dimension du bruit latent : 100
- Taille des images : 64 × 64
- Nombre de feature maps : 64
- Fonction de perte : BCEWithLogitsLoss
- Optimiseur : Adam
- Learning rate : 0.0002

**Résultats :**

Le générateur produit des compositions abstraites avec différentes couleurs et textures. Certaines images restent floues ou présentent des motifs répétitifs. Les courbes de perte montrent également les fluctuations de l'entraînement.

## 5. Ce que j'ai appris

Ce TP m'a permis de mieux comprendre les modèles génératifs et leur fonctionnement avec PyTorch.

J'ai appris à :
- Construire et entraîner des réseaux neuronaux avec PyTorch.
- Comprendre le rôle de l'encodeur, du décodeur et de l'espace latent.
- Découvrir la différence entre un Autoencoder classique et un Variational Autoencoder.
- Comprendre le fonctionnement adversarial du GAN.
- Préparer des datasets, définir des fonctions de perte et utiliser des optimiseurs.
- Exploiter un GPU pour accélérer l'entraînement.
- Analyser les courbes de perte, les reconstructions et les images générées.

## 6. Conclusion

Ce travail m'a permis de découvrir trois approches différentes de l'apprentissage génératif. L'AE est principalement utilisé pour la reconstruction, le VAE permet d'apprendre un espace latent probabiliste et le GAN permet de générer de nouvelles images grâce à la compétition entre deux réseaux.

Cette expérience m'a aidé à mieux comprendre les mécanismes de génération d'images et à mettre en pratique les concepts du Deep Learning avec PyTorch.

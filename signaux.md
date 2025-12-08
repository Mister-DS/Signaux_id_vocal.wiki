# Défense de Projet : Système d'Authentification Vocale Biométrique

## 1. Vue d'ensemble : Architecture Modulaire
Ce projet est une solution complète d'authentification biométrique vocale.Il combine deux approches algorithmiques distinctes pour valider l'identité d'un utilisateur à travers un pipeline modulaire piloté par le script principal `main.py`.

L'architecture est divisée en 4 étapes clés :
1. **Entraînement & Acquisition** (`enroll.py`, `record_manager.py`) : Enregistrement des échantillons et création des modèles.
2. **Extraction de Caractéristiques** (`features.py`) : Transformation du son en données mathématique.
3. **Moteurs d'Analyse (Engines)** (`engines.py`) : Algorithmes de décision.
4. **Validation & Métriques** (`validate.py`) : Mesure de la performance.

---

## 2. Le Cœur Technique : Traitement du Signal (`features.py`)
L'efficacité du système repose sur la qualité de la transformation du signal audio en données mathématiques exploitables.

### A. Préparation du Signal
Avant toute analyse, le signal brut est traité pour garantir la constance des données :
* **Nettoyage (Noise Reduction) :** Utilisation de la librairie `noisereduce` pour soustraire le bruit de fond stationnaire.
* **Trimming :** Suppression des silences inférieurs à 20dB aux extrémités du fichier pour ne garder que la parole active.
* **Normalisation :** Ajustement de l'amplitude pour rendre le système indépendant du volume d'enregistrement (gain du microphone).

### B. Extraction des Features (Empreinte Vocale)
Le système ne compare pas l'onde sonore brute, mais des vecteurs de caractéristiques extraits chaque milliseconde:
* **MFCC (Mel-Frequency Cepstral Coefficients) :** 20 coefficients représentant le **timbre** de la voix (modélisation de l'oreille humaine).
* **Deltas & Delta-Deltas :** Calcul des dérivées première (vitesse) et seconde (accélération) des MFCC. Ces valeurs capturent la **dynamique** de la voix (la façon dont les sons évoluent).

---

## 3. Les Moteurs de Sécurité (`engines.py`)
Le projet utilise une **double vérification** pour pallier les faiblesses des systèmes mono-facteurs.

### Moteur 1 : GMM (Gaussian Mixture Models) - "Qui parle ?"
* **Approche :** Statistique / Probabiliste.
* **Fonctionnement :** Modélise la voix comme un nuage de points (clusters) dans l'espace multidimensionnel. Indépendant du texte prononcé.
* **Sécurité "Anti-Imposteur" (UBM) :** Le système intègre un modèle "Random" (Universal Background Model). L'authentification est relative : le score de l'utilisateur doit être supérieur au score du modèle "Random" avec une marge de sécurité (`safety_margin`).
    > *Formule : Score(User) > Score(Random) + Margin*

### Moteur 2 : DTW (Dynamic Time Warping) - "Que dit-il ?"
* **Approche :** Temporelle / Géométrique.
* **Fonctionnement :** Compare l'alignement temporel de la phrase prononcée avec une référence. Si l'utilisateur parle plus vite ou plus lentement, le DTW "étire" l'axe temporel pour trouver la correspondance optimale.
* **Optimisation Avancée :**
    * Utilisation de la **distance Cosinus** (plus précise pour les formes spectrales).
    * **Pondération des Deltas :** Les coefficients de dynamique (indices 20 à 40) sont multipliés par **1.5**[cite: 15]. Cela force l'algorithme à valider non seulement le timbre, mais surtout le *mouvement* correct de la phrase.

---

## 4. Validation et Métriques (`validate.py`)
Le projet inclut un module de benchmark pour mesurer objectivement la performance de la sécurité.

* **Protocole de Test :**
    * Tests "Vrai Positif" (Bon utilisateur, bonne phrase).
    * Tests "Mauvaise Phrase" (Bon utilisateur, mauvais texte).
    * Tests "Imposteur" (Mauvais utilisateur).
* **Métriques Calculées :**
    * **FAR (False Acceptance Rate) :** Taux d'acceptation d'imposteurs (Faille de sécurité).
    * **FRR (False Rejection Rate) :** Taux de rejet d'utilisateurs légitimes (Problème d'usage).

---

## 5. Visualisation (`visualize.py`)
Un outil de diagnostic graphique permet d'expliquer les décisions de l'IA ("Explainable AI"):
1.  **Barres de confiance GMM :** Visualisation de la marge de sécurité par rapport au modèle aléatoire.
2.  **Matrice DTW :** Affichage du "chemin" de moindre coût pour vérifier la synchronisation temporelle.
3.  **Spectrogrammes & MFCC :** Comparaison visuelle des fréquences et des features entre le signal *Live* et le *Template*.

---

### Conclusion
Ce projet démontre une approche robuste de la biométrie vocale en combinant l'analyse statistique (GMM) pour l'identité et l'analyse temporelle (DTW) pour le contenu, le tout validé par des métriques industrielles (FAR/FRR).
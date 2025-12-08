# Défense de Projet : Système d'Authentification Vocale Biométrique

## 1. Vue d'ensemble : Architecture Modulaire
Ce projet est une solution complète d'authentification biométrique vocale. [cite_start]Il combine deux approches algorithmiques distinctes pour valider l'identité d'un utilisateur à travers un pipeline modulaire piloté par le script principal `main.py`[cite: 40].

L'architecture est divisée en 4 étapes clés :
1.  [cite_start]**Entraînement & Acquisition** (`enroll.py`, `record_manager.py`) : Enregistrement des échantillons et création des modèles[cite: 18, 44].
2.  [cite_start]**Extraction de Caractéristiques** (`features.py`) : Transformation du son en données mathématiques[cite: 22].
3.  [cite_start]**Moteurs d'Analyse (Engines)** (`engines.py`) : Algorithmes de décision[cite: 2].
4.  [cite_start]**Validation & Métriques** (`validate.py`) : Mesure de la performance[cite: 72].

---

## 2. Le Cœur Technique : Traitement du Signal (`features.py`)
L'efficacité du système repose sur la qualité de la transformation du signal audio en données mathématiques exploitables.

### A. Préparation du Signal
Avant toute analyse, le signal brut est traité pour garantir la constance des données :
* [cite_start]**Nettoyage (Noise Reduction) :** Utilisation de la librairie `noisereduce` pour soustraire le bruit de fond stationnaire[cite: 22].
* [cite_start]**Trimming :** Suppression des silences inférieurs à 20dB aux extrémités du fichier pour ne garder que la parole active[cite: 22].
* [cite_start]**Normalisation :** Ajustement de l'amplitude pour rendre le système indépendant du volume d'enregistrement (gain du microphone)[cite: 22].

### B. Extraction des Features (Empreinte Vocale)
[cite_start]Le système ne compare pas l'onde sonore brute, mais des vecteurs de caractéristiques extraits chaque milliseconde[cite: 23]:
* **MFCC (Mel-Frequency Cepstral Coefficients) :** 20 coefficients représentant le **timbre** de la voix (modélisation de l'oreille humaine).
* **Deltas & Delta-Deltas :** Calcul des dérivées première (vitesse) et seconde (accélération) des MFCC. Ces valeurs capturent la **dynamique** de la voix (la façon dont les sons évoluent).

---

## 3. Les Moteurs de Sécurité (`engines.py`)
Le projet utilise une **double vérification** pour pallier les faiblesses des systèmes mono-facteurs.

### Moteur 1 : GMM (Gaussian Mixture Models) - "Qui parle ?"
* [cite_start]**Approche :** Statistique / Probabiliste[cite: 2].
* **Fonctionnement :** Modélise la voix comme un nuage de points (clusters) dans l'espace multidimensionnel. [cite_start]Indépendant du texte prononcé[cite: 4, 129].
* **Sécurité "Anti-Imposteur" (UBM) :** Le système intègre un modèle "Random" (Universal Background Model). [cite_start]L'authentification est relative : le score de l'utilisateur doit être supérieur au score du modèle "Random" avec une marge de sécurité (`safety_margin`)[cite: 7, 8].
    > *Formule : Score(User) > Score(Random) + Margin*

### Moteur 2 : DTW (Dynamic Time Warping) - "Que dit-il ?"
* [cite_start]**Approche :** Temporelle / Géométrique[cite: 9, 207].
* **Fonctionnement :** Compare l'alignement temporel de la phrase prononcée avec une référence. [cite_start]Si l'utilisateur parle plus vite ou plus lentement, le DTW "étire" l'axe temporel pour trouver la correspondance optimale[cite: 16].
* **Optimisation Avancée :**
    * [cite_start]Utilisation de la **distance Cosinus** (plus précise pour les formes spectrales)[cite: 16, 209].
    * [cite_start]**Pondération des Deltas :** Les coefficients de dynamique (indices 20 à 40) sont multipliés par **1.5**[cite: 15]. Cela force l'algorithme à valider non seulement le timbre, mais surtout le *mouvement* correct de la phrase.

---

## 4. Validation et Métriques (`validate.py`)
[cite_start]Le projet inclut un module de benchmark pour mesurer objectivement la performance de la sécurité[cite: 73].

* **Protocole de Test :**
    * [cite_start]Tests "Vrai Positif" (Bon utilisateur, bonne phrase)[cite: 79].
    * [cite_start]Tests "Mauvaise Phrase" (Bon utilisateur, mauvais texte)[cite: 79].
    * [cite_start]Tests "Imposteur" (Mauvais utilisateur)[cite: 77].
* **Métriques Calculées :**
    * [cite_start]**FAR (False Acceptance Rate) :** Taux d'acceptation d'imposteurs (Faille de sécurité)[cite: 83].
    * [cite_start]**FRR (False Rejection Rate) :** Taux de rejet d'utilisateurs légitimes (Problème d'usage)[cite: 82].

---

## 5. Visualisation (`visualize.py`)
[cite_start]Un outil de diagnostic graphique permet d'expliquer les décisions de l'IA ("Explainable AI")[cite: 85]:
1.  [cite_start]**Barres de confiance GMM :** Visualisation de la marge de sécurité par rapport au modèle aléatoire[cite: 86].
2.  [cite_start]**Matrice DTW :** Affichage du "chemin" de moindre coût pour vérifier la synchronisation temporelle[cite: 87].
3.  [cite_start]**Spectrogrammes & MFCC :** Comparaison visuelle des fréquences et des features entre le signal *Live* et le *Template*[cite: 89, 90].

---

### Conclusion
Ce projet démontre une approche robuste de la biométrie vocale en combinant l'analyse statistique (GMM) pour l'identité et l'analyse temporelle (DTW) pour le contenu, le tout validé par des métriques industrielles (FAR/FRR).
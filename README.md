# Fract-ol 🌀

Un générateur de fractales interactif développé en C avec la bibliothèque MiniLibX.

## 📋 Description

Fract-ol est un projet de l'école 42 qui explore le monde fascinant des fractales mathématiques. Le programme permet de visualiser et d'interagir avec les ensembles de **Mandelbrot** et de **Julia** en temps réel.

## ✨ Fonctionnalités

- **Rendu de fractales** : Mandelbrot et Julia
- **Zoom** interactif avec la molette de la souris
- **Navigation** avec les touches fléchées
- **Ajustement de la qualité** avec +/- pour modifier le nombre d'itérations
- **Julia dynamique** : Mouvement de la souris pour modifier les paramètres de Julia en temps réel
- **Palette de couleurs** psychédéliques

## 🛠️ Compilation

```bash
make
```

Le Makefile génère l'exécutable `fractol` avec une barre de progression colorée.

## 🚀 Usage

### Ensemble de Mandelbrot
```bash
./fractol mandelbrot
```

### Ensemble de Julia
```bash
./fractol julia <valeur_réelle> <valeur_imaginaire>
```

**Exemples :**
```bash
./fractol julia -0.4 0.6
./fractol julia 0.285 0.01
./fractol julia -0.8 0.156
```

## ⌨️ Contrôles

| Touche/Action | Effet |
|---------------|-------|
| **Flèches directionnelles** | Se déplacer dans la fractale |
| **Molette haut** | Zoom avant |
| **Molette bas** | Zoom arrière |
| **+ (Plus)** | Augmenter le nombre d'itérations (meilleure qualité) |
| **- (Moins)** | Diminuer le nombre d'itérations (rendu plus rapide) |
| **Mouvement souris** | Modifier les paramètres de Julia (mode Julia uniquement) |
| **ESC** | Quitter le programme |

## 📐 Concepts mathématiques

### Ensemble de Mandelbrot
L'ensemble de Mandelbrot est défini par l'itération de la formule :
```
z(n+1) = z(n)² + c
```
où `z` commence à 0 et `c` est un nombre complexe représentant un point du plan.

### Ensemble de Julia
L'ensemble de Julia utilise la même formule, mais avec `c` fixe et `z` qui varie selon le pixel :
```
z(n+1) = z(n)² + c
```

## 🎨 Système de couleurs

Le programme utilise une palette de couleurs interpolée basée sur le nombre d'itérations nécessaires pour qu'un point s'échappe de l'ensemble. Les points appartenant à l'ensemble sont affichés en blanc.

## 📁 Structure du projet

```
fract-ol/
├── includes/
│   ├── fractol.h       # Définitions et prototypes
│   ├── keysym.h        # Symboles des touches
│   └── X.h             # Définitions X11
├── events.c            # Gestion des événements (clavier, souris)
├── init.c              # Initialisation de la structure fractale
├── main.c              # Point d'entrée du programme
├── math_utils.c        # Fonctions mathématiques (mapping, nombres complexes)
├── render.c            # Rendu de la fractale
├── string_utils.c      # Utilitaires de chaînes de caractères
├── Makefile            # Compilation du projet
└── libmlx.a            # Bibliothèque graphique MiniLibX
```

## 🔧 Dépendances

- **MiniLibX** : Bibliothèque graphique simple pour macOS
- **OpenGL** : Framework graphique
- **AppKit** : Framework d'interface utilisateur macOS

## 🧹 Commandes de nettoyage

```bash
make clean   # Supprime les fichiers objets
make fclean  # Supprime les fichiers objets et l'exécutable
make re      # Recompile entièrement le projet
```

## 🎯 Spécifications techniques

- **Résolution** : 800x800 pixels
- **Itérations par défaut** : Ajustable dynamiquement
- **Valeur d'échappement** : 4 (rayon au carré)
- **Zoom initial** : 1.0

## 📚 Ressources

- [Ensemble de Mandelbrot - Wikipedia](https://fr.wikipedia.org/wiki/Ensemble_de_Mandelbrot)
- [Ensemble de Julia - Wikipedia](https://fr.wikipedia.org/wiki/Ensemble_de_Julia)
- [Fractales et chaos](https://fr.wikipedia.org/wiki/Fractale)

## 👨‍💻 Auteur

**Guillaume Cools** - École 42

---

*Projet réalisé dans le cadre du cursus de l'école 42*

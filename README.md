# Data Analysis Boilerplate 📊

Un kit de démarrage réutilisable pour les projets d'analyse de données avec Python et visualisation web.

## 🚀 Démarrage Rapide

### 1. Cloner le dépôt
```bash
git clone <url-du-repo>
cd data-analysis-boilerplate
```

### 2. Créer et activer l'environnement virtuel
```powershell
# Windows PowerShell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

```bash
# Linux/MacOS
python -m venv .venv
source .venv/bin/activate
```

### 3. Installer les dépendances
```bash
pip install -r requirements.txt
```

## 📁 Structure du Projet

```
data-analysis-boilerplate/
├── data/
│   ├── raw/           # Données brutes (non modifiées)
│   └── processed/     # Données nettoyées et transformées
├── notebooks/         # Notebooks Jupyter pour l'exploration
├── src/               # Code source Python (modules, fonctions)
├── reporting/         # Rapports Quarto (.qmd)
├── web/               # Fichiers web et visualisations
├── .gitignore         # Fichiers exclus du versioning
├── requirements.txt   # Dépendances Python
└── README.md          # Documentation du projet
```

## 📦 Dépendances Incluses

| Librairie | Usage |
|-----------|-------|
| `pandas` | Manipulation de données |
| `numpy` | Calcul numérique |
| `jupyter` | Notebooks interactifs |
| `plotly-express` | Visualisations interactives |
| `matplotlib` | Graphiques statiques |
| `seaborn` | Visualisations statistiques |
| `quarto` | Génération de rapports |

## 🛠️ Utilisation

### Lancer Jupyter Notebook
```bash
jupyter notebook
```

### Générer un rapport Quarto
```bash
quarto render reporting/mon_rapport.qmd
```

## 📝 License

MIT License - Libre d'utilisation et de modification.

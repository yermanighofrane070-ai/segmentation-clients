# Segmentation Client RFM — PFA

Segmentation de clients e-commerce basée sur l'analyse RFM (Recency, Frequency, Monetary) avec clustering K-Means et réduction dimensionnelle par ACP.

---

## Contenu du dépôt

```
├── notebook-pfa.ipynb     # Notebook principal
├── Rapport_PFA.pdf        # Rapport complet
└── Online Retail.xlsx     # Dataset (541 909 transactions)
```

---

## Comment exécuter le notebook

**1. Cloner le dépôt**
```bash
git clone https://github.com/VOTRE_USERNAME/NOM_DU_REPO.git
cd NOM_DU_REPO
```

**2. Installer les dépendances**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy openpyxl openai
```

**3. Vérifier l'emplacement du dataset**

Le fichier `Online Retail.xlsx` est inclus dans le dépôt. Assurez-vous qu'il se trouve bien dans le même dossier que `notebook-pfa.ipynb` :
```
NOM_DU_REPO/
├── notebook-pfa.ipynb
└── Online Retail.xlsx
```

**4. Modifier le chemin du dataset dans le notebook**

Ouvrez `notebook-pfa.ipynb` et recherchez la cellule contenant :
```python
df = pd.read_excel("/kaggle/input/datasets/yosryaacoubi/datasetrfm/Online Retail.xlsx")
```
Remplacez-la par :
```python
df = pd.read_excel("Online Retail.xlsx")
```

**5. Lancer le notebook**
```bash
jupyter notebook notebook-pfa.ipynb
```

Une fois Jupyter ouvert dans le navigateur, cliquez sur `notebook-pfa.ipynb` puis lancez toutes les cellules via `Kernel > Restart & Run All`.

---

## Clé API OpenRouter (optionnelle)

Certaines cellules utilisent un modèle LLM via OpenRouter pour l'interprétation des clusters. Pour les activer :

1. Créez un compte sur [openrouter.ai](https://openrouter.ai)
2. Générez une clé API
3. Définissez la variable d'environnement :
```bash
# Linux / Mac
export OPENROUTER_API_KEY="votre_clé_ici"

# Windows
set OPENROUTER_API_KEY=votre_clé_ici
```

Sans clé API, les cellules LLM renverront une erreur mais le reste du notebook fonctionnera normalement.

---

## Technologies utilisées

`Python` `Pandas` `NumPy` `Scikit-learn` `Matplotlib` `Seaborn` `PCA` `K-Means` `OpenRouter API`

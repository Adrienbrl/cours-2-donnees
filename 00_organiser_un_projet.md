# Cours 2 — Partie 1 : Organiser et préparer un projet

Dans cette partie, tu vas transformer le dossier `cours_2_donnees` en un vrai projet Python propre : une arborescence claire, un environnement virtuel géré par **uv**, et un dépôt **Git**. C'est dans ce projet que tu feras ensuite NumPy et pandas.

Lis chaque section, puis tape les commandes dans ton terminal. À la fin, ton dossier ressemblera à ceci :

```
cours_2_donnees/
├── .git/                  ← l'historique Git (dossier caché)
├── .venv/                 ← l'environnement virtuel (dossier caché)
├── .gitignore             ← ce que Git doit ignorer
├── .python-version        ← la version de Python du projet
├── 00_organiser_un_projet.md   ← ce guide
├── README.md              ← la présentation du projet
├── pyproject.toml         ← la fiche d'identité du projet et ses dépendances
├── uv.lock                ← les versions exactes installées
├── data/
│   ├── raw/               ← les données brutes, jamais modifiées
│   └── processed/         ← les données nettoyées, produites par ton code
├── notebooks/             ← les notebooks, numérotés dans l'ordre
└── src/                   ← le code Python réutilisable (.py)
```

Les dossiers qui commencent par un point (`.git`, `.venv`) sont cachés par défaut dans le Finder. Pour les voir : `Cmd + Maj + .` dans une fenêtre du Finder. VS Code, lui, les affiche.

---

## 0. Vérifier que tes outils sont installés

Ouvre un terminal (dans VS Code : menu **Terminal → Nouveau terminal**) et tape :

```bash
uv --version
git --version
```

Chaque commande doit afficher un numéro de version.

- **Si `uv` n'est pas trouvé**, installe-le avec la commande officielle, puis ferme et rouvre le terminal :

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

- **Si `git` n'est pas trouvé**, macOS te proposera d'installer les « outils de ligne de commande » : accepte.

Si c'est la première fois que tu utilises Git sur ce Mac, dis-lui qui tu es (une seule fois, c'est enregistré pour toujours). Mets l'adresse e-mail de ton compte GitHub :

```bash
git config --global user.name "Adrien Bruel"
git config --global user.email "ton.email@exemple.com"
```

---

## 1. L'arborescence d'un projet de données

Un projet de données grossit vite : des fichiers bruts, des fichiers nettoyés, des notebooks d'exploration, du code qu'on réutilise… Sans règles, on se retrouve avec `donnees_final_v2_OK.csv` et `test3.ipynb`. Une arborescence fixe règle ça : chaque chose a sa place, et n'importe qui (toi dans six mois, ton mentor, un recruteur) comprend le projet en un coup d'œil.

| Dossier ou fichier | Ce qu'on y met | Règle à retenir |
| --- | --- | --- |
| `data/raw/` | les données telles qu'on les a reçues | on **ne les modifie jamais** : si tu fais une erreur, tu peux toujours repartir de l'original |
| `data/processed/` | les données nettoyées ou transformées | elles sont **produites par ton code**, donc on peut toujours les recréer |
| `notebooks/` | l'exploration, les analyses, les graphiques | numérote-les : `01_exploration.ipynb`, `02_nettoyage.ipynb`… |
| `src/` | les fonctions Python réutilisables, dans des fichiers `.py` | quand tu copies la même fonction dans deux notebooks, elle a sa place ici |
| `README.md` | la présentation du projet | à quoi il sert, comment l'installer, comment le lancer |
| `pyproject.toml` | le nom du projet et ses dépendances | géré par uv, tu le modifies rarement à la main |

Deux règles de nommage valent pour tout le projet : pas d'espaces ni d'accents dans les noms de fichiers et de dossiers (utilise `_` ou `-`), et des noms qui disent ce que contient le fichier.

---

## 2. Les environnements virtuels : pourquoi ?

Quand tu installes une bibliothèque comme pandas, elle doit bien être rangée quelque part. Si tout le monde l'installe au même endroit sur l'ordinateur, des problèmes arrivent vite :

- Le projet A a besoin de pandas 1.5, le projet B de pandas 2.2. Impossible d'avoir les deux au même endroit.
- Tu mets à jour une bibliothèque pour un projet, et un ancien projet arrête de fonctionner.
- Ton mentor récupère ton projet, mais il ne sait pas quelles bibliothèques installer, ni dans quelle version.

**Un environnement virtuel est une installation de Python à part, propre à un seul projet.** Il vit dans un dossier `.venv` à la racine du projet et contient la version de Python et les bibliothèques de ce projet, et uniquement celles-là. Chaque projet a le sien, ils ne se gênent jamais.

Trois choses à savoir sur `.venv` :

1. Il peut peser plusieurs centaines de Mo : on **ne le partage jamais**, ni sur Git, ni par e-mail.
2. On peut le supprimer sans crainte : uv sait le recréer à l'identique.
3. C'est possible parce que la liste exacte de ce qu'il contient est écrite dans deux petits fichiers, `pyproject.toml` et `uv.lock`. Ce sont eux qu'on partage.

---

## 3. Créer le projet avec uv

**uv** est un outil qui gère à la fois les versions de Python, l'environnement virtuel et les dépendances d'un projet. Il remplace `pip` + `venv` en beaucoup plus rapide. Une **dépendance**, c'est une bibliothèque dont ton projet a besoin pour fonctionner.

### 3.1 Initialiser le projet

Place-toi dans le dossier du projet, puis initialise-le :

```bash
cd ~/Desktop/cours_python/cours_2_donnees
uv init --bare --python 3.12
```

`uv init` crée un projet. L'option `--bare` (« nu ») lui demande de ne créer que le strict minimum, le fichier `pyproject.toml`. Tu vas ajouter le reste toi-même pour comprendre à quoi sert chaque élément.

L'option `--python 3.12` écrit dans `pyproject.toml` que le projet demande au moins Python 3.12 (`requires-python = ">=3.12"`). Sans elle, uv prend la version la plus récente installée sur ton Mac, qui peut être trop récente pour certaines bibliothèques.

Fixe ensuite la version de Python du projet :

```bash
uv python pin 3.12
```

Cette commande crée le fichier `.python-version`. Si Python 3.12 n'est pas installé sur ton Mac, uv le téléchargera tout seul au moment où il en aura besoin.

### 3.2 Créer l'arborescence

```bash
mkdir -p data/raw data/processed notebooks src
```

`mkdir` crée des dossiers. L'option `-p` crée aussi les dossiers parents (`data`) et ne râle pas s'ils existent déjà.

Git ne suit que des fichiers, jamais des dossiers vides. Pour que ces dossiers fassent partie du projet même vides, on place dans chacun un fichier vide nommé `.gitkeep` (un simple nom de convention) :

```bash
touch data/raw/.gitkeep data/processed/.gitkeep src/.gitkeep
```

`touch` crée un fichier vide.

### 3.3 Ajouter les dépendances

```bash
uv add numpy pandas
```

Cette seule commande fait trois choses :

1. elle crée l'environnement virtuel `.venv` s'il n'existe pas encore ;
2. elle installe numpy et pandas dedans ;
3. elle les note dans `pyproject.toml` et écrit les versions exactes dans `uv.lock`.

Ajoute aussi `ipykernel`, le petit programme qui permet à VS Code de faire tourner des notebooks avec cet environnement :

```bash
uv add --dev ipykernel
```

L'option `--dev` le range dans les **dépendances de développement** : des outils qui te servent pour travailler (notebooks, tests…), mais dont le projet lui-même n'a pas besoin pour fonctionner.

### 3.4 Ce que contient `pyproject.toml`

Ouvre `pyproject.toml` dans VS Code. Il ressemble à ceci (tes numéros de version seront sûrement différents) :

```toml
[project]
name = "cours-2-donnees"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "numpy>=2.3.0",
    "pandas>=2.3.0",
]

[dependency-groups]
dev = [
    "ipykernel>=7.0.0",
]
```

- `[project]` : la fiche d'identité, avec le nom, la version du projet et la version de Python requise.
- `dependencies` : les bibliothèques dont le projet a besoin. `>=2.3.0` veut dire « cette version ou une plus récente ».
- `[dependency-groups]` → `dev` : les outils de développement.

Et `uv.lock` ? C'est la liste **exacte** de tout ce qui est installé, y compris les dépendances de tes dépendances (pandas a besoin d'autres bibliothèques). Il est long, tu ne le modifies jamais à la main, mais tu le gardes dans le projet. Grâce à lui, ton mentor ou toi sur un autre ordinateur obtenez exactement les mêmes versions.

### 3.5 Les commandes uv à retenir

| Commande | Ce qu'elle fait | Quand l'utiliser |
| --- | --- | --- |
| `uv add pandas` | installe une bibliothèque et la note dans le projet | dès que tu as besoin d'une nouvelle bibliothèque |
| `uv add --dev ipykernel` | pareil, en dépendance de développement | pour les outils de travail |
| `uv remove pandas` | désinstalle une bibliothèque et la retire du projet | quand tu n'en as plus besoin |
| `uv sync` | recrée ou met à jour `.venv` pour qu'il corresponde exactement à `uv.lock` | après avoir récupéré un projet (par exemple avec `git clone`), ou si `.venv` a été supprimé |
| `uv run python fichier.py` | lance un fichier Python avec l'environnement du projet | pour exécuter un script `.py` |
| `uv run python` | ouvre Python dans l'environnement du projet | pour tester une ligne rapidement |

**Retiens surtout ceci :** n'installe pas de bibliothèque avec `pip install` dans un projet uv. Passe toujours par `uv add`, sinon elle ne sera pas notée dans `pyproject.toml` et le projet ne sera plus reproductible.

---

## 4. Utiliser l'environnement dans VS Code

Pour que tes notebooks utilisent le `.venv` du projet, le plus simple est d'ouvrir **le dossier du projet** dans VS Code :

1. **Fichier → Ouvrir le dossier…** et choisis `cours_2_donnees`.
2. Ouvre ou crée un notebook dans `notebooks/`.
3. En haut à droite, clique sur **Sélectionner le noyau** (« Select Kernel »), puis **Python Environments**, puis l'environnement `.venv` du projet (son chemin se termine par `cours_2_donnees/.venv`).

Si `.venv` n'apparaît pas dans la liste, recharge la fenêtre (`Cmd + Maj + P` → **Developer: Reload Window**) et recommence.

Pour vérifier que tout fonctionne, exécute cette cellule :

```python
import numpy as np
import pandas as pd

print("NumPy", np.__version__)
print("pandas", pd.__version__)
```

Si les deux versions s'affichent, ton environnement est prêt.

---

## 5. Git : suivre l'historique du projet

Git enregistre l'historique de ton projet sous forme de **commits** : des « photos » de tes fichiers à un instant donné, avec un message qui explique ce qui a changé. Tu peux revenir à n'importe quelle photo, voir ce qui a changé et quand, et partager le projet sur GitHub.

### 5.1 Initialiser le dépôt

Toujours dans le dossier `cours_2_donnees` :

```bash
git init -b main
```

Ça crée le dossier caché `.git`, qui contiendra tout l'historique. L'option `-b main` nomme la branche principale `main`, le nom utilisé par défaut sur GitHub.

### 5.2 Le fichier `.gitignore`

Certains fichiers ne doivent **jamais** aller dans Git : l'environnement virtuel (trop lourd, et recréable), les fichiers temporaires, et surtout les secrets (mots de passe, clés d'API). On les liste dans un fichier `.gitignore` à la racine du projet.

Crée le fichier `.gitignore` dans VS Code (clic droit dans l'explorateur → **Nouveau fichier**) avec ce contenu :

```gitignore
# Environnement virtuel : recréable avec "uv sync"
.venv/

# Fichiers temporaires de Python et de Jupyter
__pycache__/
*.pyc
.ipynb_checkpoints/

# Secrets : ne jamais les partager
.env

# Fichiers système du Mac
.DS_Store
```

Chaque ligne est un modèle de nom à ignorer. Le `/` final désigne un dossier, `*` veut dire « n'importe quoi » (`*.pyc` = tous les fichiers finissant par `.pyc`) et `#` commence un commentaire.

**Et les données ?** Ici, le fichier CSV du cours est petit, on le garde dans Git. Sur un vrai projet avec de gros fichiers (plusieurs dizaines de Mo), on ajouterait `data/` au `.gitignore` et on expliquerait dans le README où récupérer les données.

### 5.3 Le fichier `README.md`

Le README est la première chose qu'on voit sur GitHub. Crée `README.md` avec par exemple :

```markdown
# Cours 2 — Données avec NumPy et pandas

Projet d'apprentissage : les bases de NumPy et de pandas,
avec un historique de parties de League of Legends.

## Installation

    uv sync

## Organisation

- `data/raw/` : données brutes
- `data/processed/` : données nettoyées
- `notebooks/` : les notebooks du cours, dans l'ordre
- `src/` : code réutilisable
```

### 5.4 Le premier commit

Regarde d'abord ce que Git voit :

```bash
git status
```

Les fichiers en rouge ne sont pas encore suivis. **Vérifie que `.venv` n'apparaît pas** : si c'est le cas, c'est que ton `.gitignore` est mal nommé ou mal placé.

Ajoute ensuite tous les fichiers, puis crée le commit :

```bash
git add .
git commit -m "Initialisation du projet avec uv"
```

- `git add .` prépare tous les fichiers du dossier (le `.` veut dire « ici ») pour le prochain commit, sauf ceux du `.gitignore`.
- `git commit -m "..."` enregistre la photo, avec un message.

`git log --oneline` affiche ensuite la liste de tes commits.

### 5.5 Écrire de bons messages de commit

Un bon message dit **ce que fait** le commit, en une phrase courte au présent :

| ❌ À éviter | ✅ Mieux |
| --- | --- |
| `modif` | `Ajoute le notebook d'exploration NumPy` |
| `test` | `Corrige le calcul du KDA quand deaths vaut 0` |
| `trucs` | `Nettoie les valeurs manquantes de la colonne golds` |

Et fais des commits **petits et fréquents** : un commit par étape logique (une fonctionnalité, une correction), plutôt qu'un énorme commit en fin de journée.

### 5.6 Publier sur GitHub (facultatif)

1. Sur github.com, crée un nouveau dépôt **vide** (sans README ni `.gitignore`, tu les as déjà) nommé par exemple `cours-2-donnees`.
2. GitHub affiche alors l'adresse du dépôt. Relie ton projet à cette adresse, puis envoie ton commit :

```bash
git remote add origin https://github.com/TON_PSEUDO/cours-2-donnees.git
git push -u origin main
```

`origin` est le nom habituel donné au dépôt distant. L'option `-u` mémorise le lien : par la suite, un simple `git push` suffira.

### 5.7 Les notebooks et Git

Un notebook enregistre aussi ses **sorties** : résultats, tableaux, graphiques. Résultat, un fichier change à chaque exécution même si ton code n'a pas bougé, et l'historique devient illisible.

Bonne habitude : avant un commit, clique sur **Effacer toutes les sorties** (« Clear All Outputs ») dans la barre du notebook, puis enregistre. Tu ne commits ainsi que ton code et tes textes.

---

## 6. Récapitulatif : un nouveau projet en 9 commandes

Pour tes prochains projets, voici toute la procédure, plus ces deux fichiers à créer à la main :

```bash
mkdir mon_projet && cd mon_projet
uv init --bare --python 3.12
uv python pin 3.12
mkdir -p data/raw data/processed notebooks src
touch data/raw/.gitkeep data/processed/.gitkeep src/.gitkeep
uv add numpy pandas
uv add --dev ipykernel
git init -b main
# créer .gitignore et README.md, puis :
git add . && git commit -m "Initialisation du projet"
```

Ce modèle est pensé pour un projet d'**analyse de données**. Pour un autre type de projet, garde la même logique et adapte deux lignes :

- **l'arborescence** (`mkdir`) : `data/` et `notebooks/` ne servent que si tu as des données et des notebooks. Un script ou une petite application aura plutôt juste `src/` (le code) et `tests/` (les tests) ;
- **les dépendances** (`uv add`) : ajoute les bibliothèques dont ce projet a besoin, par exemple `uv add requests` pour appeler une API. Et `ipykernel` seulement si tu utilises des notebooks.

Le reste ne change jamais : `uv init`, la version de Python, `git init`, le `.gitignore`, le README et le premier commit.

Et pour récupérer un projet existant (le tien sur un autre ordinateur, ou celui de quelqu'un d'autre) :

```bash
git clone https://github.com/TON_PSEUDO/cours-2-donnees.git
cd cours-2-donnees
uv sync
```

`uv sync` recrée l'environnement virtuel à l'identique, grâce à `uv.lock`.

---

## Et ensuite ?

Une fois ton premier commit fait, préviens-moi. Je déposerai dans ton projet :

- `data/raw/parties_lol.csv` : l'historique de parties de League of Legends ;
- `notebooks/01_numpy.ipynb` : la base des bases de NumPy ;
- `notebooks/02_pandas.ipynb` : les bases de pandas.

Tu feras alors ton deuxième commit : « Ajoute les notebooks et les données du cours ».

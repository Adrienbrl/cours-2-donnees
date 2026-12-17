# Antisèche pandas (et un peu de NumPy)

Garde ce fichier ouvert à côté de ton notebook. Pour l'afficher mis en forme dans VS Code : `Cmd + Maj + V`.

Dans les exemples, `df` est un DataFrame et `"col"` le nom d'une colonne.

---

## Démarrer

```python
import numpy as np
import pandas as pd

df = pd.read_csv("../data/raw/fichier.csv")   # depuis un notebook rangé dans notebooks/
```

`..` = remonter d'un dossier. Une `FileNotFoundError` vient presque toujours d'un mauvais chemin.

---

## Je veux découvrir mes données

| Je veux… | Code |
| --- | --- |
| voir les premières / dernières lignes | `df.head()` · `df.head(10)` · `df.tail(3)` |
| le nombre de lignes et de colonnes | `df.shape` |
| le nom des colonnes | `df.columns` |
| le type de chaque colonne | `df.dtypes` |
| un résumé complet (types + valeurs non nulles) | `df.info()` |
| les statistiques des colonnes numériques | `df.describe()` |
| compter chaque valeur d'une colonne | `df["col"].value_counts()` |
| la même chose en proportions | `df["col"].value_counts(normalize=True)` |
| les valeurs différentes | `df["col"].unique()` |
| le nombre de valeurs différentes | `df["col"].nunique()` |

**Les types (`dtype`) :** `int64` = entiers · `float64` = nombres à virgule (ou entiers avec des `NaN`) · `bool` = vrai/faux · `str` = texte (`object` dans les anciennes versions de pandas) · `datetime64` = dates.

---

## Je veux une statistique

```python
df["col"].mean()      # moyenne
df["col"].median()    # médiane
df["col"].sum()       # somme
df["col"].min()       # minimum
df["col"].max()       # maximum
df["col"].count()     # nombre de valeurs NON manquantes
df["col"].idxmax()    # l'étiquette (index) de la plus grande valeur
round(df["col"].mean(), 2)   # arrondir un nombre
df["col"].round(2)           # arrondir toute une colonne
```

Sur une colonne de booléens, `mean()` donne la **proportion** de `True` (ex. : un taux de victoire) et `sum()` le **nombre** de `True`.

---

## Je veux sélectionner

| Je veux… | Code | Résultat |
| --- | --- | --- |
| une colonne | `df["col"]` | une `Series` |
| plusieurs colonnes | `df[["col1", "col2"]]` | un `DataFrame` |
| des lignes par **position** | `df.iloc[0]` · `df.iloc[10:15]` | fin **exclue** |
| des lignes et colonnes par **nom** | `df.loc[0:4, ["col1", "col2"]]` | fin **incluse** |

---

## Je veux filtrer des lignes

```python
df[df["col"] > 10]                          # une condition
df[df["texte"] == "Ahri"]                   # égal à un texte
df[df["col"] != 0]                          # différent de
df[(df["a"] > 10) & (df["b"] == "Mid")]     # ET : &   (parenthèses obligatoires !)
df[(df["a"] > 10) | (df["b"] == "Mid")]     # OU : |
df[~(df["a"] > 10)]                         # NON : ~
df[df["bool"]]                              # une colonne de booléens sert directement de filtre
df[df["col"].isin(["Mid", "ADC"])]          # la valeur fait partie d'une liste
df.loc[df["col"] > 10, ["col1", "col2"]]    # filtrer ET choisir les colonnes
```

Compter les lignes qui respectent une condition : `(df["col"] > 10).sum()` ou `len(df[df["col"] > 10])`.

---

## Je veux trier

```python
df.sort_values("col")                                  # croissant
df.sort_values("col", ascending=False)                 # décroissant
df.sort_values(["a", "b"], ascending=[True, False])    # sur plusieurs colonnes
df.nlargest(5, "col")                                  # les 5 plus grandes valeurs
df.nsmallest(5, "col")                                 # les 5 plus petites
serie.sort_index()                                     # trier selon l'index (ex. : les mois)
```

---

## Je veux créer ou modifier des colonnes

```python
df["nouvelle"] = df["a"] + df["b"]              # calcul sur toutes les lignes
df["ratio"] = df["a"] / df["b"].clip(lower=1)   # éviter la division par 0
df["grand"] = df["col"] > 10                    # colonne de booléens

df["categorie"] = "Bon"                          # valeur par défaut…
df.loc[df["col"] < 2, "categorie"] = "Faible"    # …puis modifier certaines lignes

df2 = df.rename(columns={"ancien": "nouveau"})   # renommer
df2 = df.drop(columns=["col1", "col2"])          # supprimer des colonnes
copie = df.copy()                                # une vraie copie indépendante
```

**Dates :**

```python
df["date"] = pd.to_datetime(df["date"])   # texte → vraies dates
df["date"].dt.year                        # l'année
df["date"].dt.month                       # le mois (1 à 12)
df["date"].dt.day_name()                  # le jour de la semaine (en anglais)
```

---

## Je veux gérer les valeurs manquantes (`NaN`)

```python
df.isna().sum()                      # nombre de NaN par colonne
df[df["col"].isna()]                 # les lignes où il manque "col"
df.dropna()                          # supprimer les lignes avec au moins un NaN
df.dropna(subset=["col"])            # … seulement si "col" manque
df["col"].fillna(0)                  # remplacer par une valeur
df["col"].fillna(df["col"].median()) # remplacer par la médiane
df["texte"].fillna("Inconnu")        # pour une colonne de texte
```

Les statistiques de pandas (`mean`, `sum`…) **ignorent** les `NaN` par défaut. Celles de NumPy, non : utilise `np.nanmean()`.

---

## Je veux regrouper (`groupby`)

```python
df.groupby("a")["b"].mean()                    # moyenne de b pour chaque valeur de a
df.groupby("a")["b"].mean().sort_values(ascending=False)
df.groupby("a")["b"].sum()
df.groupby("a")["b"].count()
df.groupby(["a", "b"])["c"].mean()             # sur deux colonnes à la fois

stats = df.groupby("a").agg(                   # plusieurs calculs d'un coup
    nombre=("id", "count"),
    moyenne_b=("b", "mean"),
    max_c=("c", "max"),
)
stats[stats["nombre"] >= 10]                   # un résultat de groupby se filtre comme un DataFrame
```

Calculs possibles dans `agg` : `"count"`, `"sum"`, `"mean"`, `"median"`, `"min"`, `"max"`.

---

## Je veux sauvegarder

```python
df.to_csv("../data/processed/resultat.csv", index=False)   # index sans intérêt (0, 1, 2…)
stats.to_csv("../data/processed/stats.csv")                # index utile (ex. : noms) → on le garde
```

Les données nettoyées vont dans `data/processed/`. On ne modifie **jamais** les fichiers de `data/raw/`.

---

## NumPy en 10 lignes

```python
a = np.array([3, 12, 0, 7, 5])   # créer un tableau
a.shape, a.dtype                  # forme et type
a * 2                             # calcul sur toutes les valeurs
(a + b) / c                       # entre tableaux de même taille, position par position
a.mean(), a.sum(), a.max()        # statistiques
a.argmax()                        # position de la plus grande valeur
a[a >= 5]                         # filtrer avec un masque
(a >= 5).sum()                    # compter
a[(a >= 5) & (b <= 2)]            # combiner : & | avec parenthèses
np.nanmean(x), np.isnan(x)        # gérer les NaN
```

---

## Les erreurs et pièges les plus fréquents

| Ce que tu vois | La cause probable | La solution |
| --- | --- | --- |
| `FileNotFoundError` | mauvais chemin vers le fichier | vérifie les `..` et le nom du fichier |
| `KeyError: 'col'` | nom de colonne mal écrit (majuscule, espace, accent…) | vérifie avec `df.columns` |
| `ValueError: The truth value of a Series is ambiguous` | `and` / `or` au lieu de `&` / `\|`, ou parenthèses oubliées | `(cond1) & (cond2)` |
| `ChainedAssignmentError`, et la modification ne s'applique pas | deux sélections enchaînées : `df[cond]["col"] = x` | `df.loc[cond, "col"] = x` |
| ma modification a « disparu » | la plupart des méthodes renvoient un **nouveau** DataFrame | réaffecte : `df = df.sort_values("col")` |
| `inf` dans mes résultats | division par 0 | `df["b"].clip(lower=1)` |
| une moyenne qui vaut `nan` (NumPy) | un `NaN` dans le tableau | `np.nanmean()` |
| `NameError` dans un notebook | une cellule du dessus n'a pas été exécutée | exécute les cellules dans l'ordre |

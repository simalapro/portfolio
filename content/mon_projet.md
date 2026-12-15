# **Étude de la vulnérabilité sociale et des dommages matériels lors de l'ouragan Michael dans les comtés de Bay, Calhoun et Jackson (Floride).**
## *Dans quelles mesures la vulnérabilité socio-économique (SVI) des territoires touchés peut-elle expliquer les dégâts subis lors de catastrophes naturelles ? Exemple de l'ouragan Michael.*
### **Hypothèses :** </br><br/> -> **H0** : La vulnérabilité socio-économique est *la principale raison de l'ampleur des dégâts causés*. </br>->  **H1** : La vulnérabilité socio-économique n'est ***pas** la principale raison de l'ampleur des dégâts causés*.
### **Variables :** </br></br> **Explicative *(X)* :** "RPL_THEMES", indice de vulnérabilité socio-économique (SVI) </br> **Cibles *(Y)* :** *maisons_detruites*, *maisons_endommagees*, *total_endommagees_ou_detruites*, et leur taux normalisés à *total_dossiers* en **%**
### Tableau de données sources :</br>

| Données | Nom de la couche | Fournisseur | Type | Lien de téléchargement | Date de téléchargement | Système de coordonnées | Résolution / échelle | Rôle dans l'analyse |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Dégâts aux logements (Ouragan Michael, DR-4399) | `michael_degats_totaux_qgis` (`michael_degats_totaux_qgis.csv`) | FEMA (OpenFEMA) | table attributaire | [Individual Assistance Housing Registrants - Large Disasters - v1 \| FEMA.gov](https://www.fema.gov/openfema-data-page/individual-assistance-housing-registrants-large-disasters-v1) | 25 novembre 2026 | Non spatial (jointure par comté) | Comté (`Bay`, `Calhoun`, `Jackson`) | variables dépendantes ($Y$ : `maisons_detruites`, `maisons_endommagees`, `total_endommagees_ou_detruites` et taux) |
| Vulnérabilité sociale et données démographiques croisées | `temp_couche_jointe_popouragan` | CDC / ATSDR (GRASP) | vecteur (polygones) | [The Social Vulnerability Index (SVI): Data and Tools Download for Place and Health \| CDC](https://www.atsdr.cdc.gov/place-health/php/svi/svi-data-documentation-download.html) | 25 octobre 2026 | ESPG : </br> 4326-WGS 84 | Comté | variable explicative ($X$ : `RPL_THEMES`) et données socio-démographiques |
| Limites administratives des comtés US | `source_countys` | U.S. Census Bureau | vecteur (polygones) | [2018 TIGER/Line® Shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2018.html) | 25 octobre 2026 | ESPG : </br> 4326-WGS 84 | 1:500 000 | délimitation de la zone d'étude et filtrage spatial des comtés touchés |
| Réseau routier complet et dérivés (littoral / intérieur) | `source_roads` | U.S. Census Bureau | vecteur (lignes) | [2018 TIGER/Line® Shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2018.html) | 27 octobre 2026 | ESPG : </br> 4326-WGS 84 | 1:100 000 | repérage spatial, distinction littoral/intérieur et habillage cartographique |
| Trajectoire et alertes cycloniques (Michael, 2018) | `source_trajectoire_ouragan` et `source_trajectoire_points` | NOAA / National Hurricane Center (NHC) | vecteur (polygones et points) | [NHC GIS Archive - Storm Surge Watch/Warning](https://www.nhc.noaa.gov/gis/archive_wsurge.php) | 25 octobre 2026 | ESPG : </br> 4326-WGS 84 | Synoptique (6 h) | sélection spatiale des comtés traversés et suivi chronologique de l'œil |
| Zones inondées / submersion marine potentielle | `source_zones_inondees` | NOAA / National Hurricane Center (NHC) | raster | [NHC GIS Archive - Potential Storm Surge Flooding (Inundation)](https://www.nhc.noaa.gov/gis/archive_psurge.php) | 27 octobre 2026 | ESPG : </br> 4326-WGS 84 | Haute résolution côtière | caractérisation physique de l'aléa d'inondation et habillage cartographique |
| Fond de carte topographique et routier | `OSM Standard` | Contributeurs OpenStreetMap | tuiles raster (XYZ) | [openstreetmap.org](https://www.openstreetmap.org) | flux en ligne (2026) | EPSG:3857 (Pseudo-Mercator) | Multi-échelle | fond de carte général dans QGIS |

**Agrégation des dégâts et échantillon d'analyse.** Les données brutes de la FEMA recensent des demandes individuelles d'aide au logement (*Individual Assistance*) ; elles ont été agrégées à l'échelle des comtés pour obtenir des effectifs et des taux de logements détruits ou endommagés. L'analyse porte sur les trois comtés directement traversés par la trajectoire de l'ouragan Michael en Floride (`Bay`, `Calhoun` et `Jackson`), croisés avec leur indice  de vulnérabilité sociale (SVI) (`RPL_THEMES`) afin d'ajuster un modèle de régression linéaire simple.

**Ce que le notebook ajoute au projet.** Les couches `source_` restent intactes ; les pré-traitements (sous QGIS) et ce notebook ajoutent au GeoPackage (`données finales.gpkg`) les couches intermédiaires, d'entrée et de résultats suivantes :
### Organisation du GeoPackage (`données finales.gpkg`) :

| Couche ou raster | Contenu | Écrit en |
| :--- | :--- | :--- |
| `temp_countys` | extraction et filtrage spatial des comtés américains concernés par la zone d'étude | QGIS (§4) |
| `temp_couche_jointe_popouragan` | jointure intermédiaire entre les comtés et les données socio-démographiques / SVI (`RPL_THEMES`) | QGIS (§4) |
| `temp_zones_inondees` | découpage de l'emprise d'inondation potentielle (submersion marine) sur la zone d'étude et passage de raster à vecteur | QGIS (§4) |
| `temp_roads` | extraction intermédiaire du réseau routier sur l'emprise des comtés étudiés | QGIS (§4) |
| `temp_routes_littorales` | sélection intermédiaire des axes routiers situés en zone côtière | QGIS (§4) |
| `input_countys_touches` | comtés touchés par la trajectoire de l'ouragan Michael avec leur indice SVI (`RPL_THEMES`) | QGIS (§4) |
| `input_trajectoire_lignes` | tracé linéaire de la trajectoire de l'ouragan Michael reconstruit depuis `source_trajectoire_points` | QGIS (§4) |
| `input_routes_littorales` | réseau routier côtier finalisé pour l'analyse et l'habillage cartographique | QGIS (§4) |
| `input_routes_interieures` | réseau routier intérieur finalisé pour l'analyse et l'habillage cartographique | QGIS (§4) |
| `input_analyse_comtes_michael` | tableau d'analyse final : 1 ligne par comté (`Bay`, `Calhoun`, `Jackson`), variables SVI, volumes et taux normalisés de dégâts | §8 |

### Instructions pour reproduire le notebook

1. **Organisation des dossiers et chemins relatifs :**
   - Placer ce notebook (`.ipynb`), le geopackage `données finales.gpkg` et le fichier `michael_degats_totaux_qgis.csv` dans l'arborescence relative attendue par le code (à la racine du dossier de travail ou dans le sous-dossier `data/`).

2. **Environnement Python et bibliothèques requises :**
   - Python avec les bibliothèques suivantes installées : `numpy`, `pandas`, `geopandas`, `matplotlib`, `scipy`, `scikit-learn` (ainsi que `sqlite3`, inclus dans la bibliothèque standard Python).

3. **Reproductibilité et exécution complète :**
   - La graine aléatoire est fixée dès la section **1. Configuration** (`RANDOM_STATE = 42` et `np.random.default_rng(RANDOM_STATE)`) afin de garantir des résultats strictement identiques à chaque exécution.
   - Ouvrir le notebook dans JupyterLab, Jupyter Notebook ou VS Code, puis lancer **Kernel → Restart & Run All** pour exécuter l'ensemble des cellules de manière séquentielle et régénérer les figures ainsi que les couches `input_analyse_comtes_michael` et `results_regression_svi_degats` dans `données finales.gpkg`.
  
## 1. Configuration

Initialisation l'environnement de travail pour l'ensemble du notebook :
- **Imports :** chargement des bibliothèques (`numpy`, `pandas`, `geopandas`, `sqlite3`,`matplotlib`, `scipy`, `scikit-learn`).
- **Reproductibilité :** fixation de la graine aléatoire (`RANDOM_STATE = 42` et générateur `np.random.default_rng(RANDOM_STATE)`) afin d'obtenir des résultats strictement identiques à chaque exécution.
- **Chemins relatifs et paramètres :** définition des chemins relatifs vers le GeoPackage (`données finales.gpkg`) et la table des dégâts FEMA (`michael_degats_totaux_qgis.csv`), ainsi que des noms des couches d'entrée/sortie et des variables étudiées (`RPL_THEMES` et `total_endommagees_ou_detruites`).
- *Initialisation* et *import* des couches et de la *reproductibilité* sur **Python**
```python
import sqlite3
import os
import numpy as np
import pandas as pd
import geopandas as gpd
import matplotlib.pyplot as plt
from scipy import stats

from sklearn.linear_model import LinearRegression
from sklearn.model_selection import LeaveOneOut, train_test_split
from sklearn.metrics import r2_score, mean_squared_error, mean_absolute_error

#fixation de la graine aléatoire pour la reproductibilité
RANDOM_STATE = 42
rng = np.random.default_rng(RANDOM_STATE)

#paramètres et upload des données

GPKG_PATH = os.path.join("data", "geopackage", "données finales.gpkg")
if not os.path.exists(GPKG_PATH):
    GPKG_PATH = "données finales.gpkg"  # Repli si le .gpkg est à la racine du notebook

CSV_TOTAUX_PATH = os.path.join("data", "michael_degats_totaux_qgis.csv")
if not os.path.exists(CSV_TOTAUX_PATH):
    CSV_TOTAUX_PATH = "michael_degats_totaux_qgis.csv"

LAYER_COMTES_SVI = "input_countys_touches"
LAYER_TRAJECTOIRE = "input_trajectoire_lignes"

# Noms des couches exportées dans le geopackage
OUT_LAYER_INPUT = "input_analyse_comtes_michael"
OUT_LAYER_RESULTS = "results_regression_svi_degats"

SVI_COL = "RPL_THEMES"

TARGET_COL = "total_endommagees_ou_detruites"
```
## 2. Données sources

 Le contenu du GeoPackage (`données finales.gpkg`) est scanné et charge les couches brutes (`source_*`) ainsi que la table des dégâts aux logements issue de la FEMA (`michael_degats_totaux_qgis.csv`) :
- **`source_countys` :** limites administratives des comtés américains.
- **`source_trajectoire_ouragan` et `source_trajectoire_points` :** emprise et points synoptiques de suivi de l'ouragan Michael (NOAA / NHC).
- **`source_roads` :** réseau routier brut sur l'emprise d'étude.
- **`michael_degats_totaux_qgis.csv` :** bilan par comté des logements détruits et endommagés (FEMA DR-4399).

Pour chaque couche chargée, on vérifie le nombre d'entités et le SCR.
```python
#inventaire des couches disponibles dans le geopackage
with sqlite3.connect(GPKG_PATH) as conn:
    couches_gpkg = [
        row[0]
        for row in conn.execute(
            "SELECT table_name FROM gpkg_contents WHERE data_type IN ('features', 'attributes')"
        )
    ]

print("couches présentes dans le geopackage :", couches_gpkg)

#chargement des couches sources disponibles
couches_sources = {}
for nom_couche in ["source_countys", "source_trajectoire_ouragan", "source_trajectoire_points", "source_roads"]:
    if nom_couche in couches_gpkg:
        couches_sources[nom_couche] = gpd.read_file(GPKG_PATH, layer=nom_couche)
        gdf_tmp = couches_sources[nom_couche]
        print(f"- {nom_couche} : {len(gdf_tmp)} entités | SCR = {gdf_tmp.crs}")

#chargement du fichier.csv de dégâts (FEMA)
df_totaux_brut = pd.read_csv(CSV_TOTAUX_PATH)
print(f"\nTable dégâts FEMA ({CSV_TOTAUX_PATH}) : {len(df_totaux_brut)} lignes, {len(df_totaux_brut.columns)} colonnes")
display(df_totaux_brut.head())
```
## 3. Analyse exploratoire

Avant de calibrer le modèle de régression, cette section explore la distribution spatiale et statistique des variables étudiées sur les trois comtés traversés par l'ouragan Michael (*Bay*, *Calhoun* et *Jackson*) :
1. **Jointure exploratoire et statistiques descriptives :** croisement de l'indice global de vulnérabilité sociale (`RPL_THEMES`) avec les bilans de logements détruits ou endommagés (`michael_degats_totaux_qgis.csv`), ainsi que calcul des taux normalisés (en % des logements du comté ou pour 1 000 habitants) pour neutraliser l'effet de taille démographique.
2. **Cartographie thématique :** comparaison spatiale entre la vulnérabilité sociale (`RPL_THEMES`), les dégâts bruts (`total_endommagees_ou_detruites`) et le tracé de l'ouragan Michael.
3. **Corrélations initiales :** analyse bivariée (coefficients de Pearson $r$ et de Spearman $\rho$) entre la vulnérabilité sociale et l'intensité des dégâts.
```python
#chargement et préparation de la table d'analyse
comtes = gpd.read_file(GPKG_PATH, layer=LAYER_COMTES_SVI)
df_totaux = pd.read_csv(CSV_TOTAUX_PATH)

if "county_clean" in df_totaux.columns:
    df_totaux = df_totaux[df_totaux["county_clean"].astype(str).str.upper() != "TOTAL"].copy()

col_comte = next(
    (c for c in ["county_clean", "COUNTY", "NAME", "name", "County"] if c in comtes.columns),
    None,
)
assert col_comte is not None, f"Colonne comté introuvable : {list(comtes.columns)}"

comtes["_key"] = comtes[col_comte].astype(str).str.lower().str.replace(r"\s*\(county\)\s*", "", regex=True).str.strip()
df_totaux["_key"] = df_totaux["county_clean"].astype(str).str.lower().str.replace(r"\s*\(county\)\s*", "", regex=True).str.strip()

gdf_all = comtes.merge(df_totaux.drop(columns=["county_clean"], errors="ignore"), on="_key", how="left").drop(columns=["_key"])

for c in [SVI_COL, "total_dossiers", "maisons_detruites", "maisons_endommagees", "total_endommagees_ou_detruites"]:
    if c in gdf_all.columns:
        gdf_all[c] = pd.to_numeric(gdf_all[c], errors="coerce")

#calcul des taux normalisés (%)
gdf_all["taux_detruites"] = (gdf_all["maisons_detruites"] / gdf_all["total_dossiers"]) * 100
gdf_all["taux_endommagees"] = (gdf_all["maisons_endommagees"] / gdf_all["total_dossiers"]) * 100
gdf_all["taux_total_degats"] = (gdf_all["total_endommagees_ou_detruites"] / gdf_all["total_dossiers"]) * 100

# Sous-ensemble complet sur les variables d'intérêt (Bay, Calhoun, Jackson)
gdf_analyse = gdf_all.dropna(subset=[SVI_COL, TARGET_COL]).copy().reset_index(drop=True)

traj = None
if LAYER_TRAJECTOIRE in layers:
    traj_tmp = gpd.read_file(GPKG_PATH, layer=LAYER_TRAJECTOIRE)
    if not traj_tmp.empty:
        traj = traj_tmp.to_crs(gdf_all.crs) if (gdf_all.crs and traj_tmp.crs != gdf_all.crs) else traj_tmp

#analyse exploratoire

print("\n 1. ANALYSE EXPLORATOIRE")
cols_eda = [SVI_COL, "maisons_detruites", "maisons_endommagees", "total_endommagees_ou_detruites",
            "taux_detruites", "taux_endommagees", "taux_total_degats"]
print(gdf_analyse[[col_comte] + cols_eda].to_string(index=False))

#cartes SVI/taux de dégâts
fig, axes = plt.subplots(1, 2, figsize=(14, 6))
gdf_all.plot(column=SVI_COL, ax=axes[0], cmap="YlOrRd", legend=True, edgecolor="#444", linewidth=0.8,
             legend_kwds={"label": "Indice SVI (RPL_THEMES)", "shrink": 0.75})
gdf_analyse.boundary.plot(ax=axes[0], color="black", linewidth=2)
if traj is not None:
    traj.plot(ax=axes[0], color="navy", linestyle="--", linewidth=1.6)
axes[0].set_title("Vulnérabilité sociale (SVI)")
axes[0].set_axis_off()

gdf_all.plot(ax=axes[1], color = "white", edgecolor="#888", linewidth=0.6)
gdf_analyse.plot(column=TARGET_COL, ax=axes[1], cmap="OrRd", legend=True, edgecolor="black", linewidth=1.5,
                 legend_kwds={"label": f"{TARGET_COL}", "shrink": 0.75})
if traj is not None:
    traj.plot(ax=axes[1], color="navy", linestyle="--", linewidth=1.6)
axes[1].set_title(f"Dégâts observés ({TARGET_COL})")
axes[1].set_axis_off()
plt.tight_layout()
plt.show()

#distributions statistiques(histogrammes)
fig, axes = plt.subplots(1, 2, figsize=(11, 4))
gdf_analyse[SVI_COL].hist(ax=axes[0], bins=5, color="blue", edgecolor="black")
axes[0].set_title(f"Distribution de {SVI_COL}")
axes[0].set_xlabel(SVI_COL)
axes[0].set_ylabel("Effectif")

gdf_analyse[TARGET_COL].hist(ax=axes[1], bins=5, color="red", edgecolor="black")
axes[1].set_title(f"Distribution de {TARGET_COL}")
axes[1].set_xlabel(f"{TARGET_COL}")
axes[1].set_ylabel("Effectif")
plt.tight_layout()
plt.show()

#corrélation de Pearson
paires_corr = [
    ("SVI vs maisons_detruites", [SVI_COL, "maisons_detruites"]),
    ("SVI vs maisons_endommagees", [SVI_COL, "maisons_endommagees"]),
    ("SVI vs total_endommagees_ou_detruites", [SVI_COL, "total_endommagees_ou_detruites"]),
]

fig, axes = plt.subplots(1, 3, figsize=(18, 5.2), constrained_layout=True)

for ax, (titre, cols) in zip(axes, paires_corr):
    c_mat = gdf_analyse[cols].corr(method="pearson")
    im = ax.imshow(c_mat, vmin=-1, vmax=1, cmap="coolwarm")

    clean_labels = [c.replace("_ou_", "_ou\n") for c in cols]
    ax.set_xticks([0, 1])
    ax.set_yticks([0, 1])
    ax.set_xticklabels(clean_labels, rotation=20, ha="right", fontsize=9.5)
    ax.set_yticklabels(clean_labels, fontsize=9.5)

    for i in range(2):
        for j in range(2):
            v = c_mat.iloc[i, j]
            ax.text(
                j,
                i,
                f"{v:.2f}",
                ha="center",
                va="center",
                fontsize=11,
                fontweight="bold",
                color="white" if abs(v) > 0.55 else "black",
            )

    ax.set_title(titre, fontsize=10.5, pad=10)

fig.colorbar(im, ax=axes, shrink=0.82, pad=0.02, label="Pearson (r)")
fig.suptitle("Matrices de corrélation de Pearson", fontsize=13, fontweight="bold")
plt.show()
```
**Analyse exploratoire**</br></br>
![alt text](img/image.png) </br></br>
![alt text](img/image-1.png)</br></br>
![alt text](img/image-2.png)</br></br>


## 4. Chaîne de pré-traitements

Les pré-traitements spatiaux ont été exécutés en amont dans **QGIS** via le modeleur graphique `.model3` à partir des couches `source_*` afin de produire les couches intermédiaires `temp_*` puis les couches d'entrée `input_*` stockées dans `données finales.gpkg` :

1. **Sélection des comtés étudiés (`source_countys` → `temp_countys` → `input_countys_touches`) :** filtrage spatial des comtés américains étant touchés par la surcote marine et la trajectoire de l'ouragan. Jointure avec les indicateurs du *Social Vulnerability Index (SVI)* `RPL_THEMES`.
2. **Découpage des couches d'habillage et d'exposition**(`temp_zones_inondees`, `input_routes_littorales`, `input_routes_interieures`) : extraction des routes spécifiques aux comtés de la couche `temp_countys` et cela donne la couche `temp_roads` et visualisation de l'aléa de submersion marine et mise en commun avec le réseau routier `temp_roads` entre axes inondés, classifié entre 1 et 5 selon leur degré d'inondation, et intérieurs, ce qui donne les couches `input_routes_littorales` (classifiées entre 1 et 5) et la couche `input_routes_interieures` (non-classifiée).
3. **Classification de la catégorie de l'ouragan**
(`input_trajectoire_points`) est la trajectoire de l'ouragan, avec des points montrant sa trajectoire et son avancée, de sa formation, jusqu'à sa fin, au large des côtes portugaises. Dans sa table, l'attribut *INTENSITY* détermine la catégorie de l'ourgan, se basant sur la vitesse de ses vents en noeuds. Ici, la catégorie au moment de passer sur les côtes floridiennes était de 4, bien qu'il aie été monté à 5 quelques mois après son passage, soit des vents de 112 à 136 noeuds, ce qui équivaut à environ de **207** à **252 *[km/h]***. La classification est donc faite selon cet attribut `INTENSITY` pour permettre de voir la force et l'évolution de Michael
4. **Joindre le bilan des dégâts et les comtés**
`input_countys_touches` et `michael_degats_totaux_qgis.csv` se joignent pour créer une nouvelle couche, appelée `countys_avec_degats`, qui a dans sa table attributaire la vulnérabilité socio-économique (SVI) et les dégâts par comtés.
## 5. Modélisation

Cette section ajuste et évalue un modèle de **régression linéaire simple (`LinearRegression`)** reliant l'indice global de vulnérabilité sociale (`RPL_THEMES`) au nombre total de logements endommagés ou détruits (`total_endommagees_ou_detruites`) :

1. **Choix du modèle :** une régression linéaire simple par moindres carrés ordinaires est retenue afin de modéliser une relation continue parcimonieuse sans sur-ajustement sur un effectif réduit.
2. **Stratégie de validation (échantillon de test) :** le code bascule automatiquement selon la taille de l'échantillon $n$ :
   - Si $n \ge 10$, un découpage classique entraînement/test (`train_test_split` avec 25 % de test et `random_state=42`) est appliqué.
   - Si $n < 10$ (cas des $n = 3$ comtés étudiés), une **validation croisée *Leave-One-Out* (`LeaveOneOut`)** est exécutée : chaque comté est écarté à tour de rôle comme observation de test tandis que le modèle est ajusté sur les deux autres.
3. **Métriques d'évaluation :** le pouvoir explicatif et l'erreur de prédiction sont mesurés hors-échantillon puis en ajustement global à l'aide du coefficient de détermination ($R^2$), de l'erreur quadratique moyenne ($\text{RMSE}$) et de l'erreur absolue moyenne ($\text{MAE}$). </br>
```python
#modélisation

print("\n 2. MODÉLISATION PAR RÉGRESSION LINÉAIRE")
X = gdf_analyse[[SVI_COL]].values
y = gdf_analyse[TARGET_COL].values
n = len(gdf_analyse)

if n >= 10:
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)
    modele_eval = LinearRegression().fit(X_train, y_train)
    y_test_pred = modele_eval.predict(X_test)
    eval_label = f"échantillon de test (n_test = {len(y_test)})"
else:
    loo = LeaveOneOut()
    y_test = np.zeros(n)
    y_test_pred = np.zeros(n)
    for train_idx, test_idx in loo.split(X):
        m_tmp = LinearRegression().fit(X[train_idx], y[train_idx])
        y_test[test_idx] = y[test_idx]
        y_test_pred[test_idx] = m_tmp.predict(X[test_idx])
    eval_label = f"validation hors-échantillon Leave-One-Out (n = {n})"

r2_test = r2_score(y_test, y_test_pred)
rmse_test = np.sqrt(mean_squared_error(y_test, y_test_pred))
mae_test = mean_absolute_error(y_test, y_test_pred)

print(f"Évaluation ({eval_label}) :")
print(f"  - R² (hors-échantillon)   : {r2_test:.4f}")
print(f"  - RMSE (hors-échantillon) : {rmse_test:.4f}")
print(f"  - MAE (hors-échantillon)  : {mae_test:.4f}")

reg_final = LinearRegression().fit(X, y)
gdf_analyse["pred_modele"] = reg_final.predict(X)
gdf_analyse["pred_hors_echantillon"] = y_test_pred

r2_train = r2_score(y, gdf_analyse["pred_modele"])
rmse_train = np.sqrt(mean_squared_error(y, gdf_analyse["pred_modele"]))
mae_train = mean_absolute_error(y, gdf_analyse["pred_modele"])

print(f"\nParamètres du modèle final : {TARGET_COL} = {reg_final.intercept_:.4f} + ({reg_final.coef_[0]:.4f}) * {SVI_COL}")
print(f"Métriques d'ajustement global : R² = {r2_train:.4f} | RMSE = {rmse_train:.4f} | MAE = {mae_train:.4f}")

```
![alt text](img/image-3.png)</br>

## 6. Résidus

L'analyse des résidus ($e_i = Y_i - \hat{Y}_i$) permet d'évaluer la qualité d'ajustement du modèle linéaire et d'identifier les comtés où la vulnérabilité sociale (`RPL_THEMES`) sous-estime ou surestime les dégâts réellement observés :
- **Résidu positif ($e_i > 0$) :** le modèle sous-estime les dégâts (dégâts observés supérieurs à la prédiction linéaire).
- **Résidu négatif ($e_i < 0$) :** le modèle surestime les dégâts (dégâts observés inférieurs à la prédiction linéaire).
- **Diagnostic spatial et statistique :** comparaison des résidus d'ajustement (`residus_ols`) et des erreurs de prédiction hors-échantillon (`residus_loo`), accompagnée d'une carte des résidus et d'un graphique résidus vs valeurs prédites.
```python

# Chargement direct de la trajectoire depuis le GeoPackage
gdf_traj_res = gpd.read_file(GPKG_PATH, layer=LAYER_TRAJECTOIRE)

# Calcul des résidus d'ajustement OLS et des erreurs hors-échantillon (LOOCV)
gdf_analyse["residus_ols"] = gdf_analyse[TARGET_COL] - gdf_analyse["pred_modele"]
gdf_analyse["residus_loo"] = gdf_analyse[TARGET_COL] - gdf_analyse["pred_hors_echantillon"]

# Tableau récapitulatif des prédictions et résidus par comté
cols_res = [col_comte, SVI_COL, TARGET_COL, "pred_modele", "residus_ols", "pred_hors_echantillon", "residus_loo"]
print("=== Tableau des résidus par comté ===")
display(gdf_analyse[cols_res].round(2))

# Figure : Diagnostic graphique (Résidus vs Prédits) + Carte spatiale des résidus
fig, axes = plt.subplots(1, 2, figsize=(15, 5.2))

# Panneau 1 : Graphique résidus vs valeurs prédites
axes[0].axhline(0, color="black", linestyle="--", linewidth=1.2)
axes[0].scatter(
    gdf_analyse["pred_modele"],
    gdf_analyse["residus_ols"],
    s=95,
    color="#d95f02",
    edgecolor="black",
    zorder=3,
    label="Résidus OLS (ajustement)",
)
axes[0].scatter(
    gdf_analyse["pred_hors_echantillon"],
    gdf_analyse["residus_loo"],
    s=80,
    marker="D",
    color="#7570b3",
    edgecolor="black",
    zorder=3,
    label="Résidus LOOCV (test)",
)

for _, row in gdf_analyse.iterrows():
    axes[0].annotate(
        row[col_comte],
        (row["pred_modele"], row["residus_ols"]),
        xytext=(6, 5),
        textcoords="offset points",
        fontsize=9,
        fontweight="bold",
    )

axes[0].set_xlabel("Valeurs prédites (Ŷ)")
axes[0].set_ylabel("Résidus (e = Y - Ŷ)")
axes[0].set_title("1. Diagnostic des résidus vs valeurs prédites")
axes[0].legend(loc="best", fontsize=8.5)
axes[0].grid(True, linestyle=":", alpha=0.6)

# Panneau 2 : Carte des résidus d'ajustement OLS (zoomée sur les 3 comtés)
vmax_res = np.abs(gdf_analyse["residus_ols"]).max()
gdf_analyse.plot(
    column="residus_ols",
    cmap="RdBu_r",
    vmin=-vmax_res,
    vmax=vmax_res,
    legend=True,
    edgecolor="black",
    ax=axes[1],
    legend_kwds={"label": "Résidu OLS (Y - Ŷ)", "shrink": 0.78},
)
gdf_traj_res.to_crs(gdf_analyse.crs).plot(
    ax=axes[1], color="black", linewidth=2, linestyle="--", label="Trajectoire Michael"
)

# Zoom automatique sur l'emprise des 3 comtés + 15 % de marge
minx, miny, maxx, maxy = gdf_analyse.total_bounds
marge_x = (maxx - minx) * 0.15
marge_y = (maxy - miny) * 0.15
axes[1].set_xlim(minx - marge_x, maxx + marge_x)
axes[1].set_ylim(miny - marge_y, maxy + marge_y)

# Étiquettes lisibles avec fond blanc semi-transparent
for _, row in gdf_analyse.iterrows():
    pt = row.geometry.representative_point()
    axes[1].annotate(
        f"{row[col_comte]}\n({row['residus_ols']:+.0f})",
        (pt.x, pt.y),
        ha="center",
        va="center",
        fontsize=8.5,
        fontweight="bold",
        bbox=dict(boxstyle="round,pad=0.2", fc="white", ec="none", alpha=0.75),
    )

axes[1].set_title("2. Carte spatiale des résidus OLS")
axes[1].legend(loc="lower left", fontsize=8.5)
axes[1].axis("off")

plt.tight_layout()
plt.show()
```
![alt text](img/image-4.png)

## 7. Prédictions et incertitudes

Afin de quantifier la fiabilité des estimations du modèle linéaire simple ($Y = \beta_0 + \beta_1 X + \varepsilon$), cette section calcule et cartographie les **intervalles de confiance** et les **intervalles de prédiction** à 95 % :

1. **Intervalle de confiance (IC à 95 %) de la moyenne conditionnelle $\mathbb{E}[Y \mid X_0]$ :** mesure l'incertitude liée à l'estimation de la droite de régression elle-même :
   $$\hat{Y}_0 \pm t_{1-\alpha/2,\, n-2} \cdot s \sqrt{\frac{1}{n} + \frac{(X_0 - \bar{X})^2}{\sum_{i=1}^n (X_i - \bar{X})^2}}$$
2. **Intervalle de prédiction (IP à 95 %) d'une nouvelle observation $Y_0$ :** intègre en plus la variance résiduelle individuelle $s^2 = \frac{1}{n-2}\sum e_i^2$ autour de la droite :
   $$\hat{Y}_0 \pm t_{1-\alpha/2,\, n-2} \cdot s \sqrt{1 + \frac{1}{n} + \frac{(X_0 - \bar{X})^2}{\sum_{i=1}^n (X_i - \bar{X})^2}}$$
3. **Cartographie des prédictions et export SIG :** représentation spatiale des dégâts prédits `pred_modele` accompagnée de la marge d'incertitude par comté, et sauvegarde de la couche de résultats dans `données finales.gpkg`.
```python
#GRAPHIQUES PAR COMTÉ (Bay, Calhoun, Jackson)

comtes_cibles = ["Bay", "Calhoun", "Jackson"]
cols_degats = ["maisons_detruites", "maisons_endommagees", "total_endommagees_ou_detruites"]

#vérifier si il y a  plusieurs entités avec RPL_THEMES variable dans chaque comtés
has_subcounty_svi = (
    gdf_analyse.groupby(col_comte)[SVI_COL].nunique().max() > 1
)

if has_subcounty_svi:
    #matrices de corrélation de Pearson
    fig, axes = plt.subplots(1, 3, figsize=(17, 5))
    cols_mat = [SVI_COL] + cols_degats

    for ax, nom_comte in zip(axes, comtes_cibles):
        sub = gdf_analyse[gdf_analyse[col_comte].str.lower() == nom_comte.lower()][cols_mat].dropna()
        c_mat = sub.corr(method="pearson")

        im = ax.imshow(c_mat, vmin=-1, vmax=1, cmap="coolwarm")
        ax.set_xticks(range(len(cols_mat)))
        ax.set_yticks(range(len(cols_mat)))
        ax.set_xticklabels(cols_mat, rotation=30, ha="right", fontsize=9)
        ax.set_yticklabels(cols_mat, fontsize=9)

        for i in range(len(cols_mat)):
            for j in range(len(cols_mat)):
                v = c_mat.iloc[i, j]
                ax.text(j, i, f"{v:.2f}", ha="center", va="center", fontweight="bold",
                        color="white" if abs(v) > 0.55 else "black")

        ax.set_title(f"Corrélation Pearson — {nom_comte} (n = {len(sub)})", fontsize=11, pad=10)

    fig.colorbar(im, ax=axes.ravel().tolist(), shrink=0.82, pad=0.02, label="Corrélation de Pearson (r)")
    plt.suptitle("Confrontation SVI (RPL_THEMES) et dégâts par comté", fontsize=13, y=1.03)
    plt.show()

else:
    print("Note : RPL_THEMES n'a qu'1 valeur par comté (une corrélation interne à 1 seule ligne est mathématiquement NaN).")
    print("Affichage de 3 graphiques dédiés (Bay, Calhoun, Jackson) confrontant le SVI du comté et ses dégâts.")

    fig, axes = plt.subplots(1, 3, figsize=(16, 4.8))
    labels_x = ["SVI\n(RPL_THEMES)", "Taux\ndétruites", "Taux\nendommagées", "Taux total\ndégâts"]

    for ax, nom_comte in zip(axes, comtes_cibles):
        row = gdf_analyse[gdf_analyse[col_comte].str.lower() == nom_comte.lower()].iloc[0]
        #ramener sur une échelle 0, 1 pour confronter directement SVI et proportions de dégâts
        valeurs = [
            row[SVI_COL],
            row["taux_detruites"] / 100.0,
            row["taux_endommagees"] / 100.0,
            row["taux_total_degats"] / 100.0,
        ]
        couleurs = ["#1E3A5F", "#B83227", "#2B6CB0", "#DD6B20"]

        bars = ax.bar(labels_x, valeurs, color=couleurs, edgecolor="black", width=0.58)
        ax.set_ylim(0, 1.05)
        ax.set_ylabel("Indice / Proportion (0 à 1)")
        ax.set_title(
            f"{nom_comte}\n(Détruites : {int(row['maisons_detruites'])} | Endomm. : {int(row['maisons_endommagees'])})",
            fontsize=10.5,
            fontweight="bold",
        )
        ax.grid(axis="y", linestyle=":", alpha=0.6)

        for bar, val in zip(bars, valeurs):
            ax.text(
                bar.get_x() + bar.get_width() / 2,
                val + 0.025,
                f"{val:.2f}",
                ha="center",
                va="bottom",
                fontsize=9.5,
                fontweight="bold",
            )

    plt.suptitle("Confrontation SVI (RPL_THEMES) vs dégâts par comté — Bay, Calhoun, Jackson", fontsize=13, y=1.03)
    plt.tight_layout()
    plt.show()
#prédictions & incertitudes (intervalles de prédiction à 95 %)
print("\n4. PRÉDICTIONS ET QUANTIFICATION DES INCERTITUDES")

if "pred_modele" not in gdf_analyse.columns:
    gdf_analyse["pred_modele"] = reg_final.predict(gdf_analyse[[SVI_COL]].values)
if "residu" not in gdf_analyse.columns:
    gdf_analyse["residu"] = gdf_analyse[TARGET_COL] -  gdf_analyse["pred_modele"]

n = len(gdf_analyse)
dof = max(n - 2, 1)
s_err = np.sqrt(np.sum(gdf_analyse["residu"] ** 2) / dof)
x_vals = gdf_analyse[SVI_COL].values
x_mean = np.mean(x_vals)
sxx = np.sum((x_vals - x_mean) ** 2)
t_crit = stats.t.ppf(0.975, df=dof)

se_pred = s_err * np.sqrt(1.0 + (1.0 / n) + ((x_vals - x_mean) ** 2) / sxx)
gdf_analyse["ip95_marge"] = t_crit * se_pred
gdf_analyse["ip95_bas"] = gdf_analyse["pred_modele"] - gdf_analyse["ip95_marge"]
gdf_analyse["ip95_haut"] = gdf_analyse["pred_modele"] + gdf_analyse["ip95_marge"]

print(gdf_analyse[[col_comte, "pred_modele", "ip95_bas", "ip95_haut", "ip95_marge"]].to_string(index=False))

#prédictions du modèle & incertitude (demi-largeur de l'IP 95 %)
fig, axes = plt.subplots(1, 2, figsize=(14, 5.5))

gdf_all.plot(ax=axes[0], color="#f0f0f0", edgecolor="#999999", linewidth=0.6)
gdf_analyse.plot(
    column="pred_modele",
    ax=axes[0],
    cmap="OrRd",
    legend=True,
    edgecolor="black",
    linewidth=1.5,
    legend_kwds={"label": f"Prédiction ({TARGET_COL})", "shrink": 0.75},
)
axes[0].set_title(f"Carte des prédictions du modèle ({TARGET_COL})")
axes[0].set_axis_off()

gdf_all.plot(ax=axes[1], color="#f0f0f0", edgecolor="#999999", linewidth=0.6)
gdf_analyse.plot(
    column="ip95_marge",
    ax=axes[1],
    cmap="Purples",
    legend=True,
    edgecolor="black",
    linewidth=1.5,
    legend_kwds={"label": "Marge d'incertitude IP 95 % (±)", "shrink": 0.75},
)
axes[1].set_title("Carte des incertitudes (demi-largeur IP à 95 %)")
axes[1].set_axis_off()

plt.tight_layout()
plt.show()
```
![alt text](img/image-5.png)
![alt text](img/image-6.png)
![alt text](img/image-7.png)
![alt text](img/image-8.png)</br>

## 8. Export

Afin de garantir la reproductibilité complète de la chaîne géomatique et statistique sous **QGIS** comme sous **Python**, les couches finales sont écrites dans le GeoPackage `données finales.gpkg` selon la convention de nommage du projet :
1. **Couche `input` (`input_analyse_comtes_michael`) :** table attributaire et géométrique consolidée regroupant les variables d'entrée du modèle (indicateur de vulnérabilité sociale `RPL_THEMES` et bilan des dégâts FEMA `total_endommagees_ou_detruites`).
2. **Couche `results` (`results_regression_svi_degats`) :** couche complète incluant les prédictions du modèle linéaire (`pred_modele`), les prédictions hors-échantillon *Leave-One-Out* (`pred_hors_echantillon`), les résidus (`residus_ols`, `residus_loo`) ainsi que les bornes des intervalles de confiance et de prédiction à 95 %.
3. **Contrôle d'intégrité :** relecture de la table `gpkg_contents` via `geopandas` pour vérifier la présence effective des deux couches exportées.
```python
#export dans le geopackage

cols_input_export = [
    c for c in [
        col_comte, SVI_COL, "total_dossiers", "maisons_detruites",
        "maisons_endommagees", "total_endommagees_ou_detruites",
        "taux_detruites", "taux_endommagees", "taux_total_degats", "geometry"
    ] if c in gdf_analyse.columns
]
gdf_analyse[cols_input_export].to_file(GPKG_PATH, layer=OUT_LAYER_INPUT, driver="GPKG")

cols_results_export = [
    c for c in [
        col_comte, SVI_COL, TARGET_COL, "pred_modele", "pred_hors_echantillon",
        "residu", "residu_std", "ip95_bas", "ip95_haut", "ip95_marge", "geometry"
    ] if c in gdf_analyse.columns
]
gdf_analyse[cols_results_export].to_file(GPKG_PATH, layer=OUT_LAYER_RESULTS, driver="GPKG")

print(gpd.list_layers(GPKG_PATH))
```
![alt text](img/image-9.png) </br>
## 9. Conclusion

### Réponse à la question de recherche
L'analyse spatiale et statistique menée sur les trois comtés de Floride directement traversés par l'ouragan Michael (`Bay`, `Calhoun` et `Jackson`) montre que **la vulnérabilité sociale globale (`RPL_THEMES`) ne permet pas, à elle seule, d'expliquer ni de prédire le volume de logements endommagés ou détruits (`total_endommagees_ou_detruites`)** :

- **Domination de l'intensité physique de l'aléa côtier :** contrairement à l'hypothèse intuitive d'une hausse linéaire des dégâts avec la vulnérabilité socio-économique, la régression linéaire OLS met en évidence une pente négative. Le comté côtier de `Bay` — bien qu'affichant l'indice SVI le plus faible des trois — concentre l'écrasante majorité des destructions (résidu OLS positif de *+7 389* logements), car il a subi de plein fouet l'atterrissage de l'ouragan en catégorie 5 (vents maximaux et onde de tempête). À l'inverse, les comtés ruraux intérieurs (`Calhoun` et `Jackson`) présentent une vulnérabilité sociale plus marquée mais un volume absolu de dégâts nettement moindre (`Calhoun` étant fortement surestimé par le modèle linéaire, avec un résidu de *-11 906* logements).
- **Rôle distinct du SVI dans la gestion post-catastrophe :** l'indice de vulnérabilité sociale ne prédit pas l'ampleur physique de l'impact matériel, mais demeure un indicateur essentiel pour identifier les territoires intérieurs (`Calhoun`, `Jackson`) où les populations disposent de moindres capacités socio-économiques de relèvement et de reconstruction après le passage de la tempête.

---

### Limites méthodologiques et perspectives

1. **Taille d'échantillon très réduite ($n = 3$ comtés) et effet levier :**
   - Avec seulement trois unités spatiales, le modèle OLS ne dispose que d'un seul degré de liberté ($\text{degré de liberté} = 1$), ce qui génère des intervalles de confiance et de prédiction à 95 % extrêmement larges et instables.
   - La validation croisée *Leave-One-Out* confirme que le comté de `Bay` agit comme un point levier extrême : lorsqu'il est retiré de l'échantillon d'entraînement, la droite calibrée sur `Calhoun` et `Jackson` produit des prédictions hors-échantillon extrêmement élevées (jusqu'à des valeurs négatives).
2. **Omission des variables d'exposition physique et de taille du parc immobilier :**
   - Le modèle univarié n'intègre ni l'intensité locale de l'aléa (vitesse maximale des rafales, distance à la côte, emprise de la submersion marine issue de `temp_zones_inondees`), ni la densité d'enjeux exposés (nombre total de logements `E_HU` ou population totale `E_TOTPOP`). L'analyse des résidus montre que ces facteurs physiques sont le principal déterminant des destructions matérielles.
3. **Effet d'agrégation spatiale (MAUP) :**
   - L'agrégation à l'échelle du comté masque de fortes disparités locales (par exemple entre la frange littorale et l'arrière-pays au sein même du comté de `Bay`).

**Perspectives d'amélioration :** étendre l'analyse à l'ensemble des comtés de Floride et de Géorgie affectés par l'ouragan Michael ou descendre à la maille fine des secteurs de recensement (*Census Tracts*, $n \gg 30$), en formulant une régression multiple combinant vulnérabilité sociale (`RPL_THEMES`), exposition physique (distance au littoral, vitesse des vents) et l'aire bâtie des comtés.

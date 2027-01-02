# Rapport final

## Contexte

En octobre 2018, l'**ouragan Michael**, un **ouragan de catégorie 5**, et la première catastrophe de cette force à toucher le territoire américain depuis l’ouragan Andrew en 1992, a frappé les côtes floridiennes, faisant de lourds dégâts aux territoires côtiers, mais également dans les terres. Formé dans la mer des Caraïbes quelques jours plus tôt, il s’est rapidement développé grâce aux eaux chaudes de la mer sous lui. Avant de frapper la Floride, ses vents et sa pression ont été enregistrés à **260 km/h** et **919 hPa**.

L'intensité de l'ouragan a causé la mort de **72 personnes**, dont **57 aux États-Unis** et des dégâts s'élevant jusqu'à **25 milliards de dollars** ainsi que la destruction quasiment totale de la ville de **Mexico Beach** et de lourds dégâts sur la ville de **Panama City**, au-dessus de laquelle l’ouragan est resté près d’une heure et demie. Le 8 octobre, l'état d'urgence est déclaré par le gouverneur de l'état de Floride, affectant **120'000 personnes**.

Le but de ce projet est d'analyser le **taux de dégâts causés par l'ouragan** selon la **vulnérabilité socio-économique (SVI)** de chaque comté directement touchés par la catastrophe. Le but est donc de voir s'il y a corrélation entre les dégâts de l'ouragan et les SVI de chaque comté touché.

### Question de recherche
*Dans quelle mesure la vulnérabilité socio-économique (SVI) des territoires touchés peut-elle expliquer les dégâts subis lors de catastrophes naturelles ? Exemple de l'ouragan Michael.*

### Hypothèses
* **H1 (Effet amplificateur de la vulnérabilité socio-économique) :** La vulnérabilité socio-économique de chaque comté permet d'expliquer l'étendue des dégâts subis par le passage de l'ouragan Michael, que ce soit des dégâts réversibles ou non. Cette hypothèse est **rejetée** dans le cas où le $R^2\text{}$ est *inférieur* à 50%
* **H2 :**  Il n'y a pas de corrélation entre la vulnérabilité socio-économique de chaque comté et le taux de dégâts subis, que ce soit destruction totale ou dommages structurels réversibles. Cette hypothèse est **rejetée** dans le cas où le $R^2\text{}$ est *supérieur* à 50%

### Plan d'étude
1. **Traitement spatial sous QGIS (*Model Designer*) :** extraction de la trajectoire de l'ouragan Michael et des comtés directement traversés (**Bay**, **Calhoun**, **Jackson**), découpage du réseau routier floridien, qualification des routes littorales par intersection avec les zones inondées (`DN`) et jointure des données de dégâts et de vulnérabilité sociale (`SVI`).
2. **Visualisations cartographiques finales :**
   * *Carte 1 (Vue régionale) :* trajectoire complète de l'ouragan Michael selon l'échelle de Saffir-Simpson, localisation des comtés impactés en Floride et hiérarchie de l'indice SVI.
   * *Carte 2 (Zoom local) :* analyse détaillée de l'indice SVI par comté croisé avec l'exposition des routes littorales (selon leur niveau d'inondation `DN`) et des routes intérieures.
3. **Analyse statistique et modélisation :** étude de la corrélation entre l'indice SVI et le taux de dégâts par comté afin de tester les hypothèses et d'évaluer la capacité d'explication de la vulnérabilité socio-économique.
## 2.2 Méthodologie

### Géodonnées d'origine, incertitudes et sources

| Jeu de données | Description & Format | Unité & Incertitude de mesure | Source & Lien public |
| :--- | :--- | :--- | :--- |
| **Trajectoire de l'ouragan Michael (2018)** | Points de suivi synoptiques (toutes les 6 h) et ligne de trajectoire interpolée (`EPSG:4326`, vecteur). | **Vents :** nœuds (`kts`) / km/h ($\pm 5$ à $10\text{ kts}$ selon l'estimation satellite/reconnaissance aérienne).<br>**Position :** degrés décimaux (incertitude de localisation du centre estimée à $\pm 15$ à $30\text{ km}$). | **NOAA / National Hurricane Center (NHC)** — *HURDAT2 / Best Track*<br>[https://www.nhc.noaa.gov/data/](https://www.nhc.noaa.gov/data/) |
| **Limites administratives & Indice SVI (2018)** | Polygones des comtés de Floride avec indice de vulnérabilité sociale (`RPL_THEMES`, `EPSG:4269` / `4326`). | **Indice SVI :** score relatif sans unité compris entre $0$ et $1$ (centile).<br>**Incertitude :** issu des enquêtes *American Community Survey (ACS 2014–2018)* à 5 ans ; marge d'erreur statistique (MOE) variable selon la taille de l'échantillon démographique de chaque comté. | **CDC / ATSDR** — *Social Vulnerability Index (SVI 2018)*<br>[https://www.atsdr.cdc.gov/placeandhealth/svi/data_documentation_download.html](https://www.atsdr.cdc.gov/placeandhealth/svi/data_documentation_download.html) |
| **Réseau routier de Floride** | Polylignes des axes routiers principaux et secondaires (`EPSG:4326`). | **Géométrie :** mètres / degrés décimaux.<br>**Incertitude :** précision planimétrique standard des bases topographiques nationales ($\pm 5$ à $15\text{ m}$) ; ne reflète pas l'état de chaussée avant l'événement. | **U.S. Census Bureau (TIGER/Line) / FDOT**<br>[https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html) |
| **Zones inondées / Submersion côtière** | Polygones vectorisés issus d'un raster d'emprise d'inondation (`DN` de $1$ à $5$). | **Intensité / Hauteur (`DN`) :** classes discrètes ($1$ = faible à $5$ = élevé).<br>**Incertitude :** liée à la résolution spatiale du raster source ($\approx 10$ à $30\text{ m}$), aux effets d'ombrage/nuages et à la discrétisation lors de la vectorisation. | **NOAA NHC (SLOSH / Storm Surge) / FEMA**<br>[https://www.nhc.noaa.gov/surge/](https://www.nhc.noaa.gov/surge/) |
| **Données de dégâts par comté** | Table attributaire recensant l'intensité / le taux de dégâts par comté (`county_clean`). | **Taux de dégâts :** pourcentage (`%`) ou indice agrégé par comté.<br>**Incertitude :** biais de déclaration et hétérogénéité des évaluations post-catastrophe entre comtés ruraux et urbains. | **FEMA — Disaster Declarations & Damage Assessments**<br>[https://www.fema.gov/openfema-data-page](https://www.fema.gov/openfema-data-page) |

---

### Chaîne de pré-traitement

La chaîne de traitement a été automatisée via le **Modeleur graphique de QGIS (*Model Designer*, fichier `.model3`)** et centralisée dans un **GeoPackage (`données finales.gpkg`)** afin d'assurer la reproductibilité complète des résultats :

1. **Filtrage spatial des comtés traversés (*Extract by location*) :**
   * *Entrées :* couche des comtés de Floride avec SVI (`temp_countys`) et ligne de trajectoire de l'ouragan Michael (`input_trajectoire_lignes`).
   * *Opération :* sélection par intersection géométrique des comtés directement traversés par l'œil de l'ouragan (**Bay**, **Calhoun** et **Jackson**).
   * *Sortie :* `données_finales_countys_trajectoire`.

2. **Découpage du réseau routier sur la zone d'étude (*Clip*) :**
   * *Entrées :* réseau routier complet (`source_roads`) et emprise des comtés de Floride (`temp_countys`).
   * *Opération :* découpage géométrique du réseau routier à l'intérieur des limites administratives.
   * *Sortie :* `temp_roads`.

3. **Qualification des routes littorales exposées aux inondations (*Join attributes by location*) :**
   * *Entrées :* réseau routier découpé (`temp_roads`) et polygones des zones inondées (`temp_zones_inondees`).
   * *Opération :* jointure spatiale avec le prédicat géométrique **`intersect`** (relation *un-à-un*, en rejetant les entités non jointes) afin de transférer l'attribut de niveau d'inondation **`DN`** ($1$ à $5$) aux tronçons routiers touchés.
   * *Sortie :* `input_routes_littorales`.

4. **Isolation des routes intérieures non inondées (*Difference*) :**
   * *Entrées :* réseau routier découpé (`temp_roads`) et routes littorales inondées (`input_routes_littorales`).
   * *Opération :* soustraction géométrique des tronçons inondés afin d'isoler le réseau routier intérieur épargné par la submersion.
   * *Sortie :* `input_routes_interieures`.

5. **Intégration des données de dégâts par comté (*Join attributes by field value*) :**
   * *Entrées :* comtés traversés (`données_finales_countys_trajectoire`, champ `COUNTY`) et table des dégâts (`input_degats_michael`, champ `county_clean`).
   * *Opération :* jointure attributaire sur le nom normalisé du comté pour associer l'indice de vulnérabilité sociale (`RPL_THEMES`) et le taux de dégâts subis.
   * *Sortie :* `countys_avec_degats`.

*Schéma complet de la chaîne de pré-traitement dans le Modeleur graphique QGIS (`.model3`).* </br>

![alt text](img/model3.png)

## 2.3 Résultats

### Analyse cartographique et statistique au regard des hypothèses
L'analyse conjointe des cartes produites sous QGIS et des indicateurs statistiques permet de confronter nos résultats aux hypothèses initiales :
* **Le rôle de la vulnérabilité socio-économique :** Le croisement entre l'indice `SVI` (`RPL_THEMES`) et le taux de dégâts par comté révèle que **bien que les comtés intérieurs comme Calhoun et Jackson affichent un SVI très élevé (0.72 – 0.95), le comté côtier de Bay subit les dégâts matériels bruts les plus lourds malgré un SVI plus modéré (0.40 – 0.57)**. L'hypothèse **H1** est donc **confirmée**, avec un $R^2 = \text{0.5027}$ mais aussi **nuancée**, par sa faible valeur malgré tout : la vulnérabilité sociale existante aggrave la fragilité des territoires intérieurs, mais l'intensité physique de l'aléa côtier reste le facteur déterminant des dégâts immédiats. Cela peut être étendu au fait que le comté de Jackson présente le SVI le plus élevé et a subi plus de dégâts matériels que le comté de Calhoun, qui lui, est moins vulnérable socio-économiquement, ce qui nous permet de dire que des SVI plus élevés peuvent entraîner des dégâts structurels plus élevés en cas de catastrophe. Le comté de Bay est le plus touché, et cela logiquement, par son aspect côtier. </br>

![alt text](img/carte_generale_michael.png)

![alt text](img/carte_centree_comtes.png)

![alt text](img/image.png)

---

### 1) Régression spatialisée et cartographie des prédictions
Afin de modéliser spatialement la relation entre la vulnérabilité socio-économique (`SVI`) et les dégâts observés, un modèle de **régression linéaire par les moindres carrés ordinaires (OLS)** a été ajusté sur les comtés touchés ($n = \text{3}$) :

$$\widehat{\text{Dégâts}}_i = \beta_0 + \beta_1 \cdot \text{SVI}_i$$

* **Paramètres estimés :** ordonnée à l'origine $\beta_0 = \text{44307.2600}$, pente $\beta_1 = \text{-47184.2894}$, coefficient de détermination $R^2 = \text{0.5027}$ ($p\text{-value} = \text{0.498}$) et erreur quadratique moyenne $\text{RMSE} = \text{8500.2050} \text{ bâtiments}$.
* **Cartographie des prédictions :** Les valeurs prédites ($\widehat{\text{Dégâts}}_i$) et les résidus ($e_i = y_i - \hat{y}_i$) ont été réinjectés dans le GeoPackage (`données finales.gpkg`) et cartographiés sur la zone d'étude (**Figure 4**). La carte des résidus montre une **[surestimation / sous-estimation]** marquée sur le comté littoral de **Bay** (résidu positif élevé dû à la submersion marine non capturée par le seul SVI).
* **Choix et justification des intervalles de prédiction (95 %) :** Nous retenons ici les **intervalles de prédiction à 95 %** plutôt que les simples intervalles de confiance. En effet, l'intervalle de confiance ne mesure que l'incertitude sur la droite de tendance moyenne, alors que notre objectif de gestion des risques est d'évaluer la plage de dégâts plausibles **pour un comté individuel donné** (incluant à la fois l'erreur d'estimation du modèle et la variance résiduelle naturelle entre comtés). Pour nos trois comtés cibles, les valeurs prédites et leurs intervalles de prédiction à 95 % sont de **$22\,131 \pm 247\,920\text{ structures}$** pour **Bay** (contre $29\,534$ observées), **$14\,109 \pm 216\,380\text{ structures}$** pour **Calhoun** (contre $2\,373$ observées) et **$1\,369 \pm 259\,070\text{ structures}$** pour **Jackson** (contre $5\,929$ observées).

---

### 2) Quantification des incertitudes et limites

| Type d'incertitude | Sources identifiées dans l'étude | Quantification (valeurs et unités) |
| :--- | :--- | :--- |
| **Incertitude de mesure** | Imprécision du suivi satellite/aéroporté de l'ouragan (NHC), marge d'erreur des enquêtes démographiques (ACS/CDC) et résolution des rasters d'inondation. | • Position de l'œil : **$\pm 15$ à $30\text{ km}$**<br>• Vitesse des vents max : **$\pm 5$ à $10\text{ kts}$** ($\pm 9$ à $19\text{ km/h}$)<br>• Indice SVI (`RPL_THEMES`) : **$\pm 0.03$ à $0.08$** (sans unité, MOE ACS 5 ans)<br>• Réseau routier & raster inondation : **$\pm 10$ à $30\text{ m}$** |
| **Incertitude d'estimation** | Faible taille de l'échantillon spatial ($n = 3$ comtés traversés, $1$ degré de liberté) et omission de variables physiques locales (hauteur d'onde de tempête, distance à la côte) dans le modèle univarié. | • Erreur de prédiction du modèle (ajustement global) : **$\text{RMSE} = \pm 8\,500.21\text{ structures}$** ($\text{MAE} = 7\,937.45\text{ structures}$)<br>• Erreur hors-échantillon (LOOCV) : **$\text{RMSE}_{\text{LOOCV}} = \pm 34\,131.21\text{ structures}$**<br>• Demi-largeur moyenne de l'intervalle de prédiction à 95 % : **$\pm 241\,123\text{ structures}$** (entre $\pm 216\,380$ et $\pm 259\,070\text{ structures}$) |
| **Incertitude de visualisation** | Discrétisation des variables continues (SVI, prédictions) en 5 classes choroplèthes, généralisation des polylignes routières et agrégation par polygone administratif (effet MAUP). | • Seuils de classes SVI : pas de **$0.15$ à $0.20$** (sans unité)<br>• Précision d'affichage cartographique à l'échelle $1:1\,500\,000$ ($0.2\text{ mm}$ sur carte) : **$\approx \pm 300\text{ m}$** sur le terrain |

**Discussion des écarts et limites :** Les résultats s'écartent d'une corrélation positive entre SVI et dégâts en raison de la forte hétérogénéité physique entre le littoral (submersion marine massive sur le comté urbanisé de Bay) et l'intérieur des terres (vents seuls sur les comtés ruraux de Calhoun et Jackson). De plus, la faible taille de l'échantillon de comtés directement traversés ($n = 3$, avec $p = 0.498$ et $R^2_{\text{LOOCV}} = -7.02$) et l'agrégation des données à l'échelle du comté (effet de bord et MAUP) élargissent fortement les intervalles de prédiction et limitent le pouvoir explicatif du modèle univarié. Les grands écarts des variables de prédiction nous montrent le petit nombre de comtés étudiés nous provoque une grand disparité dans les modèles prédictifs, ce qui ne nous permet pas de faire des conclusions définitives dans ce travail. Travailler de manière globale pour toute la Panhandle floridienne est possible, mais compte tenu du temps donné pour réaliser ce projet, ce n'était pas réalisable.
## 2.4 Données et métadonnées

### Lien de téléchargement et architecture du projet empaqueté
L'intégralité du projet empaqueté (archive `.zip` de taille inférieure à $2\text{ Go}$) est accessible en téléchargement public à l'adresse suivante :
* **Lien de téléchargement :** `(https://unils-my.sharepoint.com/:u:/r/personal/simeon_ponserre_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fsimeon%5Fponserre%5Funil%5Fch%2FDocuments%2FDesktop%2FPrises%20de%20notes%20r%C3%A9sum%C3%A9es%20UNIL%2F3eme%20ann%C3%A9e%2Fg%C3%A9oinfo%202%2Fponserre%5Fsim%C3%A9on%5Fprojet%2Ezip&parent=%2Fpersonal%2Fsimeon%5Fponserre%5Funil%5Fch%2FDocuments%2FDesktop%2FPrises%20de%20notes%20r%C3%A9sum%C3%A9es%20UNIL%2F3eme%20ann%C3%A9e%2Fg%C3%A9oinfo%202&share=cQp9l50V1IHcR52pxvD4lgbmEgUDW0Mh0XbaM4blIxW95l11Mw)`

L'archive est organisée de manière autonome et reproductible selon l'arborescence suivante :
* `projet_ouragan_michael.qgz` : projet QGIS principal configuré avec des chemins relatifs (`./`), incluant les deux mises en page cartographiques finales et la carte des prédictions.
* `donnees_finales.gpkg` : base de données GeoPackage centralisant toutes les couches vectorielles propres (trajectoire, comtés traversés avec SVI, routes littorales, routes intérieures, dégâts et prédictions OLS) ainsi que leurs styles intégrés.
* `projetperso.model3` : fichier du Modeleur graphique QGIS permettant de réexécuter l'intégralité du pré-traitement spatial en un clic.
* `styles/` : dossier contenant les fichiers de symbologie `.qml` associés à chaque couche.
* `modelisation.ipynb` : notebook Jupyter (Python) contenant l'analyse statistique, la régression linéaire OLS, la validation croisée LOOCV et la génération des graphiques.
* `README.md` : guide pas-à-pas détaillant les prérequis logiciels (QGIS $\ge 4.2$, Python $\ge 3.11$) et la procédure d'exécution.

---

### Respect des principes FAIR
* **Findable :** Chaque jeu de données et couche finale dispose d'un nommage explicite et normalisé (sans espaces ni caractères spéciaux dans les identifiants techniques), accompagné de métadonnées complètes (titre, résumé, mots-clés thématiques, emprise géographique en Floride et date de référence d'octobre 2018).
* **Accessible :** L'archive complète est hébergée sur un dépôt en accès libre sans restriction d'authentification (`< 2 Go`) et repose exclusivement sur des sources publiques ouvertes (NOAA, CDC/ATSDR, U.S. Census Bureau, FEMA).
* **Interoperable :** Toutes les données spatiales sont stockées au format ouvert et standardisé **OGC GeoPackage (`.gpkg`)** dans un système de coordonnées de référence explicite (`EPSG:4326` / `WGS 84`), tandis que les scripts d'analyse sont fournis au format standard **Jupyter Notebook (`.ipynb`)**.
* **Reusable :** La chaîne de traitement est entièrement documentée et automatisée via le fichier `.model3` et le notebook Python ; chaque couche du GeoPackage intègre ses propres métadonnées (source d'origine, licence publique, description des champs attributaires et incertitudes associées) permettant une réutilisation directe sur d'autres événements cycloniques.

---
Google Gemini a été utilisé pour le débogage (assistance au codage Python et au format MarkDown) ainsi pour la correction orthographique et la relecture du rapport. Le traitement des données, leur analyse, le contenu du texte et la visualisation des cartes a été réalisé par moi même.

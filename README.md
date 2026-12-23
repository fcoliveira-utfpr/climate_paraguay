<div align="center">

<a href="https://fcoliveira-utfpr.github.io/climate_paraguay/"><img src="assets/banner.svg" alt="ClimaTec PY — Climate classifications of Paraguay" width="100%"></a>

# 🇵🇾 ClimaTec PY

### Paraguay's climate, pixel by pixel and district by district

<a href="https://fcoliveira-utfpr.github.io/climate_paraguay/"><img src="https://img.shields.io/badge/%F0%9F%8C%90%20OPEN%20THE%20SITE-D52B1E?style=for-the-badge" alt="Open the site"></a>
<a href="https://fcoliveira-utfpr.github.io/climate_paraguay/?secao=atlas"><img src="https://img.shields.io/badge/%F0%9F%93%9A%20ATLAS-FFFFFF?style=for-the-badge" alt="Atlas"></a>
<a href="https://fcoliveira-utfpr.github.io/climate_paraguay/mapa.html?sistema=koppen"><img src="https://img.shields.io/badge/%F0%9F%97%BA%EF%B8%8F%20MAPS-0038A8?style=for-the-badge" alt="Maps"></a>

![Visits](https://komarev.com/ghpvc/?username=fcoliveira-utfpr&repo=climate_paraguay&label=Visits&color=D52B1E&style=flat)
[![agrometeorologiapy](https://img.shields.io/badge/agrometeorologiapy-%E2%89%A5%201.6.0-0038A8.svg)](https://github.com/fcoliveira-utfpr/agrometeorologiapy)
[![Data: CHELSA V2.1](https://img.shields.io/badge/data-CHELSA%20V2.1-D52B1E.svg)](https://chelsa-climate.org/)
[![Period](https://img.shields.io/badge/normal-1991%E2%80%932020-0038A8.svg)](#-methodology)
[![Languages](https://img.shields.io/badge/languages-ES%20%C2%B7%20PT%20%C2%B7%20EN-D52B1E.svg)](#-languages)

| 🌧️ **Köppen-Geiger** | 💧 **Thornthwaite** | 🌳 **Holdridge** |
|:---:|:---:|:---:|
| 6 classes | 5 moisture classes | 2 life zones |
| [Open map →](https://fcoliveira-utfpr.github.io/climate_paraguay/mapa.html?sistema=koppen) | [Open map →](https://fcoliveira-utfpr.github.io/climate_paraguay/mapa.html?sistema=thornthwaite) | [Open map →](https://fcoliveira-utfpr.github.io/climate_paraguay/mapa.html?sistema=holdridge) |

</div>

Climate classifications of **Köppen-Geiger**, **Thornthwaite** and **Holdridge life zones** for all of
Paraguay, computed at each ~1 km pixel from the **1991–2020** climatological normals of
**CHELSA V2.1**, using the [`agrometeorologiapy`](https://github.com/fcoliveira-utfpr/agrometeorologiapy) library,
and summarized by **district** (218) and **department** (17 + Asunción). This is the Paraguayan version of
[ClimaTec Data — climas_brasil](https://fcoliveira-utfpr.github.io/climas_brasil/).

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>

## 📑 Contents

- [What the site offers](#️-what-the-site-offers)
- [Main results](#-main-results)
- [File structure](#-file-structure)
- [Data format](#-data-format)
- [Methodology](#-methodology)
- [Languages](#-languages)
- [Local use](#-local-use)
- [Libraries used](#-libraries-used)
- [Data sources and references](#-data-sources-and-references)
- [Authorship](#-authorship)

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>

## 🗺️ What the site offers

| Page | Content |
|---|---|
| [Home](https://fcoliveira-utfpr.github.io/climate_paraguay/) | Introduction, **Maps** and **Atlas** tabs |
| [Köppen-Geiger](https://fcoliveira-utfpr.github.io/climate_paraguay/mapa.html?sistema=koppen) | Interactive map of the Köppen-Geiger classification |
| [Thornthwaite](https://fcoliveira-utfpr.github.io/climate_paraguay/mapa.html?sistema=thornthwaite) | Moisture, seasonal variation, thermal efficiency and summer concentration |
| [Holdridge](https://fcoliveira-utfpr.github.io/climate_paraguay/mapa.html?sistema=holdridge) | Holdridge life zones |

On each map:

- **pixel-by-pixel** classification (~1 km) with district and department boundaries overlaid;
- filters by **department** and **district**, and an **opacity** control;
- when clicking a district: **majority class** (% of area), **climate indices**, **monthly climograph**
  (precipitation, PET and mean temperature) and **CSV** download;
- **all climates in the district** with the % of area of each (bar and list; also on mouse hover),
  since many districts have more than one climate;
- **climate at the clicked point**, read from the ~1 km layer (for Thornthwaite, the full climate type of the point);
- direct link to a district and to a point: `mapa.html?sistema=koppen&distrito=PRY.5.3_1&ponto=-22.3,-60.9`
  (district GADM code; latitude, longitude).

The **Atlas** brings together 16 national maps (classifications and climatological variables), in all three languages.

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>

## 📊 Main results

Percentage of the country's area:

| Classification | Result |
|---|---|
| 🌧️ **Köppen-Geiger** | Aw 42.7% · Cfa 33.3% · BSh 12.2% · Am 8.3% · Cwa 2.2% · Af 1.3% |
| 💧 **Thornthwaite** (moisture, AWC = 100 mm) | D 40.9% · C1 33.1% · C2 20.0% · B1 5.7% · B2 0.4% |
| 🌳 **Holdridge** (Holdridge PET) | Subtropical moist forest 60.7% · Subtropical dry forest 39.3% |

The pattern follows the west–east rainfall gradient (≈ 700 mm/year in the central Chaco and ≈ 1,800 mm/year in the
east): semiarid climate (BSh, D) and dry forest in the western Chaco; Aw/Cfa boundary near 24.5°S, where the
coldest month drops below 18 °C; humid climate (Cfa, C2, B1) in the Eastern Region.

| City | Köppen | Thornthwaite | Holdridge |
|---|---|---|---|
| Mariscal Estigarribia | BSh | DdA′a′ | Subtropical dry forest |
| Filadelfia | Aw | DdA′a′ | Subtropical dry forest |
| Concepción | Aw | C1dA′a′ | Subtropical moist forest |
| Asunción | Cfa | C1dA′a′ | Subtropical moist forest |
| Pedro Juan Caballero | Cfa | C2rA′a′ | Subtropical moist forest |
| Encarnación | Cfa | B1rA′a′ | Subtropical moist forest |
| Ciudad del Este | Cfa | C2rA′a′ | Subtropical moist forest |

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>

## 📦 File structure

```
climate_paraguay/
│
├── 🌐 Pages
│   ├── index.html                    # home, Maps (iframes) and Atlas (gallery) tabs
│   └── mapa.html                     # interactive map: ?sistema=koppen|thornthwaite|holdridge
│                                     #                  &lang=es|pt|en  &distrito=<GID_2>
│
├── ⚙️ assets/
│   ├── i18n.js                       # interface texts in Spanish, Portuguese and English
│   ├── comum.js                      # menu, navigation and number formatting
│   ├── banner.svg                    # README banner (red, white and blue stripes)
│   └── divisor.svg                   # red, white and blue stripe between sections
│
├── 📊 dados/                         # data that feeds the maps
│   ├── distritos.geojson             # 218 districts (GADM 4.1, simplified geometry ~300 m)
│   ├── departamentos.geojson         # 17 departments + Asunción (drawing only)
│   ├── distritos_koppen.csv          # majority class + Köppen variables per district
│   ├── distritos_thornthwaite.csv    # climate type + water balance indices per district
│   ├── distritos_holdridge.csv       # life zone + biotemperature and PET/P ratio per district
│   ├── mensal_distritos.json         # 1991-2020 monthly normal per district (tas, pr, pet)
│   ├── composicao_distritos.json     # % of area of each climate in each district, per layer
│   ├── legendas.json                 # code → color and class name (es/pt/en)
│   ├── camadas.json                  # path and geographic bounds of each PNG layer
│   └── camadas/                      # pixel-by-pixel classification (transparent PNG, Web Mercator)
│       ├── koppen.png
│       ├── th_umidade.png
│       ├── th_subtipo.png
│       ├── th_termica.png
│       ├── th_concentracao.png
│       └── holdridge.png
│
└── 📚 atlas/
    ├── atlas.json                    # index of figures and captions in es/pt/en
    ├── es/                           # 16 figures in Spanish
    ├── pt/                           # 16 figures in Portuguese
    └── en/                           # 16 figures in English
        ├── fig_koppen.png            # Köppen-Geiger
        ├── fig_p_anual.png           # annual precipitation
        ├── fig_p_mes_seco.png        # precipitation of the driest month
        ├── fig_t_anual.png           # mean annual temperature
        ├── fig_t_mes_frio.png        # temperature of the coldest month
        ├── fig_th_umidade.png        # Thornthwaite: moisture class
        ├── fig_th_subtipo.png        # Thornthwaite: seasonal variation
        ├── fig_th_termica.png        # Thornthwaite: thermal efficiency
        ├── fig_th_concentracao.png   # Thornthwaite: summer concentration
        ├── fig_th_im.png             # moisture index (Im)
        ├── fig_th_def.png            # annual water deficit
        ├── fig_th_exc.png            # annual water surplus
        ├── fig_pet_anual.png         # annual PET (Penman-Monteith)
        ├── fig_holdridge.png         # Holdridge life zones
        ├── fig_biotemp.png           # biotemperature
        └── fig_razao_etp.png         # PET/P ratio
```

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>

## 🧾 Data format

All CSV files have one row per district and share the columns `id` (GADM code `GID_2`), `departamento` and
`distrito`. `pct_area` is the percentage of the district's area covered by the majority class. Decimal
separator: dot.

| File | Specific columns |
|---|---|
| `distritos_koppen.csv` | `koppen` (e.g. `Cfa`), `koppen_id` (1–31), `t_anual`, `t_mes_frio`, `t_mes_quente` (°C), `p_anual`, `p_mes_seco`, `pet_anual` (mm), `composicao` (e.g. `Aw 62.8% · BSh 37.2%`) |
| `distritos_thornthwaite.csv` | `tipo` (e.g. `C2rA'a'`), `umidade_id`, `subtipo_id`, `termica_id`, `concentracao_id`, `Im`, `Ih`, `Ia` (%), `ETP_anual`, `DEF_anual`, `EXC_anual` (mm), `composicao_umidade` (e.g. `C2 86.0% · C1 14.0%`) |
| `distritos_holdridge.csv` | `zona_id` (1–38), `biotemperatura` (°C), `P_anual`, `ETP_anual` (mm; Holdridge PET), `razao_ETP`, `composicao` (zone code and %) |

`composicao_distritos.json` — `{ "<id>": { "<layer>": [[code, %], ...] } }`, layers `koppen`, `th_umidade`,
`th_subtipo`, `th_termica`, `th_concentracao` and `holdridge`; classes with ≥ 0.5% of the area, from largest to smallest.

`mensal_distritos.json` — `{ "<id>": { "tas": [12 values, °C], "pr": [12, mm], "pet": [12, mm] } }`, from January to
December.

Column names are in Portuguese, the same as in the
[climas_brasil](https://github.com/fcoliveira-utfpr/climas_brasil) repository.

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>

## 🔬 Methodology

1. **Data.** Monthly CHELSA V2.1 (`tas`, `pr`, `pet`) from 1991 to 2020, clipped to Paraguay with a 0.5°
   margin. PET (Penman-Monteith) does not exist in the source from May/2019 to December/2020: its normal uses 28–29 years.
2. **1991–2020 normal.** Monthly mean per pixel (~1 km).
3. **Classifications**, using the vectorized functions of `agrometeorologiapy`:
   - **Köppen-Geiger** — `classificacao_koppen_grade`: Alvares et al. (2013), with the f/s/w seasonality of
     Kottek et al. (2006);
   - **Thornthwaite** — `classificacao_thornthwaite_grade`: Thornthwaite (1948), Thornthwaite and Mather (1955)
     water balance, AWC = 100 mm, CHELSA Penman-Monteith PET, tables from Aparecido et al. (2016);
   - **Holdridge** — `classificacao_holdridge_grade`: 38 zones of the hexagon chart of Holdridge (1967) and Lugo et al. (1999), with the
     critical temperature line (16.97 °C); Holdridge PET = 58.93 × biotemperature.
4. **Maps.** 3×3 mode filter to remove isolated pixels and clipping by the country boundary. Areas and
   district statistics use the **unfiltered** classification.
5. **Districts.** Majority class by area (pixels weighted by cos(latitude)) and means of the variables.

> ⚠️ With Penman-Monteith PET, Thornthwaite's thermal efficiency (A′) and summer concentration (a′)
> are the same throughout Paraguay (the same happens in Brazil): the variation lies in the moisture class and in the
> subtype.

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>

## 🌍 Languages

The interface, class names and Atlas are available in **Spanish** (default), **Portuguese** and
**English**. The language is chosen with the ES · PT · EN buttons in the header or in the URL:

- <https://fcoliveira-utfpr.github.io/climate_paraguay/?lang=es>
- <https://fcoliveira-utfpr.github.io/climate_paraguay/?lang=pt>
- <https://fcoliveira-utfpr.github.io/climate_paraguay/?lang=en>

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>

## 💻 Local use

The pages read the data with `fetch`, so they require a server (they do not work with `file://`):

```bash
git clone https://github.com/fcoliveira-utfpr/climate_paraguay.git
cd climate_paraguay
python3 -m http.server 8000      # open http://localhost:8000
```

The data can also be read directly from Python:

```python
import pandas as pd

url = "https://fcoliveira-utfpr.github.io/climate_paraguay/dados/distritos_koppen.csv"
koppen = pd.read_csv(url)
print(koppen["koppen"].value_counts())
```

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>

## 🧰 Libraries used

**Agrometeorological computation**

- [**agrometeorologiapy**](https://github.com/fcoliveira-utfpr/agrometeorologiapy) (≥ 1.6.0) — climatological water
  balance and gridded Köppen-Geiger, Thornthwaite and Holdridge classifications.

**Data processing (Python)**

- [rasterio](https://rasterio.readthedocs.io/) — partial reading of CHELSA GeoTIFFs, reprojection and rasterization
- [NumPy](https://numpy.org/) · [SciPy](https://scipy.org/) (mode filter) · [pandas](https://pandas.pydata.org/)
- [GeoPandas](https://geopandas.org/) · [pyproj](https://pyproj4.github.io/pyproj/) — boundaries and projections
- [Matplotlib](https://matplotlib.org/) — Atlas figures
- [Pillow](https://python-pillow.org/) — PNG layers
- [requests](https://requests.readthedocs.io/) · [tqdm](https://tqdm.github.io/) — download and progress

**Website**

- [Leaflet](https://leafletjs.com/) — interactive map
- [Chart.js](https://www.chartjs.org/) — climographs
- [PapaParse](https://www.papaparse.com/) — CSV reading and export
- [Tailwind CSS](https://tailwindcss.com/) · [Lucide](https://lucide.dev/) — styling and icons
- Basemap: Esri World Light Gray Canvas

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>

## 📚 Data sources and references

**Data**

- **CHELSA V2.1** — Karger, D. N. et al. (2017). Climatologies at high resolution for the earth's land surface
  areas. *Scientific Data*, 4, 170122. <https://chelsa-climate.org/>
- **GADM 4.1** — administrative boundaries of Paraguay. <https://gadm.org/>

**Methods**

- Alvares, C. A. et al. (2013). Köppen's climate classification map for Brazil. *Meteorologische Zeitschrift*, 22(6), 711–728.
- Aparecido, L. E. O. et al. (2016). Köppen, Thornthwaite and Camargo climate classifications for climatic zoning in the State of Paraná, Brazil. *Ciência e Agrotecnologia*, 40(4), 405–417.
- Holdridge, L. R. (1967). *Life zone ecology*. Tropical Science Center, San José, Costa Rica.
- Kottek, M. et al. (2006). World map of the Köppen-Geiger climate classification updated. *Meteorologische Zeitschrift*, 15(3), 259–263.
- Lugo, A. E. et al. (1999). The Holdridge life zones of the conterminous United States in relation to ecosystem mapping. *Journal of Biogeography*, 26(5), 1025–1038.
- Thornthwaite, C. W. (1948). An approach toward a rational classification of climate. *Geographical Review*, 38(1), 55–94.
- Thornthwaite, C. W.; Mather, J. R. (1955). *The water balance*. Publications in Climatology, 8(1). Drexel Institute of Technology.

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>

## 👤 Authorship

**Fabrício Correia de Oliveira** — Federal University of Technology – Paraná (UTFPR), Santa Helena Campus ·
fcoliveira@utfpr.edu.br

Related projects: [climas_brasil](https://github.com/fcoliveira-utfpr/climas_brasil) ·
[agrometeorologiapy](https://github.com/fcoliveira-utfpr/agrometeorologiapy) ·
[agrometeorologia](https://github.com/fcoliveira-utfpr/agrometeorologia)

<p align="center"><img src="assets/divisor.svg" width="100%" height="12" alt=""></p>
<p align="center"><b>🇵🇾 🤝 🇧🇷 UTFPR Santa Helena Campus</b></p>

# 🌍 Beyond Economic Growth
### Exploring the relationship between Economic Growth and Food Availability

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.40-FF4B4B?logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-5.24-3F4F75?logo=plotly&logoColor=white)

An interactive data visualisation project exploring how economic prosperity, climate conditions, agricultural capacity and trade relate to food availability across countries.

**[🔗 Live Dashboard](https://beyond-economic-growth.streamlit.app/)** | [📓 Exploratory Notebooks](notebooks/) | [📊 Project Presentation](presentation/Beyond_Economic_Growth.pdf)

---

## At a Glance

| **177** | **2010–2023** | **7** |
|:---:|:---:|:---:|
| Countries | Years Covered | Dashboard Pages |

---

## Project Overview

Economic growth is often viewed as the primary driver of food security. This project investigates whether wealth alone is sufficient to explain food availability across countries.

Using integrated datasets from **FAOSTAT** and the **World Bank**, the analysis explores how **climate change**, **agricultural capacity**, and **trade** contribute to resilient food systems.

The analytical findings are presented through an interactive **Streamlit dashboard**, enabling users to explore global trends as well as country-level insights.

> *Does higher GDP per capita consistently translate into greater food availability — or does resilience depend on more than wealth alone?*

---

## Dashboard Preview

<table>
<tr>
<td width="50%"><img src="assets/dashboard_preview.png" alt="Executive Overview"/></td>
<td width="50%"><img src="assets/country_explorer.png" alt="Country Explorer"/></td>
</tr>
<tr>
<td align="center"><sub>Executive Overview — global KPIs and world map</sub></td>
<td align="center"><sub>Country Explorer — single-country deep dive vs. regional average</sub></td>
</tr>
</table>

**[→ Explore the full live dashboard](https://beyond-economic-growth.streamlit.app/)**

---

## Project Objectives

- Evaluate the relationship between GDP and food availability
- Examine the influence of climate change on food security
- Assess the contribution of agricultural land and food production
- Analyse long-term food security trends
- Develop a composite Food System Resilience Index
- Build an interactive dashboard for exploratory analysis

---

## Data Sources

| Source | Dataset |
|---------|---------|
| FAOSTAT | [Food Balance Sheets](https://www.fao.org/faostat/en/#data/FBS) |
| FAOSTAT | [Temperature Change on Land](https://www.fao.org/faostat/en/#data/ET) |
| World Bank | [GDP per Capita](https://data.worldbank.org/indicator/NY.GDP.PCAP.CD) |
| World Bank | [Population](https://data.worldbank.org/indicator/SP.POP.TOTL) |
| World Bank | [Agricultural Land (%)](https://data.worldbank.org/indicator/AG.LND.AGRI.ZS) |

**Coverage:** 177 countries · 2010–2023

---

## Repository Structure

```text
beyond-economic-growth/
├── Home.py
├── config.py
├── utils.py
├── requirements.txt
├── runtime.txt
├── README.md
│
├── assets/
│   ├── dashboard_preview.png
│   └── country_explorer.png
│
├── pages/
│
├── data/
│   └── processed/
│
├── notebooks/
│   ├── 01_Data_Preparation.ipynb
│   ├── 01_Data_Preparation.html
│   ├── 02_Analytical_Questions.ipynb
│   └── 02_Analytical_Questions.html
│
└── presentation/
    └── Beyond_Economic_Growth.pdf
```

---

## Analytical Framework

The project addresses **twelve analytical questions**, organised into four themes:

| Theme | Analytical Questions |
|---|---|
| Economy & Prosperity | AQ1, AQ6, AQ9 |
| Climate & Resilience | AQ2, AQ3, AQ4 |
| Agriculture & Trade | AQ5, AQ7, AQ8 |
| Change & Composite Analysis | AQ10, AQ11, AQ12 |

---

## Interactive Dashboard

The Streamlit dashboard consists of seven pages:

| Dashboard Page | Description |
|---|---|
| Executive Overview | Global KPIs and overview |
| Global Trends | Exploration of global trends |
| Economy & Food | Economic indicators and food availability |
| Climate Impact | Climate-related analysis |
| Agriculture & Production | Agricultural land and production patterns |
| Country Explorer | Country-level exploration and regional comparisons |
| Rankings | Country rankings based on selected indicators |

### Key Features

- Interactive filters for year and region.
- Country-level exploration with regional benchmarking.
- KPI cards with regional average comparisons.
- Interactive Plotly visualisations.
- Colour-vision-deficiency-conscious colour palette.
- Responsive dashboard layout.

---

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Dashboard Framework | Streamlit |
| Data Visualisation | Plotly |
| Data Manipulation | Pandas, NumPy |
| Statistical Analysis | SciPy |

---

## Getting Started

### Prerequisites

- Python 3.11
- pip

### Installation

Clone the repository:
```bash
git clone https://github.com/Anupriya-Segar/beyond-economic-growth
```

Install dependencies:
```bash
pip install -r requirements.txt
```

Run the dashboard:
```bash
streamlit run Home.py
```

---

## Future Improvements

Potential extensions include:

- Incorporating additional climate and environmental indicators.
- Exploring time-series forecasting for selected indicators.
- Extending the composite resilience assessment.
- Automating data updates.

---

## Author

**Anupriya Segar**


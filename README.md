# TEP4221 Project – Circular Economy and Textiles

## Project Overview

This project explores a business idea within sustainability and the circular economy, focusing on the textile and clothing industry.

The main goal is to use real-world data and Python-based analysis to investigate an environmental problem and demonstrate why a proposed circular business solution could be relevant and environmentally beneficial.

Our current focus is on textile waste, garment composition, textile reuse, and fibre-to-fibre recycling.

## Environmental Problem

Textile waste is a challenge for the circular economy because garments can contain different fibres, blends, layers, and additional components.

These characteristics can make sorting, reuse, and recycling more difficult.

We want to investigate how the composition and characteristics of post-consumer garments could affect their potential for reuse and recycling.

The analysis will help us understand where opportunities may exist for improving the circular use of textile materials.

## Proposed Business Idea

Our current business idea is a hypothetical **B2B textile pre-processing company**.

The company would prepare post-consumer garments for further recycling by:

* Identifying and analysing garment material composition.
* Sorting garments according to their material characteristics.
* Identifying potential recycling or reuse pathways.
* Removing or separating components that may create barriers to recycling.
* Preparing suitable textile materials for further fibre-to-fibre recycling.

The company would operate as a B2B service, providing prepared textile materials or pre-processing services to other businesses involved in textile recycling or clothing production.

The exact business model will be refined based on the results of the data analysis.

## Data and Python

We will use datasets related to garment composition and post-consumer textiles to investigate the problem.

Python will be used to:

* Explore the datasets and their structure.
* Clean and process the data.
* Standardize and analyse textile material categories.
* Investigate fibre composition and garment characteristics.
* Identify patterns related to textile reuse and recycling.
* Create visualizations to communicate the findings.
* Use the results to substantiate the relevance of the proposed business idea.

The final research question and analysis approach will be defined after the datasets have been reviewed and approved.

## Current Datasets

### 1. Nordic Textile Anatomy Database

**Source:** DTU Data

[Dataset – Nordic Textile Anatomy Database](https://data.dtu.dk/articles/dataset/Nordic_Textile_Anatomy_Database_Composition_of_Garments_Available_in_the_Nordic_Retail_Mass_Market_and_Post-Consumer_Textile_Waste_Market_/24581700)

The dataset contains information about garments available in the Nordic retail market and post-consumer textile waste.

We are interested in using it to investigate:

* Fibre composition.
* Single-fibre and blended garments.
* Garment structure and components.
* Material characteristics relevant to reuse and recycling.

### 2. Norwegian Post-Consumer Garment Dataset

**Source:** Zenodo

[Dataset – Norwegian Post-Consumer Garment Data](https://zenodo.org/records/18821901)

This dataset contains information about post-consumer clothing samples from donations and discarded clothing in Norway.

We are interested in using it to investigate:

* Material composition of discarded and donated garments.
* Textile fibre types and combinations.
* Garment characteristics.
* Potential challenges related to sorting and recycling.

## Dataset Approval

The datasets are currently being considered for the project and are **pending lecturer approval**.

After approval, we will determine the final dataset combination, research question, and data-processing methodology.

## Other Data Sources Considered

During the initial project research, we also considered the following sources:

* [European Environment Agency (EEA) Datahub](https://www.eea.europa.eu/en/datahub)
* [FAOSTAT](https://www.fao.org/faostat/en/#home)
* [1.5 Degree Lifestyles – Nordic climate attitudes and carbon footprints](https://zenodo.org/records/10656970)
* [EXIOBASE](https://zenodo.org/records/15689391)
* [Norwegian data portal](https://data.norge.no/nb)
* [Geonorge](https://www.geonorge.no)
* [Harmonized Fast-Fashion Garment-Variant Dataset](https://zenodo.org/records/20006389)
* [OpenTextile-NIR Dataset](https://zenodo.org/records/18269172)
* [Second-Hand Fashion Clothing Dataset](https://zenodo.org/records/12518734)

These sources were considered during the dataset selection process but are not necessarily part of the final analysis.

## Important Dataset Requirement

According to the project instructions, datasets from **Our World in Data** and **Eurostat** will not be used.

The selected data should also provide sufficient opportunities for data cleaning, processing, and analysis rather than being treated as an already fully processed dataset.


## Project Status

**Current stage: Dataset selection and lecturer approval.**

## Repository Structure

```text
TEP4221-Project/
│
├── README.md
├── docs/
├── data/
├── scripts/
├── requirements.txt
└── .gitignore
```

### Folder Description

* `docs/` – Project documentation, notes, and dataset information.
* `data/` – Original and processed datasets.
* `scripts/` – Python scripts for data processing and analysis.
* `requirements.txt` – Python dependencies.
* `.gitignore` – Files and folders excluded from version control.

# Circular Economy and Textiles

## Project Overview

This project explores a business idea within sustainability and the circular economy, focusing on the textile and clothing industry.

The main objective is to use real-world textile datasets and Python-based data analysis to investigate challenges related to post-consumer textile waste, garment composition, reuse, and fibre-to-fibre recycling.

By analysing garment characteristics and material composition, the project aims to identify patterns and potential opportunities that could support better textile sorting and pre-processing. The findings will be used to assess the relevance of a proposed circular business solution.

## Environmental Problem

Textile waste is a challenge for the circular economy. Post-consumer garments can contain different fibre types, fibre blends, multiple material layers, and additional components such as buttons, zippers, and rivets.

These characteristics can make the identification, sorting, reuse, and recycling of garments more difficult. In particular, mixed fibres and additional components may create challenges for processes that aim to recover textile materials.

This project investigates how the composition and characteristics of post-consumer garments can be analysed to better understand these challenges and identify potential opportunities for more circular use of textile materials.

## Proposed Business Idea

Our current business idea is a hypothetical **B2B textile pre-processing company**.

The proposed company would provide services to businesses involved in textile collection, sorting, reuse, and recycling. Its role would be to prepare post-consumer garments and textile materials for further processing.

Potential services include:

- Identifying and analysing garment material composition.
- Sorting garments according to their material characteristics.
- Identifying potential reuse and recycling pathways.
- Identifying components that may create barriers to further processing.
- Removing or separating selected components where appropriate.
- Preparing suitable textile materials for downstream recycling processes.

The company would operate as a B2B service provider, offering pre-processing services or prepared textile materials to other companies in the textile recycling and clothing industries.

This is a preliminary business concept. Its feasibility, target customers, services, and business model will be refined based on the data analysis and further research.

## Data and Python

The project uses three cleaned datasets related to garment composition and post-consumer textiles.

Python is used throughout the project for data preparation, exploration, and visualization. The main libraries include:

- **pandas** – data loading, cleaning, transformation, and analysis.
- **NumPy** – numerical operations and calculations.
- **Matplotlib** – data visualization.
- **openpyxl** – reading Excel files.

The analysis focuses on:

- Exploring dataset structures and data quality.
- Cleaning and processing raw data.
- Standardizing textile fibre names and material categories.
- Investigating fibre composition and garment characteristics.
- Exploring garment types, layers, and additional components.
- Comparing selected characteristics between datasets.
- Creating visualizations to communicate relevant patterns.
- Using the findings to assess the relevance of the proposed business idea.

The analysis is descriptive and exploratory. Dataset characteristics alone cannot establish whether a garment is technically recyclable, whether it will actually be recycled, or what environmental benefits a specific recycling process would achieve.

## Datasets

Three datasets are currently included in the project. Data from Our World in Data and Eurostat are not used, in accordance with the project instructions.

### 1. Nordic Textile Anatomy Database

**Source:** DTU Data

[Nordic Textile Anatomy Database – Composition of Garments Available in the Nordic Retail Mass Market and Post-Consumer Textile Waste](https://data.dtu.dk/articles/dataset/Nordic_Textile_Anatomy_Database_Composition_of_Garments_Available_in_the_Nordic_Retail_Mass_Market_and_Post-Consumer_Textile_Waste_Market_/24581700)

This database contains information about garments from the Nordic retail market and post-consumer textile waste.

Two sheets are used in this project:

| Dataset | Description |
|---|---|
| `RMM_DK` | New garments from the Danish retail mass market, with fibre composition information obtained from garment labels. |
| `PCTWM_SE` | Garments from Swedish post-consumer textile bales, covering pre-sorted and post-sorted material. |

The two datasets provide different perspectives on garment composition: new garments entering the market and garments collected after consumer use.

### 2. Norwegian Post-Consumer Garment Dataset (NPCGA), Version 1.1

**Source:** Zenodo, version 1.1, published 1 June 2026.

[Norway post-consumer garment data and images: 16,464 clothing samples from donations and discards](https://doi.org/10.5281/zenodo.20440761)

NPCGA contains information about 16,464 post-consumer garments collected in Norway. Version 1.1 provides cleaned and renamed column labels and documentation describing the variables and codes.

The dataset includes information about:

- Product type and colour.
- Degree of wear, using a scale from 1 to 5 (5 represents the best condition).
- Up to four garment layers.
- Up to 19 fibre slots per layer, including fibre names and percentages.
- Counts of findings and trims, such as buttons, zippers, rivets, and similar components.
- Collection areas, sites, and collection streams.

The dataset includes two collection streams: `Donation` and `T_waste`. Their counts and characteristics can be explored, but differences between streams should be interpreted carefully because collection sites and streams are not fully independent.

### Dataset Limitations

The datasets have different collection methods, geographical contexts, and variable definitions. Therefore, comparisons between them must consider these differences.

These limitations are considered when interpreting the results and developing the business idea.

## Data Cleaning and Traceability

The original raw datasets are preserved and are not modified by the cleaning notebooks.

Each cleaning notebook creates a processed dataset for subsequent analysis. Where applicable, original values are retained in corresponding `_original` columns to support traceability.

The cleaning process also produces supporting files, such as cleaning logs and column maps, documenting transformations and changes made during processing.

Processed datasets are stored separately from the original files:

- `data/raw/` – original source files.
- `data/processed/` – cleaned datasets and supporting cleaning outputs.

This separation makes it possible to reproduce the analysis and trace how the original data was transformed.

## Notebooks and Analysis Workflow

The notebooks are organized by dataset and analysis stage. Run the cleaning notebook before its corresponding EDA notebook.

| Notebook | Purpose | Main output |
|---|---|---|
| `01_RMM_Data_Cleaning.ipynb` | Clean the RMM_DK dataset | `RMM_DK_clean.csv` |
| `02_RMM_EDA.ipynb` | Explore RMM_DK | Tables and figures |
| `03_PCTWM_Data_Cleaning.ipynb` | Clean the PCTWM_SE dataset | `PCTWM_SE_clean.csv`, `PCTWM_SE_column_map.csv` |
| `04_PCTWM_EDA.ipynb` | Explore PCTWM_SE | Tables and figures |
| `05_RMM_vs_PCTWM_Comparison.ipynb` | Compare RMM_DK and PCTWM_SE | Comparison tables and figures |
| `06_NPCGA_Data_Cleaning.ipynb` | Clean NPCGA version 1.1 | `NPCGA_clean.csv`, `NPCGA_cleaning_log.csv`, `NPCGA_column_map.csv` |
| `07_NPCGA_EDA.ipynb` | Explore NPCGA version 1.1 | Tables and figures |

### Draft and Final Notebooks

The project contains two types of notebooks:

- **Draft notebooks** ( `DRAFT` in the filename) are used for experimentation, testing ideas, trying different approaches, and fixing errors. They may contain incomplete code or temporary changes and are not intended to be part of the main execution workflow.
- **Final notebooks** are the clean, reviewed versions. They use the main numbered filenames (`01`, `02`, and etc.) and contain the finalized code used for the project's data cleaning and analysis.

**Which notebooks should you use?**

Use the main numbered notebooks when following the project workflow. Draft notebooks are kept for development and reference purposes.

### How to Run the Notebooks

1. Clone or download the repository.
2. Install the required Python packages.
3. Open the project folder in Jupyter Notebook or JupyterLab.
4. Open the relevant notebook from the `scripts/` directory.
5. Restart the kernel and select **Run All**.
6. Run the cleaning notebook before running its corresponding EDA notebook.

The notebooks use paths relative to the project directory, so they should be executed from within the project structure.

## Repository Structure

```text
TEP4221-Project/
│
├── README.md
├── .gitignore
│
├───data
│   ├───processed
│   │       NPCGA_clean.csv
│   │       NPCGA_cleaning_log.csv
│   │       NPCGA_column_map.csv
│   │       PCTWM_SE_clean.csv
│   │       PCTWM_SE_column_map.csv
│   │       RMM_DK_clean.csv
│   │       
│   └───raw
│       ├───nordic_textile_anatomy
│       │       Nordic_TextileAnatomy_DB.xlsx
│       │       Nordic_TextileAnatomy_DB_EU_CN.csv
│       │       Nordic_TextileAnatomy_DB_PCTWM_SE.csv
│       │       Nordic_TextileAnatomy_DB_readme.csv
│       │       
│       └───npcga
│               NPCGA_datatable_1.1.csv
│               
├───docs
│   │   our_business_plan.pdf
│   │   
│   ├───nordic_textile_anatomy
│   │       Nordic_TextileAnatomy_DB.xlsx
│   │       Nordic_TextileAnatomy_DB_EU_CN.csv
│   │       Nordic_TextileAnatomy_DB_readme.csv
│   │       
│   └───npcga
│           README_for_datatable.pdf
│           
└───scripts
    ├───comparison
    │       05_RMM_vs_PCTWM_Comparison.ipynb
    │       
    ├───npcga
    │       06.1_NPCGA_Data_Cleaning_backup_before_repair.ipynb
    │       06_NPCGA_Data_Cleaning.ipynb
    │       07.1_NPCGA_EDA_backup_before_repair.ipynb
    │       07_NPCGA_EDA.ipynb
    │       
    ├───pctwm
    │       03.1_PCTWM_Data_Cleaning_backup_before_repair.ipynb
    │       03_PCTWM_Data_Cleaning.ipynb
    │       04.1_PCTWM_EDA_backup_before_repair.ipynb
    │       04_PCTWM_EDA.ipynb
    │       
    └───rmm
            01.1_RMM_Data_Cleaning_backup_before_repair.ipynb
            01_RMM_Data_Cleaning.ipynb
            02.1_RMM_EDA_backup_before_repair.ipynb
            02_RMM_EDA.ipynb
```

## Folder Description

| Folder | Description |
|---|---|
| `data/raw/` | Original datasets obtained from their sources. These files are not modified by the notebooks. |
| `data/processed/` | Cleaned datasets, column maps, and cleaning logs generated by the cleaning notebooks. |
| `docs/` | business plan, and dataset documentation. |
| `scripts/rmm/` | Cleaning and EDA notebooks for RMM_DK. |
| `scripts/pctwm/` | Cleaning and EDA notebooks for PCTWM_SE. |
| `scripts/npcga/` | Cleaning and EDA notebooks for NPCGA. |
| `scripts/comparison/` | Notebooks comparing datasets. |

## Setup

The project uses Python 3.

Install the required packages using:

```bash
pip install -r requirements.txt
```

The main dependencies are:

- `pandas`
- `numpy`
- `matplotlib`
- `openpyxl`
- `jupyter`

If the environment has not been configured using `requirements.txt`, the packages can also be installed directly:

```bash
pip install pandas numpy matplotlib openpyxl jupyter
```
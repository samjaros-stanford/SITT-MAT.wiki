<a href="https://github.com/samjaros-stanford/SITT-MAT"> <img src="SITT-MAT_logo.jpeg" alt="SITT-MAT Project Logo" width="200"/> </a>


# Overview of SITT-MAT
The SITT-MAT (Stagewise Implementation To Treat - Medications for Addiction Treatment) Clinical Trial's purpose is to expand access to medications for opioid use disorder (MOUD) in specialty addiction programs in Washington State. 

The study features sixty-four addiction treatment programs which participate in an adaptive implementation strategy trial that uses a stagewise implementation-to-target (stepped "care" type) approach.

## Purpose of this GitHub

This repository contains the files required to run the analysis for the SITT-MAT clinical trial. Data cleaning steps take raw survey data from REDCap and calculate the needed outcome variables by site by month. There is also a data pipeline for calculating cost data from Qualtrics survey results.

1. [Usage](#usage)
2. [Getting Started](#getting-started)
3. [Intake & Process Raw Data](https://github.com/samjaros-stanford/SITT-MAT/wiki/Intake-&-Process-Raw-Data)
4. [Statistical Analysis](https://github.com/samjaros-stanford/SITT-MAT/wiki/Statistical-analysis)
5. [Tables & Visualizations](https://github.com/samjaros-stanford/SITT-MAT/wiki/Tables-&-Visualizations)

## Usage
Within the `code/` folder, you will find various files categorized into three groups: `00 - 09`, `10 - 19`, and `20 - 29`. These files are responsible for different tasks related to data processing, analysis, and visualization.

* The files in the `00 - 09` range handle the initial stage of data processing by extracting raw data from RedCap and preparing it for further analysis and visualization. The pre-processed data will be saved in the `data` folder as the final output.

* Moving on, the files in the `10 - 19` range focus on performing statistical analysis on the pre-processed data.

* Lastly, the files in the `20 - 29` range are responsible for generating tables and other visualizations based on the analyzed data, which are saved in the `figures` folder.

* There may also be code files that start with a letter, like `a_example_name.R`. These files are designated as temporary. They do not need to be tracked in the repo. However, they may be pushed if they contain example or reference code. These files are set apart because they should not be regularly run as part of the SITT-MAT pipeline.

To generate the desired analysis and tables, you have two options:

1. Run each file sequentially, starting from `00` and going up to `29`. This approach ensures that each step is executed in the correct order.

2. Alternatively, you can run the `_runner.R` file, which automates the execution of all the files (00 to 29). However, it's important to note that the _runner.R file may not be fully validated, meaning it may not have undergone thorough testing or verification.

By following either of these approaches, you can produce the desired analysis and tables based on the data in the `raw_data` file.

To access detailed instructions and documentation for each of these processes, please consult the respective pages dedicated to each topic.

## Getting Started

clone the repository

```
git clone https://github.com/samjaros-stanford/SITT-MAT.git
cd SITT-MAT
```

### Getting the raw data
The first step in running the preprocessing and analysis is to obtain the raw data files from RedCap and put them in the `raw-data` folder. To do so, navigate to the [Stagewise Implementation-To-Target - Medications for Addiction Treatment (SITT-MAT):PC](https://redcap.stanford.edu/redcap_v13.6.0/index.php?pid=26137) and [Stagewise Implementation-To-Target - Medications for Addiction Treatment (SITT-MAT):SC](https://redcap.stanford.edu/redcap_v13.6.0/index.php?pid=26671) in RedCap.


1. Navigate to Data Exports, Reports, and Stats
![red cap image](red_cap_images/repcap.png)

2. For each report needed for scripts `00 - 05`, click on `Export Data`.
![red cap image](red_cap_images/redcap2.png)

3. Click on the top format `CSV/Miscrosoft Excel raw data` and proceed to export the data.
![red cap image](red_cap_images/redcap3.png)

4. Click on the exported csv to download.
![red cap image](red_cap_images/redcap4.png)

Move the exported files in their raw format to the `raw_data` folder in the `SIT-MATT` directory. You'll then need to change the file name accordingly to match format `[Report]_[YYYYMMDD]_[PC|SUD].csv` using the current date and the site type. For example, `CDI_20230619_PC.csv`.

# Acronyms

There are many acronyms used across this repo and study. This list will attempt to fully document these abbreviations. Please notify the maintainers if any need to be added here.

- **SITT-MAT** - Stagewise Implementation To Treatment - Medication for Addiction Treatment
- **CDI** - Contextual Determinants Inventory
- **IMAT** - Integrating Medications for Addiction Treatment
- **RE-AIM** - Reach, Effectiveness, Adoption, Implementation, and Maintenance
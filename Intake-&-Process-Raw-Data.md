#  Intake & Process Raw Data

## Obtain Raw Data
The first step in running the preprocessing and analysis is to obtain the raw data files from RedCap and put them in the `raw-data` folder.

See the ["Getting the Raw Data" section](Home.md) for instructions.

### 00_calc_cdi.R

This file processes the CDI assessment data. The goal is to calculate CDI scores and then output the results to a CSV file, which can be used in an EMF sheet.

TODO: fill in acronyms

We look for CSV files in the `raw_data` folder. It identifies files containing `CDI` and either `PC` or `SUD` in their names, representing different types of CDI survey data (e.g., PC for Primary Care, SUD for Substance Use Disorder). 

We read the contents of the the CDI SUD and PC files, combine them, and filter out sites that have withdrawn from the survey.

First, we transform the data into long format using `pivot_longer()` and apply the CDI scoring scheme to calculate scaled values. We categorize these scaled values into `barriers, neutral,` and `facilitators` based on a specified `neutral_cutoff`. We also deal with `Does not apply (8)` responses, setting them to a neutral value or leaving them missing (NA) based on the value of dna.

The data is then transformed back into wide format using a base version of `pivot_wider()`. It also creates a summary of the total CDI score `(cdi_9total)` by summing up the `barriers, neutral,` and `facilitators` values for each category.

Export: The final processed data is written to a CSV file specified by `output_file`. Additionally, the processed data in long format is saved as an RDS file, `current_long_cdi.rds`, for potential future use.

### 01_flip_baseline.R
In this script, we process the RE-AIM (Reach, Effectiveness, Adoption, Implementation, Maintenance) and IMAT (Implementation Monitoring & Assessment Tool) outcomes. We convert the data into long-form format and then combine both RE-AIM and IMAT data together, and then export.

First, we combine the data and filter out sites that have withdrawn from the survey. The data is then reshaped into long form to facilitate further calculations.

We then perform calculations related to RE-AIM metrics. We deal with missing values in the columns "b3" and "b4" to calculate "b4" (which is the sum of "b3" and "b4") and "b4p" (b4 percentage) based on the "b1" value.
We also process the IMAT data. Similar to the RE-AIM section, we read the files for both "PC" and "SUD" types, combine the data, and filter out withdrawn sites.

Calculations for IMAT: The script reshapes the IMAT data into long form, extracting "variable" and "value" columns. We also convert `"char_value"` into numeric format and derives the `"date"` column from `"redcap_event_name"` for each site. We then merge the RE-AIM and IMAT processed data together.

The final combined data is written to a CSV file specified by `output_file.` Additionally, the combined data in long format is saved as an RDS file 

### 02_assemble_site_info.R
In this script, we processes the "Program Information" data. The script merges the information from both "SUD" (Substance Use Disorder) and "PC" (Primary Care) types into a single dataset.

We read the data from the "SUD" program information file and filter out widthdrawn sites. The script then processes the data to create additional columns such as `site_type, isOutpatient, isInpatient,` and `care_level`, which categorizes the site type and level of care based on the values in the `demo_level_of_care column`. The demo_goal column is converted into a factor variable with appropriate labels for `"Start MOUD"` and `"Expand MOUD."`

We then read the "PC" program information file. Similar to the "SUD" data processing, we filter out widthdrawn sites. Since all primary cares are outpatient, we set `isOutpatient` to `TRUE` and `isInpatient` to `FALSE`. The `care_level` and `demo_goal` columns are also processed and converted as done for the "SUD" data.

We then combine the processed data from both "SUD" (raw_SUD) and "PC" (raw_PC) datasets. We create a new dataset with columns `program_id, demo_goal, site_type,` and `care_level`. The final combined site information data is saved as an RDS file specified by `prog_info_file`.

### 03_calc_REAIM.R
In this script, we calcuate REAIM (Reach, Effectiveness, Adoption, Implementation, and Maintenance) measures and processing data from a patient registry. 

We define the `input_cleanup` function, which takes a file name and a site type (either "SUD" or "PC"). The function reads the data from the file, preprocesses it, fills in missing values, filters out sites that are no longer in the study, and extracts survey months.

We calculate Adoption measures related to prescribers who have prescribed medications for opioid use disorder (MOUD) to patients. We extract relevant columns for prescribers, relationships, and survey months, and then calculate measures A1 and A2.


### 04_calc_IMAT.R

In this script, we import IMAT data, processes the data to create separate datasets for individual items and subscales, and then export these datasets as RDS files.

We create a dataframe `item_imat` that contains data for all individual items of the IMAT survey. Our columns are `"program_id," "date," "variable," and "value,"` where each row represents a specific IMAT item response from a participant. We also create a dataframe `subscale_imat` that contains data for the subscales of the IMAT survey. We select the relevant columns from the raw data with columns `"date," "program_id," "variable," and "value,"` where each row represents a subscale score for a specific participant.

`item_imat`, and `subscale_imat`, are saved as RDS (R Data Storage) files named `"current_imat_item.rds"` and `"current_imat_subscale.rds,"` respectively. 

For the current REAIM measures, we use temporary measures from a manual sheet (MANUAL_SITT-MAT_Quarterly Data Reports - Completed Manuals.csv) for REAIM calculations. The data from this sheet is read, transformed, and saved as an RDS file (`current_reaim.rds`). The temporary measures will be replaced with data from the new REAIM registry once it is complete.

### 05_calc_53-62_REAIM.R
In this script, we take raw inputs directly from the Electronic Health Records (EHR) and converting them into counts for sites 53 to 62.

We read the `"visit_file"` and `"rx_file"` using `read_excel()` and `rename()` function to provide more friendly column names. It converts date columns to the date format using `ymd()` from lubridate. The data includes information about patient visits (visits) and prescriptions (prescriptions) for sites 53 to 62.

We correct patient IDs to reflect the site from where the data was collected. We use an ID decoder CSV file `(53-62_decoder.csv)` to translate site names to program IDs and assigns new patient IDs (pr_id).


We calculate the number of integrated prescribers per month (A1 measure) by grouping prescriptions by the site (`rx_site_name`) and the month-year of the prescription (`month_year`). Then, we count the unique providers (`rx_provider`) for each group, representing the number of integrated prescribers per site and month.

### 09_combine_for_emf.R
In this script, we take the data from the `current_reaim.rds` and `current_imat_subscale.rds` files and prepares them in long format for use in the "Quarterly REAIM/IMAT Reports" (QRIR).

First, we add a new column called "type" to distinguish between the different clinic types ("SUD" or "PC"). The clinic types are determined based on the "program_id" column, where if the program ID starts with "id00" to "id49," it is considered "SUD," otherwise it is "PC." We do this for both IMAT and REAIM.

We then combine the prepared REAIM and IMAT data into a single data frame. The resulting data frame represents the data for the "Quarterly REAIM/IMAT Reports" (QRIR).
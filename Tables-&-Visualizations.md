# Tables & Visualizations

The following are descriptions of the code files that produce tables and visualizations for the SITT-MAT project. Some code files are described here. Other code files are described in the analysis section if they correspond with an analysis.

## Interview Selection

`23_interview_selection_table.R`

At the request of the research team, this table assembles relevant data from across the study including clinic characteristics, SITT-MAT goals, study engagement, and answers to questions relevant to community support. This table was then used to select clinics for qualitative interviews. This file can be modified to choose sites for future interviews.

## IMAT Graphs and Summaries

`24_imat_visualizations.R`

This file collects IMAT data and contains code to plot summary statistics of IMAT scores by site type. It also contains code designed to output IMAT data to Excel spreadsheets used in downstream analyses by the research team. This code has not been used or updated recently.

## EMF Graphs

`25_emf_graphs.R`

Running this file produces a series of plots to be manually placed in the sites' EMF reports. This code has been extracted into settings and functions to make repeated and partial running of the code easier. There is a section at the bottom that allows the user to specify which site IDs they want to run the report for. These plots will be placed inside a folder labeled with their site ID which is contained in a folder labeled with the report quarter. These reports can be zipped and sent along for checking and pasting into the EMF. Additonal automation or any changes that make the code more friendly to use are welcome.
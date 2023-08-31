Welcome to the detect_pilot_test_1y wiki!

# File structure

* **analysis**. This folder contains code files used for analysis (e.g., for reports and manuscripts).
  * nij_reports. This folder contains code files used to create reports for the National Institute of Justice.
  * paper_01_evaluation. This folder contains code files used to complete the analyses for [Evaluation of the Detection of Elder Mistreatment Through Emergency Care Technicians Project Screening Tool](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2765655?resultClick=3).
  * paper_02_1year. This folder contains code files used to complete the analyses for the 1 year pilot paper

* **data**. This folder contains data files (e.g., csv, Rds). 
  * Study data should never be pushed to GitHub.

* **data_management**. This folder contains code files used to import, clean, and transform data.

  * fastlink_benchmark_medstar_epcr.qmd. This file contains the code and description of the exploration of limitations in the use of the fastLink package for record linkage, primarily CPU/RAM limitations and the number of variables. It utilized "medstar_epcr_01.rds" in testing.

  * **aps**. This folder contains code files used in cleaning and processing the APS data set.
    * aps_cleaning_01_initial_clean.qmd. This file contains the code and description of the process used to initially clean and wrangle the APS data. It utilizes "aps_data.xlsx" and "aps_01_phi_cleaning.csv". It outputs "aps_01.rds" and "aps_id_replacement_map.rds". It uses the functions `get_unique_value_summary`, `get_cases_from_person`, `get_person_from_cases`, and `get_all_cases_persons`.
    * aps_cleaning_02_determination_vars.qmd. This file contains the code and description of the processed utilized to further clean and wrangle the APS data after receipt of clarifying information regarding APS determination data variables. It utilizes "aps_01.rds". It outputs "aps_02.rds". It uses the functions `get_unique_value_summary` and `redefine_aps_determinations`.
   * aps_cleaning_03_revisions_afer_merge_map.qmd. This file contains the code and description of the process for revising subject-level data after the subject ID revisions made during the MedStar-APS merge. It utilizes "aps_03.rds". It outputs "aps_04.rds". It uses the functions `get_unique_value_summary` and `redefine_determinations_modified`.
    * aps_codebookr_01.qmd. This file contains the code and process for creating the codebook "aps_codebook_01.docx" for the data file "aps_01.rds"
    * aps_codebookr_06.qmd. This file contains the code and process for creating the codebook "aps_codebook_06.docx" for the data file "aps_06.rds"

  * **medstar**. This folder contains code files used in cleaning and processing the MedStar data sets
    * medstar_epcr_cleaning_01_initial_clean.qmd. This file contains the code and description of the process used to initially clean and wrangle the MedStar ePCR data. It utilizes "medstar_epcr.xlsx" and "medstar_epcr_01_phi_cleaning.csv". It outputs "medstar_epcr_01.rds". It uses the function `get_unique_value_summary`.
    * medstar_epcr_cleaning_02_fastLink.qmd. This file contains the code and description of the process to generate a unique subject ID within the MedStar ePCR data set using fastLink. It includes the exploration of variable selection for record linkage to establish a productive posterior probability range for manual verification and creation of initial ID assignments. It utilizes "medstar_epcr_01.rds". It outputs "medstar_epcr_02_fastlinkobj.rds", "medstar_epcr_02_stacked_pairs.rds", and "medstar_epcr_02_id_initial.rds". It uses the functions `get_unique_value_summary`, `fmr_fastlink_stack_matches`, and `fmr_add_unique_id`.
    * medstar_epcr_cleaning_03_unique_ids.qmd. This file contains the code and description of the process to manually verify and clean unique subject ID assignments in the MedStar ePCR data set. It uses "medstar_02_fastlinkobj.rds", "medstar_epcr_02_stacked_pairs.rds", and "medstar_02_id_initial.rds". It outputs "medstar_epcr_03_cleaned_ids.rds". It uses the functions `get_unique_value_summary`, `fmr_fastlink_stack_matches`, `fmr_add_unique_id`, and `add_replacement_rows`.
    * medstar_compliance_01_cleaning.qmd. This file contains the code and description of the process to initially clean and wrangle the MedStar Compliance data. It utilizes "medstar_compliance.xlsx". It outputs "medstar_compliance_01_cleaned.rds". It uses the function `get_unique_value_summary`.
    * medstar_merging_epcr_compliance.qmd. This file contains the code and description of the process to merge the MedStar ePCR and Compliance data sets, which was highly limited due to a lack of identifiers in the Compliance data. It utilizes "medsdtar_epcr_03_cleaned_ids.rds" and "medstar_compliance_01_cleaned.rds". It outputs "medstar_01.rds"
    * medstar_codebookr_01.qmd. This file contains the code and process for creating the codebook "medstar_codebook_01.docx" for the data file "medstar_01.rds"
    * medstar_codebookr_04.qmd. This file contains the code and process for creating the codebook "medstar_codebook_04.docx" for the data file "medstar_04.rds"


  * **merge_aps_medstar**. This folder contains code files used in the process of merging the APS and MedStar data sets.
    * merge_aps_medstar_01_fastLink.qmd. This file contains the code used to generate initial cross-set IDs linking the MedStar and APS Data sets using fastLink, and description of the process. It includes the exploration of variable selection for record linkage to establish a productive posterior probability range for manual verification and creation of initial ID assignments. It utilizes "medstar_01.rds" and "aps_02.rds". It outputs "merge_aps_medstar_01_fastlinkobj.rds", "merge_aps_medstar_01_stacked_pairs.rds", and "merge_aps_medstar_01_id_initial.rds". It uses the functions `get_unique_value_summary`, `get_pair_data`, and `stack_ids`.
    * merge_aps_medstar_02_group_ids.qmd. This file contains the code and description of the process for refining initial ID assignments, including manual verification and adjustment of assignments. It utilizes "merge_aps_medstar_01_id_initial.rds", "medstar_01.rds", "aps_02.rds", and "aps_id_replacement_map.rds". It outputs "aps_id_revision_pattern_01.rds", "medstar_id_revision_pattern_01.rds", "aps_medstar_full_subjid_map_01.rds", "medstar_02.rds", and "aps_03.rds". It uses the functions `get_unique_value_summary`, `get_stacked_pairs`, `get_subjid_from_groups`, `get_groups_from_subjids`, `get_all_groups_subjids`, `search_by_group`, `get_subjid_from_row`, `build_source_map`, and `add_replacement_rows`.
    * merge_aps_medstar_03_refining_obsrvations.qmd. This file contains the code and description of the process for creating direct-matched pairs between MedStar responses and APS Intakes. It utilizes "medstar_02.rds", "aps_04.rds", and "aps_medstar_full_subjid_map_01.rds". It outputs "medstar_aps_full_row_map_01.rds", "medstar_03.rds", and "aps_05.rds". It uses the functions `get_unique_value_summary`, and `point_map_aps`. 
    * merge_aps_medstar_04_creating_merge_datasets.qmd. This file contains the code and description of the process for creating the merged datasets from the MedStar and APS data sets. It utilizes "medstar_03.rds", "aps_05.rds", and "medstar_aps_full_row_map_01.rds". It outputs "medstar_04.rds", "aps_06.rds", "medstar_aps_mergd_01_timeline_all_rows.rds", "medstar_aps_merged_02_response_based_row_pairs.rds", "medstar_aps_merged_03_single_subject_per_row.rds", and "medstar_aps_merged_04_temporal_case_nums.rds".
    * medstar_aps_merged_codebookr_01_timeline_all_rows.qmd. This file contains the code and process for creating the codebook "medstar_aps_merged_codebook_01_timeline_all_rows.docx" for the data file "medstar_aps_merged_01_timeline_all_rows.rds"
    * medstar_aps_merged_codebookr_02_response_based_row_pairs.qmd. This file contains the code and process for creating the codebook 
"medstar_aps_merged_codebook_02_response_based_row_pairs.docx" for the data file "medstar_aps_merged_02_response_based_row_pairs.rds".
    * medstar_aps_merged_codebookr_03_single_subject_per_row.qmd. This file contains the code and process for creating the codebook "medstar_aps_merged_codebook_03_single_subject_per_row.docx" for the data file "medstar_aps_merged_03_single_subject_per_row.rds".
    * medstar_aps_merged_codebookr_04_temporal_case_nums.qmd. This file contains the code and process for creating the codebook "medstar_aps_merged_codebook_04_temporal_case_nums.docx" for the data file "medstar_aps_merged_04_temporal_case_nums.rds"

  * **redcap_processing**. This folder contains the code files used to process the original XLSX data files for upload into REDCap utilizing API calls, including the generation of the required DataDictionary.

  * **paper_01_evaluation**. This folder contains code files used to process the data for [Evaluation of the Detection of Elder Mistreatment Through Emergency Care Technicians Project Screening Tool](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2765655?resultClick=3).


* **docs**. This folder contains Word, PDF, and other documents that aren't direct inputs to, or outputs of, any data management or analysis code, but they do provide context or other useful information.
  * **codebooks**. This folder contains the codebook(s) for the DETECT 1-year pilot study data frames. The names of the codebook files should match the names of the data files, with "_codebook_" appended between the prefix and numeral in the file name (i.e. the codebook for the data set "data_01_testing.rds" should be "data_codebook_01_testing.docx", created with "data_codebookr_01_testing.qmd"). Files containing the code should be in *data_management* or the other most appropriate code-based folder.

* **exploratory**. This folder contains code for minor one-off and exploratory analyses.

* **img**. This folder contains image files.

* **python**. This folder contains Python scripts. We may end up wanting to integrate these into `data_management` and `analysis`.

* **r**. This folder contains R scripts. Typically, R scripts are only used for writing custom functions.

* **sas**. This folder contains SAS code files. We may end up wanting to integrate these into `data_management` and `analysis`.


# File naming conventions

* Separate data cleaning and data analysis into separate Rmd files.
  - Data cleaning files should be named: 
    + data_[order number]_[purpose]
    + Example: data_03_prep_for_sna
  - Analysis files that do not directly create a table or figure should be
    named: 
    + analysis_[order number]_[brief summary of content]
    + Example: analysis_01_exploratory
  - Analysis files that DO directly create a table or figure should be named:
    + table_[brief summary of content] or 
    + fig_[brief summary of content]
    + Example: table_network_characteristics

* Images should be png and should be saved to the img folder and given a 
  descriptive name.

* Word and pdf files should be saved to the docs folder and given a 
  descriptive name.

* RDS, RData, CSV, Excel, etc. files should be saved to the data folder and
  given a descriptive name.
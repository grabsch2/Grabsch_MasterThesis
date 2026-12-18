
This folder contains the R codes from the original workflow, users therefore need to adapt the directories. The core files are provided for each script in the data folder. 
For raw data refer to the Data Access Document in the Data folder.


00_SpatialData_Prep.Rmd
- creates the planning unit raster and vector files
- creates all non-sdm input data for Prioritization scripts (B)

SDM scripts (A):

0a_GBIF_download_cleaning
- contains download and initial filtering of records
- requires: SpeciesSelection_use.csv
- final output: SpeciesSelection_cleaned_20152024_03082026.Rdata


0b_SpatialDat_prep
- creates the planning unit in two crs, as raster and vector and further all not-sdm related raster files for the prioritization planning problem
- requires:-> data availability statement
NDA_2025 NatDA_2025_v01_public_EuropeEPSG3035.gpkg
Natura2000_end2021_rev1_epsg3035.shp
Natura2000_end2023_HABITATS.csv
Natura2000_end2023_HABITATCLASS.csv
NatDA_2025_v01_public_DesignatedArea.csv
EPFDB_polygones_de.shp
ssp1a26_RunA_comp_25-04-07_AFTCodes_base2019-yr2100.nc
ssp370_RunA_comp_25-04-07_AFTCodes_base2019-yr2100.nc
- final output: planning unit; raster data for prioritization planning

01a_DuplClean_BG_sampling_thinning.Rmd
- duplicate cleaning, kernel Density estimation, weighted Background sampling, thinning
- final output:final_species_data.rds and final species list with occurence and Background Point number



01b_EnvCreation.Rmd
- process the downloaded climatic data and create the climatic variables, create baseline Climate data stack raster, pearson correlation test,
land-use pooling; environmental raster stack through stacking of climate+land-use
- final output: environmental data stack, correlation test



01c_Sp_Env_merge.Rmd
- merges thinned species data and the environmental data stack and saves as rasters and dataframes
- final output: species-envionmental rasters and dataframe per species


02a_DummyCellCreation.Rmd
- creates dummy cells which are needed for climLu model construction (RF and BRT) and spatial-block cross Validation (all algorithms)
final output: dummy cells

03a_Models_climLu.Rmd
- creates bootstraped replicates for random forest and boosted Regression trees (seed); model Fitting for GLM, GAM, Maxent, RF, BRT
- final output: replicate file, fitted models for the Five algorithms for the climate+land-use predictor set

03a_Models_climOnly.Rmd
- creates bootstraped replicates for random forest and boosted Regression trees (seed); model Fitting for GLM, GAM, Maxent, RF, BRT
- final output: replicate file, fitted models for the Five algorithms for the climate-only predictor set


04a_SpatialBlockCreation.Rmd
- creates the spatial block for spatial block cross-validation
- output: spatial block objects


04b_Validation_climLu.Rmd
- spatial-block cross Validation on all climLu models; dummy cells appended to each folds training set for each model algorithm, includes ensemble Validation; loads helper functions from "SDM Workflows Project - Smith et al. "A Collaborative Study on Structural Uncertainty in Species Distribution Modeling" created by Damaris Zurell, July 2024


04b_Validation_climOnly.Rmd
- spatial-block cross Validation on all climLu models, includes ensemble Validation; loads helper functions from "SDM Workflows Project - Smith et al. "A Collaborative Study on Structural Uncertainty in Species Distribution Modeling" created by Damaris Zurell, July 2024


05a_FutureEnvCreation.Rmd
- creation of the future environmental layers based on raw chelsa files (link to chelsa storage in data Access table); script processes bio04 and bio15 and creates breeding period Climate variables based on 30-year averages ('2041-2070','2071-2100') from tas and prec variables for the three GCMs 'gfdl-esm4_r1i1p1f1_w5e5', 'ukesm1-0-ll_r1i1p1f1_w5e5', 'mpi-esm1-2-hr_r1i1p1f1_w5e5', for 'ssp126', 'ssp370'
output Climate variables: "bp_prec_sum","bp_tas_mean","bio04","bio15
- creation of pooled crafty projections at annual Resolution for the same two time periods and ssps
- stacked to create 12 environmental raster stacks, of 34 layers each (4 climatic variables at 30-year Resolution; 30 land-use layers at annual Resolution)


05b_BaselinePredictions_climLu.Rmd
-creates the baseline Habitat suitability predictions for the climLu models
Note: I only provide the prediction dataframe as Rdata in the repositry, not the final rasters

05b_BaselinePredictions_climOnly.Rmd
-creates the baseline Habitat suitability predictions for the climLu models
Note: I only provide the prediction dataframe as Rdata in the repositry, not the final rasters


05c_FuturePredictions_climLu.Rmd
-creates the future Habitat suitability predictions for the climLu models
Note: I only provide the prediction dataframe as Rdata in the repositry, not the final rasters


05c_FuturePredictions_climOnly.Rmd
-creates the baseline Habitat suitability predictions for the climLu models
Note: I only provide the prediction dataframe as Rdata in the repositry, not the final rasters


06_SDM_PostProcessing_PrioritizationInputs
- creates the normalaization for baseline+future predictions per species and SSP
- creates the AUC based weighting factors for prioritization


06_sdms_validationsresults.Rmd
- creates the datatables (Appendix) for climLu and climOnly ensemble model results
- creates the results section (3.3.1) performance metric figure 



06a_sdm_changes_results.Rmd
- creates sdm Maps for all time periods; creates table on habitat suitability sum changes (Appendix I); 
- creates Boxplots on Habitat suitability sum and range changes

07_CRAFTY_Pooling_thesisVisualisation.Rmd
- table of pooling scheme
- Trends of land-use class area proportions over time under both ssps

07b_PredictorEffects._climLu_clim.Rmd
- creation mean ensemble response curves for climLu and climOnly models, for climLu predictions were averaged across land-use classes
- creation of land-use class Level prediction, mean effect from 


# Prioritization scripts:

B_01a_PrioritizationInsideBeyond_climLu.Rmd
- creates the Inside and Beyond Scenario solution (rasters) and the Evaluation metrics on feature Level


B_01b_PrioritizationInsideBeyond_climLu_results.Rmd
- based on results from "B_01a_PrioritizationInsideBeyond_climLu.Rmd"
- creates Inside Scenario prioritization solution under SSP1-2.6 and SSP3-7.0 Maps; Inside vs Beyond prioritization overlap under both SSPs (results section)
- creates Target Attainament implications from Inside to Beyond Scenario on species Level figure (results section)
- creates representation computation for the existing PA network, StPAs, high-Carbon ecosystems and the resulting table  (results section)

B_2a_SensitvityPredictor_Inside.Rmd
- Inside Scenario based on the climOnly normalized SDMs

B_2b_SensitvityPredictor_Inside_results.Rmd
- calculates the overlap between the Solutions of the Inside Scenario from climLu and climOnly models per SSP, with and without locked-in Areas


B_2c_SensitivityAUC_Inside.Rmd
- creates Inside Scenario solution under both SSPs without AUC-based weights

B_2c_SensitivityAUC_Inside_results.Rmd
- creates the barplots (Appendix) with mean representation per red list category from Inside solution, with and and without AUC-based weights under both SSPS



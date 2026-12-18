# Integrating bird species distribution modeling and prioritization approaches for planning protected areas in Germany under climate and land-use change

**Author:** Leonhard Georg Mehriz Grabsch  
**Master's thesis (M.Sc.):** Ecology, Evolution and Conservation  
**University of Potsdam, 2026**
**Submitted:** 20th of December, 2026

## Study overview

This repository accompanies my master's thesis, in which I combined scenario-based species distribution modeling (SDM) and systematic conservation planning to identify priority areas for expanding the existing network of strictly protected areas in Germany in the context of the EU Biodiversity Strategy 2030.

I modeled habitat suitability for twenty breeding bird species listed in Annex I of the EU Birds Directive under baseline (1981-2010 for climatic data, 2019 for land-use) and future environmental conditions. Future projections were based on two climate and land-use change scenarios (SSP1-2.6 and SSP3-7.0) for two future periods (2041–2070 and 2071–2100).

Based on the resulting habitat suitability maps, I compared two conservation planning scenarios for achieving strict protection across 10% of the terrestrial study region:

- **Inside:** Additional sites are selected within the existing protected area network, except for the mandatory inclusion of high-carbon ecosystems, excluding urban sites.
- **Beyond:** Additional sites can also be selected beyond the existing protected area network, excluding urban sites.



## Repository structure

Directory - Description 

Data/  contains Core input data, processed datasets and SDM and prioritization outputs. 
 Scripts/ contains R scripts  used for data preparation, species distribution modeling, conservation prioritization and evaluation of results. 
 Figures/ contains Supplementary figures, including species-specific habitat suitability projections. 

## Data availability

The repository provides the core input and output data of the study. Not all original datasets and intermediate processing files are included.

A detailed overview of the provided data, the data folder structure and information on accessing external datasets can be found in the data directory.

## Workflow 

An overview of the analytical workflow, the individual scripts and their execution order is provided in the Scripts/README.md .

The scripts retain the original working directory structure,  file paths therefore require adaptation to the folder structure of the user.

## Software requirements

All analyses were conducted in R (version 4.6.1).

Furthermore, the Gurobi Optimizer solver needs to be downloaded.

Further package requirements are provided in the individual scripts.

## Contact

Leonhard Grabsch  
Email leon@grabsch.de

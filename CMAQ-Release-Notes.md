## Template
Find the appropriate section below.  Copy and fill out the following template with the information about your code change. Feel free to add additional topics or subtopics to improve the overall organization. 

### Title
[Contact name](mailto:contact.email@epa.gov), U.S. Environmental Protection Agency  
**Type of update** [examples: bug fix, science update, documentation, new feature]  
**Release Version/Date**  
**Description**  
**Significance and Impact**  
**References**  
**Internal PRs** [PR#xxx](https://github.com/USEPA/CMAQ_Dev/pull/xxx) 

## Instrumented Models
### CMAQ-ISAM
### CMAQ-DDM-3D

## Chemistry
### Gas Phase Chemistry
### Aerosol Dynamics and Chemistry
### Aqueous Chemistry, Scavenging and Wet Deposition

## Transport Processes

## Dry Deposition/Air-Surface Exchange
### M3DRY
#### New Aerosol Deposition Model (aero_depv)  
[Jon Pleim](mailto:pleim.jon@epa.gov), U.S. Environmental Protection Agency  
**Type of update:** Science Update  
**Release Version/Date:** CMAQv5.4  
**Description**  
A new aerosol deposition model has been developed and added to CMAQv5.4.  The model development, description, and testing are described in a new Journal article to be published in JAMES (Pleim et al, 2022).
The inspiration for this new model comes from comparisons of currently used aerosol dry deposition models to a compendia of published field measurement studies in various landscapes that show very poor agreement over a wide range of particle sizes.  The new aerosol dry deposition model that is a modification of the current model in CMAQv5.3 agrees much better with measured dry deposition velocities across particle sizes.  The key innovation is the addition of a second inertial impaction term for microscale obstacles such as leaf hairs, microscale ridges, and needleleaf edge effects.  
**Significance and Impact** 
The most significant effect of the new model is to increase the mass dry deposition of the accumulation mode aerosols in CMAQ.  Accumulation mode mass dry deposition velocities increase by almost an order of magnitude in forested areas with lesser increases for shorter vegetation.  Peak PM2.5 concentrations are reduced in some forested areas by up to 40% in CMAQ simulations.   
**References**  
Pleim, J., Ran, L., Saylor, R. Willison, J., Binkowski, F. 2022. A New Aerosol Dry Deposition Model for Air Quality and Climate Modeling.  Submitted to J. of Advances in Modeling Earth Systems.

**Internal PRs** [PR#842](https://github.com/USEPA/CMAQ_Dev/pull/842) 

### STAGE

## Emissions Updates
### DESID
### Biogenic Emissions
#### MEGAN
#### BEIS
### Lightning Emissions
### Sea Spray Emissions

## Process Analysis

## Structural Improvements

## Diagnostic Options

## Pre-processors and Utilities
### MCIP
### ICON
### BCON
### create_OMI
### create_ebi
### inline_phot_preproc

## Post-processors
### calc_tmetric
### combine
### hr2day
### sitecmp
### sitecmp_dailyo3


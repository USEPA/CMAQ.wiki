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
### Land use and deposition species mapping
[Jesse Bash](mailto:bash.jesse@epa.gov), U.S. Environmental Protection Agency  
**Type of update** bug fix, new feature  
**Release Version/Date** CMAQ 5.4  
**Description**  
This update to STAGE has three primary parts: 
1. introduces the mapping of land use data from the meteorological model to an internal land use category similar as with the AQMEII 4 project. This mapping is defined in the CMAQ_Control_STAGE.nml and is fully customizable allowing the user to set the number and parameters for the land use types and define the meteorological models land use data. These parameters now include the NH3 and Hg compensation points for bidirectional options. This also provides the logic when mapping from land use specific deposition to high resolution land use data, e.g. MODIS.
2. Land use specific conductances are now normalized to the meteorological model’s grid average value. This results in little change when using WRF 3.8.1 with the PX land surface scheme but does change results with other versions of WRF and land surface schemes. When using WRF 4.1.2 using the PX land surface scheme in the EQUATES project, this resulted in a reduction in Maximum 8 hour O3 concentrations over the Eastern US by 1-3 ppb in July and little change in January. This resulted in an improvement in model performance, see figures below. 
3. The mapping of dry deposition species to vertical diffusion species has been completely revised. This mapping is now done in the initialization DEPV_DEFN.F rather than at each sync step. This mapping is now editable without the need to recompile using the CMAQ_Control_STAGE namelist allowing users to add deposition processes to any modeled species. The mapping between vdiff and dep is stored in a derived data type and is also used to control the output of the optional grid and tiled deposition velocity files. 

**Significance and Impact** Overall, these result in a reduction in model run time, particularly when the MOSAIC option is set, and improved model O3 performance and reduced NH3 error when compared against AMoN observations when using meteorology with MODIS land use. There is little impact on other model species. Land use and species-specific deposition parameters have been aggregated allowing for easier maintenance, improved transparency, and gives the user much more control over the governing deposition processes.

**References**  
**Internal PRs** [PR#847](https://github.com/USEPA/CMAQ_Dev/pull/847) 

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
#### Clarification of W126 Daily Index Computation and Minor Code Corrections
[Christian Hogrefe](mailto:hogrefe.christian@epa.gov), U.S. Environmental Protection Agency  
**Type of update**: documentation, minor bug fix  
**Release Version/Date**: CMAQv5.4  
**Description**: Updated the README and inline code documentation to clarify that the W126 option computes the W126 daily index value as a weighted average of ozone concentrations between 8am & 7pm and that these daily index values are only an intermediate step in computing the W126 metric for secondary ozone standard analyses. These daily index values can then be used to calculate annual W126 values for the secondary ozone standard by using different tools to first compute 3-month sums of daily W126 index values and then determine the consecutive three month period with the largest 3-month sum of daily W126 values. There were also minor code corrections that fixed two issues that may have caused problems for certain compilers in debug mode but did not affect the results of the computations in the tests conducted.   
**Significance and Impact**: No impact on results for the cases tested.  
**References**: N/A  
**Internal PRs** [PR#859](https://github.com/USEPA/CMAQ_Dev/pull/859) 
### sitecmp
### sitecmp_dailyo3


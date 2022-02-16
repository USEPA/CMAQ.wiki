## Table of Contents
* [Template](#Template)
* [Instrumented Models](#Instrumented-Models)
* [Chemistry](#Chemistry)
* [Transport Processes](#Transport-Processes)
* [Air-Surface Exchange](#Air-Surface-Exchange)
* [Emissions Updates](#Emissions-Updates)
* [Process Analysis](#Process-Analysis)
* [Structural Improvement](#Structural-Improvement)
* [Diagnostic Options](#Diagnostic-Options)
* [Pre-processors, Post-processors, and Utilities](Pre-processors-Post-processors-and-Utilities)

***

## Template
Find the appropriate section below.  Copy and fill out the following template with the information about your code change. 
### Title
[Contact name](mailto:contact.email@epa.gov), U.S. Environmental Protection Agency  
**Type of update** [examples: bug fix, science update, documentation, new feature]  
**Release Version/Date**  
**Description**  
**Significance and Impact**  
**References**  
**Internal PRs** [PR#xxx](https://github.com/USEPA/CMAQ_Dev/pull/xxx) 

## Instrumented Models

## Chemistry

## Transport Processes

## Air-Surface Exchange
### New Aerosol Deposition Model (aero_depv)  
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

## Emissions Updates

## Process Analysis

## Structural Improvements

## Diagnostic Options

## Pre-processors, Post-processors, and Utilities

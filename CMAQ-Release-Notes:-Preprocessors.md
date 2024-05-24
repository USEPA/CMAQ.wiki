## [MCIP](https://github.com/USEPA/CMAQ/tree/main/PREP/mcip)

### Updates to Calculation of XORIG/YORIG for Lambert (MCIP, aqprep, and combine)
[Tanya Spero](mailto:spero.tanya@epa.gov), U.S. Environmental Protection Agency    

**Type of update**: Bug Fix  

**Release Version/Date**: CMAQv5.5

**Description**:  The calculations of XORIG and YORIG in MCIP, _aqprep_, and _combine_ had constraints that were introduced to facilitate matching the MM5 and WRF domains in Lambert conformal projection. Those constraints were only used if Lambert conformal projection was used with WRF **and** the user specified a reference latitude via the namelist. The algorithm that was used to align the XORIG and YORIG adjusted for real-number disagreements. The prior version of the algorithm constrained the XORIG and YORIG to increments of 500 meters. However, that algorithm did not work well for very small horizontal grid spacing (such as 0.444-km). The algorithm in MCIP and _aqprep_ was updated to constrain to increments of 5 meters, which creates "neater" XORIG and YORIG values across compilers.

The original algorithm was removed from _combine_, and it was replaced with other logic that allowed for concurrent processing of WRF and CMAQ output. The expected use case in _combine_ for WRF and CMAQ is to include meteorological output from WRF when MCIP is not available, i.e., from the two-way WRF-CMAQ runs. Thus, the updates in _combine_ restrict the expected usage of that code for WRF and CMAQ to cases when those models have concentric domains with a symmetric perimeter removed from WRF to form the CMAQ domain. In addition, an error condition was introduced into _combine_ to stop the code if domains are pushed through with a grid spacing that is <400 meters because we have not tested the rigor of the algorithm at that scale. Realistically, it is not expected that the user community will try to send finer domains through _combine_, but the code now guards against it.

**Significance and Impact**: The algorithm in MCIP and _aqprep_ that is used to align the XORIG and YORIG at factors of 500 meters is not appropriate for very small grid spacing (on the order of 1 km or less). The constraint is reduced to 5 meters in those codes. That constraint was not appropriate for _combine_, and the logic was changed. A different constraint was introduced into _combine_ to only allow WRF and CMAQ data to be processed together when the domains are concentric, such as from the two-way WRF-CMAQ model.  

**References**: None.

**Internal PRs**: [PR#1090](https://github.com/USEPA/CMAQ_Dev/pull/1090)  


### Removed Superfluous Open/Close Couplet to Read WRF Files in MCIP

[Tanya Spero](mailto:spero.tanya@epa.gov), U.S. Environmental Protection Agency    

**Type of update**: Efficiency 
 
**Release Version/Date**: CMAQv5.5

**Description**: Updated rdwrfem.f90 in MCIP to remove redundant open/close of netCDF files.

**Significance and Impact**: This change improves efficiency and does not change the simulation results. The change reduces runtime of MCIP by ~25-30% per day for hourly WRF output in daily files on the benchmark domain. Reductions in runtime become negligible for large computational domains.

**References**: N/A 

**Internal PRs**: [PR#1097](https://github.com/USEPA/CMAQ_Dev/pull/1097)  

### Updated MCIP Metadata for WRF Physics Beyond WRFv4.1
[Tanya Spero](mailto:spero.tanya@epa.gov), U.S. Environmental Protection Agency   
 
**Type of update**: Metadata Update   

**Release Version/Date**: CMAQv5.5

**Description**: The global header information (i.e., metadata) in the MCIP output files lists the high-level WRF physics options that were used in the simulation processed by MCIP. The text interpretation of the WRF token values (collected from the WRF metadata in its output header) is based on a translation in MCIP that is performed in the subroutine wrfemopts.f90. That subroutine had not been updated since WRFv4.1 was released, and additional WRF physics options have been implemented between then and the release of WRFv4.5.2. This set of changes to MCIP updates the cross-reference listing to provide accurate metadata for newer WRF physics options.

**Significance and Impact**: This change to MCIP does not affect the numerical calculations. However, it improves the accuracy of the metadata in the MCIP header when newer WRF physics options (implemented after WRFv4.1) are exercised and subsequently processed through MCIP.

**References**: [WRF Users Guide for WRFv4.5](https://www2.mmm.ucar.edu/wrf/users/wrf_users_guide/build/html/physics.html)

**Internal PRs**: [PR#1098](https://github.com/USEPA/CMAQ_Dev/pull/1098)   

### Additional MCIP release notes can be found under the [DOCS/MCIP](https://github.com/USEPA/CMAQ/tree/main/PREP/mcip/docs) folder. 

## [ICON](https://github.com/USEPA/CMAQ/tree/main/PREP/icon)
 No changes were made to ICON in CMAQv5.4.
## [BCON](https://github.com/USEPA/CMAQ/tree/main/PREP/bcon)

### Improved IC/BC species mappings for CRACMM

[Havala Pye](mailto:pye.havala@epa.gov) and [Christian Hogrefe](mailto:hogrefe.christian@epa.gov), U.S. Environmental Protection Agency   

**Type of update**: Bug fix 
 
**Release Version/Date**: CMAQv5.5

**Description**: The species definition file mapping carbon bond-based mechanism species to CRACMM species located at PREP/bcon/map2mech/SpecDef_*.txt was updated to improve consistency across mechanisms and reduce unnecessary mapping. Mapping of tracers/species that do not contribute meaningfully to mass (TOLRO2, XYLRO2, AH3OP, IEPOXP) were removed. Mapping across monoterpene and isoprene systems was updated. These updates were implemented for CRACMM1 and were carried forward to CRACMM2 as part of CRACMM2 development.   

Additionally, the mapping of carbon bond species SVSQT was updated for both CRACMM1 and CRACMM2. Previously, SVSQT was mapped to a species name that was not a valid CRACMM species. This resulted in a loss of mass for SVSQT (which is expected to have small concentrations at the model boundaries). This species mapping has been updated in CMAQv5.5 to correctly map SVSQT for both CRACMM1 and CRACMM2. This is the only change in species mappings in CRACMM1 between CMAQv5.4 and CMAQv5.5. Additional mapping updates for CRACMM2 support the renaming of aromatic species XYL (xylenes and other aromatic species) and EBZ (ethylbenzene), the addition of species STY (styrene), and the addition of methane emissions tracer species ECH4.   

**Significance and Impact**: Improves consistency in how species map across mechanisms. Minor changes to model predictions are expected. This file is not recommended for mapping emissions between mechanisms as the representation of fresh emissions is more variable between mechanisms than the representation of processed emissions. Updates to CRACMM2 species mappings support species that are new or that have been modified in CRACMM2.

**References**: N/A 

**Internal PRs**: [PR#958](https://github.com/USEPA/CMAQ_Dev/pull/958); [PR#1095](https://github.com/USEPA/CMAQ_Dev/pull/1095); [PR#1133](https://github.com/USEPA/CMAQ_Dev/pull/1133)  

## [Create OMI](https://github.com/USEPA/CMAQ/tree/main/PREP/create_omi) 

[William T. Hutzell](mailto:hutzell.bill@epa.gov), U.S. Environmental Protection Agency     

**Type of update**: Bug fix and Scripts Update         

**Release Version/Date**: CMAQv5.4    

**Description**:  A bug fix and script enhancement was made. The bug fix corrects format statements used to write the ASCII output file. The error and its fix were identified in a [CMAS Forum post](https://forum.cmascenter.org/t/some-questions-about-using-different-resolution-omi-file-in-cmaq5-3-2/2569/4). When the latitude and longitude resolution is greater than 360X360 degrees, the format descriptors are too small and cause the output lines to wrap around themselves. The error causes the total ozone column to be incorrectly calculated in CCTM and produce bad values of photolysis frequencies from the inline build option. The bad values do not exist in the repositories version of the OMI data file under CCTM/src/phot/inline.
 The script enhancement revises create_omi's build and run scripts so they function as similar scripts for ICON and BCON tools.      

**Significance and Impact**:  If the simulation uses an OMI data file created with lat/long resolution greater than 360X360 degrees, CCTM will calculate and use bad values of photolysis frequencies.

**References**: N/A 
 
**Internal PRs** [PR#779](https://github.com/USEPA/CMAQ_Dev/pull/779)


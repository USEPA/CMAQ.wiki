## [MCIP](https://github.com/USEPA/CMAQ/tree/main/PREP/mcip)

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
 No changes were made to BCON in CMAQv5.4.

## [Create OMI](https://github.com/USEPA/CMAQ/tree/main/PREP/create_omi) 

[William T. Hutzell](mailto:hutzell.bill@epa.gov), U.S. Environmental Protection Agency     

**Type of update**: Bug fix and Scripts Update         

**Release Version/Date**: CMAQv5.4    

**Description**:  A bug fix and script enhancement was made. The bug fix corrects format statements used to write the ASCII output file. The error and its fix were identified in a [CMAS Forum post](https://forum.cmascenter.org/t/some-questions-about-using-different-resolution-omi-file-in-cmaq5-3-2/2569/4). When the latitude and longitude resolution is greater than 360X360 degrees, the format descriptors are too small and cause the output lines to wrap around themselves. The error causes the total ozone column to be incorrectly calculated in CCTM and produce bad values of photolysis frequencies from the inline build option. The bad values do not exist in the repositories version of the OMI data file under CCTM/src/phot/inline.
 The script enhancement revises create_omi's build and run scripts so they function as similar scripts for ICON and BCON tools.      

**Significance and Impact**:  If the simulation uses an OMI data file created with lat/long resolution greater than 360X360 degrees, CCTM will calculate and use bad values of photolysis frequencies.

**References**: N/A 
 
**Internal PRs** [PR#779](https://github.com/USEPA/CMAQ_Dev/pull/779)


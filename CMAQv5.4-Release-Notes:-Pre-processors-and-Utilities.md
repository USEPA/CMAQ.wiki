## Pre-processors and Utilities
### MCIP
### ICON
### BCON    

### Updates to the create_omi PREP tool

[William T. Hutzell](mailto:hutzell.bill@epa.gov), U.S. Environmental Protection Agency     
**Type of update** bug fix and scripts        
**Release Version/Date** CMAQ Version 5.4    
**Description**  A bug fix and script enhancement was made. The bug fix corrects format statements used to write the ASCII output file. The error and its fix were identified in a [CMAS Forum post](https://forum.cmascenter.org/t/some-questions-about-using-different-resolution-omi-file-in-cmaq5-3-2/2569/4). When the latitude and longitude resolution is greater than 360X360 degrees, the format descriptors are too small and cause the output lines to wrap around themselves. The error causes the total ozone column to be incorrectly calculated in CCTM and produce bad values of photolysis frequencies from the inline build option. The bad values do not exist the repositories version of the OMI data file under CCTM/src/phot/inline.
 The script enhancement revises create_omi's build and run scripts so they function as similar scripts for ICON and BCON tools.      
**Significance and Impact**  If the simulation uses an OMI data file created with lat/long resolution greater than 360X360 degrees, CCTM will calculate and use bad values of photolysis frequencies.      
**Internal PRs** [PR#779](https://github.com/USEPA/CMAQ_Dev/pull/779)


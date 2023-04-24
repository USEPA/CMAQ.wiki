## Removal of appendwrf, bldoverlay and blockextract  
**Type of update**: Model Clean-up  
**Release Version/Date**: CMAQv5.4    
**Description**: 
The POST tools appendwrf, bldoverlay, and blockextract are no longer maintained and have been removed from the CMAQ code repository beginning with version 5.4. These tools can still be accessed through previous CMAQ versions.

## [calc_tmetric](https://github.com/USEPA/CMAQ/tree/main/POST/calc_tmetric) 
 No changes were made to this tool in CMAQv5.4.
## [combine](https://github.com/USEPA/CMAQ/tree/main/POST/combine)
### CRACMM SpecDef Deposition Updates for HNO4 and CLNO2
[Havala Pye](mailto:Pye.Havala@epa.gov), U.S. Environmental Protection Agency  
**Type of update**: Bug Fix  
**Release Version/Date**: CMAQv5.4+ / March 2, 2023  
**Description**: Removes any formulas that include "CLNO2", CRACMM does not have "CLNO2". Fixes any formulas that contain "PNA", which is named "HNO4" in CRACMM.   
**Significance and Impact**: Enables automated post processing of deposition via combine. Does not affect model results.    
**References**: N/A  
**Internal PRs**: [PR#966](https://github.com/USEPA/CMAQ_Dev/pull/966) 



## [hr2day](https://github.com/USEPA/CMAQ/tree/main/POST/hr2day)
### Clarification of W126 Daily Index Computation and Minor Code Corrections
[Christian Hogrefe](mailto:hogrefe.christian@epa.gov), U.S. Environmental Protection Agency  
**Type of update**: documentation, minor bug fix  
**Release Version/Date**: CMAQv5.4  
**Description**: Updated the README and inline code documentation to clarify that the W126 option computes the W126 daily index value as a weighted average of ozone concentrations between 8am & 7pm and that these daily index values are only an intermediate step in computing the W126 metric for secondary ozone standard analyses. These daily index values can then be used to calculate annual W126 values for the secondary ozone standard by using different tools to first compute 3-month sums of daily W126 index values and then determine the consecutive three month period with the largest 3-month sum of daily W126 values. There were also minor code corrections that fixed two issues that may have caused problems for certain compilers in debug mode but did not affect the results of the computations in the tests conducted.   
**Significance and Impact**: No impact on results for the cases tested.  
**References**: N/A  
**Internal PRs**: [PR#859](https://github.com/USEPA/CMAQ_Dev/pull/859) 
## [sitecmp](https://github.com/USEPA/CMAQ/tree/main/POST/sitecmp)
 No changes were made to this tool in CMAQv5.4.
## [sitecmp_dailyo3](https://github.com/USEPA/CMAQ/tree/main/POST/sitecmp_dailyo3)
 No changes were made to this tool in CMAQv5.4.

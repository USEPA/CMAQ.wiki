##  Cleanup of unit conversions and wetdep output mapping  
[Ben Murphy](mailto:murphy.benjamin@epa.gov), U.S. Environmental Protection Agency      
**Type of update**: Science Update    
**Release Version/Date**: CMAQv5.5  

**Description**:  
Currently, there are at least 3 or 4 different mapped vectors data is passed through to get from CGRID to the local arrays within scavwdep and aqchem. Each of these steps constrains the ability to expand gas and aerosol components and necessitates the deviation of codes to separate modules. For example, 'mp', and 'kmt' flavors require special versions of AQ_DATA and/or aq_map to handle mapping. Unfortunately, when these codes diverge it becomes much less likely that they will benefit from instrumented codes like STM and ISAM. It's also more difficult to keep cloud process codes like CONVCLD and RESCLD consistent across all options.

With improved mapping procedures, these can all be merged and all the cloud chemical schemes can take advantage of STM, ISAM, and other improvements made to the base code. These improvements will also reduce maintenance needed.

This code update simplifies the unit conversions in cldproc and the mapping of wet deposition rates. Vectors supporting these maps are now available in CGRID_SPCS and don't need to be recalculated in cldproc. Scavwdep was updated to take advantage of aerosol masks. Further updating of scavwdep will occur in subsequent PR's but I didn't want to change results too much yet. DDM and ISAM codes were modified for consistency with the new changes.

**Significance and Impact**: This code update is designed to improve the transparency and flexibility of mapping, speciation, and instrumentation within the cloud chemistry/removal processor.  

**Internal PRs**: [PR#651](https://github.com/USEPA/CMAQ_Dev/pull/651)  
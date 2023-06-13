### DESID: Minor Improvement to Chemical Family Support
[Ben Murphy](mailto:murphy.ben@epa.gov), U.S. Environmental Protection Agency  
**Type of update**: Bug Fix  
**Release Version/Date**: CMAQv5.4+ / June 12, 2023  
**Description**: Allows for aerosol bulk names to be used on emission input files (e.g. APOC or ASO4). These variable names do not include the mode suffixes. DESID should be able to map them to an internal CMAQ species using a rule like:
```
Region             Stream      Emission    CMAQ     Phase       Scale      Basis    Operator
                               Variable    Species            Factor
'EVERYWHERE', 'ALL'          ,'APOC',     'APOC'      ,'FINE',    1.0,        'UNIT',   'a',
```
but it currently cannot because it automatically stores all aerosol bulk names as families with members equivalent to the list of aerosol species matching that chemical (i.e. APOC contains APOCI and APOCJ). If an input file has APOC on it, and the user tries to map to it, DESID looks for APOCI and APOCJ, can't find them, and reports a problem (but moves on and runs). Previous CMAQ versions (5.3.3) had this capability and the introduction of aerosol bulk name families broke it.

In the new approach, if the algorithm detects that a variable name is an aerosol bulk name, it looks for an emission variable matching that name, instead of breaking it apart into its members. On the other hand, if the name is used in the CMAQ species column (i.e. the second occurrence of APOC in the example above), then DESID will match the components and scale them each as desired.

Other improvements in this update include a check when families are defined to make sure that if a user defines a family that has the same name as an active aerosol bulk name, then the user definition is preferred and the number of chemical families is reduced.

**Significance and Impact**: No impact on model results. Restoration of features available in previous model versions and better error checking and handling.  
**References**: N/A    
**Internal PRs**: [PR#963](https://github.com/USEPA/CMAQ_Dev/pull/963)  


### Restructuring and Miscellaneous updates to the DESID Interface and Processing Features
[Ben Murphy](mailto:murphy.ben@epa.gov), U.S. Environmental Protection Agency  
**Type of update**: Interface Update  
**Release Version/Date**: CMAQv5.4  
**Description**: 
The DESID Emission Control file has been restructured and several minor updates have been made to the functionality and features available in the DESID interface. Specific details as follows:
- The Emission control file has been streamlined and split to improve maintainability. There are now three control files including CMAQ_Control_Misc.nml which contains input parameters for non-DESID modules like ELMO and the Budget tool, CMAQ_Control_DESID.nml which contains DESID parameters that are independent of chemical mechanism (e.g. region and are size distribution parameters), and CMAQ_Control_DESID_${MECH}.nml which contains mechanism-dependent scaling rules.
- Area normalization - if offline streams are provided in units of area-normalized flux, DESID can now be told to multiply the flux inputs by the area of each grid cell projected to the real area on the Earth's surface, if appropriate.
- A computational inefficiency was discovered that has been corrected for cases when there are more than 200,000 point sources on a single sub-domain block.
- Diagnostic options have been expanded so that users can choose which variables and sources will populate individual output files.
- A bug in the processing of region-based scaling parameters was discovered and revised.
- Variables and comments have been revised for clarity.
- Chemical families have been revised to so they are accessed globally by other modules like ELMO.

**References**: N/A

**Internal PRs**: [PR #817](https://github.com/USEPA/CMAQ_Dev/pull/817), [PR #809](https://github.com/USEPA/CMAQ_Dev/pull/809), [PR #766](https://github.com/USEPA/CMAQ_Dev/pull/766), [PR #714](https://github.com/USEPA/CMAQ_Dev/pull/714), [PR #709](https://github.com/USEPA/CMAQ_Dev/pull/709), [PR #648](https://github.com/USEPA/CMAQ_Dev/pull/648), [PR #894](https://github.com/USEPA/CMAQ_Dev/pull/894), [PR #638](https://github.com/USEPA/CMAQ_Dev/pull/638), [PR #772](https://github.com/USEPA/CMAQ_Dev/pull/772) 

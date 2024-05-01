### Minor Updates to Emissions Diagnostics and Log Output
[[Ben Murphy](mailto:murphy.ben@epa.gov)], U.S. Environmental Protection Agency    
**Type of update**: Diagnostic and Log Updates  
**Release Version/Date**:  v5.5  
**Description**:  
Several issues with emissions diagnostics were identified by internal developers and external users. These have been resolved. Issues include:

- Process analysis errors when PA_BLEV > 1 and emissions are restricted to layer 1 only.  This issue was first identified on the CMAS User Forum: https://forum.cmascenter.org/t/really-large-ipr-emis-results-for-upper-layers/
- Inconsistent time vector for B3GTS. On the CONUS domain, it was observed to equal 25 or 26 hours on random days. It should be 24 hours.
- Timing on lightning diagnostic files starting at 00000 instead of 10000.
- Formatting of DESID scale factors in log file has always been F6.3. Users have complained for some time. This is updated to ES9.2.
- The EMVAR molecular weight table defined in desid_vars.F is now assigned with individual operational lines instead of one continuous parameter statement in the module specification section. This update will avoid fortran continuation line limit issues in the future if the number of emission species continues to expand.
- Adding space for environment variables like the symbolic date labels to be printed completely in the log files

**Significance and Impact**: These updates improve consistency among diagnostic output files and improve readability of the log files. 
**References**:   
**Internal PRs**: [PR#1077](https://github.com/USEPA/CMAQ_Dev/pull/1077)  

## Add precision to timing metrics in logfiles
[Ben Murphy](mailto:murphy.ben@epa.gov), U.S. Environmental Protection Agency  
**Type of update**: Improvement (Minor log formatting change)  
**Release Version/Date**: v5.5
**Description**: This PR adds three decimal places of precision to the process-level timing metrics in the ascii logfile.
**Significance and Impact**: At high computational efficiency, the default precision provided for the timing metrics in the logfile was yielding 0.0. When aggregated, this underestimated the time taken by these processes.  
**References**: N/A  
**Internal PRs**: [961](https://github.com/USEPA/CMAQ_Dev/pull/961)

## Improvement of Logfile output and error reporting
[Ben Murphy](mailto:murphy.ben@epa.gov), U.S. Environmental Protection Agency  
**Type of update**: Bug Fix and Log File Improvements  
**Release Version/Date**: CMAQv5.4  
**Description**: 
- Propagated SHA ID from git repository to configuration file and execution ID to support versioning and matching code state to results.
- Propagated (mostly documentation) improvements to v5.4 branch from existing v5.3 release branch. 
- Added M3EXIT output to Main logfile to improve discoverability.
  
**Significance and Impact**: No impact on results for the cases tested.  
**References**: N/A  
**Internal PRs**: [PR#639](https://github.com/USEPA/CMAQ_Dev/pull/639), [PR#637](https://github.com/USEPA/CMAQ_Dev/pull/637), [PR#769](https://github.com/USEPA/CMAQ_Dev/pull/769)  

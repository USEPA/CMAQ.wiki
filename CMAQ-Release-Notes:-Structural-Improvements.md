## Add precision to timing metrics in logfiles
[Ben Murphy](mailto:murphy.ben@epa.gov), U.S. Environmental Protection Agency  
**Type of update**: Improvement (Minor log formatting change)  
**Release Version/Date**: v5.4+ Nov. 2022  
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

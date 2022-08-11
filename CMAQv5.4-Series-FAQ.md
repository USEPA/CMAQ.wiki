# Frequently Asked Questions for Upgrading to the Latest CMAQ Version
[Link to CMAQv5.3.3 FAQ as an example](https://github.com/USEPA/CMAQ/blob/main/DOCS/Release_Notes/CMAQ_FAQ.md)

## Table of Contents:
* [Why are there more frequent CMAQ releases?](#why_more_releases)
* [Do I need to update from v5.3.3 to v5.4?](#why_update_v533_v54)
* [What do I need to do to update from v5.3.3 to v5.4?](#update_v533_v54)
  * [What differences should I expect in the required model input files?](#diff_v533_v54_input_files)
  * [What differences should I expect in my model output files?](#diff_v533_v54_ouput_files)
* [What differences should I expect in my model results with v5.4 compared to v5.3.3?](#diff_v533_v54_output)
* [Additional FAQ](#additional_faq)
* [Technical support for CMAQ](#tech_support)

<a id=why_more_releases></a>
## Why are there more CMAQ releases?
CMAQ is being updated more frequently to provide bug fixes to the community in a more timely fashion. For these minor releases, users should carefully read the release notes associated with the new version and evaluate the impact of the updates for their application to inform their decision on whether the newer version is beneficial. 

<a id=why_update_v533_v54></a>
## Do I need to update from v5.3.3 to v5.4?
CMAQv5.4 is a major update from version 5.3.3 including many scientific enhancements and new features.

#### CMAQv5.4 System Updates
* 

#### New Features and Processes in v5.4
* Explicit and Lumped CMAQ Model Output (ELMO) Module
* Budget Tool 
* New Diagnostics for the Detailed Emission Scaling, Isolation, and Diagnostics (DESID) Module
* Automatic chemical reaction mechanism source-code generation with Autochem

#### Further information on v5.4
* CMAQv5.4 Fact Sheet 
* CMAS presentations

<a id=update_v533_v54></a>
## What do I need to do to update from v5.3.3 to v5.4?

<a id=diff_v533_v54_input_files></a>
### What differences should I expect in the required model input files?
* New variables needed in the ocean file...
* The option of using BELD3 as a windblown dust input has been removed. BELD3 is outdated and in CMAQ 5.3 the windblown dust module did not support BELD4 or BELD5. Beginning in CMAQ 5.4 the necessary land use information for windblown dust is taken from MCIP input files or WRF. For CMAQ 5.4 we strongly recommend the use of WRFv4.1+ and the PX LSM when enabling windblown dust emissions.

<a id=diff_v533_v54_output_files></a>
### What differences should I expect in my model output files?

Two key output files (CCTM_PMDIAG and CCTM_APMDIAG) have been replaced with output files from the Explicit and Lumped CMAQ Model Output (ELMO) Module. These files are prefixed with CCTM_ELMO and CCTM_AELMO for instantaneous and average files, respectively. 
- CCTM_PMDIAG -- > CCTM_ELMO
- CCTM_APMDIG --> CCTM_AELMO  

The new ELMO files allow users to directly output CMAQ scalars (e.g. O3, SO2, NO, ASO4J, AECJ, etc.) and aggregates (e.g. PM25, PMF_OA, etc.). Please see Appendix G of the CMAQ User Guide for detailed information.

A new ascii file for output of Budget information (CCTM_BUDGET_xxx.txt) reports domain-wide process magnitudes. The destination folder must be specified in the RunScript with $OUTDIR or the file will be written to the root directory.

Change in output files - new names and new files
SOILOUT two different soil outs (used to only have one biogenic option now have 2):
1.) CCTM_BSOILOUT_* (Beis)
2.) CCTM_MSOILOUT_* (MegaN)
potentially two soilouts can now be output from CMAQ depending on what combination of megan/beis is run for BVOC and Soil NOx

Two Additional New files:
CCTM_BDNSP (related to Biogenics emissions in megan) 
CCTM_BUDGET_*.txt (related to the budget tool)

<a id=diff_v533_v54_output></a>
## What differences should I expect in my model results with v5.4 compared to v5.3.3?

The following summary is based on our incremental testing of the science updates in CMAQv5.4 using v5.4 and v5.3.3 annual 2018 simulations over the CONUS (12km horizontal grid resolution, 35 vertical layers, cb6r5_ae7_aq chemical mechanism).
### Ozone
* 
* **Summary**: 
### PM<sub>2.5</sub>
*
* **Summary**: 

### Wet Deposition 
*
* **Summary**: 


<a id=additional_faq></a>
## Additional FAQ
A more general list of Frequent CMAQ Questions can be found on our website: https://www.epa.gov/cmaq/frequent-cmaq-questions

<a id=tech_support></a>
## Technical support for CMAQ
Technical support for CMAQ, including questions about model inputs, downloading, compiling, and running the model, 
and pre- and post-processing utilities, should be directed to the [CMAS Center User Forum](https://forum.cmascenter.org/). 
 [**Please read and follow these steps**](https://forum.cmascenter.org/t/please-read-before-posting/1321) prior to submitting new questions to the User Forum.

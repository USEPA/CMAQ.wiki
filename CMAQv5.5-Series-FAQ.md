# Frequently Asked Questions for Upgrading to the Latest CMAQ Version

## Table of Contents:
* [Do I need to update from v5.4 to v5.5?](#why_update_v54_v55)
* [What do I need to do to update from v5.4 to v5.5?](#update_v54_v55)
  * [What differences should I expect in the required model input files?](#diff_v54_v55_input_files)
  * [What differences should I expect in my model output files?](#diff_v54_v55_ouput_files)
* [What differences should I expect in my model results with v5.5 compared to v5.4?](#diff_v54_v55_model_results)
* [Additional FAQ](#additional_faq)
* [Technical support for CMAQ](#tech_support)

<a id=why_update_v54_v55></a>
## Do I need to update from v5.4 to v5.5?
CMAQv5.5 includes many scientific enhancements and new features that will benefit certain applications. See the v5.5 Release Notes for a description of each change.   

#### Instrumented Models
* Several updates were incorporated in CMAQ-ISAM: (1) accounting for the loss of aerosol mass from gravitational settling was incorporated, so that the tagged and bulk concentrations matched more precisely; (2) a new tag was incorporated to attribute O3 to be of “stratospheric origin” based on the PV-scaling methodology; (3) addressed instabilities associated with mass distribution between tags immediately after cloud chemistry. See: [CMAQ-ISAM Release Notes](https://github.com/USEPA/CMAQ/wiki/CMAQ-Release-Notes:-Instrumented-Models:-CMAQ-ISAM) for more information. 

* In CMAQ-DDM: (1) enabled estimation of sensitivity of O3 to PV-O3 specification; (2) corrected calculation of second-order sensitivity in chemistry routines; (3) corrected error that caused incorrect dry deposition sensitivity in output. See  [CMAQ-DDM Release Notes](https://github.com/USEPA/CMAQ/wiki/CMAQ-Release-Notes:-Instrumented-Models:-CMAQ-DDM3D) for more information. 

* Fixes to Sulfur Tracking Model (STM) correct errors in attribution of sulfate from gas phase chemistry, which inadvertently got introduced in the previous model version. See [CMAQ-STM Release Notes](https://github.com/USEPA/CMAQ/wiki/CMAQ-Release-Notes:-Process-Analysis-&-Sulfur-Tracking-Model-(STM)#fix-to-option-for-sulfur-tracking-model) for more information. 

#### WRF-CMAQ Coupled Model  
*  
* Coupled WRF-CMAQv5.5 [(Wong et al., 2010)](https://doi.org/10.5194/gmd-5-299-2012) is compatible with WRF versions 4.4 to 4.5.1. EPA's testing of WRF-CMAQ has included chemical mechanisms CB6r5 and CRACMMv1 with the M3DRY dry deposition scheme. Other model options can be used with the WRF-CMAQ model but will have limited user support for issues that are encountered.  

#### Chemistry
* 
#### Dry Deposition/Air Surface Exchange
* 
#### Emissions
* 
#### Process Analysis
* 
#### Structural Improvements
* 
#### Diagnostic Options
* 
#### Pre-processors and Utilities
* 
#### Post-processors
* 
#### Utilities
* 

<a id=update_v54_v55></a>
## What do I need to do to update from v5.4 to v5.5?

<a id=diff_v54_v55_input_files></a>
### What differences should I expect in the required model input files?
* 


<a id=diff_v54_v55_ouput_files></a>
### What differences should I expect in my model output files?
* 

<a id=diff_v54_v55_model_results></a>
## What differences should I expect in my model results with v5.5 compared to v5.4?

#### Natural Emissions
* 

### Ozone
* 
* **Summary**:   

### PM2.5
* 
* **Summary**:  

### Deposition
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

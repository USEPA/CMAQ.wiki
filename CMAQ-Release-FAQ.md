# Frequently Asked Questions for Upgrading to the Latest CMAQ Version
[Link to CMAQv5.3.3 FAQ as an example](https://github.com/USEPA/CMAQ/blob/main/DOCS/Release_Notes/CMAQ_FAQ.md)

## Table of Contents:
* [Why are there more frequent CMAQ releases?](#why_more_releases)
* [Do I need to update from v5.3.3 to v5.4?](#why_update_v533_v54)
* [What do I need to do to update from v5.3.3 to v5.4?](#update_v533_v54)
* [What differences should I expect in my model results with v5.4 compared to v5.3.3?](#diff_v533_v54)
* [Additional FAQ](#additional_faq)
* [Technical support for CMAQ](#tech_support)

<a id=why_more_releases></a>
## Why are there more CMAQ releases?
CMAQ is being updated more frequently to provide bug fixes to the community in a more timely fashion. For these minor releases, users should carefully read the release notes associated with the new version and evaluate the impact of the updates for their application to inform their decision on whether the newer version is beneficial. 

<a id=why_update_v533_v54></a>
## Do I need to update from v5.3.3 to v5.4?
CMAQv5.4 is a major update from version 5.3.3 including many scientific enhancements and new features.

#### Aerosols and Gas Chemistry Updates in v5.4
* Research version of the Community Regional Atmospheric Chemistry Multiphase Mechanism (CRACMM)
* Minor updates to the aerosol microphysics in aero7
* Updates to simple halogen chemistry in CB6 (cb6r5_ae7_aq), reducing ozone loss along coastlines
* Updates to detailed halogen chemistry (cb6r5m_ae7_aq)
* Streamlined chemical mechanism generation process
* Update from Cb6 revision 3 to revision 5 (cb6r3 -- > cb6r5)
	
#### Dry Deposition Updates in v5.4
* M3DRY
  * New treatment of aerosol deposition within M3DRY based on Pleim et al. 2022 scheme
* STAGE
  * Added flexibility within STAGE by including three science options for treating aerosol deposition: 
  * Emerson et al. 2022 scheme (default)
  * Pleim et al. 2022 scheme 
  * STAGE CMAQv5.3.3 scheme

#### Biogenics and Land Use Updates in v5.4
* BEIS
  * Updated to version 4 which requires fewer input files (no bioseason file)
* BELD 
  * Land use data have been updated to BELD version 6.  The combination of BEIS4 and BELD6 improves isoprene performance compared to observations
* MEGAN
  * CMAQv5.4 and beyond will now support online biogenic emissions from the Model of Emissions of Gases and Aerosols from Nature (MEGAN) version 3.2 as an alternative to the BEIS model for biogenic VOCs and soil NO
  * Two different algorithms for soil NO are supported in the CMAQ implementation of MEGAN3.2.

#### Coupled and Instrumented Models in v5.4
* WRF-CMAQ: Streamlined build process for the WRFv4.4+ with CMAQv5.4+
* CMAQ-ISAM: Source Apportionment of all gas and particle species with new options for gas-phase attribution
* CMAQ-DDM: Automatic inline Jacobian generation to improve compatibility with more gas chemistry mechanisms.  Now fully integrated with the base model as a compile time option. 

#### Diagnostics and Tools in v5.4
* New online budget tool: Tracks hourly mass changes for every species through all chemical processes
* DESID: Update offers greater flexibility and more robust error checking
* Explicit and Lumped air quality Model Output (ELMO) Synthesizer: Streamlines the definition, calculation, and maintenance of over 170 aggregate particulate matter parameters online in CMAQ
* AMETv1.5: New analysis scripts on both the MET and AQ sides of AMET; new and improved interactive scripts; improved error checking; various bug fixes

#### Further information on v5.4
* CMAQv5.4 Fact Sheet 
* CMAS presentations

<a id=update_v533_v54></a>
## What do I need to do to update from v5.3.3 to v5.4?
* 
<a id=diff_v533_v54></a>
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

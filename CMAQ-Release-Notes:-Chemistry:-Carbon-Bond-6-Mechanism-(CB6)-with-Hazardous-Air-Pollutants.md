### Correction to Species Tables for cb6r5hap_ae7_aq
**Type of update**: Documentation update  
**Release Version/Date**: CMAQ version 5.5   
**Description** [See release note under Carbon Bond 6 Mechanism](https://github.com/USEPA/CMAQ_Dev/wiki/CMAQ-Release-Notes:-Chemistry:-Carbon-Bond-6-Mechanism-(CB6)#correction-to-species-tables-for-cb6r3_ae7_aq-cb6r5_ae7_aq-cb6r5hap_ae7_aq-cb6r5m_ae7_aq)   


### Multi-Pollutant version of the cb6r5hap_ae7_aq mechanism
[William T. Hutzell](mailto:hutzell.bill@epa.gov), U.S. Environmental Protection Agency  

**Type of update**: Science Update and New Feature  

**Release Version/Date**: CMAQ version 5.4   

**Description**  The Multi-pollutant version of the cbr6 mechanism replaces the cb6mp_ae6_aq mechanism in version 5.3.3. The new mechanism is based on  cb6r5_ae7_aq and is called cb6r5hap_ae7_aq. It includes the same toxic gas and aerosol species as the cb6mp_ae7_aq while adds (1) gas and aerosol reactive tracers for benzo[a]pyrene and (2) nonreactive tracers for PAHs lumped based on their Toxic Equivalency Factors. 

**Significance and Impact**: Users can selectively model a wide range of Hazardous Air Pollutants based on the r5 version of the carbon bond 6 mechanisms in CMAQ 5.4.

**Internal PRs**: [PR#887](https://github.com/USEPA/CMAQ_Dev/pull/887), [PR#731](https://github.com/USEPA/CMAQ_Dev/pull/731), [PR#722](https://github.com/USEPA/CMAQ_Dev/pull/722), [PR#887](https://github.com/USEPA/CMAQ_Dev/pull/887), [PR#684](https://github.com/USEPA/CMAQ_Dev/pull/684)
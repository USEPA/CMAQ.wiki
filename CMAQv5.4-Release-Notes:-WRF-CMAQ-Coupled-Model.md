# WRF-CMAQ Coupled Model
## New WRF-CMAQ model using WRFv4.4 and CMAQv5.4
[Contact name](mailto:contact.email@epa.gov), U.S. Environmental Protection Agency  
**Type of update**  new feature  
**Release Version/Date**  CMAQ5.4  
**Description**  The new WRF-CMAQ model is based on WRFv4.4 and CMAQv5.4. It supports only RRTMG radiation scheme for short wave aerosol direct effect. It uses core-shell model to perform aerosol optics calculations rather than volume mixing technique as in the previous version of the WRF-CMAQ model.

The code used to couple the WRFv4.4-CMAQv5.4 models is now released as part of the CMAQ Github Repository.

Starting from WRF V4.4 and CMAQ v5.3.3, user can construct the coupled model with any version of WRF (v4.4 or later) and any version of CMAQ (v5.3.3 or later) with the following steps:

* download the desirable version of WRF
* download the desirable version of CMAQ
* build CMAQ by executing bldit_cctm.csh with build_twoway turns on
* move the built CMAQ code, BLD* into WRF direction with the name cmaq
* setenv WRF_CMAQ 1
* setenv IOAPI the_path_IOAPI     (for example: /home/wdx/lib/x86_64/gcc-9.1/ioapi_3.2)
* setenv WRFIO_NCD_LARGE_FILE_SUPPORT 1
* configure
* compile em_real

The "setenv WRF_CMAQ 1" must be there when you compile or recompile code and the "setenv IOAPI the_path_IOAPI" must be there before typing configure.

A complete step by step build process and run instructions are provided in the WRF-CMAQ Tutorial.

**Significance and Impact**  This simplifies the WRF-CMAQ coupled model construction process and lets users have choices to build the coupled model with a desirable version of WRF and CMAQ.
 
**References**  
**Internal PRs** [PR#xxx](https://github.com/USEPA/CMAQ_Dev/pull/xxx) 

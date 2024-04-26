## Potential Vorticity Scaling of Ozone (PVO3) a Runtime Option

[Bill Hutzell](mailto:hutzell.bill@epa.gov), U.S. Environmental Protection Agency  

**Type of update**: Infrastructure Update 

**Release Version/Date**: CMAQv5.5  

**Description**: The update changes the build option for scaling ozone with potential vorticity in the upper troposphere to represent Stratosphere-Troposphere exchange (STE) to a runtime option. The change seeks to simplify building and running CCTM with the same chemical mechanism over different domains where using the process depends on the meteorological inputs or domain's size and location. Also, changes may ease reading model code by reducing the number of embedded CPP directives.
  
**Significance and Impact**: Update makes easier application of the same CCTM executable over difference models where ozone scaling by potential vorticity is not always wanted. 
 
**References**: N/A  

**Internal PRs**: [PR#1089](https://github.com/USEPA/CMAQ_Dev/pull/1089) 

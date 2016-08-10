==Brief Description==





=== Schematic of SOA in aero6i===

[[File:Cmaq51_aero6i_schematic2.jpg|left|thumb|700px|Figure 1: Schematic of CMAQv5.1 SOA in AERO6i. Pathways in red are new to CMAQv5.1 and present in both AERO6 and AERO6i. Pathways in purple are only available in AERO6i. Species in grey boxes are nonvolatile. ]] 
<br clear=all>

=== Organic aerosol species in v5.1 aero6i===

'''Table 1''': Nonvolatile POA species first introduced in CMAQ v5.0. Only active with nvPOA mechanisms.

{| class = "wikitable"
|- 
! POA species
! description
! molec wt (g/mol)
! reference
|-
| POCI
| primary organic carbon in aitken mode
| 220
| Simon and Bhave 2012
|-
| POCJ
| primary organic carbon in accumulation mode
| 220
| Simon and Bhave 2012
|-
| ANCOMI
| non-carbon organic matter (H, O, etc.) attached to POC in aitken mode
| 220
| Simon and Bhave 2012
|-
| ANCOMJ
| non-carbon organic matter (H, O, etc.) attached to POC in accumulation mode
| 220
| Simon and Bhave 2012
|-
|}

'''Table 2''': SOA species in AERO6i. Species in bold are only in aero6i or differ from the species with the same name in aero6
*SOA species in blue are semivolatile.
*SOA species in green are low volatility and treated as effectively nonvolatile.
*SOA species in yellow form due to reactive uptake and are treated as nonvolatile.
*SOA formed from particle-phase processing is in purple.

{| class = "wikitable"
|- 
! SOA species
! version introduced
! precursor 
! oxidants 
! semivolatile  
! alpha (mass-based)
! C* (ug/m3)
! enthlapy (kJ/mol) 
! number of C
! molec wt (g/mol)
! OM/OC 
! Model ref
! Experimental ref
|- style="background: skyblue; color: black; text-align: center"
| AALK1 || v5.1 || long-chain alkanes || OH || SV_ALK1 || 0.0334 || 0.1472 || 53.0 || 12 || 168 || 1.17   || Pye and Pouliot 2012 || Presto et al. 2010
|- style="background: skyblue; color: black; text-align: center"
| AALK2 || v5.1 || long-chain alkanes || OH || SV_ALK2 || 0.2164 || 51.8774 || 53.0 || 12 || 168 || 1.17   || Pye and Pouliot 2012 || Presto et al. 2010
|- style="background: skyblue; color: black; text-align: center"
| AXYL1 || v4.7 || XYL/ARO2 excluding naphthalene || OH,NO || SV_XYL1 || 0.0310 || 1.3140 || 32.0 || 8 || 192 ||  2.0  || Carlton et al 2010 || Ng et al. 2007 
|- style="background: skyblue; color: black; text-align: center"
| AXYL2 || v4.7 || XYL/ARO2 excluding naphthalene || OH,NO || SV_XYL2 || 0.0900 || 34.4830 || 32.0 || 8 || 192 ||  2.0  || Carlton et al. 2010 || Ng et al. 2007 
|- style="background: palegreen; color: black; text-align: center"
| AXYL3 || v4.7 || XYL/ARO2 excluding naphthalene || OH,HO2 || NA-nonvolatile || 0.36 || NA || NA || NA || 192 ||  2.0  || Carlton et al. 2010 || Ng et al. 2007 
|- style="background: skyblue; color: black; text-align: center" 
| ATOL1 || v4.7 || TOL/ARO1 || OH,NO || SV_TOL1 || 0.0310 || 2.3260 || 18.0 || 7 || 168 ||  2.0  || Carlton et al. 2010 || Ng et al. 2007 
|- style="background: skyblue; color: black; text-align: center"
| ATOL2 || v4.7 || TOL/ARO1 || OH,NO || SV_TOL2 || 0.0900 || 21.2770 || 18.0 || 7 || 168 ||  2.0  || Carlton et al. 2010  || Ng et al. 2007 
|- style="background: palegreen; color: black; text-align: center"
| ATOL3 || v4.7 || TOL/ARO1 || OH,HO2 || NA-nonvolatile || 0.30 || NA || NA || NA || 168 ||  2.0  || Carlton et al. 2010  || Ng et al. 2007 
|- style="background: skyblue; color: black; text-align: center"
| ABNZ1 || v4.7 || benzene || OH,NO || SV_BNZ1 || 0.0720 || 0.3020 || 18 || 6 || 144 ||  2.0  || Carlton et al. 2010  || Ng et al. 2007 
|- style="background: skyblue; color: black; text-align: center"
| ABNZ2 || v4.7 || benzene || OH,NO || SV_BNZ2 || 0.8880 || 111.1100 || 18 || 6 || 144 ||  2.0  || Carlton et al. 2010  || Ng et al. 2007
|- style="background: palegreen; color: black; text-align: center"
| ABNZ3 || v4.7 || benzene || OH,HO2 || NA-nonvolatile || 0.37 || NA || NA || NA || 144 ||  2.0  || Carlton et al. 2010  || Ng et al. 2007 
|- style="background: skyblue; color: black; text-align: center"
| APAH1 || v5.1 || naphthalene || OH,NO || SV_PAH1 || 0.2100 || 1.6598 ||18 || 10 || 243 ||  2.03   || Pye and Pouliot 2012 || Chan et al. 2009 
|- style="background: skyblue; color: black; text-align: center"
| APAH2 || v5.1 || naphthalene || OH,NO || SV_PAH2 || 1.0700 || 264.6675 || 18 || 10 || 243 || 2.03    || Pye and Pouliot 2012 || Chan et al. 2009
|- style="background: palegreen; color: black; text-align: center"
| APAH3 || v5.1 || naphthalene || OH,HO2 || NA-nonvolatile || 0.73 || NA || NA || NA || 243 || 2.03    || Pye and Pouliot 2012 || Chan et al. 2009
|- style="background: skyblue; color: black; text-align: center"
| AISO1 || v4.7 || isoprene || OH,NO3 || SV_ISO1 || 0.2320 || 116.010 || 40 || 5 || 96 ||  1.6  || Carlton et al. 2010  || Kroll et al. 2006 
|- style="background: skyblue; color: black; text-align: center"
| AISO2 || v4.7 || isoprene || OH,NO3 || SV_ISO2 || 0.0288 || 0.6170 || 40 || 5 || 96 ||  1.6  || Carlton et al. 2010  || Kroll  et al. 2006 
|- style="text-align: center"
| '''AISO3''' || deprecated || NA || NA || NA || NA || NA || NA || NA || NA ||  NA  || NA  || NA 
|- style="background: skyblue; color: black; text-align: center"
| '''ATRP1''' || v4.7 || APIN+TERP monoterpenes || OH,O3P,O3 || SV_TRP1 || 0.1393 || 14.7920 || 40 || 10 || 168 ||  1.4  || Carlton et al. 2010  || Griffin et al. 1999 
|- style="background: skyblue; color: black; text-align: center"
| '''ATRP2''' || v4.7 || APIN+TERP monoterpenes || OH,O3P,O3 || SV_TRP2 || 0.4542 || 133.7297 || 40 || 10 || 168 ||  1.4   || Carlton et al. 2010 || Griffin et al. 1999 
|- style="background: skyblue; color: black; text-align: center"
| ASQT || v4.7 || sesquiterpenes || OH,O3,NO3 || SV_SQT2 || 1.5370 || 24.9840 || 40 || 15 || 378 ||  2.1   || Carlton et al. 2010 || Griffin et al. 1999
|- style="background: plum; color: black; text-align: center"
| AOLGA || v4.7 || anthropogenic SOA || time || NA-nonvolatile || NA || NA || NA || NA || 176.4 || 2.1 || Carlton et al. 2010 || Kalberer et al. 2004
|- style="background: plum; color: black; text-align: center"
| AOLGB || v4.7 || biogenic SOA || time || NA-nonvolatile || NA || NA || NA || NA || 252 || 2.1 || Carlton et al. 2010 || Kalberer et al. 2004
|- style="text-align: center"
| AORGC || v4.7 || SOA from cloud processing of glyoxal, methylglyoxal || OH || NA-nonvolatile || NA || NA || NA || NA || 177 || 2.0 || Carlton et al. 2008 || 
|- style="background: yellow; color: black; text-align: center"
| '''AGLY''' || v5.1 || SOA from aerosol uptake of glyoxal, methylglyoxal || NA || NA-nonvolatile || NA || NA || NA || NA || 66.40 || 2.13 || Pye et al. 2015 || Liggio et al. 2005
|- style="background: skyblue; color: black; text-align: center"
| '''AMTNO3''' || v5.1 || TERP organic nitrates || OH/NO,NO3 || MTNO3 || NA || 12.0 || 40 || NA || 231 ||  1.9  || Pye et al. 2015 || Fry et al. 2009 
|- style="background: skyblue; color: black; text-align: center"
| '''AISOPNN''' || v5.1 || ISOP+NO3 organic nitrates || NO3 || ISOPNN || NA || 8.9 || 40 || NA || 226 ||  3.8   || Pye et al. 2015 || Rollins et al. 2009 
|- style="background: plum; color: black; text-align: center"
| '''AMTHYD''' || v5.1 || AISOPNN+AMTNO3 || NA-hydrolysis || NA-nonvolatile || NA || NA || NA || NA || 185 ||  1.54   || Pye et al. 2015 || Boyd et al. 2015 
|- style="background: yellow; color: black; text-align: center"
| '''AIETET''' || v5.1 || IEPOX || NA-acid catalyzed uptake || NA-nonvolatile || NA || NA || NA || NA || 136.15 ||  2.27  || Pye et al. 2013 || Eddingsaas et al. 2010 
|- style="background: yellow; color: black; text-align: center"
| '''AIEOS''' || v5.1 || IEPOX || NA-acid catalyzed uptake || NA-nonvolatile || NA || NA || NA || NA || 216.20 ||  3.6   || Pye et al. 2013 || Eddingsaas et al. 2010 
|- style="background: yellow; color: black; text-align: center"
| '''AIDIM''' || v5.1 || IEPOX || NA-acid catalyzed uptake || NA-nonvolatile || NA || NA || NA || NA || 248.23 ||  2.07  || Pye et al. 2013 || Eddingsaas et al. 2010 
|- style="background: yellow; color: black; text-align: center"
| '''AIMGA''' || v5.1 || MAE+HMML || NA-acid catalyzed uptake|| NA-nonvolatile || NA || NA || NA || NA || 120.10 ||  2.5   || Pye et al. 2013 || Eddingsaas et al. 2010 
|- style="background: yellow; color: black; text-align: center"
| '''AIMOS''' || v5.1 || MAE+HMML || NA-acid catalyzed uptake || NA-nonvolatile || NA || NA || NA || NA || 200.16 ||  4.17   || Pye et al. 2013 || Eddingsaas et al. 2010 
|-
|}

The reference temperature for table properties (C* and enthalpy) is 298 K.

If more than one gas-phase precursor is named, the first name corresponds to CB05 and the second to SAPRC07.

Number of carbons is used to conserve carbon upon oligomerization to nonvolatile form.

==Summary of changes==


===New files===



==Significance and Impact==


==Other information==

Calculation of OC and OM (for species definition file and combine). Be sure to check the spacing and place on one line before using.

 AOCIJ           ,ugC/m3    ,(AXYL1J[1]+AXYL2J[1]+AXYL3J[1])/2.0+
 (ATOL1J[1]+ATOL2J[1]+ATOL3J[1])/2.0+
 (ABNZ1J[1]+ABNZ2J[1]+ABNZ3J[1])/2.0 +
 (AISO1J[1]+AISO2J[1])/1.6+AISO3J[1]/2.7+
 (ATRP1J[1]+ATRP2J[1])/1.4+ASQTJ[1]/2.1+
 0.64*(AALK1J[1]+AALK2J[1])+
 AORGCJ[1]/2.0+(AOLGBJ[1]+AOLGAJ[1])/2.1+
 APOCI[1]+APOCJ[1]+
 APAH1J[1]/2.03+APAH2J[1]/2.03+APAH3J[1]/2.03+
 AIETETJ[1]/2.27+AIEOSJ[1]/3.6+ADIMJ[1]/2.07+AIMGAJ[1]/2.5+AIMOSJ[1]/4.17+
 AMTNO3J[1]/1.9+AISOPNNJ[1]/3.8+AMTHYDJ[1]/1.54+
 AGLYJ[1]/2.13

 AOMIJ           ,ug/m3  ,AXYL1J[1]+AXYL2J[1]+AXYL3J[1]+
 ATOL1J[1]+ATOL2J[1]+ATOL3J[1]+
 ABNZ1J[1]+ABNZ2J[1]+ABNZ3J[1]+
 AISO1J[1]+AISO2J[1]+ATRP1J[1]+ATRP2J[1]+ASQTJ[1]+
 (AALK1J[1]+AALK2J[1])+AORGCJ[1]+
 APOCI[1]+APOCJ[1]+APNCOMI[1]+APNCOMJ[1]+
 APAH1J[1]+APAH2J[1]+APAH3J[1]+
 AIETETJ[1]+AIEOSJ[1]+ADIMJ[1]+AIMGAJ[1]+AIMOSJ[1]+
 AMTNO3J[1]+AISOPNNJ[1]+AMTHYDJ[1]+AGLYJ[1]


==References==
Boyd, C. M.; Sanchez, J.; Xu, L.; Eugene, A. J.; Nah, T.; Tuet, W. Y.; Guzman, M. I.; Ng, N. L., Secondary organic aerosol formation from the b-pinene+NO3 system: effect of humidity and peroxy radical fate. Atmos. Chem. Phys. 2015, 15 (13), 7497-7522. [http://www.atmos-chem-phys.net/15/7497/2015/acp-15-7497-2015.html article]

Carlton, A. G.; Bhave, P. V.; Napelenok, S. L.; Edney, E. D.; Sarwar, G.; Pinder, R. W.; Pouliot, G. A.; Houyoux, M., Model representation of secondary organic aerosol in CMAQv4.7. Environmental Science & Technology 2010, 44 (22), 8553-8560. [http://pubs.acs.org/doi/abs/10.1021/es100636q article]

Carlton, A. G.; Turpin, B. J.; Altieri, K. E.; Seitzinger, S. P.; Mathur, R.; Roselle, S. J.; Weber, R. J., CMAQ Model Performance Enhanced When In-Cloud Secondary Organic Aerosol is Included: Comparisons of Organic Carbon Predictions with Measurements. Environmental Science & Technology 2008, 42 (23), 8798-8802. [http://pubs.acs.org/doi/abs/10.1021/es801192n article]

Carter, W. P. L.; Heo, G., Development of revised SAPRC aromatics mechanisms. Atmos. Environ. 2013, 77 (0), 404-414. [http://dx.doi.org/10.1016/j.atmosenv.2013.05.021 article]

Chan, A. W. H.; Kautzman, K. E.; Chhabra, P. S.; Surratt, J. D.; Chan, M. N.; Crounse, J. D.; Kurten, A.; Wennberg, P. O.; Flagan, R. C.; Seinfeld, J. H.Secondary organic aerosol formation from photooxidation of naphthalene and alkylnaphthalenes: Implications for oxidation of intermediate volatility organic compounds (IVOCs) Atmos. Chem. Phys. 2009, 9 (9), 3049-3060. [http://www.atmos-chem-phys.net/9/3049/2009/acp-9-3049-2009.html article]

Crounse, J. D.; Knap, H. C.; Ornso, K. B.; Jorgensen, S.; Paulot, F.; Kjaergaard, H. G.; Wennberg, P. O., Atmospheric Fate of Methacrolein. 1. Peroxy Radical Isomerization Following Addition of OH and O-2. J. Phys. Chem. A. 2012, 116 (24), 5756-5762. [http://pubs.acs.org/doi/abs/10.1021/jp211560u article]

Eddingsaas, N. C.; VanderVelde, D. G.; Wennberg, P. O., Kinetics and products of the acid-catalyzed ring-opening of atmospherically relevant butyl epoxy alcohols. J. Phys. Chem. A. 2010, 114 (31), 8106-8113. [http://pubs.acs.org/doi/abs/10.1021/jp103907c article]

Fry, J. L.; Kiendler-Scharr, A.; Rollins, A. W.; Wooldridge, P. J.; Brown, S. S.; Fuchs, H.; Dubé, W.; Mensah, A.; dal Maso, M.; Tillmann, R.; Dorn, H. P.; Brauers, T.; Cohen, R. C., Organic nitrate and secondary organic aerosol yield from NO3 oxidation of β-pinene evaluated using a gas-phase kinetics/aerosol partitioning model. Atmos. Chem. Phys. 2009, 9 (4), 1431-1449. [http://www.atmos-chem-phys.net/9/1431/2009/acp-9-1431-2009.html article]

Fu, T.-M.; Jacob, D. J.; Wittrock, F.; Burrows, J. P.; Vrekoussis, M.; Henze, D. K., Global budgets of atmospheric glyoxal and methylglyoxal, and implications for formation of secondary organic aerosols. J. Geophys. Res. 2008, 113 (D15), D15303. [http://onlinelibrary.wiley.com/wol1/doi/10.1029/2007JD009505/abstract article]

Griffin, R. J.; Cocker, D. R.; Flagan, R. C.; Seinfeld, J. H., Organic aerosol formation from the oxidation of biogenic hydrocarbons. J. Geophys. Res. 1999, 104 (D3), 3555-3567. [http://onlinelibrary.wiley.com/doi/10.1029/1998JD100049/abstract article]

Kalberer, M.; Paulsen, D.; Sax, M.; Steinbacher, M.; Dommen, J.; Prevot, A. S. H.; Fisseha, R.; Weingartner, E.; Frankevich, V.; Zenobi, R.; Baltensperger, U., Identification of polymers as major components of atmospheric organic aerosols. Science 2004, 303 (5664), 1659-1662. [http://www.sciencemag.org/content/303/5664/1659 article]

Kroll, J. H.; Ng, N. L.; Murphy, S. M.; Flagan, R. C.; Seinfeld, J. H., Secondary organic aerosol formation from isoprene photooxidation. Environ. Sci. Technol. 2006, 40 (6), 1869-1877. [http://pubs.acs.org/doi/abs/10.1021/es0524301 article]

Lee, L.; Teng, A. P.; Wennberg, P. O.; Crounse, J. D.; Cohen, R. C., On Rates and Mechanisms of OH and O-3 Reactions with Isoprene-Derived Hydroxy Nitrates. J. Phys. Chem. A. 2014, 118 (9), 1622-1637. [http://pubs.acs.org/doi/abs/10.1021/jp4107603 article]

Liggio, J.; Li, S.-M.; McLaren, R., Reactive uptake of glyoxal by particulate matter. J. Geophys. Res.  2005, 110 (D10), D10304.[http://onlinelibrary.wiley.com/doi/10.1029/2004JD005113/abstract article]

Lin, Y.-H.; Zhang, H.; Pye, H. O. T.; Zhang, Z.; Marth, W. J.; Park, S.; Arashiro, M.; Cui, T.; Budisulistiorini, S. H.; Sexton, K. G.; Vizuete, W.; Xie, Y.; Luecken, D. J.; Piletic, I. R.; Edney, E. O.; Bartolotti, L. J.; Gold, A.; Surratt, J. D., Epoxide as a precursor to secondary organic aerosol formation from isoprene photooxidation in the presence of nitrogen oxides. Proc. Natl. Acad.  Sci. USA. 2013, 110 (17), 6718-6723. [http://www.pnas.org/content/110/17/6718.abstract article]

Ng, N. L.; Kroll, J. H.; Chan, A. W. H.; Chhabra, P. S.; Flagan, R. C.; Seinfeld, J. H., Secondary organic aerosol formation from m-xylene, toluene, and benzene. Atmos. Chem. Phys. 2007, 7 (14), 3909-3922. [http://www.atmos-chem-phys.net/7/3909/2007/acp-7-3909-2007.pdf article]

Presto, A. A.; Miracolo, M. A.; Donahue, N. M.; Robinson, A. L.Secondary organic aerosol formation from high-NOx photo-oxidation of low volatility precursors: n-alkanes Environ. Sci. Technol. 2010, 44, 2029– 2034. [http://pubs.acs.org/doi/abs/10.1021/es903712r article]

Pye, H. O. T., D. J. Luecken, L. Xu, C. M. Boyd, N. L. Ng, K. Baker, B. A. Ayres, J. O. Bash, K. Baumann, W. P. L. Carter, E. Edgerton, J. L. Fry, W. T. Hutzell, D. Schwede, P. B. Shepson, Modeling the current and future roles of particulate organic nitrates in the southeastern United States, Environ. Sci. Technol., 2015. [http://pubs.acs.org/doi/abs/10.1021/acs.est.5b03738 article]

Pye, H. O. T., R. W. Pinder, I. Piletic, Y. Xie, S. L. Capps, Y.-H. Lin, J. D. Surratt, Z. Zhang, A. Gold, D. J. Luecken, W. T. Hutzell, M. Jaoui, J. H. Offenberg, T. E. Kleindienst, M. Lewandowski, and E. O. Edney, Epoxide pathways improve model predictions of isoprene markers and reveal key role of acidity in aerosol formation, Environ. Sci.  Technol.,  2013, 47 (19), 11056-11064. [http://pubs.acs.org/doi/abs/10.1021/es402106h article]

Pye, H. O. T. and G. A. Pouliot, Modeling the role of alkanes, polycyclic aromatic hydrocarbons, and their oligomers in secondary organic aerosol formation, Environ. Sci. Technol., 2012, 46 (11), 6041-6047. [http://pubs.acs.org/doi/abs/10.1021/es300409w article]

Rollins, A. W.; Kiendler-Scharr, A.; Fry, J. L.; Brauers, T.; Brown, S. S.; Dorn, H. P.; Dubé, W. P.; Fuchs, H.; Mensah, A.; Mentel, T. F.; Rohrer, F.; Tillmann, R.; Wegener, R.; Wooldridge, P. J.; Cohen, R. C., Isoprene oxidation by nitrate radical: alkyl nitrate and secondary organic aerosol yields. Atmos. Chem. Phys. 2009, 9 (18), 6685-6703. [http://www.atmos-chem-phys.net/9/6685/2009/acp-9-6685-2009.html article]

Simon, H. and P. V. Bhave, Simulating the degree of oxidation in atmospheric organic particles, Environ. Sci. Technol., 2012, 46, 331-339, 2012. [http://pubs.acs.org/doi/abs/10.1021/es202361w  article]

Xie, Y.; Paulot, F.; Carter, W. P. L.; Nolte, C. G.; Luecken, D. J.; Hutzell, W. T.; Wennberg, P. O.; Cohen, R. C.; Pinder, R. W., Understanding the impact of recent advances in isoprene photooxidation on simulations of regional air quality. Atmos. Chem. Phys. 2013, 13 (16), 8439-8455. [http://www.atmos-chem-phys.net/13/8439/2013/acp-13-8439-2013.html article]

==Contact==
'''[mailto:pye.havala@epa.gov Havala Pye]''' and '''[mailto:murphy.benjamin@epa.gov Ben Murphy]''', NERL, U.S. EPA


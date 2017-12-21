# CMAQ Integration Log

## Objectives of integration testing
* Detect issues with recent merges
* Provide documentation on the current state of the code
* Provide a record that can be used to determine the influence of code updates

## Results of integration tests
|appl|start.time|end.time|xorig|yorig|N|O3.units|O3.min|O3.mean|O3.max|OH.units|OH.min|OH.mean|OH.max|ASO4J.units|ASO4J.min|ASO4J.mean|ASO4J.max|
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
|v52_intel_SE52BENCH_20171031|2011-07-14 00:00:00|2011-07-14 23:00:00|798|-1074|192000|ppmV|9.71624831e-05|4.08610938e-02|1.07955359e-01|ppmV|2.13131540e-10|8.83341286e-08|9.97736151e-07|micrograms/m**3|2.00755754e-03|2.62056481e+00|1.92418060e+01|  
|v52_intel_SE52BENCH_20171013|2011-07-14 00:00:00|2011-07-14 23:00:00|798|-1074|192000|ppmV|9.71626287e-05|4.08611272e-02|1.07954234e-01|ppmV|2.13130166e-10|8.83346854e-08|9.97612233e-07|micrograms/m**3|2.00777384e-03|2.62055582e+00|1.92419548e+01|  
|v52_intel_SE52BENCH_20171006|2011-07-14 00:00:00|2011-07-14 23:00:00|798|-1074|192000|ppmV|9.73803981e-05|4.08749535e-02|1.08169332e-01|ppmV|2.13137008e-10|8.84707498e-08|9.97778784e-07|micrograms/m**3|1.94472866e-03|2.63112737e+00|1.94732323e+01|  

## Log Notes
### Time and date:	2017-12-21 3:30:00 PM  
Integrator:	H.O.T. Pye  
Current SHA id: 	 64b1fa5da04c7525ce4aed3b3430f2f3fc5c366c    
Code location:				/work/MOD3DEV/has/benchmarks/CMAQ_REPO20171221  
Number of PR closed since last test: 	1   (merged: 266)  
Overview of closed PRs:	option to invoke debug flags in makefile at build time   
Number of open PR: 	4   
Filepath: /work/MOD3DEV/has/benchmarks/CMAQ_project20171221  
Benchmark simulation results (SEUS domain-wide, 7/14, digits reflect precision of ACONC, n=32): 
 
| Metric       | Minimum           | Average  | Maximum |  
| ------------- | ------------- | ------------- | ------------- |   
| Elapsed time per day     |   |  |    |  
  		
Benchmark results reviewed by:

### Time and date:	2017-12-01 3:00:00 PM  
Integrator:	H.O.T. Pye  
Current SHA id: 	956692f44be40e89f691b03387dff66bd54183a7     
Code location:				/work/MOD3DEV/has/benchmarks/CMAQ_REPO20171201  
Number of PR closed since last test: 	3   (merged: 257, 258, 255; closed and not merged: 254)  
Overview of closed PRs:	combine post processing update, save attribute on l2sg, Hay land use   
Number of open PR: 	4   
Filepath: /work/MOD3DEV/has/benchmarks/CMAQ_project20171201   
Benchmark simulation results (SEUS domain-wide, 7/14, digits reflect precision of ACONC, n=32): 
 
| Metric       | Minimum           | Average  | Maximum |  
| ------------- | ------------- | ------------- | ------------- |   
| Elapsed time per day     |   |  |    |  
  		
Benchmark results reviewed by:

### Time and date:	2017-11-17 4:00:00 PM  
Integrator:	H.O.T. Pye  
Current SHA id: 	c78e9c90c7ccf4527ed63826599f07634e8ab02a     
Code location:				/work/MOD3DEV/has/benchmarks/CMAQ_REPO20171117  
Number of PR closed since last test: 	1   (252)  
Overview of closed PRs:	aerosol IC/BC checks improved   
Number of open PR: 	5   
Filepath: /work/MOD3DEV/has/benchmarks/CMAQ_project20171117   
Benchmark simulation results (SEUS domain-wide, 7/14, digits reflect precision of ACONC, n=32): 
 
| Metric       | Minimum           | Average  | Maximum |  
| ------------- | ------------- | ------------- | ------------- |   
| Elapsed time per day     |   |  |    |  
  		
Benchmark results reviewed by:

### Time and date:	2017-10-31 10:00:00 AM  
Integrator:	H.O.T. Pye  
Current SHA id: 	a8b8db37668bb8992b70a9c9a5f77dc3a78ff16e   
Code location:				/work/MOD3DEV/has/benchmarks/CMAQ_REPO20171031  
Number of PR closed since last test: 	2   
Overview of closed PRs:	removed duplicate s07tc reaction, updates to compilation/include paths  
Number of open PR: 	2   
Filepath: /work/MOD3DEV/has/benchmarks/CMAQ_project20171031   
Benchmark simulation results (SEUS domain-wide, 7/14, digits reflect precision of ACONC, n=32): 
 
| Metric       | Minimum           | Average  | Maximum |  
| ------------- | ------------- | ------------- | ------------- |   
| Elapsed time per day     | 384  | 457 |  512  |  
  		
Benchmark results reviewed by: HOT Pye. Note that the elapsed time per day has significantly decreased. Although the same number of processors (32) were requested, previous runs (10/6 and 10/13) used NPCOLxNPROW=8. This one used NPCOLxNPROW=32. Results for O3, OH, and ASO4J were consistent with the previous test.

### Time and date:	2017-10-13 1:00:00 PM  
Integrator:	H.O.T. Pye  
Current SHA id: 	c806d54a0a2fc79c6c806ad2cba077558997cfa4  
Code location:				/work/MOD3DEV/has/benchmarks/CMAQ_REPO20171013  
Number of PR closed in last week: 	1   
Overview of closed PRs:	added call to getpar, updates related to aerosol moment calculations  
Number of open PR: 	3   
Filepath: /work/MOD3DEV/has/benchmarks/CMAQ_project20171013   
Benchmark simulation results (SEUS domain-wide, 7/14, digits reflect precision of ACONC, n=32): 
 
| Metric       | Minimum           | Average  | Maximum |  
| ------------- | ------------- | ------------- | ------------- |   
| Elapsed time per day     | 1152  | 1261.7 | 1280   |  
  		
Benchmark results reviewed by:  HOT Pye and BN Murphy. Changes in ATRP1J and ATRP2J were also examined as indicators of semivolatile SOA species. The min, mean, and max each changed by less than 2%.

### Time and date:	2017-10-06 12:00:00 PM  
Integrator:	H.O.T. Pye  
Current SHA id: 	ab5066760b8eadd4ea4022e330c2773715a72865  
Code location:				/work/MOD3DEV/has/benchmarks/CMAQ_REPO20171006  
Number of PR closed in last week: 	1   
Overview of closed PRs:	added tolerance for advection grid check to allow for rounding errors in specification of grid (e.g. 1.333 km)  
Number of open PR: 	4   
Filepath: /work/MOD3DEV/has/benchmarks/CMAQ_project20171006  
Benchmark simulation results (SEUS domain-wide, 7/14, digits reflect precision of ACONC, n=32):    

| Metric       | Minimum           | Average  | Maximum |  
| ------------- | ------------- | ------------- | ------------- |  
| Elapsed time per day     |  1152  |  1261.7   |   1280 |  

Benchmark results reviewed by:	HOT Pye  

## Future testing
* Greater detection of extreme changes (current focus on mean state)
* Larger domain?
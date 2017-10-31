# CMAQ Integration Log

## Objectives of integration testing
* Detect issues with recent merges
* Provide documentation on the current state of the code
* Provide a record that can be used to determine the influence of code updates

## Results of integration tests
|appl|start.time|end.time|xorig|yorig|N|O3.units|O3.min|O3.mean|O3.max|OH.units|OH.min|OH.mean|OH.max|ASO4J.units|ASO4J.min|ASO4J.mean|ASO4J.max|
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
|v52_intel_SE52BENCH_20171013|2011-07-14 00:00:00|2011-07-14 23:00:00|798|-1074|192000|ppmV|9.716263e-05|4.086113e-02|1.079542e-01|ppmV|2.131302e-10|8.833469e-08|9.976122e-07|micrograms/m**3|2.007774e-03|2.620556e+00|1.924195e+01|  
|v52_intel_SE52BENCH_20171006|2011-07-14 00:00:00|2011-07-14 23:00:00|798|-1074|192000|ppmV|9.738040e-05|4.087495e-02|1.081693e-01|ppmV|2.131370e-10|8.847075e-08|9.977788e-07|micrograms/m**3|1.944729e-03|2.631127e+00|1.947323e+01|

## Log Notes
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
  		
Benchmark results reviewed by: HOT Pye. Note that the elapse time per day has significantly increased. Also the same number of processors (32) were requested, previous runs (10/6 and 10/13) used NPCOL*NPROW=8. This one used NPCOL*NPROW=32.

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
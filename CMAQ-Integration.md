## Responsibilities for Integrator
* Review detail of documentation under Pull Request and request more if it’s inadequate  
* Monitor Pull Request Reviews  
* Monitor Issues List  
* Merge Accepted Pull Requests  
* Decide whether the developer must run standard tests:   
  * Mandatory - compiling (at least one mechanism and one compiler). With debug flags on (check-bounds, uninitialized variables, fpes). Run on small domain. Monitor changes in concentrations and runtime  
  * Ideally – all three compilers and multiple chemical mechanisms. Warnings on.  
* [[Periodically run standard test | CMAQ Integration Log]] 
* Guide incremental development of standardize test  
* Implement release tags  
* Back up repo on asm  
* Present (informally) the status report to integration team and potentially CMAQ meeting  
* Enforce code Standards unless it’s an old file.  

## Group Responsibilities
Group may revisit code standards:
* More “use only” statements are encouraged.
* Don’t go beyond 132 columns
* Comment formatting
* Single vs double precision
* These should probably go on the GitHub wiki so its proximal to the code
  
Group should meet at transition and half-way through terms

## Timeline (aligns with fiscal year calendar):
### 2017  
Jan 1 - March 31: **Ben**  
April 1 – Jun 30: **Bill**  
July 1 – Sept 30: **Shawn/Sergey**  
Oct 1 – Dec 31: **Havala**  
### 2018  
Jan 1 – March 31: **Daiwen**  
April 1 – Jun 30: **Chris?**  

## Standardized Test
1. Standard script that compiles with debug flags  
2. Window to southeast US  

The inputs for July 1-14, 2011 over the southeast US have been generated and reside in /work/MOD3DEV/cmaq_bench.

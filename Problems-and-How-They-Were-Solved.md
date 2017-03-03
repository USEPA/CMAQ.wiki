### Extremely low ozone. 
For example issue #185 https://github.com/USEPA/CMAQ_Dev/issues/185
* Check that MCIP output is nonzero on first timestep
* Check library consistency (intel 13.1 vs 15)
* Check for bugs


### Simulation "Killed."  
Run does not complete and debug flags do not provide any additional information.  
Possible reason: out of memory  
Compute nodes have 32 GB, 48 GB (columns 2 and 5), or 148 GB (sandy_bridge, column 6) of memory.
Ways to look at how much memory your job is using:
* Before run completes, use the following to identify the nodes your job is running on. Then, cd to the first node listed and run a top command.  
`qstat -f -u <username>`
* After the run completes, use the following to see memory usage for recently completed runs.  
`postja -memuse`  

You can request large memory nodes using one of these  
`#PBS -l nodes=m48g`  
`#PBS -l nodes=m128g`

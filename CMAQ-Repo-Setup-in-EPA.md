**Recommended Workflow for CMAQv5.2 Setup and Execution**
=

# Background and Motivation
One task during nearly all CMAQ releases is to disseminate to the outside user community updates to the scripts that build and run the model. Historically, this was done by handing an example script used internally to CMAS and letting them create a streamlined and generalized version to pass to the community. The public versions rarely fed back to EPA and informed workflows or design choices internally. As a result, the process of synchronizing functionality between "inside" scripts and "outside" scripts was not only arduous, but grew over time.

With the release of CMAQv5.2, a concerted effort has been made to synchronize the scripts fully and to take steps to reduce the stressors that led to divergence in these scripts over time. For example, small inconsistencies among EPA users in choices of compiler, library versions or even compiler flags can make users apprehensive about adopting a new build script, even when the updates to that script are important for them to incorporate in order to take advantage of new functionality in the model. In order to alleviate this, the config_cmaq.csh script in the current repository references a common shell script (/work/MOD3DEV/cmaq_common/cmaq_env.csh) with environment variables so that all users at EPA may work with consistent, and dependable configurations.

Other measures have been taken to simplify the steps involved in configuring, compiling and running the CCTM and other CMAQ tools. It is hoped that these improvements will encourage developers to make more code contributions outside their area of expertise, and more routinely compile with various compiler brands and options that may not have been available to them in the past.

# CMAQ Workflows
In discussion with CMAS, it became clear that many users (including non-developers), would benefit from being able to build and run the model directly inside the repository folder structure. However, users and developers at EPA have long avoided this approach as it increases the risk of accidentally making changes to the common source code (e.g. on the master branch). EPA users have generally relied on a "protected" version of the source code existing in one central location in their workspace. They then pull files from that repository and build project files, executables, etc. In this way, the repository itself is untouched. Both of these workflows are now accommodated.

This pdf will not go into detail on how to build the model inside the repository structure. For that instruction, please go to the [Quick Start Guide](https://github.com/USEPA/CMAQ_Dev/blob/master/DOCS/User_Manual/CMAQ_OGD_quick_start.md).

# Build a CMAQ "Project" Outside of the Repository
The bldit_project.csh script has been created to facilitate users who want to build the model and its tools outside of the repository. For EPA users, one line has been added that refers to a specific script on EPA servers designed to add in the functionality needed to run on the EPA queue system.

To use bldit_project.csh, open the file and edit the variable `CMAQ_HOME` to point to some folder on your system.  
```
 set CMAQ_HOME = [New Directory]  
```  
This will be your new project space. Now proceed through the series of logical flags and choose the ones you would like to export from the repository. For example,  
```
set EXT_CCTM = Y
```
instructs the script to copy the build and run scripts for the CCTM to the new project space. If you don't want a particular tool, just enter "N" on that line. The bldit_project.csh script will move all of the build and run scripts that you have requested.

Importantly, the script will also automatically insert the location of the repository into the config_cmaq.csh script so that the build scripts can find the source code later. You will not have to do this step yourself at all.

For users inside EPA, the script will insert job scheduler information in the header of all runscripts so that you do not have to take this step either, although you will have to customize it with your own user and group information. The epa_scheduler script will automatically detect whether you are running on Sol or Atmos and will insert PBS or SLURM (respectively) header information consistent with your computing system.

Execute the build project script:
```
 ./bldit_project.csh epa
```

# Building the CCTM
 To build the CCTM, navigate to `$CMAQ_HOME/CCTM/scripts`. Then execute the following command:
```
 ./bldit_cctm.csh [compiler] [ optional: compilerVrsn ]
```
 You must enter a choice of compiler. This will be passed to config_cmaq.csh to configure your run. Your choices are clear: intel, gcc, or pgi. Starting with CMAQv5.2, you have the option of adding a version number to options. Look in the file
```
 /work/MOD3DEV/cmaq_common/cmaq_env.csh
```
 to determine what versions are supported for the compiler you want to choose. If you don't supply a version number, the default will be selected and the system will proceed.

 The build script should also automatically compile your CCTM executable after creating the build directory and extracting the source files (i.e. `set MakeFileOnly` is commented out in the build script). This is advantageous since the compiler environment has already been set by config_cmaq.csh. If you decide to compile the executable manually, you will need to set up your environment yourself and ensure it is compatible with the way the Makefile is configured.

# Running the CCTM
 The model is preconfigured to run the CMAQ southeast US (July 1-14, 2011) benchmark case that resides in the common MOD3DEV space (`/work/MOD3DATA/SE53BENCH`). The output will go to `$CMAQ_HOME/data`. Make any customized changes you wish and run the model as usual.

# Questions?
 Contact Ben Murphy (murphy.benjamin@epa.gov) if you have concerns or suggestions on how to make the workflow better.

# Preprocessing fMRI data  
  
### Typical Workflow  
* [BIDS](https://github.com/niblunc/NIBL/tree/master/TheBrainPipeline/preprocessing/BIDS)
* [FMRIPREP](https://github.com/niblunc/NIBL/tree/master/TheBrainPipeline/Data_Prep/fmriprep)  
* Motion Correction (FD_Check)[]()
* Skull stripping functionals[]()
* Grab MOCOS from fmriprep[]()
* Get/Setup onsets[]()


Singularity Images: fmriprep.simg


This container allows us to open up an environment to run fmriprep.  
  
The `fmriprep` workflow takes as principal input the path of the dataset that is to be processed. The input dataset it required to be in valid BIDS format, must include at least one T1w structural image, and a BOLD series(this can be disabled with a flag). 

[Reference the docs](https://fmriprep.readthedocs.io/en/stable/usage.html)
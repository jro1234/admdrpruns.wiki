Welcome to the admdrpruns wiki! 

This page is used to coordinate work in our effort to have the Radical Cybertools Stack execute AdaptiveMD tasks. We are currently implementing a software model that integrates AdaptiveMD as a workflow generator, with tasks handled by Radical Pilot. Everything is (somewhat to very) specific to using the Titan supercomputer. 


[[Meetings|Meetings]]:  
 * Fridays, 10-11am EST.  
 * http://bit.ly/adaptivemd  to join the video conference.

Activities:
- [[ORNL|ORNL Activity]]
- [[Rutgers|Rutgers Activity]]
- [[Rice|Rice Activity]]
- [[Berlin|Berlin Activity]]

Planning:
- [[Use Case Document|https://docs.google.com/document/d/1UXcyoNa7GFvSqoNBhmhX9yXXMoKG9NQMaEgnJfoTPOY/edit#]]. This was made for planning long-term sustainable software solution, but is germane to the current workflow model. 

Papers:
- Integration of AdaptiveMD & Radical Pilot [[repository|https://github.com/jrossyra/ADMDRP-paper]]
- AdaptiveMD Package for Adaptive Sampling [[repository|https://github.com/ClementiGroup/INCITE/AdaptiveMD-paper]]

Reports:
- INCITE Q5 [[draft|https://github.com/ClementiGroup/INCITE/Quarterly-Reports/Q5]]
- INCITE Q4 [[report|report]]
- INCITE Q3 [[report|report]]
- INCITE Q2
- INCITE Q1


Package:  
The [[code|https://github.com/jrossyra/admdrpruns/]] in this repository is used to install the integrated AdaptiveMD-Radical Pilot software stack, and create files used for workflow execution from a template. This repo is very light, and is intended to live in a separate location such as `/ccs/home/$USER/` than the actual execution environment, which may be `/lustre/atlas/proj-shared/bip149/$USER/admdrp/`. As part of the installation, the folder `runs` will be copied to the specified execution directory. 

Usage:  
`runs` contains all of the templates and scripts used to run a workflow. The file `runmaker.py` in `runs` is fed potentially many options, and it prints files used to execute a workflow in `runs/runs/[run_name]`. See the [[README|https://github.com/jrossyra/admdrpruns/blob/master/README.md]] for more details on this. From there, the user moves to the execution directory and runs the workflow with `sh run_admdrp.sh`
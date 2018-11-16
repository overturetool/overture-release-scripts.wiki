This page contains details on managing the Overture FMU plugin (Overture FMU)

# Overture FMU Dependencies 
The figure below shows how the different dependencies related to Overture FMU works.
![Overture FMU Dependencies](https://github.com/overturetool/overture-release-scripts/blob/master/wiki_figures/overture_fmu_dependencies.png)

**Therefore, when a new version of Overture is released and Overture FMU is updated to reflect this, the following is required:**
- To update VDM2C to a newer version of Overture requires changing 1 dependency
- To update Crescendo to a newer version of Overture requires changing 1 dependency
- To update Overture FMU to a newer version requires changing 3 dependencies: 1 to crescendo, 1 to VDM2C and 1 to Overture. 
- The dependency to Overture must be the same across VDM2C, Crescendo, and Overture FMU.
- VDM2C and Crescendo **MUST** be released before Overture FMU
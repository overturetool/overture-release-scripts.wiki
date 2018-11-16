This page contains details on managing the Overture FMU plugin

# Overture FMU Dependencies 
The figure below shows how the different dependencies related to Overture FMU works.
![Overture FMU Dependencies](https://github.com/overturetool/overture-release-scripts/blob/master/wiki_figures/overture_fmu_dependencies.png)

**Therefore, when a new version of Overture is released and Overture FMU should be be updated to use this newer version the following is required, in the given order:**
- To update VDM2C to a newer version of Overture requires changing 1 dependency
- To update Crescendo to a newer version of Overture requires changing 1 dependency
- To update Overture FMU to a newer version corresponding to a newer version of Crescendo, VDM2C and Overture requires changing 3 dependencies

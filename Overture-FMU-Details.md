This page contains details on managing the Overture FMU plugin (the Overture FMU)

# Overture FMU Dependencies 
The figure below shows how the dependencies between the Overture FMU and other Overture-based tools.
![Overture FMU Dependencies](https://github.com/overturetool/overture-release-scripts/blob/master/wiki_figures/overture_fmu_dependencies.jpg)

**When a new version of Overture is released, the Overture FMU must be updated accordingly. Specifically, the following must be carried out:**
- Update VDM2C to a newer version of Overture (and possibly Eclipse)
- Update Crescendo to a newer version of Overture (and possibly Eclipse)
- Update the Overture FMU to a newer version by changing three dependencies: one for Crescendo, one for VDM2C and one for Overture. (and possibly Eclipse)
- The dependency for Overture must be the same for VDM2C, Crescendo, and the Overture FMU.
- VDM2C and Crescendo **MUST** be released before the Overture FMU
- TBD: Where does Overture traceability fit in?
## Releasing Overture FMU
See [Overture-FMU README](https://github.com/overturetool/overture-fmu/blob/development/readme.md)

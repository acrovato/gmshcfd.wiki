## GmshCFD
GmshCFD is a Python tool based on [Gmsh](https://gmsh.info/) for creating CFD meshes around lifting surfaces suitable for external aerodynamic analysis.

## Build
* Dev: run.py
* Install: python -m pip install . [--user]

## Use
* Airfoils: Selig format (from suction TE to pressure TE, duplicated TE)
* Domain: potential = wake => sharp TE, no BL
* Describe cfg

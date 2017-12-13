[![Build Status](https://travis-ci.org/kel85uk/opm-simulators.svg?branch=task%2F%233%2FBlackoilAquiferModel)](https://travis-ci.org/kel85uk/opm-simulators)

This will be my daily logbook.

Main tasks as laid out by the todo.txt in the project directory:

Rohith

1. Support and fully parse the following input Keywords: AQUDIMS, AQUTAB,AQUCT, AQUANCON
2. Connect Aquifer to required gridblocks of the simulation model
3. Compute aquifer influx rate from input data for each connection
4. Update cumulative aquifer influx at each timestep
5. Support summary quantities AAQR and AAQT for output

Kelvin
Assumptions: Global grid index will be resolved at the opm-parser level
1. a) Check differences between Eclipse and OPM solver. 
   b) Source term treatment can be done differently, need to check when the source function is called
2. Check potential modules for aquifer function to be implemented.
3. Check how Wells are being implemented in flow-ebos compared to Aquifers.

Questions to be asked to the community:
1. How to extract grid information related to AQUANCON?
2. If Wells are considered as BCs, then do we need a separate interface for boundary conditions (superclass)
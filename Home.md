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



For this evening:

Test the parsing of aqutab by just giving an output of a table of aqutab.
example implementation is in eclmateriallawmanager.
  void readGasOilEffectiveParametersSlgof_(GasOilEffectiveTwoPhaseParams& effParams,
                                             Scalar Swco,
                                             const Opm::SlgofTable& slgofTable)
    {
        // convert the saturations of the SLGOF keyword from "liquid" to oil saturations
        std::vector<double> SoSamples(slgofTable.numRows());
        std::vector<double> SoKroSamples(slgofTable.numRows());
        for (size_t sampleIdx = 0; sampleIdx < slgofTable.numRows(); ++ sampleIdx) {
            SoSamples[sampleIdx] = slgofTable.get("SL", sampleIdx);
            SoKroSamples[sampleIdx] = slgofTable.get("SL", sampleIdx) - Swco;
        }

        effParams.setKrwSamples(SoKroSamples, slgofTable.getColumn("KROG").vectorCopy());
        effParams.setKrnSamples(SoSamples, slgofTable.getColumn("KRG").vectorCopy());
        effParams.setPcnwSamples(SoSamples, slgofTable.getColumn("PCOG").vectorCopy());
        effParams.finalize();
    }

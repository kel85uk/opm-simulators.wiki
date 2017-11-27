So, here's what my understanding is, so far of the flow code.

# Flow.cpp
We start with flow.cpp, and depending on which phases are active and present in the eclipse input deck, we call the relevant main functions. For our test input deck, there's just water and oil. So, it calls 

# FlowMainEbos.hpp
FlowMainEbos< TTAG(EclFlowOilWaterProblem) > mainfunc, which then executes i.e. (call FlowMainEbos execute function with EclFlowOilWaterProblem as the problem type). Within execute of FlowMainEbos, it calls the runSimulator() which calls the simulator.run() using the reservoirstate as defined by Simulator.

# SimulatorFullyImplicitBlackoilEbos
The Simulator class for all of these different problem types is always SimulatorFullyImplicitBlackoilEbos.hpp. This class uses the BlackoilState (opm-core) and BlackOilFluidSystem (opm-material). Model is BlackoilModelEbos.hpp

Check run(...) in SimulatorFullyImplicitBlackoilEbos.hpp

In the run, it calls AdaptiveTimeStepping_impl -> NonlinearSolver -> BlackoilModelEbos.nonlinearIteration(...)

Within the NonlinearSolver, the PhysicalModel is almost always the type BlackoilModelEbos

## In BlackoilModelEbos.hpp -> nonlinearIteration(iteration, timer, nonlinear_solver&, reservoir_state&, well_state&)
/// Called once per nonlinear iteration.
        /// This model will perform a Newton-Raphson update, changing reservoir_state
        /// and well_state. It will also use the nonlinear_solver to do relaxation of
        /// updates if necessary.
        /// \param[in] iteration              should be 0 for the first call of a new timestep
        /// \param[in] timer                  simulation timer
        /// \param[in] nonlinear_solver       nonlinear solver used (for oscillation/relaxation control)
        /// \param[in, out] reservoir_state   reservoir state variables
        /// \param[in, out] well_state        well state variables

## Equations assemble!
/// Residual structure of the fully implicit solver.
    /// All equations are given as AD types, with multiple
    /// jacobian blocks corresponding to the primary unknowns. The
    /// primary unknowns are for a three-phase simulation, in order:
    ///    p    (pressure)
    ///    sw   (water saturation)
    ///    xvar (gas saturation, gas-oil ratio or oil-gas ratio)
    ///    qs   (well outflows by well and phase)
    ///    bhp  (bottom hole pressures)
    /// In the above, the xvar variable will have a different
    /// meaning from cell to cell, corresponding to the state in
    /// that cell (saturated, undersaturated oil or undersaturated
    /// gas). In a two-phase simulation, either sw or xvar is not
    /// used, depending on which phase is missing.


Within nonlinearIteration -> assemble
It calls assembleMassBalance which calls the blackoilmodel.hh from ewoms, which sets a NewtonMethod as Ewoms::BlackOilNewtonMethod, which is a friend of newtonmethod.hh

Worthwhile checking out newtonmethod.hh -> apply()

wellModel.assemble(iterationIdx,dt) [Biggest clue!]
-> getConvergence

Clue as to which equation variable indices -> convertInput(...)

# Well model
WellModel ==> BlackoilWellModel
* Need to discuss this with Kai. Let's send him an email tomorrow (11/16/2017)

# The issue with impl...
Take particular note: While reading the classes, sometimes there's also class_impl.hpp, that's a preprocessor trick, why it's being done? You tell me... For example, NonlinearSolver.hpp adds a tiny line... #include "NonlinearSolver_impl.hpp", which supposedly does the implementation inline... bwoah...

# Other important stuff
Extremely important to have this because it helps when we want to assemble the matrix and solve the aquifer equations:
[Original_dune_cheat_sheet](https://www.dune-project.org/pdf/dune-cheat-sheet.pdf)
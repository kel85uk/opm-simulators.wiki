So, here's what my understanding is, so far of the flow code.

# Flow.cpp
We start with flow.cpp, and depending on which phases are active and present in the eclipse input deck, we call the relevant main functions. For our test input deck, there's just water and oil. So, it calls 

# FlowMainEbos.hpp
FlowMainEbos< TTAG(EclFlowOilWaterProblem) > mainfunc, which then executes i.e. (call FlowMainEbos execute function with EclFlowOilWaterProblem as the problem type). Within execute of FlowMainEbos, it calls the runSimulator() which calls the simulator.run() using the reservoirstate as defined by Simulator.

# SimulatorFullyImplicitBlackoilEbos
The Simulator class for all of these different problem types is always SimulatorFullyImplicitBlackoilEbos.hpp. This class uses the BlackoilState (opm-core) and BlackOilFluidSystem (opm-material). Model is BlackoilModelEbos.hpp

Check run(...) in SimulatorFullyImplicitBlackoilEbos.hpp

In the run, it calls AdaptiveTimeStepping_impl -> NonlinearSolver -> BlackoilModelEbos.nonlinearIteration(...)

## Equations assemble!
Within nonlinearIteration -> assemble -> wellModel.assemble(iterationIdx,dt) [Biggest clue!]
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
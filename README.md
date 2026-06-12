# MoDELib2 Developer README

[English](README.md) | [中文](README.zh-CN.md)

MoDELib2 is a C++20 research codebase for defect-evolution simulation in crystalline materials.  This fork extends the MoDELib discrete-dislocation-dynamics stack with cluster-dynamics-assisted climb, bulk-diffusion climb, and pipe-diffusion climb logic.

This document is written for developers who need to modify, debug, or extend the code.  It focuses on architecture, module contracts, build constraints, data flow, and active engineering risks.

## High-Level System

The repository builds a single core target, `MoDELib`, and optional tools around it.

```text
MoDELib
|-- numerical infrastructure
|   |-- Math
|   |-- Geometry
|   |-- Mesh
|   |-- FEM
|   `-- Quadrature
|-- material model infrastructure
|   |-- Lattices
|   |-- PolycrystallineMaterials
|   |-- GlidePlanes
|   `-- DislocationMobilities
|-- defect physics
|   |-- DislocationDynamicsBase
|   |-- DislocationDynamics
|   |-- ClusterDynamics
|   |-- ElasticDeformation
|   |-- InclusionMicrostructure
|   `-- MicrostructureGeneration
`-- IO and tools
    |-- DislocationDynamicsIO
    |-- DDomp
    |-- microstructureGenerator
    |-- DDqt
    `-- pyMoDELib
```

The main runtime composition is:

```text
DislocationDynamicsBase<3>
    owns global simulation data:
    - DefectiveCrystalParameters
    - SimplicialMesh
    - Polycrystal
    - optional FiniteElement
    - GlidePlaneFactory
    - PeriodicGlidePlaneFactory

DefectiveCrystal<3>
    derives from MicrostructureContainer<3>
    conditionally creates:
    - InclusionMicrostructure<3>
    - ElasticDeformation<3>
    - ClusterDynamics<3>
    - DislocationNetwork<3>
```

Module activation is controlled by `inputFiles/DD.txt`, mainly:

```text
useFEM
useElasticDeformation
useElasticDeformationFEM
useDislocations
useInclusions
useClusterDynamics
useClusterDynamicsFEM
useCracks
glideSolverType
climbSolverType
```

## Repository Map

```text
include/                         Public headers and template-heavy APIs
src/                             Compiled implementation units for MoDELib
Library/                         Simulation templates, materials, meshes, noise data
tools/                           Executables and Python extension target
python/                          Python helpers, pybind11 examples, experimental ML solver
tests/                           Manual validation and research scripts
tutorials/                       Case-generation scripts
tutorialsInProgress/             Draft case-generation scripts
doxygen/                         Doxygen config and sparse reference pages
manual_beta/                     LaTeX/PDF theory and method notes
```

Important implementation files:

```text
src/DislocationDynamics/DefectiveCrystal.cpp
src/DislocationDynamics/DislocationNetwork.cpp
src/DislocationDynamics/GalerkinGlideSolver.cpp
src/DislocationDynamics/GalerkinClimbSolver.cpp
src/DislocationDynamics/DislocationGlideSolverFactory.cpp
src/DislocationDynamics/DislocationClimbSolverFactory.cpp
src/DislocationDynamicsBase/DislocationDynamicsBase.cpp
src/DislocationDynamicsBase/MicrostructureContainer.cpp
src/DislocationDynamicsBase/ClusterDynamicsParameters.cpp
src/ClusterDynamics/ClusterDynamics.cpp
src/ClusterDynamics/ClusterDynamicsFEM.cpp
src/ElasticDeformation/ElasticDeformation.cpp
```

## Runtime Call Chain

The command-line runner `tools/DDomp/DDomp.cpp` is the shortest production path:

```text
main(folder)
    DislocationDynamicsBase<3> ddBase(folder)
    DDconfigIO<3> configIO(ddBase.simulationParameters.traitsIO.evlFolder)
    configIO.read(ddBase.simulationParameters.runID)
    DefectiveCrystal<3> DC(ddBase)
    DC.initializeConfiguration(configIO)
    DC.runSteps()
```

`DefectiveCrystal::runSingleStep()` drives one simulation step:

```text
runSingleStep()
    MicrostructureContainer::solve()
    simulationParameters.dt = MicrostructureContainer::getDt()
    if output step:
        output config, aux, F history
    MicrostructureContainer::updateConfiguration()
    totalTime += dt
    ++runID
```

`MicrostructureContainer` is a summation layer.  It forwards lifecycle calls to each active microstructure and sums field contributions:

```text
averagePlasticDistortion()
averagePlasticDistortionRate()
displacement(x)
stress(x)
averageStress()
inelasticDisplacementRate(x)
mobileConcentration(x)
```

This means new physics modules must respect the `MicrostructureBase<dim>` contract and return zero-valued contributions for quantities they do not own.

## Dislocation Network Flow

`DislocationNetwork<3>` owns the loop/network topology and velocity solve.  The important lifecycle methods are:

```text
initializeConfiguration(configIO)
    init static parameters
    construct glide solver
    construct climb solver
    locate optional inclusions
    setConfiguration(configIO)
    updateGeometry()

solve()
    decide glide step or climb step
    create quadrature points
    update quadrature points
    solve node velocities
    write velocities to network nodes
    update loop rates
    store pending discrete events

updateConfiguration()
    moveNodes(dt)
    execute pending discrete events
    update glideStepsSinceLastClimb
    updateGeometry()
```

Step type selection:

```text
if glideSolver exists:
    climb step when:
        climbSolver exists
        glideStepsSinceLastClimb > 0
        averagePlasticDistortionRate().norm() < climbSolver->glideEquilibriumRate
else:
    climb step when climbSolver exists
```

The time step is delegated to `DDtimeStepper`, with different velocity reference scales for glide and climb.

## Glide Solver Contract

Glide solvers derive from:

```cpp
DislocationGlideSolverBase<DislocationNetworkType>
```

Factory:

```text
DislocationGlideSolverFactory::getGlideSolver(DN, solverType)
```

Currently supported `glideSolverType` values:

```text
Galerkin
pybind11 / Pybind11
```

Required implementation:

```cpp
Eigen::VectorXd getNodeVelocities() const override;
```

The returned vector must have size:

```text
NetworkNodeType::NdofXnode * DN.networkNodes().size()
```

`DislocationNetwork::solve()` writes the returned vector into network nodes through `DislocationNode::set_V(...)`, which then projects velocities according to glide planes, boundaries, nodal constraints, climb/glide mode, and optional velocity filtering.

## Climb Solver Contract

Climb solvers derive from:

```cpp
DislocationClimbSolverBase<DislocationNetworkType>
```

Factory:

```text
DislocationClimbSolverFactory::getClimbSolver(DN, solverType)
```

Currently supported `climbSolverType`:

```text
Galerkin
```

The climb solver requires an active `ClusterDynamics<dim>` module.  If `useClusterDynamics=0`, climb construction is disabled.

Required methods:

```cpp
void computeClimbScalarVelocities() override;
Eigen::VectorXd getNodeVelocities() const override;
```

The current `GalerkinClimbSolver` separates two physical paths:

```text
computeClimbScalarVelocities()
    computeClimbScalarVelocitiesBulk()

getNodeVelocities()
    getNodeVelocitiesBulk()
    getNodeVelocitiesPipe()
    return bulk + pipe
```

Bulk climb uses the difference between:

```text
qPoint.cDD  # dislocation-equilibrium mobile concentration
qPoint.cCD  # cluster-dynamics/background mobile concentration
```

Pipe climb fits a cubic Hermite concentration field along dislocation segments, solves a constrained global concentration system, and stores fitted self-climb velocity on quadrature points.

## Cluster Dynamics Contract

`ClusterDynamics<dim>` contributes mobile species concentration and inelastic displacement-rate fields.  It can run through a FEM path or a uniform-controller path.

Core files:

```text
include/ClusterDynamics/ClusterDynamics.h
include/ClusterDynamics/ClusterDynamicsFEM.h
include/DislocationDynamicsBase/ClusterDynamicsParameters.h
src/ClusterDynamics/ClusterDynamics.cpp
src/ClusterDynamics/ClusterDynamicsFEM.cpp
src/DislocationDynamicsBase/ClusterDynamicsParameters.cpp
```

`ClusterDynamicsParameters<dim>` is a compile-time shape contract:

```cpp
static constexpr int mSize = 1;
static constexpr int iSize = 0;
```

This matters because material files such as `Zr_CD2.txt` and `Zr_CD4.txt` contain multiple mobile species.  Those files are not just runtime inputs; they require `mSize` and related fixed-size matrices to match at compile time.

Pipe diffusion parameters are read from material files when cluster dynamics is active:

```text
Ufc_eV
Umc_eV
D0c_SI
```

If these keys are missing in a selected material while `useClusterDynamics=1`, parsing will fail.

## IO and Data Contracts

`DDtraitsIO` resolves simulation folder structure:

```text
simulationFolder
|-- inputFiles/
|   |-- DD.txt
|   |-- polycrystal.txt
|   |-- initialMicrostructure.txt
|   |-- <material>.txt
|   `-- <mesh>.msh
|-- evl/
`-- F/
```

Important files:

```text
inputFiles/DD.txt                 Simulation switches and solver parameters
inputFiles/polycrystal.txt        Material file, mesh file, crystal orientation, scaling
inputFiles/initialMicrostructure.txt
inputFiles/ElasticDeformation.txt
evl/evl_<runID>.txt or .bin       Configuration state
evl/ddAux_<runID>.txt or .bin     Auxiliary quadrature/output data
F/F_0.txt                         Scalar time history
F/F_labels.txt                    Column labels for F_0.txt
```

`DDconfigIO` owns persistent configuration data:

```text
network nodes
loops
loop links
loop nodes
spherical inclusions
polyhedron inclusions
elastic deformation state
cluster dynamics state
```

`DDauxIO` owns transient/diagnostic output such as quadrature-point data.

`F/F_0.txt` is append-oriented.  `DefectiveCrystal` opens it with `std::ios_base::app`, so failed or repeated runs can append to existing data unless the case directory is cleaned.

## Build System

Top-level CMake target:

```text
project(MoDELib VERSION 2.0.0 LANGUAGES C CXX)
add_library(MoDELib ...)
```

Options:

```cmake
option(USE_PYBIND11 "enables pybind11" ON)
option(BUILD_TOOLS "builds tools" ON)
```

Core dependency:

```text
Eigen3 REQUIRED
```

Optional dependencies:

```text
Boost
CHOLMOD
UMFPACK
FFTW3
Python development files
pybind11
Qt6
VTK
OpenMP
```

Current CMake behavior to keep in mind:

- Compiler flags are set globally with GCC/Clang-style options.
- `CMAKE_BUILD_TYPE` is forced to `Release`.
- A local macOS Qt CMake path is appended.
- `USE_PYBIND11=ON` calls `find_package(pybind11 CONFIG REQUIRED)` when Python is found.
- `BUILD_TOOLS=ON` unconditionally adds `tools/DDqt`, which requires Qt6 and VTK during configure.
- There is no CMake option yet for "build DDomp and microstructureGenerator but skip DDqt".

Minimal core build:

```powershell
cmake -S . -B build -DUSE_PYBIND11=OFF -DBUILD_TOOLS=OFF
cmake --build build --config Release
```

Full build requires all optional tool dependencies:

```powershell
cmake -S . -B build -DUSE_PYBIND11=ON -DBUILD_TOOLS=ON
cmake --build build --config Release
```

Developer recommendation:

```text
Before making physics changes:
1. Get a core-library-only build working.
2. Enable pybind11 only if Python-facing APIs are touched.
3. Enable tools only when Qt6/VTK are available or after adding per-tool CMake switches.
```

## Tools

### DDomp

Command-line simulation runner.

```text
tools/DDomp/DDomp.cpp
```

Responsibilities:

- construct `DislocationDynamicsBase`
- read restart or initial `evl` configuration
- construct `DefectiveCrystal`
- run `Nsteps`

### microstructureGenerator

Input-to-configuration generator.

```text
tools/MicrostructureGenerator/microstructureGenerator.cpp
```

Responsibilities:

- construct `DislocationDynamicsBase`
- read `inputFiles/initialMicrostructure.txt`
- generate network/inclusion/crack configuration data
- write `evl/evl_0`

### pyMoDELib

pybind11 extension module.

```text
tools/pyMoDELib/pyMoDELib.cxx
```

Exposes selected C++ types for Python workflows:

```text
DislocationDynamicsBase
DefectiveCrystal
MicrostructureGenerator
Polycrystal
SimplicialMesh
GammaSurface
GlidePlaneNoiseBase
microstructure specification classes
selected dislocation mobility laws
loop/network accessors
```

### DDqt

Qt/VTK visualizer.

```text
tools/DDqt/
```

Requires Qt6 and VTK at CMake configure time.

## Python Layer

`python/modlibUtils.py` is a practical scripting layer for generating and modifying input files.  It provides:

```text
PolyCrystalFile
readEVLtxt
readAUXtxt
readFfile
getFarray
getStringInFile
getValueInFile
setInputVariable
setInputVector
setInputMatrix
angleAxis
```

`python/modelibPy11.py` and `python/defectFields.py` are pybind11 usage examples.

`python/MLglideSolver.py` is experimental.  It imports PyTorch, DGL, NumPy, and VTK and is used by the `PyGlideSolver` path when `glideSolverType=pybind11`.

## Extension Points

### Add a Glide Solver

1. Add a class deriving from `DislocationGlideSolverBase<DislocationNetworkType>`.
2. Implement `getNodeVelocities()`.
3. Add source/header files under `include/DislocationDynamics` and `src/DislocationDynamics`.
4. Register it in `DislocationGlideSolverFactory.cpp`.
5. Add a string selector in `DD.txt`, for example `glideSolverType=NewSolver`.
6. Validate returned vector size and node projection behavior.

### Add a Climb Solver

1. Add a class deriving from `DislocationClimbSolverBase<DislocationNetworkType>`.
2. Implement `computeClimbScalarVelocities()` and `getNodeVelocities()`.
3. Register it in `DislocationClimbSolverFactory.cpp`.
4. Decide whether it requires `ClusterDynamics`.
5. Confirm `getDt()` behavior through `DDtimeStepper`.
6. Confirm quadrature-point state needed by `DislocationQuadraturePoint::updateForcesAndVelocities(...)`.

### Add a Microstructure Type

1. Derive from `MicrostructureBase<dim>`.
2. Implement lifecycle methods:
   - `initializeConfiguration`
   - `solve`
   - `getDt`
   - `output`
   - `updateConfiguration`
3. Implement field contribution methods or return zeros.
4. Add conditional construction in `DefectiveCrystal`.
5. Extend `DDconfigIO` and `DDauxIO` if persistent or auxiliary output is needed.

### Add a Material Parameter

1. Add the key to the relevant file under `Library/Materials`.
2. Read it through `TextFileParser` in the owning parameter class.
3. Define unit conversion at the read site.
4. Decide default/fallback behavior when the feature is disabled.
5. Update tutorial generators that copy or override the material file.

### Add a Python Binding

1. Add the binding in `tools/pyMoDELib/pyMoDELib.cxx`.
2. Use explicit return-value policies for references into C++ containers.
3. Be careful with opaque STL containers and `std::shared_ptr` ownership.
4. Test from a case directory, not only from repository root, because many paths are case-relative.

## Validation Strategy

There is no integrated CTest/pytest suite at the moment.  Existing scripts under `tests/` are manual validation and research workflows.

Useful scripts:

```text
tests/dislocationMobility/test.py
tests/gammaSurface/test.py
tests/periodicFields/test.py
tests/analyticalSolidSolutionCorrelations/main.py
tests/mdSolidSolutionCorrelations/main.py
tests/mdStackingFaultCorrelations/main.py
```

Recommended developer validation sequence:

```text
1. Configure a minimal core build.
2. Build MoDELib.
3. If CLI tools are available, run a small tutorial case.
4. Verify generated evl and F outputs.
5. Run a focused Python validation script if pyMoDELib is involved.
6. For climb changes, inspect quadrature-point fields in ddAux output.
```

For climb and cluster-dynamics work, validate at least:

```text
- no-climb baseline
- climb enabled with useClusterDynamics=1
- glide-only step sequence
- climb-step transition after glide equilibrium
- bulk-only diagnostic path
- pipe-only diagnostic path, if temporarily exposed
- combined bulk + pipe path
```

## Active Engineering Risks

Build and packaging:

- Top-level CMake is not platform-neutral.
- Tool selection is too coarse.
- Qt6/VTK are configure-time blockers when `BUILD_TOOLS=ON`.
- pybind11 is required when Python is found and `USE_PYBIND11=ON`.
- No top-level install/export package is defined.

Runtime and data:

- Output files are append-oriented and can silently mix repeated runs.
- Several parsers assume required keys exist when a feature is enabled.
- Many simulation paths are sensitive to case-relative paths.
- `mSize` and `iSize` are compile-time constants but material files can look runtime-configurable.

Code organization:

- `src/Lattices_NEW` has a standalone CMake target but is not integrated into the main `src/CMakeLists.txt`.
- `tools/DDsegments` and `tools/DDconverter` are outside the top-level tool build path.
- Some Doxygen pages are stubs.
- `manual_beta/` contains useful theory but is not linked from generated documentation.

Licensing:

- Most source headers mention GPL v2.
- There is no top-level `LICENSE` file.
- `ClusterDynamicsParameters` keeps inherited GreatWhite restrictive header text.  Clarify licensing before external redistribution.

## Current Branch Notes

Current branch focus, based on code structure and latest commit metadata:

```text
pipe diffusion
full solver for bulk diffusion
cluster-dynamics-assisted climb
```

Primary files for this work:

```text
include/DislocationDynamics/GalerkinClimbSolver.h
src/DislocationDynamics/GalerkinClimbSolver.cpp
include/DislocationDynamicsBase/ClusterDynamicsParameters.h
src/DislocationDynamicsBase/ClusterDynamicsParameters.cpp
src/DislocationDynamics/DislocationNetwork.cpp
src/DislocationDynamics/DislocationQuadraturePoint.cpp
```

Review hotspots:

```text
GalerkinClimbSolver::computeClimbScalarVelocitiesBulk
GalerkinClimbSolver::getNodeVelocitiesBulk
GalerkinClimbSolver::solveGlobalConcentrationCoefficient
GalerkinClimbSolver::calculateSelfClimbVelocity
GalerkinClimbSolver::getNodeVelocitiesPipe
DislocationQuadraturePoint::updateForcesAndVelocities
DislocationQuadraturePoint::setselfClimbV
DislocationNetwork::isClimbStep
DislocationNetwork::solve
```

## Documentation Sources

Developer-facing source of truth is currently split across:

```text
README.md                         This engineering map
manual_beta/MoDELib_manual.tex    Theory and method notes
doxygen/dox/mainPage.dox          Legacy Doxygen entry point
Library/*                         Input schema examples
tutorials/*                       Case-construction examples
tests/*                           Validation scripts
```

When implementation and docs disagree, prefer the implementation and input templates, then update this README.

# MoDELib2 开发者 README

[English](README.md) | [中文](README.zh-CN.md)

MoDELib2 是一个 C++20 材料缺陷演化仿真研究代码库。本 fork 在 MoDELib 的离散位错动力学栈上，扩展了簇动力学辅助攀移、体扩散攀移和管扩散攀移逻辑。

本文档面向需要修改、调试或扩展代码的开发者，重点说明架构、模块契约、构建约束、数据流和当前活跃的工程风险。

## 高层系统

仓库构建一个核心目标 `MoDELib`，并围绕它提供若干可选工具。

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

主要运行时组合关系如下：

```text
DislocationDynamicsBase<3>
    持有全局仿真数据：
    - DefectiveCrystalParameters
    - SimplicialMesh
    - Polycrystal
    - optional FiniteElement
    - GlidePlaneFactory
    - PeriodicGlidePlaneFactory

DefectiveCrystal<3>
    继承自 MicrostructureContainer<3>
    按开关条件创建：
    - InclusionMicrostructure<3>
    - ElasticDeformation<3>
    - ClusterDynamics<3>
    - DislocationNetwork<3>
```

模块启用由 `inputFiles/DD.txt` 控制，主要开关包括：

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

## 仓库地图

```text
include/                         公共头文件和模板接口
src/                             编译进 MoDELib 的实现单元
Library/                         仿真模板、材料、网格、噪声数据
tools/                           可执行工具和 Python 扩展目标
python/                          Python 辅助脚本、pybind11 示例、实验性 ML 求解器
tests/                           手动验证和研究脚本
tutorials/                       案例生成脚本
tutorialsInProgress/             草稿状态的案例生成脚本
doxygen/                         Doxygen 配置和稀疏参考页
manual_beta/                     LaTeX/PDF 理论和方法笔记
```

关键实现文件：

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

## 运行时调用链

命令行运行器 `tools/DDomp/DDomp.cpp` 是最短的生产路径：

```text
main(folder)
    DislocationDynamicsBase<3> ddBase(folder)
    DDconfigIO<3> configIO(ddBase.simulationParameters.traitsIO.evlFolder)
    configIO.read(ddBase.simulationParameters.runID)
    DefectiveCrystal<3> DC(ddBase)
    DC.initializeConfiguration(configIO)
    DC.runSteps()
```

`DefectiveCrystal::runSingleStep()` 驱动单个仿真步：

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

`MicrostructureContainer` 是一个求和层。它把生命周期调用转发给每个激活的 microstructure，并累加场贡献：

```text
averagePlasticDistortion()
averagePlasticDistortionRate()
displacement(x)
stress(x)
averageStress()
inelasticDisplacementRate(x)
mobileConcentration(x)
```

因此，新物理模块必须遵守 `MicrostructureBase<dim>` 契约；对不归自己负责的物理量，应返回零贡献。

## 位错网络流程

`DislocationNetwork<3>` 持有 loop/network 拓扑和速度求解逻辑。关键生命周期方法如下：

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

步类型选择逻辑：

```text
if glideSolver exists:
    climb step when:
        climbSolver exists
        glideStepsSinceLastClimb > 0
        averagePlasticDistortionRate().norm() < climbSolver->glideEquilibriumRate
else:
    climb step when climbSolver exists
```

时间步长委托给 `DDtimeStepper`，滑移和攀移使用不同的参考速度尺度。

## Glide Solver 契约

Glide solver 继承自：

```cpp
DislocationGlideSolverBase<DislocationNetworkType>
```

工厂入口：

```text
DislocationGlideSolverFactory::getGlideSolver(DN, solverType)
```

当前支持的 `glideSolverType`：

```text
Galerkin
pybind11 / Pybind11
```

必须实现：

```cpp
Eigen::VectorXd getNodeVelocities() const override;
```

返回向量大小必须为：

```text
NetworkNodeType::NdofXnode * DN.networkNodes().size()
```

`DislocationNetwork::solve()` 会通过 `DislocationNode::set_V(...)` 将该向量写入网络节点。随后节点速度会根据滑移面、边界、节点约束、滑移/攀移模式以及可选 velocity filter 被投影。

## Climb Solver 契约

Climb solver 继承自：

```cpp
DislocationClimbSolverBase<DislocationNetworkType>
```

工厂入口：

```text
DislocationClimbSolverFactory::getClimbSolver(DN, solverType)
```

当前支持的 `climbSolverType`：

```text
Galerkin
```

Climb solver 需要激活的 `ClusterDynamics<dim>` 模块。如果 `useClusterDynamics=0`，climb solver 构造会被禁用。

必须实现：

```cpp
void computeClimbScalarVelocities() override;
Eigen::VectorXd getNodeVelocities() const override;
```

当前 `GalerkinClimbSolver` 分离了两条物理路径：

```text
computeClimbScalarVelocities()
    computeClimbScalarVelocitiesBulk()

getNodeVelocities()
    getNodeVelocitiesBulk()
    getNodeVelocitiesPipe()
    return bulk + pipe
```

Bulk climb 使用以下两者的差值：

```text
qPoint.cDD  # dislocation-equilibrium mobile concentration
qPoint.cCD  # cluster-dynamics/background mobile concentration
```

Pipe climb 沿位错线段拟合三次 Hermite 浓度场，求解带约束的全局浓度系统，并把拟合得到的 self-climb velocity 写入 quadrature point。

## Cluster Dynamics 契约

`ClusterDynamics<dim>` 贡献 mobile species concentration 和 inelastic displacement-rate 场。它可以走 FEM 路径，也可以走 uniform-controller 路径。

核心文件：

```text
include/ClusterDynamics/ClusterDynamics.h
include/ClusterDynamics/ClusterDynamicsFEM.h
include/DislocationDynamicsBase/ClusterDynamicsParameters.h
src/ClusterDynamics/ClusterDynamics.cpp
src/ClusterDynamics/ClusterDynamicsFEM.cpp
src/DislocationDynamicsBase/ClusterDynamicsParameters.cpp
```

`ClusterDynamicsParameters<dim>` 是一个编译期形状契约：

```cpp
static constexpr int mSize = 1;
static constexpr int iSize = 0;
```

这一点很重要，因为 `Zr_CD2.txt`、`Zr_CD4.txt` 等材料文件包含多个 mobile species。它们不是纯运行时输入；相关固定大小矩阵需要在编译期与 `mSize` 匹配。

当 cluster dynamics 激活时，pipe diffusion 参数从材料文件读取：

```text
Ufc_eV
Umc_eV
D0c_SI
```

如果选定材料在 `useClusterDynamics=1` 时缺少这些键，解析会失败。

## IO 和数据契约

`DDtraitsIO` 解析仿真目录结构：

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

重要文件：

```text
inputFiles/DD.txt                 仿真开关和求解器参数
inputFiles/polycrystal.txt        材料文件、网格文件、晶体取向、缩放
inputFiles/initialMicrostructure.txt
inputFiles/ElasticDeformation.txt
evl/evl_<runID>.txt or .bin       配置状态
evl/ddAux_<runID>.txt or .bin     辅助 quadrature/output 数据
F/F_0.txt                         标量时间历史
F/F_labels.txt                    F_0.txt 的列标签
```

`DDconfigIO` 持久化配置数据：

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

`DDauxIO` 持有 transient/diagnostic 输出，例如 quadrature-point 数据。

`F/F_0.txt` 是 append-oriented。`DefectiveCrystal` 使用 `std::ios_base::app` 打开它，因此失败后重跑或重复运行可能会把新数据追加到旧数据后面，除非先清理 case 目录。

## 构建系统

顶层 CMake 目标：

```text
project(MoDELib VERSION 2.0.0 LANGUAGES C CXX)
add_library(MoDELib ...)
```

选项：

```cmake
option(USE_PYBIND11 "enables pybind11" ON)
option(BUILD_TOOLS "builds tools" ON)
```

核心依赖：

```text
Eigen3 REQUIRED
```

可选依赖：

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

当前 CMake 行为需要注意：

- 编译参数以 GCC/Clang 风格全局设置。
- `CMAKE_BUILD_TYPE` 被强制为 `Release`。
- 追加了一个本地 macOS Qt CMake 路径。
- 当 `USE_PYBIND11=ON` 且找到 Python 时，会执行 `find_package(pybind11 CONFIG REQUIRED)`。
- `BUILD_TOOLS=ON` 会无条件加入 `tools/DDqt`，因此配置阶段需要 Qt6 和 VTK。
- 目前没有“构建 DDomp 和 microstructureGenerator 但跳过 DDqt”的 CMake 选项。

最小核心构建：

```powershell
cmake -S . -B build -DUSE_PYBIND11=OFF -DBUILD_TOOLS=OFF
cmake --build build --config Release
```

完整构建需要所有可选工具依赖：

```powershell
cmake -S . -B build -DUSE_PYBIND11=ON -DBUILD_TOOLS=ON
cmake --build build --config Release
```

开发建议：

```text
修改物理模型前：
1. 先让 core-library-only 构建通过。
2. 只有触碰 Python-facing API 时再启用 pybind11。
3. 只有 Qt6/VTK 可用，或已加入 per-tool CMake 开关后，再启用 tools。
```

## 工具

### DDomp

命令行仿真运行器。

```text
tools/DDomp/DDomp.cpp
```

职责：

- 构造 `DislocationDynamicsBase`
- 读取 restart 或初始 `evl` 配置
- 构造 `DefectiveCrystal`
- 运行 `Nsteps`

### microstructureGenerator

输入到配置的生成器。

```text
tools/MicrostructureGenerator/microstructureGenerator.cpp
```

职责：

- 构造 `DislocationDynamicsBase`
- 读取 `inputFiles/initialMicrostructure.txt`
- 生成 network/inclusion/crack 配置数据
- 写出 `evl/evl_0`

### pyMoDELib

pybind11 扩展模块。

```text
tools/pyMoDELib/pyMoDELib.cxx
```

暴露部分 C++ 类型给 Python 工作流：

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

Qt/VTK 可视化工具。

```text
tools/DDqt/
```

CMake 配置阶段需要 Qt6 和 VTK。

## Python 层

`python/modlibUtils.py` 是实际常用的输入文件生成和修改脚本层，提供：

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

`python/modelibPy11.py` 和 `python/defectFields.py` 是 pybind11 使用示例。

`python/MLglideSolver.py` 是实验性模块。它导入 PyTorch、DGL、NumPy 和 VTK，并在 `glideSolverType=pybind11` 的 `PyGlideSolver` 路径中使用。

## 扩展点

### 添加 Glide Solver

1. 添加继承自 `DislocationGlideSolverBase<DislocationNetworkType>` 的类。
2. 实现 `getNodeVelocities()`。
3. 在 `include/DislocationDynamics` 和 `src/DislocationDynamics` 下添加头文件/源文件。
4. 在 `DislocationGlideSolverFactory.cpp` 注册。
5. 在 `DD.txt` 中添加字符串选择，例如 `glideSolverType=NewSolver`。
6. 验证返回向量大小和节点投影行为。

### 添加 Climb Solver

1. 添加继承自 `DislocationClimbSolverBase<DislocationNetworkType>` 的类。
2. 实现 `computeClimbScalarVelocities()` 和 `getNodeVelocities()`。
3. 在 `DislocationClimbSolverFactory.cpp` 注册。
4. 明确它是否依赖 `ClusterDynamics`。
5. 通过 `DDtimeStepper` 确认 `getDt()` 行为。
6. 确认 `DislocationQuadraturePoint::updateForcesAndVelocities(...)` 需要的 quadrature-point 状态。

### 添加 Microstructure 类型

1. 继承 `MicrostructureBase<dim>`。
2. 实现生命周期方法：
   - `initializeConfiguration`
   - `solve`
   - `getDt`
   - `output`
   - `updateConfiguration`
3. 实现场贡献方法，或返回零贡献。
4. 在 `DefectiveCrystal` 中添加条件构造。
5. 如果需要持久化或辅助输出，扩展 `DDconfigIO` 和 `DDauxIO`。

### 添加材料参数

1. 在 `Library/Materials` 对应文件中加入 key。
2. 在拥有该参数的 parameter class 中通过 `TextFileParser` 读取。
3. 在读取位置定义单位转换。
4. 决定 feature 关闭时的默认值或 fallback 行为。
5. 更新会复制或覆盖材料文件的 tutorial generator。

### 添加 Python Binding

1. 在 `tools/pyMoDELib/pyMoDELib.cxx` 中添加 binding。
2. 对指向 C++ 容器内部对象的引用显式设置 return-value policy。
3. 注意 opaque STL containers 和 `std::shared_ptr` 所有权。
4. 从 case 目录测试，而不仅是仓库根目录，因为大量路径是 case-relative。

## 验证策略

当前没有集成的 CTest/pytest 测试套件。`tests/` 下的脚本是手动验证和研究工作流。

有用脚本：

```text
tests/dislocationMobility/test.py
tests/gammaSurface/test.py
tests/periodicFields/test.py
tests/analyticalSolidSolutionCorrelations/main.py
tests/mdSolidSolutionCorrelations/main.py
tests/mdStackingFaultCorrelations/main.py
```

推荐开发验证顺序：

```text
1. 配置最小核心构建。
2. 构建 MoDELib。
3. 如果 CLI tools 可用，运行一个小型 tutorial case。
4. 检查生成的 evl 和 F 输出。
5. 如果涉及 pyMoDELib，运行聚焦的 Python 验证脚本。
6. 对 climb 相关修改，检查 ddAux 输出中的 quadrature-point 字段。
```

对于 climb 和 cluster-dynamics 工作，至少验证：

```text
- no-climb baseline
- climb enabled with useClusterDynamics=1
- glide-only step sequence
- climb-step transition after glide equilibrium
- bulk-only diagnostic path
- pipe-only diagnostic path, if temporarily exposed
- combined bulk + pipe path
```

## 活跃工程风险

构建和打包：

- 顶层 CMake 还不是平台中立的。
- tool selection 粒度过粗。
- `BUILD_TOOLS=ON` 时 Qt6/VTK 会成为 configure-time blocker。
- 当找到 Python 且 `USE_PYBIND11=ON` 时，pybind11 是必需项。
- 没有顶层 install/export package。

运行时和数据：

- 输出文件是 append-oriented，重复运行可能静默混合数据。
- 多个 parser 在 feature 启用时假定 required key 存在。
- 很多仿真路径对 case-relative path 敏感。
- `mSize` 和 `iSize` 是编译期常量，但材料文件看起来像运行时可配置。

代码组织：

- `src/Lattices_NEW` 有独立 CMake target，但未集成进主 `src/CMakeLists.txt`。
- `tools/DDsegments` 和 `tools/DDconverter` 不在顶层工具构建路径中。
- 部分 Doxygen 页面仍是 stub。
- `manual_beta/` 包含有用理论内容，但尚未链接进生成文档。

许可：

- 大多数源码头注释提到 GPL v2。
- 仓库没有顶层 `LICENSE` 文件。
- `ClusterDynamicsParameters` 保留了继承自 GreatWhite 的限制性头注释。外部分发前需要澄清许可。

## 当前分支说明

根据代码结构和最新提交信息，当前分支重点是：

```text
pipe diffusion
full solver for bulk diffusion
cluster-dynamics-assisted climb
```

主要相关文件：

```text
include/DislocationDynamics/GalerkinClimbSolver.h
src/DislocationDynamics/GalerkinClimbSolver.cpp
include/DislocationDynamicsBase/ClusterDynamicsParameters.h
src/DislocationDynamicsBase/ClusterDynamicsParameters.cpp
src/DislocationDynamics/DislocationNetwork.cpp
src/DislocationDynamics/DislocationQuadraturePoint.cpp
```

Review hotspot：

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

## 文档来源

当前开发者事实来源分散在：

```text
README.md                         英文工程地图
README.zh-CN.md                   中文工程地图
manual_beta/MoDELib_manual.tex    理论和方法笔记
doxygen/dox/mainPage.dox          旧 Doxygen 入口
Library/*                         输入 schema 示例
tutorials/*                       case 构造示例
tests/*                           验证脚本
```

当实现和文档不一致时，优先相信实现和输入模板，然后更新本 README。

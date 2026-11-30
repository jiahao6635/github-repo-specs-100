# krzysg/FaspHeuristic — Reimplementation Specification

- **Rank**: 81
- **Repository**: `krzysg/FaspHeuristic`
- **URL**: https://github.com/krzysg/FaspHeuristic
- **Commit / Snapshot**: `1929c40e3fbc49e68b04acfc5522539a18758031` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`FaspHeuristic` implements the **TIGHT-CUT** heuristic for solving the **Feedback Arc Set Problem (FASP)** on directed unweighted and edge-weighted graphs: finding a minimum-cardinality or minimum-weight subset of directed edges (feedback arcs) whose removal transforms the input graph into a directed acyclic graph (DAG). The library realizes the algorithm described by Michael Hecht, Krzysztof Gonciarz, and Szabolcs Horvát in *Tight Localizations of Feedback Sets* (https://arxiv.org/abs/2001.01440).

**In scope:**
- A header-only C++17 library (`FaspTightCut::FaspTightCut`) providing directed graph containers, edge and vertex property maps, reusable low-level traversal buffers (`DynamicBitset`, `Stack`), an embedded highest-label preflow-push minimum s-t cut solver (`HIPR`), the `isoCut` and `tightCut` heuristics, the greedy `GR` baseline, synthetic known-FASP graph generators, and flat-file graph IO.
- Two standalone command-line solvers (`tightCut` and `tightCutWeighted`) reading graphs from `stdin` and emitting feedback arcs to `stdout`.
- A GoogleTest unit test suite and an optional C++17 plus MATLAB benchmark harness with HDF5 output persistence.

**Explicit non-goals:**
- Parallel multi-edges (graphs are simple directed graphs; duplicate edges are disallowed).
- Network services, HTTP or RPC endpoints, databases, or distributed execution.
- Embedded exact integer linear programming (ILP) solvers (ILP benchmarks compare against precomputed reference files on disk).

## 2. Tech Stack, Runtime, and Dependencies

The production library, CLI tools, unit tests, and benchmark binary are written in **C++17** (`cxx_std_17`) configured via **CMake 3.10+** (`LANGUAGES C CXX`, MIT license in `LICENSE`). Although automated repository byte counts report Perl due to large `.al` circuit adjacency-list datasets (such as `benchmark/benchmarks/benchCircuits/ibm/ibm01.al`), no Perl runtime is required; offline benchmark visualization scripts use MATLAB.

| Component | Technology or Dependency | Scope | Provenance |
| :--- | :--- | :--- | :--- |
| Build system | CMake >= 3.10, `GNUInstallDirs`, `CMakePackageConfigHelpers` | All targets | `CMakeLists.txt`, `cmake/FaspTightCutConfig.cmake.in` |
| Core language & stdlib | C++17 (`<future>`, `<random>`, `<unordered_map>`, `<unordered_set>`, `<bitset>`, `<memory>`) | Core library & tools | `CMakeLists.txt`, `include/FaspTightCut/graphFasp.h` |
| Threading | POSIX Threads (`Threads::Threads`, `THREADS_PREFER_PTHREAD_FLAG ON`) | Tools & tests | `tools/CMakeLists.txt`, `test/CMakeLists.txt` |
| POSIX directory API | `<dirent.h>` (`opendir`, `readdir`, `closedir`) | Directory scanning | `include/FaspTightCut/graphIO.h` |
| Max-flow solver | Embedded Goldberg–Cherkassky HI_PR (`Graph::HIPR`) | Core library | `include/FaspTightCut/hipr/hi_pr.h`, `include/FaspTightCut/hipr/COPYRIGHT` |
| Unit testing | GoogleTest & GoogleMock (`cxx_std_11`, configured at build time) | Tests (`OFF` by default) | `test/CMakeLists.txt`, `test/cmake/GoogleTestCMakeLists.txt.in` |
| Benchmark persistence | HDF5 C library (`find_package(HDF5 REQUIRED)`, `<hdf5.h>`) | Benchmarks (`OFF` by default) | `benchmark/CMakeLists.txt`, `benchmark/hdf5/dataHdf5.h` |
| Benchmark CLI & logging | Vendored TCLAP & Easylogging++ | Benchmarks only | `benchmark/tclap/CmdLine.h`, `benchmark/tools/easylogging++.cc` |
| Plotting & analysis | MATLAB scripts | Offline benchmark analysis | `benchmark/benchmarks/matlabHelpers/loadHDF5.m` |

## 3. Architecture, Directory Layout, and Module Structure

The codebase follows a strictly layered header-only architecture: zero-dependency primitive containers underpin the directed graph ADT and external property maps, which feed the embedded `HIPR` flow solver and the cache-aligned `GraphSpeedUtils` heuristic engine. Executables in the tools, test, and benchmark subsystems consume the `FaspTightCut::FaspTightCut` CMake `INTERFACE` target without compiling any core library object files.

| Path | Layer | Primary Symbols & Responsibility |
| :--- | :--- | :--- |
| `include/FaspTightCut/tools/dynamicBitset.h` | Primitive container | `DynamicBitset`: runtime-sized contiguous bit array with O(1) `set`, `clear`, `test`, `clearAll`. |
| `include/FaspTightCut/tools/stack.h` | Primitive container | `Stack`: fixed-capacity array-backed LIFO stack with O(1) `push`, `pop`, `clear`. |
| `include/FaspTightCut/graph.h` | Core graph ADT | `Graph::GraphBase`, `Edge`, `NeighborVertices`, `Graph::Graph`: bidirectional adjacency-list digraph. |
| `include/FaspTightCut/graphExt.h` | Graph properties | `Graph::Ext::EdgeHasher`, `EdgeProperties`, `VertexProperties`, `getEdgeProperties`, `getVertexProperties`. |
| `include/FaspTightCut/hipr/hi_pr.h` | Flow engine | `Graph::HIPR`: embedded preflow-push max-flow and min-cut solver (`parse`, `stageOne`, `stageTwo`, `runHipr`). |
| `include/FaspTightCut/graphFasp.h` | FASP solver | `Graph::Fasp::GraphSpeedUtils`, `isoCut`, `tightCut`: Tarjan SCC, DFS, isolated-cycle localization, TIGHT-CUT. |
| `include/FaspTightCut/graphFaspTools.h` | Baselines & generators | `Graph::FaspTools::GR`, `generateGraphWithKnownFasp`, `generateGraphWithKnownFaspAndSameWeights`. |
| `include/FaspTightCut/graphIO.h` | Persistence | `Graph::IO`: `graphFromFile`, `graphToFile`, `graphWithWeightsFromFile`, `graphWithWeightsToFile`, `getFilesInDir`, `solutionFromFile`, `timingFromFile`. |
| `tools/tightCut.cpp` | CLI executable | `main`: unweighted `stdin` graph parser invoking `Graph::Fasp::tightCut`. |
| `tools/tightCutWeighted.cpp` | CLI executable | `main`: weighted (`double`) `stdin` graph parser invoking weighted `Graph::Fasp::tightCut`. |
| `benchmark/main.cpp` | Benchmark CLI | `configureLogger`, `reqArgHdl`, `main`: TCLAP CLI dispatching 6 benchmark suites. |
| `benchmark/hdf5/dataHdf5.h` | Benchmark IO | `Hdf5Type` specializations and `writeString` fixed-width HDF5 dataset writer. |
| `benchmark/tools/easylogging++.h`, `benchmark/tools/easylogging++.cc` | Benchmark logging | Vendored Easylogging++ runtime (`el::Configuration`, `el::LevelHelper`, `el::ConfigurationTypeHelper`). |
| `benchmark/tools/prettyprint.h`, `benchmark/tools/timer.h`, `benchmark/tools/tools.h` | Benchmark utilities | Container stream formatting, timing wrappers, and shared benchmark helpers. |
| `benchmark/benchmarks/benchILPvsHEURISTIC/benchILPvsHEURISTIC.h` | Benchmark suite | Compares heuristic cuts against precomputed ILP solutions (`benchmark/benchmarks/benchILPvsHEURISTIC/benchmark.m`). |
| `benchmark/benchmarks/benchIsoCut/benchIsoCut.h` | Benchmark suite | Evaluates isolated-cut effectiveness across varying FASP sizes (`benchmark/benchmarks/benchIsoCut/benchIsoCut.m`). |
| `benchmark/benchmarks/benchGraphsFromPaper/benchGraphsFromPaper.h` | Benchmark suite | Runs published benchmark graphs (`benchmark/benchmarks/benchGraphsFromPaper/results.txt`). |
| `benchmark/benchmarks/benchHeuristics/benchHeuristics.h` | Benchmark suite | Sweeps FASP size, vertex count, density, and weights (`benchmark/benchmarks/benchHeuristics/benchHeuristics.m`). |
| `test/TestGraph.cpp`, `test/TestDynamicBitset.cpp`, `test/TestGraphIO.cpp`, `test/TestStack.cpp`, `test/TestGraphFasp.cpp` | Unit tests | GoogleTest suites for containers, graph operations, file IO, and FASP algorithms. |
| `CMakeLists.txt`, `tools/CMakeLists.txt`, `test/CMakeLists.txt`, `benchmark/CMakeLists.txt`, `cmake/FaspTightCutConfig.cmake.in` | Build & packaging | CMake targets, compile flags, install exports, and CTest registration. |

Additional repository assets include benchmark plotting scripts (`benchmark/benchmarks/benchResultsDistribution/benchResultsDistribution.m`, `benchmark/benchmarks/benchScalability/benchScalability.m`, `benchmark/benchmarks/benchTiming/benchTiming.m`, `benchmark/benchmarks/benchTiming/benchTimingConstFaspVarVE.m`, `benchmark/benchmarks/benchWeights/benchWeights.m`, `benchmark/benchmarks/benchXL/xl.m`), dataset notes (`benchmark/benchmarks/benchmarkInfo.md`, `benchmark/benchmarks/FASP-benchmarks/data/README.md`), the original HIPR archive (`include/FaspTightCut/hipr/originalHIPR.tgz`), repository configuration (`.gitignore`, `.gitmodules`, `README.md`), and `projectId.sh` (`PROJECTID=5716`).

## 4. Entry Points and Execution Flow

The repository exposes four operational entry points plus five CTest unit test binaries:

1. **Header-Only Library Entry (`include/FaspTightCut/graph.h`, `include/FaspTightCut/graphFasp.h`)**: Downstream C++17 projects link `FaspTightCut::FaspTightCut`, construct `Graph::Graph<VERTEX_TYPE>`, optionally initialize edge weights via `Graph::Ext::getEdgeProperties`, and invoke `Graph::Fasp::tightCut`.
2. **Unweighted CLI (`tools/tightCut.cpp` -> `main`)**:
   - Reads `std::cin` line by line (tracking 1-based `lineCnt`).
   - Splits each line on ASCII whitespace using `std::istringstream` and `std::istream_iterator<std::string>`.
   - For non-empty lines, parses `src = std::stoi(tokens[0])`, calls `graph.addVertexSafe(src)`, and for each subsequent token parses `dst`, calls `graph.addVertexSafe(dst)`, and inserts edge `(src, dst)`.
   - Invokes unweighted `Graph::Fasp::tightCut` and prints header statistics plus removed feedback arcs (`src dst`) to `std::cout`.
3. **Weighted CLI (`tools/tightCutWeighted.cpp` -> `main`)**:
   - Uses `VERTEX_TYPE = int` and `EDGE_PROP_TYPE = double`.
   - Reads `std::cin` line by line, accepting lines with exactly `1` token (isolated vertex) or `3` tokens (`src`, `dst`, `weight`), populating `graph` and `weights` (`Graph::Ext::EdgeProperties<int, double>`).
   - Invokes weighted `Graph::Fasp::tightCut` and prints vertex count, edge count, FASP edge count, total cut capacity, and each removed arc to `std::cout`.
4. **Benchmark Executable (`benchmark/main.cpp` -> `main`)**:
   - Calls `configureLogger()` to initialize Easylogging++ output format and color flags.
   - Configures 18 optional TCLAP flags plus 1 required constrained positional argument (`benchmarkName`), calls `cmd.parse(argc, argv)`.
   - Dispatches to one of 6 benchmark routines, validating benchmark-specific mandatory flags via `reqArgHdl` before execution; benchmark routines generate or load graphs via `Graph::IO` or `Graph::FaspTools`, run heuristics under timers (`benchmark/tools/timer.h`), and serialize numeric and string results to HDF5 via `benchmark/hdf5/dataHdf5.h`.
5. **Unit Test Executables (`test/CMakeLists.txt`)**: Five standalone `gtest_main` binaries (`testGraph`, `testDynamicBitset`, `testGraphIO`, `testStack`, `testGraphFasp`) registered with CTest.

## 5. Core Data Models, Schemas, and State

### Graph and Property Containers

`Graph::Graph<VERTEX_TYPE>` (`include/FaspTightCut/graph.h`) stores a simple directed graph as an associative mapping from `Vertex` (`VERTEX_TYPE`) to `NeighborVertices`, keeping mirrored outgoing (`to`) and incoming (`from`) adjacency vectors so both out-neighbors and in-neighbors are retrieved in O(1) without scanning all edges. `Graph::Ext` (`include/FaspTightCut/graphExt.h`) stores edge weights externally in hash maps keyed by `Edge` via `EdgeHasher`.

```cpp
namespace Graph {
template <typename VERTEX_TYPE>
class GraphBase {
public:
    using Vertex = VERTEX_TYPE;
    using Vertices = std::vector<Vertex>;
    class Edge {
    public:
        Vertex src = -1, dst = -1;
        Edge() : src(-1), dst(-1) {}
        Edge(Vertex aSrc, Vertex aDst) : src(aSrc), dst(aDst) {}
        bool operator==(const Edge &r) const;
        bool operator!=(const Edge &r) const;
        bool operator<(const Edge &r) const;
    };
    using Edges = std::vector<Edge>;
    struct NeighborVertices { Vertices to; Vertices from; };
};
}
```

**Core state invariants:**
- **Symmetry of `to` and `from`**: `dst` appears in `graph[src].to` if and only if `src` appears in `graph[dst].from`. Every `addEdge`, `removeEdge`, and `removeVertex` maintains this invariant.
- **No duplicate edges**: `addEdge` asserts that both endpoints exist in `graph` and neither `to` nor `from` already contains the edge.
- **Edge hashing (`EdgeHasher::operator()`)**: Computes `s = std::hash<Vertex>{}(key.src)` and `d = std::hash<Vertex>{}(key.dst)` and returns `(17 * 31 + s) * 31 + d`.
- **Property map completeness**: `getEdgeProperties(graph, initValue)` populates an entry for every directed edge present in `graph`; `getVertexProperties(graph, initValue)` populates an entry for every vertex.

### Reusable Scratch Buffers and Cache-Aligned State

- **`DynamicBitset<ELEMENT_TYPE, IDX>`** (`include/FaspTightCut/tools/dynamicBitset.h`): Stores `iSize` logical bits across `iNumOfElements = (iSize + BitsPerElement - 1) / BitsPerElement` heap-allocated `ELEMENT_TYPE` words (`iData`). `get(aBitNum)` returns `std::pair{std::ref(iData[idx]), Bit << off}` with `idx = aBitNum / BitsPerElement` and `off = aBitNum % BitsPerElement`. `clearAll()` zeroes memory with `memset`. Copy constructor deep-copies with `memcpy`.
- **`Stack<ELEMENT_TYPE, IDX>`** (`include/FaspTightCut/tools/stack.h`): Fixed capacity `iSize` backed by heap array `iData` and top index `iIdx` (initialized to `-1`). `empty()` is `iIdx < 0`; `size()` is `iIdx + 1`; `clear()` resets `iIdx = -1` in O(1).
- **`alignas(64) GraphSpeedUtils<VERTEX_TYPE>`** (`include/FaspTightCut/graphFasp.h`): 64-byte cache-line aligned scratch workspace preventing false sharing across concurrent `<future>` workers. Constructed with `aN` (vertex index bound): holds `DynamicBitset iVisited(aN)`, `Stack stack(aN)`, `std::vector parents(aN, 0)`, `std::vector lowLinks(aN, -1)`, and `std::vector index(aN, -1)`.

### Embedded Flow Network and HDF5 Schemas

- **`Graph::HIPR`** (`include/FaspTightCut/hipr/hi_pr.h`): Represents flow instances in flat C arrays of `nodeSt` (excess of type `excessType`, distance label `d`, bucket pointer `bNext`, current arc), `arcSt` (residual capacity of type `cType` which is `unsigned long`, head pointer, reverse arc pointer), and distance `bucket` lists. `excessType` is `unsigned long` or `unsigned long long int` depending on `EXCESS_TYPE_LONG`. `parse` builds a contiguous vertex mapping `mapVertices` translating arbitrary `VERTEX_TYPE` IDs to dense node pointers.
- **HDF5 Dataset Mapping (`benchmark/hdf5/dataHdf5.h`)**: Template struct `Hdf5Type<T>::type()` maps native C++ integer types (`int8_t`, `uint8_t`, `int16_t`, `uint16_t`, `int`, `unsigned int`, and numeric scalars) to HDF5 `hid_t` native datatypes. String vectors written via `writeString` use `H5Tcopy(H5T_C_S1)` sized to fixed `MaxStrLen = 256` bytes per element with 1D dataspace `{s.size()}`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP routes, gRPC services, or network protocols exist in this repository. External interfaces consist of the C++17 library API, two stdin and stdout CLI tools, file formats, and the benchmark CLI.

### Public C++17 Library API

| Namespace & File | Signature | Behavior & Return Contract |
| :--- | :--- | :--- |
| `Graph::Graph` (`include/FaspTightCut/graph.h`) | `addVertex`, `addVertexSafe`, `removeVertex`, `hasVertex`, `addEdge`, `addEdges`, `hasEdge`, `removeEdge`, `removeEdges`, `getOutVertices`, `getInVertices`, `getVertices`, `getEdges`, `getNumOfVertices`, `getNumOfEdges`, `toString` | Full digraph mutation and query API; `toString` formats `<v>->{<d1>,<d2>}  `. |
| `Graph::Ext` (`include/FaspTightCut/graphExt.h`) | `getEdgeProperties(graph, aInitValue)` and `getVertexProperties(graph, aInitValue)` | Initializes edge and vertex associative maps for `graph`. |
| `Graph::Fasp` (`include/FaspTightCut/graphFasp.h`) | `tightCut<Bool1, Bool2, VERTEX_TYPE, EDGE_PROP_TYPE>(aGraph, aWeights)` and `tightCut(aGraph)` | Returns 5-tuple `[capacity, removedEdges, saEdgesCnt, saRndEdgesCnt, redRndEdgesCnt]`. |
| `Graph::Fasp` (`include/FaspTightCut/graphFasp.h`) | `isoCut(aGraph, aWeights, aUtils, aUseRelaxedApproach = false)` and unweighted overload | Executes isolated-cycle localization on mutable `aGraph` using `aUtils`. |
| `Graph::FaspTools` (`include/FaspTightCut/graphFaspTools.h`) | `GR(aGraph, aWeights)` | Runs Eades–Lin–Smyth greedy FASP heuristic (requires signed `EDGE_PROP_TYPE`). |
| `Graph::FaspTools` (`include/FaspTightCut/graphFaspTools.h`) | `generateGraphWithKnownFasp(...)`, `generateGraphWithKnownFaspAndSameWeights(...)` | Generates synthetic directed graphs and weight maps with known FASP capacity. |
| `Graph::IO` (`include/FaspTightCut/graphIO.h`) | `graphFromFile`, `graphToFile`, `graphWithWeightsFromFile`, `graphWithWeightsToFile`, `solutionFromFile`, `timingFromFile`, `getFilesInDir` | Reads and writes flat-text graph files, scalar benchmark metadata, and POSIX directory listings. |

### CLI Tools (`tightCut` and `tightCutWeighted`)

Both binaries take no command-line flags, read from `stdin`, and write to `stdout`. Vertices are non-negative integers (arbitrary values allowed, not required to be contiguous).

| Tool | Input Line Grammar (`stdin`) | Output Format (`stdout`) |
| :--- | :--- | :--- |
| `tightCut` (`tools/tightCut.cpp`) | `<src> [<dst1> <dst2> ...]` (adjacency list; single token adds isolated vertex) | `# Input graph: #vertices=<V> #edges=<E>`<br>`# FASP size (#edges to cut): <K>`<br>`# Feedback arcs:`<br>followed by `<src> <dst>` lines |
| `tightCutWeighted` (`tools/tightCutWeighted.cpp`) | `<vertex>` (1 token) or `<src> <dst> <weight>` (3 tokens; `weight` parsed as `double`) | `# Input graph: #vertices=<V> #edges=<E>`<br>`# FASP size (#edges to cut): <K>, capacity of edges: <C>`<br>`# Feedback arcs:`<br>followed by `<src> <dst>` lines |

`Graph::IO::graphFromFile` and `Graph::IO::graphToFile` use the same unweighted adjacency-list grammar as `tightCut`; `Graph::IO::graphWithWeightsFromFile` and `Graph::IO::graphWithWeightsToFile` use the same 1-token or 3-token grammar as `tightCutWeighted`, with vertices sorted ascending on write.

### Benchmark CLI (`benchmark/main.cpp`)

Invocation: `benchmark <benchmarkName> [flags...]`. Exit code is `0` on completion and `-1` on TCLAP parse failure (`TCLAP::ArgException`) or missing required flag (`reqArgHdl`).

| Flag | Type | Semantics |
| :--- | :--- | :--- |
| `-d`, `--outputDirectory` | `string` | Output directory for benchmark artifacts |
| `-n`, `--fileName` | `string` | Output filename |
| `-i`, `--inputDirectory` | `string` | Input graph dataset directory |
| `-y`, `--v` / `-b`, `--vmin` / `-e`, `--vmax` | `int` | Fixed vertex count, min vertices, max vertices |
| `-w`, `--e` / `-s`, `--emin` / `-t`, `--emax` | `int` | Fixed edge count, min edges, max edges |
| `-u`, `--d` / `-j`, `--dmin` / `-k`, `--dmax` | `double` / `int` / `int` | Fixed density (`e` divided by `v`), min density, max density |
| `-f`, `--f` / `-m`, `--fmin` / `-x`, `--fmax` | `int` | Fixed FASP size, min FASP size, max FASP size |
| `-z`, `--steps` / `-r`, `--reps` | `int` | Sweep step count and repetitions per step |
| `-l`, `--logScale` | switch (`bool`) | Enable logarithmic sweep spacing (default `false`) |

| Positional `benchmarkName` | Dispatched Function | Mandatory Flags (`reqArgHdl`) | Optional Flags |
| :--- | :--- | :--- | :--- |
| `benchILPvsHEURISTIC` | `benchILPvsHEURISTIC` | `-i`, `-d`, `-n` | None |
| `benchIsoCutConstWeightVarFaspConstVE` | `benchIsoCutConstWeightVarFaspConstVE` | `-d`, `-y`, `-w`, `-m`, `-x`, `-z`, `-r` | `-l` |
| `benchGraphsFromPaper` | `benchGraphsFromPaper1` | `-d`, `-i` | None |
| `benchVarFaspConstWeightVE` | `benchVarFaspConstWeightVE` | `-d`, `-y`, `-w`, `-m`, `-x`, `-z`, `-r` | `-l` |
| `benchVarVConstDensityFaspWeight` | `benchVarVConstDensityFaspWeight` | `-d`, `-b`, `-e`, `-u`, `-f`, `-z`, `-r` | `-l` |
| `benchVarWeightFaspConstVE` | `benchVarWeightFaspConstVE` | `-d`, `-y`, `-w`, `-m`, `-x`, `-z`, `-r` | `-l` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Iterative Tarjan SCC and Acyclic Pruning

`GraphSpeedUtils::stronglyConnectedComponents(aGraph, aSkipSingleVertexSCCs)` (`include/FaspTightCut/graphFasp.h`) computes strongly connected components iteratively without recursion stack overflow:
- Resets `stack.clear()`, `iVisited.clearAll()`, `index_counter = 0`, and initializes `lowLinks` entries to `unprocessedVertex = std::numeric_limits<VERTEX_TYPE>::max()`.
- Uses `iVisited` (`DynamicBitset`) for O(1) on-stack membership checks while unwinding Tarjan SCC roots.
- Returns `std::vector<std::unordered_set<VERTEX_TYPE>>`, omitting size-1 components when `aSkipSingleVertexSCCs == true`.
- Inside `tightCut`, helper `cleanGraphWithScc` deletes every vertex belonging to a size-1 SCC via `aGraph.removeVertex(*s.begin())`, which automatically deletes all edges incident to those acyclic vertices because edges crossing distinct SCCs cannot belong to any directed cycle.
- `pathExistsDFS` and `findPathDFS` perform iterative DFS reusing `iVisited`, `stack`, and `parents` (with `pathExistsDFS` short-circuiting to `true` when `aSrc == aDst`); `isAcyclic` and `findEdgesWithCycles` classify acyclicity and cycle-bearing edges using these primitives.

### 2. Isolated-Cycle Localization (`findIsolatedCycles` and `isoCut`)

A directed cycle bundle isolated to a single candidate edge `e = (u, v)` can be cut optimally in polynomial time via a minimum s-t edge cut:
1. Given candidate edge `aEdge = (u, v)`, `findIsolatedCycles(aGraph, aEdge, aBlueEdges, weighted)` removes `aEdge` from a working graph copy.
2. It runs `stronglyConnectedComponents(aGraph, true)` to identify all remaining nontrivial SCCs (size > 1), which contain cycles independent of `aEdge`.
3. Every edge whose endpoints lie inside any such nontrivial SCC is removed from the working copy.
4. Any cycle remaining in `aGraph + aEdge` must pass through `aEdge` (i.e., corresponds to directed paths from `v` to `u`). If `aGraph` still connects `v` to `u`, `isoCut` computes `minStCut(aGraph, v, u, aWeights)` via `HIPR::runHipr`.
5. Comparing the resulting s-t cut capacity against `aWeights[aEdge]` yields a tight local minimum feedback cut for that isolated cycle bundle; edges verified as non-cut or outside active cycles are tracked in `aBlueEdges` to avoid redundant trials. Setting `aUseRelaxedApproach = true` enables the relaxed localization variant in `isoCut`.

### 3. TIGHT-CUT Main Heuristic Loop (`Graph::Fasp::tightCut`)

`tightCut` operates on a copy of the input graph, decomposing it into nontrivial SCCs and iterating deterministic localization, randomized sparsification, and fallback red-edge removal until no cycles remain:

```text
function tightCut(G, weights):
    workG = copy(G); removedEdges = []; capacity = 0
    saEdgesCnt = saRndEdgesCnt = redRndEdgesCnt = 0
    cleanGraphWithScc(workG, utils)
    while workG.getNumOfVertices() > 0:
        cut = isoCut(workG, weights, utils, relaxed=false)
        if cut not empty:
            applyCut(workG, cut, removedEdges, capacity); saEdgesCnt += |cut|
        else:
            subG = copy(workG)
            utils.getRandomSubgraph(subG, numEdgesToRemove, blueEdges)
            cut = isoCut(subG, weights, utils, relaxed=true)
            if cut not empty:
                applyCut(workG, cut, removedEdges, capacity); saRndEdgesCnt += |cut|
            else:
                redEdge = utils.getRedEdge(workG, weights, candidateEdges)
                applyCut(workG, {redEdge}, removedEdges, capacity); redRndEdgesCnt += 1
        cleanGraphWithScc(workG, utils)
    return (capacity, removedEdges, saEdgesCnt, saRndEdgesCnt, redRndEdgesCnt)
```

**Concurrency rule**: Because `include/FaspTightCut/graphFasp.h` includes `<future>` and aligns `GraphSpeedUtils` to 64 bytes (`alignas(64)`), independent SCCs or parallel candidate localization probes execute with thread-local `GraphSpeedUtils` instances so bitsets, stacks, and PRNG state (`randInt`) never contend on shared cache lines.

### 4. Preflow-Push Minimum s-t Cut (`Graph::HIPR`)

`GraphSpeedUtils::minStCut` delegates to `HIPR::runHipr` (`include/FaspTightCut/hipr/hi_pr.h`):
- `parse` allocates contiguous `node` and `arc` arrays from `Graph<VERTEX_TYPE>` and `EdgeProperties`, mapping external vertex IDs via `mapVertices`.
- `allocDS` and `init` initialize distance buckets, zero node excesses, and saturate outgoing arcs from `aSrc`.
- `stageOne` executes highest-label preflow-push via `discharge`, `relabel`, `wave`, and `checkMax`, applying the `gap(bucket *emptyB)` heuristic (raising distance labels above an empty bucket to infinity) and periodic `globalUpdate` reverse-BFS relabeling from `aDst`.
- `stageTwo` runs reverse-flow-graph DFS from nodes holding residual excess, cancels flow cycles, and returns excess in topological order.
- The reachable vs unreachable partition from `aSrc` in the final residual graph defines the exact minimum s-t cut edges and capacity returned as `double`.

### 5. Baseline Greedy Heuristic and Synthetic Graph Generators

- **`Graph::FaspTools::GR`** (`include/FaspTightCut/graphFaspTools.h`): Implements the Eades–Lin–Smyth greedy algorithm on a copy `g(aGraph)`. Maintains ordered vertex sequences `s1` and `s2` (reserved to `getNumOfVertices()`). In each outer loop, iteratively peels all sinks (`getOutVertices(v).size() == 0`) into `s2` and sources (`getInVertices(v).size() == 0`) into `s1`, then selects the remaining vertex maximizing weighted out-degree minus in-degree into `s1`. Edges directed backward with respect to the concatenated order `s1 + reverse(s2)` form the feedback arc set.
- **`generateGraphWithKnownFasp` and `generateGraphWithKnownFaspAndSameWeights`**: Create vertices `0 .. aNumOfVertices - 1`, construct forward (acyclic) edges and leftward (feedback) edges with controlled total capacity `aFaspCapacity`, using `std::mt19937` seeded via `std::random_device`. `generateGraphWithKnownFaspAndSameWeights` validates `aFaspCapacity <= maxNumOfEdges / 2` and `aNumOfEdges >= 2 * aFaspCapacity` where `maxNumOfEdges = aNumOfVertices * (aNumOfVertices - 1)`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Build and Runtime Configuration

| Option or Flag | Default | Effect |
| :--- | :--- | :--- |
| `FASP_HEURISTIC_INSTALL` | `ON` | Installs public headers, CMake package config files, and CLI tools (`bin`) |
| `FASP_HEURISTIC_BUILD_TOOLS` | `ON` | Builds `tightCut` and `tightCutWeighted` (`tools/CMakeLists.txt`) |
| `FASP_HEURISTIC_BUILD_TESTS` | `OFF` | Downloads GoogleTest and registers 5 CTest targets (`test/CMakeLists.txt`) |
| `FASP_HEURISTIC_BUILD_BENCHMARKS` | `OFF` | Builds `benchmark` linked to HDF5 (`benchmark/CMakeLists.txt`) |
| `CMAKE_BUILD_TYPE` | `Release` | Forced to `Release` if unset; choices: `Debug`, `Release`, `MinSizeRel`, `RelWithDebInfo` |
| `CMAKE_INSTALL_PREFIX` | CMake default | Installation prefix for headers, CMake configs, and CLI binaries |
| Library compiler flags | `-Werror -Wall -pedantic` | Enforced on all consumers of `FaspTightCut::FaspTightCut` (`CMakeLists.txt`) |
| Benchmark compiler flags | GCC: `-O4 -pthread -DNDEBUG` (`Release`), `-O0 -g` (`Debug`); Clang: `-Ofast -DNDEBUG` (`Release`), `-O0 -g` (`Debug`) | Target-specific optimization in `benchmark/CMakeLists.txt` |

Runtime logging in `benchmark/main.cpp` (`configureLogger`) configures Easylogging++ with `ColoredTerminalOutput`, `DisableApplicationAbortOnFatalLog`, all 6 log levels enabled (`Trace` through `Fatal`), `SubsecondPrecision` set to `1`, and log pattern `[%datetime, %fbase:%line] %msg`.

### Error Handling Taxonomy and Boundary Conditions

- **Debug assertions (`assert`)**: `Graph::addEdge`, `Graph::removeEdge`, `Graph::removeVertex`, `DynamicBitset::get`, `Stack::push`, `Stack::pop`, and `Graph::FaspTools::GR` (`std::is_signed<EDGE_PROP_TYPE>::value`) enforce preconditions via `assert`, which aborts in `Debug` builds and is compiled out when `-DNDEBUG` is set.
- **CLI input parsing (`tools/tightCut.cpp`, `tools/tightCutWeighted.cpp`)**: Wraps `std::stoi` (and weight parsing in `tightCutWeighted`) in `try` blocks with line-number tracking (`lineCnt`). Blank lines or lines not matching token-count rules (`>= 1` for unweighted; `1` or `3` for weighted) are skipped or rejected.
- **Benchmark argument validation (`benchmark/main.cpp`)**: Missing per-benchmark flags log an `ERROR` via `reqArgHdl` and call `exit(-1)`; invalid flags or unknown `benchmarkName` values throw `TCLAP::ArgException`, logged and returning `-1`.
- **Invalid generator parameters**: `generateGraphWithKnownFaspAndSameWeights` returns an empty graph when `aFaspCapacity > maxNumOfEdges / 2` or `aNumOfEdges < 2 * aFaspCapacity`.
- **POSIX directory scan (`Graph::IO::getFilesInDir`)**: Returns an empty vector if `opendir` returns `NULL`; skips `.` and `..` when `aFileType == FT_DIRECTORY`.
- **Edge cases for reimplementation**:
  - Support arbitrary non-negative integer vertex IDs (sparse or non-contiguous) in CLI input; internally remap or size `GraphSpeedUtils` to cover the vertex ID domain safely.
  - Ensure `DynamicBitset::operator<<` bounds its word loop by `obj.iNumOfElements - 1` rather than calling `.size()` on a raw array smart pointer.
  - Sort vertex IDs before serializing weighted graphs (`graphWithWeightsToFile`) for deterministic output across hash-based containers.
  - Preserve `HIPR` `EXCESS_TYPE_LONG` overflow detection when edge weights are large; scale floating-point `double` weights cleanly when converting to integer `cType` capacities in `HIPR::parse`.

### Packaging and Deployment

Consumers integrate the library either as a Git submodule (`.gitmodules`) via `add_subdirectory` or as an installed CMake package discovered with `find_package(FaspTightCut REQUIRED)` using the generated `FaspTightCutConfig.cmake` (from `cmake/FaspTightCutConfig.cmake.in`), `FaspTightCutConfigVersion.cmake` (`SameMajorVersion` compatibility), and `FaspTightCutTargets.cmake`, then link `FaspTightCut::FaspTightCut`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Install, Run, and Test Commands

```bash
# Configure and build header-only library plus CLI tools (Release default)
mkdir build && cd build
cmake ..
make

# Optional: install library and CLI binaries to a custom prefix
cmake -DCMAKE_INSTALL_PREFIX=install_prefix .. && make install

# Configure and run unit tests (downloads GoogleTest during configure)
cmake -DFASP_HEURISTIC_BUILD_TESTS=ON .. && make && ctest --output-on-failure

# Configure and build benchmarks (requires system HDF5 development package)
cmake -DFASP_HEURISTIC_BUILD_BENCHMARKS=ON .. && make
```

Run the compiled CLI tools from the tools output directory by piping a graph on `stdin`:

```bash
tightCut < unweighted_graph.txt
tightCutWeighted < weighted_graph.txt
benchmark benchVarFaspConstWeightVE -d out_dir -y 100 -w 500 -m 5 -x 50 -z 10 -r 5
```

### Ordered Reimplementation Steps

1. **Primitive buffers**: Implement `DynamicBitset` (`include/FaspTightCut/tools/dynamicBitset.h`) and `Stack` (`include/FaspTightCut/tools/stack.h`) with deep-copy constructors, `assert` bounds checks, and O(1) `clearAll` and `clear`.
2. **Graph ADT and property maps**: Implement `Graph::GraphBase`, `Edge`, `NeighborVertices`, and `Graph::Graph` (`include/FaspTightCut/graph.h`) maintaining bidirectional `to` and `from` invariants without parallel edges, followed by `EdgeHasher`, `EdgeProperties`, `VertexProperties`, `getEdgeProperties`, and `getVertexProperties` (`include/FaspTightCut/graphExt.h`).
3. **Minimum s-t cut engine**: Implement `Graph::HIPR` (`include/FaspTightCut/hipr/hi_pr.h`) using highest-label preflow-push with gap relabeling, global updates, Stage 2 cycle cancellation, and `Graph` to array translation (`parse`, `runHipr`).
4. **Graph traversal and TIGHT-CUT core**: Implement 64-byte aligned `GraphSpeedUtils` (`pathExistsDFS`, `findPathDFS`, `isAcyclic`, `findEdgesWithCycles`, `stronglyConnectedComponents`, `minStCut`, `randInt`, `getRandomSubgraph`, `getRedEdge`, `findIsolatedCycles`), `isoCut`, and `tightCut` (`include/FaspTightCut/graphFasp.h`).
5. **IO and baseline tools**: Implement `Graph::IO` (`include/FaspTightCut/graphIO.h`) for unweighted, weighted, and POSIX directory operations, plus `Graph::FaspTools` (`GR`, `generateGraphWithKnownFasp`, `generateGraphWithKnownFaspAndSameWeights` in `include/FaspTightCut/graphFaspTools.h`).
6. **CLI tools and CMake packaging**: Build `tools/tightCut.cpp`, `tools/tightCutWeighted.cpp`, `CMakeLists.txt`, `tools/CMakeLists.txt`, and `cmake/FaspTightCutConfig.cmake.in` exporting `FaspTightCut::FaspTightCut`.
7. **Verification and benchmarks**: Implement unit tests (`test/TestDynamicBitset.cpp`, `test/TestStack.cpp`, `test/TestGraph.cpp`, `test/TestGraphIO.cpp`, `test/TestGraphFasp.cpp`) verifying acyclicity of every `tightCut` output and exact cut recovery on known-FASP synthetic graphs; optionally add `benchmark/main.cpp` and `benchmark/hdf5/dataHdf5.h`.

### Grounded Source Provenance

- **Build & Packaging**: `CMakeLists.txt`, `cmake/FaspTightCutConfig.cmake.in`, `tools/CMakeLists.txt`, `test/CMakeLists.txt`, `test/cmake/GoogleTestCMakeLists.txt.in`, `benchmark/CMakeLists.txt`, `README.md`, `LICENSE`, `.gitignore`, `.gitmodules`, `projectId.sh`.
- **Core Library Headers & Symbols**:
  - `include/FaspTightCut/graph.h`: `GraphBase`, `Edge`, `NeighborVertices`, `Graph`, `addVertex`, `addVertexSafe`, `removeVertex`, `hasVertex`, `addEdge`, `addEdges`, `hasEdge`, `removeEdge`, `removeEdges`, `getOutVertices`, `getInVertices`, `getVertices`, `getEdges`, `toString`, `getNumOfVertices`, `getNumOfEdges`.
  - `include/FaspTightCut/graphExt.h`: `EdgeHasher`, `getEdgeProperties`, `getVertexProperties`.
  - `include/FaspTightCut/graphFasp.h`: `GraphSpeedUtils`, `pathExistsDFS`, `findPathDFS`, `isAcyclic`, `findEdgesWithCycles`, `minStCut`, `stronglyConnectedComponents`, `randInt`, `getRandomSubgraph`, `getRedEdge`, `findIsolatedCycles`, `isoCut`, `tightCut`.
  - `include/FaspTightCut/graphFaspTools.h`: `GR`, `generateGraphWithKnownFasp`, `generateGraphWithKnownFaspAndSameWeights`.
  - `include/FaspTightCut/graphIO.h`: `graphFromFile`, `graphToFile`, `solutionFromFile`, `timingFromFile`, `FileType`, `getFilesInDir`, `graphWithWeightsToFile`, `graphWithWeightsFromFile`.
  - `include/FaspTightCut/hipr/hi_pr.h`, `include/FaspTightCut/hipr/COPYRIGHT`, `include/FaspTightCut/hipr/originalHIPR.tgz`: `HIPR`, `excessType`, `cType`, `nodeSt`, `arcSt`, `bucket`, `min`, `allocDS`, `init`, `checkMax`, `globalUpdate`, `stageTwo`, `gap`, `relabel`, `discharge`, `wave`, `stageOne`, `runHipr`, `parse`.
  - `include/FaspTightCut/tools/dynamicBitset.h`: `DynamicBitset`, `get`, `getSize`, `set`, `clear`, `test`, `clearAll`.
  - `include/FaspTightCut/tools/stack.h`: `Stack`, `empty`, `size`, `clear`, `push`, `pop`, `capacity`.
- **Tools, Tests, & Benchmarks**: `tools/tightCut.cpp`, `tools/tightCutWeighted.cpp`, `test/TestDynamicBitset.cpp`, `test/TestGraph.cpp`, `test/TestGraphFasp.cpp`, `test/TestGraphIO.cpp`, `test/TestStack.cpp`, `benchmark/main.cpp` (`configureLogger`, `reqArgHdl`, `main`), `benchmark/hdf5/dataHdf5.h` (`Hdf5Type`), `benchmark/tools/easylogging++.cc` (`Configuration`, `convertToString`, `convertFromString`, `forEachLevel`, `forEachConfigType`, `abort`), `benchmark/tools/easylogging++.h`, `benchmark/tools/prettyprint.h`, `benchmark/tools/timer.h`, `benchmark/tools/tools.h`, `benchmark/tclap/Arg.h` (`TCLAP`, `Arg`, `argMatches`, `trimFlag`, `forceRequired`, `xorSet`, `addToList`), `benchmark/tclap/CmdLine.h`, `benchmark/benchmarks/benchGraphsFromPaper/benchGraphsFromPaper.h`, `benchmark/benchmarks/benchGraphsFromPaper/results.txt`, `benchmark/benchmarks/benchHeuristics/benchHeuristics.h`, `benchmark/benchmarks/benchHeuristics/benchHeuristics.m`, `benchmark/benchmarks/benchILPvsHEURISTIC/benchILPvsHEURISTIC.h`, `benchmark/benchmarks/benchILPvsHEURISTIC/benchmark.m`, `benchmark/benchmarks/benchIsoCut/benchIsoCut.h`, `benchmark/benchmarks/benchIsoCut/benchIsoCut.m`, `benchmark/benchmarks/benchCircuits/ibm/ibm01.al`, `benchmark/benchmarks/benchmarkInfo.md`, `benchmark/benchmarks/FASP-benchmarks/data/README.md`, `benchmark/benchmarks/matlabHelpers/loadHDF5.m`, `benchmark/benchmarks/benchResultsDistribution/benchResultsDistribution.m`, `benchmark/benchmarks/benchScalability/benchScalability.m`, `benchmark/benchmarks/benchTiming/benchTiming.m`, `benchmark/benchmarks/benchTiming/benchTimingConstFaspVarVE.m`, `benchmark/benchmarks/benchWeights/benchWeights.m`, `benchmark/benchmarks/benchXL/xl.m`.
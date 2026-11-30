# koredebishi/scalation — Reimplementation Specification

- **Rank**: 91
- **Repository**: `koredebishi/scalation`
- **URL**: https://github.com/koredebishi/scalation
- **Commit / Snapshot**: `72b5caddb89a84938ccb6a0e183410c7c543becf` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

ScalaTion (`SCALAble SimulaTION`, Version 2.0) is a Scala 3 library and standalone executable suite for multi-paradigm simulation modeling, mathematical optimization, and data analytics, distributed under an MIT-style license (`LICENSE.html`). As documented in `README.html`, the framework supports `tableau`, `event`, `process`, `dynamics`, `dynamics_pde`, `activity`, and `state` oriented simulation paradigms alongside predictive analytics and numerical optimization, with both sequential and `.par` parallel algorithm packages.

The repository spans 1,096 tracked files (~7.87 MB of source code across 627 Scala files, 48 HTML pages, 4 Bash scripts, and 2 Java files), anchored by the foundational `scalation` package. Core capabilities in this foundational layer include domain-specific numeric and algebraic types (`Complex`, `CommonFunctions`, `Bool`), specialized collections (`BiMap`, `CircularQueue`, `DoublyLinkedList`, `Counter`), geographic-to-canvas coordinate projection (`Coordinates`), file ingestion and switchable output writers (`FileReader`, `EasyWriter`), and static HTML source indexing (`GenIndexHtml`).

**Explicit Scope and Non-Goals**:
- **In scope**: Single-JVM Scala 3 library modules, `@main` driver programs, local flat-file datasets (CSV, JSON, GPS text), Java-serialized relational table files, and Swing or AWT 2D animation support.
- **Out of scope**: Networked HTTP or RPC services, distributed cluster schedulers, external SQL server daemons, and unfinished future packages noted in `README.html` (`scala3d` and `physics`).

## 2. Tech Stack, Runtime, and Dependencies

ScalaTion targets the JVM with Scala 3 as its primary language and sbt as its build tool (`build.sbt` and `project/build.properties`). `README.html` documents a baseline of Scala 3.3.1 on Java 17 through Java 21, while the workspace IDE and Build Server Protocol descriptors target JDK 23, sbt `1.9.6`, and Scala `3.6.3` or `3.6.4`.

| Component | Version | Role | Grounded Reference |
| --- | --- | --- | --- |
| Scala 3 Compiler & Stdlib | `3.3.1` (doc baseline); `3.6.3`, `3.6.4` (IDE) | Primary language runtime and `inline` DSL support | `README.html`, `.idea/libraries/sbt__scala_sdk_3_6_3.xml`, `.idea/libraries/scala3_library_3_3_6_3.xml`, `.idea/libraries/scala3_library_3_3_6_4.xml` |
| Scala 2.13 Library | `2.13.15`, `2.13.16` | Binary-compatible standard collections backing Scala 3 | `.idea/libraries/scala_library_2_13_15.xml`, `.idea/libraries/scala_library_2_13_16.xml` |
| Java Virtual Machine (JDK) | Java 17 to 21 (doc); JDK 23 (IDE and BSP) | Execution runtime, `java.io`, `java.nio`, `java.awt`, `javax.swing` | `README.html`, `.idea/misc.xml`, `.bsp/sbt.json` |
| sbt & BSP Launcher | sbt `1.9.6`, BSP `2.1.0-M1`, sbt meta-Scala `2.12` | Compilation, dependency resolution, `runMain` runner | `build.sbt`, `project/build.properties`, `.bsp/sbt.json` |
| Google Gson | `2.10`, `2.11` | JSON parsing for datasets such as `data/covid.json` | `.idea/libraries/gson_2_10.xml`, `.idea/libraries/gson_2_11.xml` |
| Incremental Compiler & Snapshot Jar | `inc_compile_3`, `scalation_3_0_1_0_SNAPSHOT` | IDE incremental build and packaged artifact descriptor | `.idea/libraries/inc_compile_3.xml`, `.idea/libraries/scalation_3_0_1_0_SNAPSHOT.xml`, `where_is_jar.txt` |

## 3. Architecture, Directory Layout, and Module Structure

ScalaTion uses a flat package hierarchy rooted at `scalation`. Foundational primitives sit directly in `scalation` and are consumed by ten domain packages enumerated in `README.html`: `animation`, `calculus`, `database`, `dynamics`, `mathstat`, `modeling`, `optimization`, `random`, `scala2d`, and `simulation` (plus `.par` subpackages for parallel variants).

| File Path | Layer or Domain | Key Symbols | Responsibility |
| --- | --- | --- | --- |
| `src/main/scala/scalation/BiMap.scala` | Core collections | `BiMap`, `biMapTest` | Mutable bidirectional hash map supporting forward (`apply`) and reverse (`from`) lookup |
| `src/main/scala/scalation/Bool.scala` | Core DSL | `and`, `or`, `xor`, `not`, `boolTest` | Scala 3 `inline infix` word-form Boolean operators |
| `src/main/scala/scalation/Calc.scala` | Core math CLI | `f`, `f2`, `runCalc`, `runCalcHelp` | Evaluates scalar gravitational formulas and prints operator reference help |
| `src/main/scala/scalation/CircularQueue.scala` | Core collections | `CircularQueue`, `circularQueueTest` | Fixed-capacity array-backed ring queue with strict and overwriting insertion |
| `src/main/scala/scalation/CommonFunctions.scala` | Core math | `id`, `max0`, `recip`, `sq`, `cb`, `sec`, `csc`, `cot`, `log2`, `lroot`, `pow2`, `pow10`, `pow_`, `powTo`, `ihs`, `logb`, `commonFunTest` | Scalar elementary, trigonometric, logarithmic, rational-power, and integer-root math helpers |
| `src/main/scala/scalation/Complex.scala` | Core numeric | `Complex`, `complexTest` | Immutable complex numbers implementing `Fractional[Complex]` and `Ordered[Complex]` |
| `src/main/scala/scalation/Coordinates.scala` | Spatial projection | `Coordinates`, `coordinatesTest` to `coordinatesTest4` | Projects geographic `(lat, lon)` arrays through CTM to scaled 2D animation canvas coordinates |
| `src/main/scala/scalation/Counter.scala` | Core utility | `Counter`, `counterTest` | Lightweight mutable integer counter with reset, increment, and decrement |
| `src/main/scala/scalation/DoublyLinkedList.scala` | Core collections | `DoublyLinkedList`, `Node`, `NodeIterator`, `ListIterator`, `doublyLinkedListTest`, `doublyLinkedListTest2` | Serializable doubly linked list with `ahead` and `behind` node links for car-following queues |
| `src/main/scala/scalation/EasyWriter.scala` | Core output | `EasyWriter`, `redirectOutTest`, `easyWriterTest` | `java.io.Writer` subclass toggling output between project log files and standard output |
| `src/main/scala/scalation/Fib.scala` | Core benchmarks | `fib`, `min`, `fibTest` | Recursive Fibonacci timing and recursive array minimum stack-depth test |
| `src/main/scala/scalation/FileReader.scala` | Core input | `readFile`, `readFileIntoArray`, `readFileIter`, `readFileTest`, `readFileTest2` | Text-file line counting, bounded array loading, and lazy iterator streaming from `DATA_DIR` |
| `src/main/scala/scalation/GenIndexHtml.scala` | Build tooling | `genIndexHtml` | Recursively generates browsable `index.html` pages (such as `src/index.html`) across `SRC_DIR` |
| `src/main/scala/scalation/GetterSetter.scala` | Core pattern | `width`, `width_=`, `SetterOnly`, `getterSetterTest` | Scala 3 custom property getter, setter, and write-only setter patterns |
| `build.sbt`, `project/build.properties`, `build_all.sh`, `open.sh`, `release.sh`, `runMain` | Build & scripts | sbt build spec, shell helpers | Project compilation, runner invocation, HTML opener, and release automation |
| `data/covid.json`, `data/gps_mainline.txt`, `data/Mainline_VDS_Donald_Doyle/1-401112ML.csv`, `data/Ramps_VDS_Donald_Doyle/1-403157OR.csv` | Input datasets | PeMS traffic, GPS, COVID data | Empirical sensor traffic flows, highway ramp GPS points, and epidemic datasets |
| `store/cinema.ser`, `store/movie.ser`, `store/purchase.ser`, `store/professor.ser` | Persistent store | Serialized tables | Java-serialized sample relational tables for the `database` package |
| `.idea/copilotDiffState.xml` | IDE diff snapshot | `OneWayVehicle2L` process model | Captures a 4-lane US-101 highway process-interaction traffic simulation consuming PeMS and GPS data |

Legacy backup copies are archived in `old/README.html.bak`, `old/README.html.bak2`, `old/build.sbt.bak`, `old/build.sbt.bak2`, `old/build.sbt.bak3`, and `old/build_all.sh`.

## 4. Entry Points and Execution Flow

ScalaTion has no single daemon entrypoint; every runnable module exposes Scala 3 `@main` top-level functions launched through `sbt "runMain <fully.qualified.name> [args]"` or the root `runMain` helper script.

| Entry Point (`scalation.*`) | Defining File | Arguments | Execution Summary |
| --- | --- | --- | --- |
| `biMapTest` | `src/main/scala/scalation/BiMap.scala` | None | Inserts 12 month-to-integer pairs via `put` and `+=` and verifies lookups |
| `boolTest` | `src/main/scala/scalation/Bool.scala` | None | Compares `and`, `or`, `xor` against `&&`, `||`, `!=` across `1 to 3` grid |
| `runCalc` | `src/main/scala/scalation/Calc.scala` | `x: Double` | Evaluates `Calc.f(x)` and prints `f($x) = ${f(x)}` |
| `runCalcHelp` | `src/main/scala/scalation/Calc.scala` | None | Prints supported arithmetic and trigonometric operators |
| `circularQueueTest` | `src/main/scala/scalation/CircularQueue.scala` | None | Allocates capacity 4 queue, pushes 5 ints via `+=`, prints state and `dequeue()` |
| `commonFunTest` | `src/main/scala/scalation/CommonFunctions.scala` | None | Compares `expm1` vs `exp - 1` and `log1p` vs `log(1 + x)` at `x = 1e-10` |
| `complexTest` | `src/main/scala/scalation/Complex.scala` | None | Exercises `Complex` operations and `scala.util.Sorting.quickSort` ordering |
| `coordinatesTest` to `coordinatesTest4` | `src/main/scala/scalation/Coordinates.scala` | None | Projects real GPS loops and synthetic meridian arrays to animation coordinates |
| `counterTest` | `src/main/scala/scalation/Counter.scala` | None | Runs three `inc()` and two `dec()` calls, printing final count `1` |
| `doublyLinkedListTest`, `doublyLinkedListTest2` | `src/main/scala/scalation/DoublyLinkedList.scala` | None | Tests insertion, removal, traversal, and ordering in `DoublyLinkedList` |
| `redirectOutTest`, `easyWriterTest` | `src/main/scala/scalation/EasyWriter.scala` | None; `args: String*` | Redirects `System.out` to `LOG_DIR`; tests `EasyWriter("scalation", "test.txt")` |
| `fibTest` | `src/main/scala/scalation/Fib.scala` | None | Times `Fib.fib(n)` and invokes recursive `Fib.min` on 10,023 random integers |
| `readFileTest`, `readFileTest2` | `src/main/scala/scalation/FileReader.scala` | None | Exercises `readFile`, `readFileIntoArray`, and `readFileIter` against `DATA_DIR` |
| `genIndexHtml` | `src/main/scala/scalation/GenIndexHtml.scala` | None | Walks `SRC_DIR` recursively (skipping `"old"`) to emit `index.html` listings |
| `getterSetterTest` | `src/main/scala/scalation/GetterSetter.scala` | None | Reads and mutates `GetterSetter.width` and exercises `SetterOnly` |

`README.html` also documents analytics entry points `scalation.modeling.simpleRegressionTest` and `scalation.modeling.regressionTest`.

**End-to-End Execution Flows**:
1. **Core Utility and Test Flow**: `sbt` compiles sources under `build.sbt` -> resolves `scalation` package constants (`DATA_DIR`, `LOG_DIR`, `SRC_DIR`, `banner`, `time`) -> executes `@main` -> logs formatted diagnostics to stdout or `EasyWriter`.
2. **Process-Interaction Traffic Simulation Flow** (captured in `.idea/copilotDiffState.xml`, paired with `data/15min_US101_N_Willow_to_Marsh_2miles_ML/gps_mainline.txt`, `data/15Min_US101_N_Willow_to_Marsh_Ramps/gps_ramp.txt`, and VDS sensor CSVs under `data/Mainline_VDS_Donald_Doyle/1-401112ML.csv` and `data/Ramps_VDS_Donald_Doyle/1-403157OR.csv`): instantiates `OneWayVehicle2L` -> loads 15-minute PeMS arrival tables and GPS coordinates -> projects coordinates via `Coordinates` to a 1000 by 800 canvas -> builds `VSource`, `Junction`, `Ramp`, 4-lane `Route`, and `Sink` components -> schedules discrete-event `Car` actors with Gipps car-following dynamics -> records sensor counts per interval -> computes mean SMAPE against PeMS ground truth -> writes sensor statistics and invokes `Model.shutdown()`.

## 5. Core Data Models, Schemas, and State

Foundational data structures in `scalation` favor lightweight mutable JVM objects for simulation throughput and immutable `case class` values for numeric algebra.

```scala
package scalation

class BiMap [K, V]:
  private val fore = HashMap [K, V] ()
  private val back = HashMap [V, K] ()

class CircularQueue [A: ClassTag] (cap: Int):
  private val maxSize = cap
  private val store   = Array.ofDim [A] (maxSize)
  private var front   = 0; private var rear = -1; private var nElem = 0

case class Complex (re: Double, im: Double = 0.0)
  extends Fractional [Complex] with Ordered [Complex]

class Coordinates (aniWidth: Double, aniHeight: Double,
                   coords: Array [(Double, Double)])

class Counter (private var value: Int = 0)

class DoublyLinkedList [A] extends AbstractIterable [A] with Serializable:
  case class Node (elem: A, var ahead: Node, var behind: Node)
  private var head_ : Node = null; private var tail_ : Node = null

class EasyWriter (project: String, filename: String,
                  private var toFile: Boolean = true) extends Writer ()
```

**Entity Contracts and State Invariants**:
- **`BiMap[K, V]`** (`src/main/scala/scalation/BiMap.scala`): Maintains paired mutable `HashMap` tables `fore: HashMap[K, V]` and `back: HashMap[V, K]`. Intended invariant is a 1-to-1 bijection (`fore(k) == v` iff `back(v) == k`). Because `put(k, v)` writes `fore.put(k, v)` and `back.put(v, k)` without evicting previous reverse or forward bindings, callers must insert unique keys and unique values to preserve bijectivity.
- **`CircularQueue[A]`** (`src/main/scala/scalation/CircularQueue.scala`): Fixed backing array `store` of length `maxSize == cap`. Invariants: `0 <= nElem <= cap`; `isEmpty` iff `nElem == 0`; `isFull` iff `nElem == cap`; modular indices wrap via `(idx + 1) % maxSize`. Requires `ClassTag[A]` for generic array allocation.
- **`Complex`** (`src/main/scala/scalation/Complex.scala`): Immutable pair `(re: Double, im: Double)` defaulting `im = 0.0`. Satisfies Scala's `Fractional[Complex]` and `Ordered[Complex]` typeclasses, supporting `scala.util.Sorting.quickSort` and numeric generic algorithms. Polar view `(radius, angle)` is computed on demand from `(re, im)`.
- **`Coordinates`** (`src/main/scala/scalation/Coordinates.scala`): Holds canvas bounds `(aniWidth, aniHeight)`, source `(latitude, longitude)` pairs, derived planar `cTMCoords: ListBuffer[(Double, Double)]`, and a 6-element bounding array `nsew` ordered as `[north, south, east, west, ctmWidth, ctmHeight]` (`nsew(1)` = south, `nsew(3)` = west, `nsew(4)` = width, `nsew(5)` = height).
- **`DoublyLinkedList[A]`** (`src/main/scala/scalation/DoublyLinkedList.scala`): Serializable mutable list whose node references `ahead` and `behind` directly model ordered vehicle queues (where `head_` is the leading element with `ahead == null` and `tail_` is the trailing element with `behind == null`). Empty invariant: `head_ == null && tail_ == null`. Non-empty invariant: `head_.ahead == null`, `tail_.behind == null`, and for adjacent nodes `a.behind == b` iff `b.ahead == a`.
- **`Counter`** (`src/main/scala/scalation/Counter.scala`): Wraps a single mutable `Int` initialized to `value_` (default `0`).
- **`EasyWriter`** (`src/main/scala/scalation/EasyWriter.scala`): Extends `java.io.Writer`; holds target `project`, `filename`, mutable routing flag `toFile` (default `true`), and an internal `PrintWriter` targeting `LOG_DIR`.
- **`SetterOnly` and `GetterSetter`** (`src/main/scala/scalation/GetterSetter.scala`): Encapsulates private backing `Double` state behind custom `width` and `width_=` accessors and a write-only `setLength(length_ : Double)` mutator.

**External Dataset and Serialized Store Schemas**:
- **Java Serialized Relational Stores**: Binary `.ser` files using Java `Serializable` for sample database schemas across three domains: cinema (`store/cinema.ser`, `store/movie.ser`, `store/movieExec.ser`, `store/movieStar.ser`, `store/starsIn.ser`, `store/studio.ser`), academics (`store/professor.ser`, `store/professor2.ser`), and retail orders (`store/product.ser`, `store/purchase.ser`, `store/po_line.ser`).
- **Traffic & Spatial Data**: Mainline and ramp PeMS VDS CSV time series (`data/Mainline_VDS_Donald_Doyle/1-401112ML.csv`, `data/Mainline_VDS_Donald_Doyle/2-401104ML.csv`, `data/Mainline_VDS_Donald_Doyle/3-400712ML.csv`, `data/Ramps_VDS_Donald_Doyle/1-403157OR.csv`, `data/Ramps_VDS_Donald_Doyle/2-403108OR.csv`) paired with coordinate lists (`data/gps_mainline.txt`, `data/15min_US101_N_Willow_to_Marsh_2miles_ML/gps_mainline.txt`, `data/15Min_US101_N_Willow_to_Marsh_Ramps/gps_ramp.txt`).
- **Epidemic Analytics Data**: JSON document `data/covid.json` and archived weekly CSV tables `data/covid_19_weekly.csv.bak` and `data/covid_19_weekly.csv.bak2`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

ScalaTion exposes no HTTP, REST, WebSocket, or gRPC endpoints. Its external surface consists of public Scala 3 library APIs, sbt and shell CLI commands, text and binary file contracts, and BSP tooling integration.

### Public Scala 3 Library API Contracts

| Module | Public Signatures | Behavioral Contract |
| --- | --- | --- |
| `BiMap` | `+=(kv: (K, V))`, `put(kv: (K, V)): this.type`, `put(k: K, v: V): Option[V]`, `apply(k: K): V`, `from(v: V): K`, `contains(k: K): Boolean` | Forward and reverse lookups; `put(k, v)` returns prior `Option[V]` from `fore` |
| `Bool` | `inline infix def and(y: Boolean): Boolean`, `or(y: Boolean)`, `xor(y: Boolean)`, `inline infix def not: Boolean` | Extension methods on `Boolean` mapping to `&&`, `||`, `!=`, `!` |
| `Calc` | `f(x: Double): Double`, `f2(x: Double): Double` | Computes surface gravitational force on mass `x` using `~^` exponentiation |
| `CircularQueue` | `size: Int`, `isEmpty: Boolean`, `isFull: Boolean`, `enqueue(elem: A): this.type`, `+=(elem: A): this.type`, `dequeue(): A`, `dequeueOrNull(): A`, `toString: String` | Strict (`enqueue`, `dequeue`) vs overwriting (`+=`) and nullable (`dequeueOrNull`) queue operations |
| `CommonFunctions` | `id`, `max0` (`Double` and `Int`), `recip`, `sq`, `cb`, `sec`, `csc`, `cot`, `log2`, `pow2`, `pow10`, `ihs`, `logb(b, x)`, `powTo(p)(x)`, `pow_(x: Double, r: Rat): Double`, `lroot(x: Long, y: Long): Long` | Inline scalar mathematical primitives plus rational power and integer $y$-th root |
| `Complex` | Arithmetic (`unary_-`, `negate`, `+`, `plus`, `-`, `minus`, `*`, `times`, `div`, operator `/`), powers (`~^`, `pow`, `↑`, `pow_`), comparisons (`=~`, `≈`, `near_eq`, `compare`, `≠`, `≤`, `≥`, `in`, `∈`, `max`, `min`), geometry (`radius`, `angle`, `polar`, `bar`, `abs`), flags (`isInfinity`, `isNaN`, `isIm`, `isRe`), companion (`apply(String)`, `create(String)`, `signum`, `sqrt`) | Complete complex field arithmetic, total ordering, polar conversion, and string parsing |
| `Coordinates` | `getCentral(c): Double`, `calcAniCoords(): (ListBuffer[(Double, Double)], Double)`, `getCtmCoords(): ListBuffer[(Double, Double)]`, `findNSEW(): Array[Double]`, `dist(p, q): Double` | Projects `(lat, lon)` coordinates via CTM and scales to canvas pixels |
| `Counter` | `reset(value_ : Int = 0): Unit`, `inc(): Int`, `dec(): Int`, `get: Int`, `toString: String` | Pre-increment and pre-decrement counter returning updated value |
| `DoublyLinkedList` | `nodeIterator`, `iterator`, `getAhead(n)`, `getBehind(n)`, `elemAt(n)`, `head`, `headNode`, `last`, `lastNode`, `isEmpty`, `addFirst(elm): Node`, `add(elm, nn = tail_): Node`, `remove(n = head_): Unit`, `clear()`, `toList`, `toString` | O(1) node insertion, removal, and tail-to-head iteration |
| `EasyWriter` | `off()`, `toggle()`, `print(s)`, `println(s)`, `println()`, `write(cbuf, off, len)`, `flush()`, `close()`, `finish()` | Writes text to file or stdout based on mutable `toFile` flag |
| `Fib` | `fib(n: Long): Long`, `min(a: Array[Int], i: Int): Int` | Recursive Fibonacci and recursive prefix minimum |
| `FileReader` | `readFile(fileName, fullPath = false): Int`, `readFileIntoArray(fileName, fullPath = false, limit = -1): Array[String]`, `readFileIter(fileName, fullPath = false): (Iterator[String], BufferedSource)` | Relative-to-`DATA_DIR` or absolute text file ingestion |

### CLI Commands, Scripts, and Input String Formats

| Interface | Invocation or Format | Semantics & Exit Behavior |
| --- | --- | --- |
| sbt compile | `sbt compile` | Compiles Scala 3 and Java sources defined by `build.sbt`; exits `0` on success, non-zero on compile error |
| sbt runner | `sbt "runMain scalation.runCalc 70.0"` | Invokes any `@main` method with typed CLI argument parsing provided by Scala 3 |
| Shell scripts | `runMain`, `build_all.sh`, `open.sh`, `release.sh` | Repository automation for launching mains, full builds, opening HTML docs, and packaging releases |
| BSP protocol | `.bsp/sbt.json` (`xsbt.boot.Boot -bsp`) | Exposes sbt `1.9.6` build targets over Build Server Protocol `2.1.0-M1` to IDEs |
| `Complex.apply(cs)` | `"a+bi"`, `"bi"`, or `"a"` | Splits on `'+'`; if single token ends with `'i'`, sets `re = 0.0` and parses imaginary part; else parses `re` and `im` |
| `Complex.create(cs)` | `"(a, b)"` | Splits on `','`, strips leading `'('` and trailing `')'`, parses `(re, im)` as `Double` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Bounded Ring Buffer (`CircularQueue`)
`CircularQueue` supports two contrasting overflow policies over a single circular array `store` of size `maxSize = cap`:
- `enqueue(elem)` enforces strict capacity, raising `BufferOverflowException` when `nElem == cap`.
- `+=(elem)` acts as a sliding window: when `isFull`, it drops the oldest item by advancing `front` and decrementing `nElem` before writing to the next `rear`.
- `dequeue()` throws `BufferUnderflowException` on empty queues, whereas `dequeueOrNull()` returns `null.asInstanceOf[A]`.

```scala
def enqueue(elem: A): this.type =
  if isFull then throw new BufferOverflowException()
  rear = (rear + 1) % maxSize
  store(rear) = elem
  nElem += 1
  this

def +=(elem: A): this.type =
  if isFull then
    front = (front + 1) % maxSize
    nElem -= 1
  rear = (rear + 1) % maxSize
  store(rear) = elem
  nElem += 1
  this

def dequeue(): A =
  if isEmpty then throw new BufferUnderflowException()
  val elem = store(front)
  front = (front + 1) % maxSize
  nElem -= 1
  elem
```

### 7.2 Geographic-to-Canvas Projection (`Coordinates`)
`Coordinates` converts geographic `(latitude, longitude)` waypoints into screen-space animation coordinates while preserving geometric aspect ratio:
1. Computes a central meridian via `getCentral(coords)` and projects every input coordinate with `LatLong2CTM.latLong2CTMxy` into `cTMCoords` (also importing `LatLong2UTM.latLong2UTMxy`).
2. Computes planar extrema `nsew = findNSEW()` returning `[north, south, east, west, cw, ch]`.
3. Translates every planar point relative to the southwest corner `(w, s) = (nsew(3), nsew(1))`.
4. Chooses uniform scale `scale = if ah / aw <= ch / cw then ah / ch else aw / cw` so the entire bounding box fits inside effective canvas dimensions `(aw, ah)`.
5. Maps each translated point `(x, y)` to screen coordinates `(x * scale + xt, y * -scale + ah + yt)`, inverting the vertical axis because screen `y` increases downward while geographic northing increases upward, and returns `(aniCoords, scale)`.

```scala
def calcAniCoords(): (ListBuffer[(Double, Double)], Double) =
  val (s, w) = (nsew(1), nsew(3))
  val ctmT   = for c <- cTMCoords yield (c._1 - w, c._2 - s)
  val (cw, ch) = (nsew(4), nsew(5))
  val scale  = if (ah / aw) <= (ch / cw) then ah / ch else aw / cw
  val aniCoords = ListBuffer[(Double, Double)]()
  for c <- ctmT do
    aniCoords += ((c._1 * scale + xt, c._2 * -scale + ah + yt))
  (aniCoords, scale)
```

### 7.3 Complex Arithmetic, Ordering, and Principal Square Root (`Complex`)
- **Principal Square Root (`Complex.sqrt`)**: For $c = a + bi$ with modulus $r = \text{c.radius}$ and constant $\text{rr2} = 1 / \sqrt{2}$, computes $\operatorname{Re}(\sqrt{c}) = \text{rr2} \cdot \sqrt{r + a}$ and $\operatorname{Im}(\sqrt{c}) = \text{rr2} \cdot \sqrt{r - a} \cdot \operatorname{signum}(b)$.
- **Signum (`Complex.signum`)**: Lexicographic sign returning `_1` if `re > 0.0`, `_1n` if `re < 0.0`, and `Complex(math.signum(c.im))` when `re == 0.0`.
- **Approximate Equality & Ordering**: `=~`, `≈`, and `near_eq` test numeric proximity within tolerance; `compare` defines a total order compatible with `Ordered[Complex]` and `quickSort`; `in` and `∈` test inclusive membership within a `(min, max)` complex tuple.

### 7.4 Integer Root and Rational Exponentiation (`CommonFunctions`)
- **`lroot(x: Long, y: Long): Long`**: Computes the floor integer $y$-th root $\lfloor x^{1/y} \rfloor$ via Newton-Raphson iteration starting at `r = 1L`. Each step evaluates `q = ((y - 1) * r + x / r~^(y - 1)) / y` and repeats while `q < r`, returning `r` upon monotonic convergence.
- **`pow_(x: Double, r: Rat): Double`**: Evaluates $x^{p/q}$ where `r` has numerator `r.num` and denominator `r.den`. When `x >= 0.0`, computes `pow(x, r.toDouble)`. When `x < 0.0` and `r.den % 2 == 1`, returns `pow(-1, r.num.toDouble) * pow(-x, r.toDouble)`; otherwise returns `Double.NaN` (avoiding complex outputs in real arithmetic).
- **Precision-Safe Elementary Helpers**: `commonFunTest` verifies `expm1(x)` and `log1p(x)` against naive `exp(x) - 1.0` and `log(1.0 + x)` near `x = 1e-10`; `log2(x)` divides `log(x)` by precomputed `log_2`; `sec`, `csc`, `cot` invert `cos`, `sin`, `tan`; `max0` clamps negative values to `0`.

### 7.5 Vehicle-Ordered Doubly Linked List (`DoublyLinkedList`)
- **`addFirst(elm)`**: Allocates `n = Node(elm, null, head_)`. If `head_ != null`, sets `head_.ahead = n`; updates `head_ = n`; if `tail_ == null`, sets `tail_ = n`. Returns `n`.
- **`add(elm, nn = tail_)`**: If `isEmpty || nn == null`, delegates to `addFirst(elm)`; otherwise splices the new node directly behind reference node `nn`, updating `nn.behind` and `tail_` when inserting after `tail_`.
- **`remove(n = head_)`**: Unlinks `n` in O(1) time by wiring `n.ahead.behind = n.behind` (or advancing `head_`) and `n.behind.ahead = n.ahead` (or retreating `tail_`).
- **Iteration**: Both `NodeIterator` and `ListIterator` default their cursor `ns` to `tail_`, iterating in the `ahead` direction toward `head_`, matching rear-to-front traversal of a lane or queue.

### 7.6 File Ingestion, Dual-Sink Output, and HTML Indexing
- **`FileReader`**: Resolves `path = if fullPath then fileName else DATA_DIR + fileName`. `readFileIntoArray` opens a `BufferedSource`, collects lines into an `ArrayBuffer[String]` (stopping early if `limit >= 0`), and closes the source in cleanup. `readFileIter` returns `(Iterator[String], BufferedSource)` for streaming without loading the full file into memory.
- **`EasyWriter`**: Routes `print`, `println`, and `write(cbuf, off, len)` to its backing file `PrintWriter` when `toFile == true` or standard output when toggled via `toggle()` or disabled via `off()`. `redirectOutTest` demonstrates process-wide stdout redirection via `System.setOut` targeting `LOG_DIR + "outfiles" + ⁄ + "stdout"`.
- **`GenIndexHtml.genIndexHtml`**: Starting at `SRC_DIR`, recursively descends directory trees via `recCreate(File)` to generate browsable `index.html` pages, explicitly skipping any directory matching `SKIP = "old"`.
- **Highway Process-Interaction Loop (`.idea/copilotDiffState.xml`)**: In `OneWayVehicle2L`, each spawned `Car` reads its source `subtype`. Mainline vehicles (`subtype == 0`) sample an initial lane (`getLaneRV`), append themselves to the lane's active vehicle list behind `lane.getLast`, traverse highway segments `0 until main_sensors.length - 1` with `Bernoulli(0.8)` lane-change checks (`changeLane`) and `seg.move()` calls under `GippsDynamics`, trigger `main_sensors(seg + 1).jump()`, and optionally branch onto the off-ramp at segment 6 (`Bernoulli(0.8)`) before leaving via `Sink`. Ramp vehicles (`subtype > 0`) traverse their on-ramp, record at `ramp_sensors(rampId).jump()`, merge into rightmost lane `0` at `rampJoinSeg(rampId)` (indices `1`, `2`, `5`), and finish the remaining mainline segments.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Workspace Settings

| Configuration Source | Key Settings | Purpose |
| --- | --- | --- |
| Package constants (`scalation`) | `DATA_DIR`, `LOG_DIR`, `SRC_DIR`, `⁄` (path separator) | Base paths used by `FileReader`, `EasyWriter`, `redirectOutTest`, and `GenIndexHtml` |
| `build.sbt`, `project/build.properties` | Project name, Scala 3 version, sbt launcher version | Primary build configuration for `sbt compile` and `sbt runMain` |
| `.bsp/sbt.json` | `version: "1.9.6"`, `bspVersion: "2.1.0-M1"`, `-Xms100m`, `-Xmx100m` | BSP launcher invoking `xsbt.boot.Boot -bsp` on JDK 23 |
| `.idea/misc.xml`, `.idea/sbt.xml`, `.idea/scala_compiler.xml`, `.idea/scala_settings.xml` | `JDK_23`, module definitions (`scalation.iml`, `scalation.main.iml`, `scalation.test.iml`) | IntelliJ IDEA project, compiler flags, and code style (`.idea/codeStyles/Project.xml`, `.idea/codeStyles/codeStyleConfig.xml`) |
| `where_is_jar.txt`, `.idea/libraries/gson_2_10.xml`, `.idea/libraries/gson_2_11.xml` | Unmanaged library locations and jar references | Documents how external Scala projects copy ScalaTion and third-party jars |

### Error Taxonomy and Edge Cases
- **Queue Overflow and Underflow**: `CircularQueue.enqueue` throws `java.nio.BufferOverflowException` when `nElem == cap`; `CircularQueue.dequeue` throws `java.nio.BufferUnderflowException` when `nElem == 0`. `dequeueOrNull` returns `null.asInstanceOf[A]`, which unboxes to `0`, `0.0`, or `false` if `A` is a JVM primitive value type. Calling `CircularQueue.newBuilder` triggers Scala's unimplemented `???` operator at runtime.
- **BiMap Overwrite Staleness**: `BiMap.apply(k)` and `BiMap.from(v)` throw `NoSuchElementException` for absent entries. Re-inserting an existing key `k` with a new value `v2` leaves the old `v1 -> k` mapping in `back`; a clean reimplementation should remove stale inverse entries on overwrite if strict bijection is required.
- **Numeric and Parsing Boundaries**:
  - `Complex.apply(cs)` splits strictly on `'+'`; inputs with negative imaginary signs (`"2.0-3.0i"`) or whitespace are not handled and throw `NumberFormatException`. `Complex.create(cs)` requires surrounding delimiters `"(a, b)"` and throws on missing commas.
  - `CommonFunctions.pow_(x, r)` returns `Double.NaN` for `x < 0.0` with an even denominator `r.den`; `lroot(x, y)` requires `x >= 1` and `y >= 1` to avoid division by zero.
  - `Bool.and` and `Bool.or` declare strict `y: Boolean` parameters on `inline infix` methods, meaning side-effecting right-hand expressions may evaluate differently from short-circuiting `&&` and `||`.
- **Recursion Depth & Resource Leaks**: `Fib.min` is non-tail-recursive and overflows the JVM stack at 10,024 elements (`fibTest` explicitly tests 10,023 as the upper working bound); `Fib.fib(n)` exhibits exponential time complexity (impractical by `n = 60`). `FileReader.readFileIter` transfers `BufferedSource` ownership to the caller, which must invoke `.close()` to avoid file-descriptor leaks. A JVM fatal crash log (`hs_err_pid31912.log`) is also tracked at the root.
- **Packaging and Deployment**: ScalaTion deploys as a local JVM jar consumed by downstream sbt projects (`README.html` documents copying the built ScalaTion jar and unmanaged dependencies listed in `where_is_jar.txt`, built and packaged via `sbt`, `build_all.sh`, and `release.sh`).

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands
```bash
# Compile all Scala 3 and Java sources via sbt
sbt compile

# Run core foundational test drivers via sbt runMain
sbt "runMain scalation.biMapTest"
sbt "runMain scalation.boolTest"
sbt "runMain scalation.runCalc 70.0"
sbt "runMain scalation.runCalcHelp"
sbt "runMain scalation.circularQueueTest"
sbt "runMain scalation.commonFunTest"
sbt "runMain scalation.complexTest"
sbt "runMain scalation.coordinatesTest"
sbt "runMain scalation.counterTest"
sbt "runMain scalation.doublyLinkedListTest"
sbt "runMain scalation.easyWriterTest"
sbt "runMain scalation.fibTest"
sbt "runMain scalation.readFileTest"
sbt "runMain scalation.genIndexHtml"
sbt "runMain scalation.getterSetterTest"

# Run documented analytics regression tests (per README.html)
sbt "runMain scalation.modeling.simpleRegressionTest"
sbt "runMain scalation.modeling.regressionTest"
```
Repository shell wrappers `build_all.sh`, `runMain`, `open.sh`, and `release.sh` provide scripted automation around these sbt workflows.

### Ordered Reimplementation Steps
1. **Bootstrap Build & Constants**: Create `build.sbt` (Scala 3.3+ on JDK 17–23, Gson `2.11` dependency) and `project/build.properties`, and define `scalation` package-level constants and utilities (`DATA_DIR`, `LOG_DIR`, `SRC_DIR`, path separator `⁄`, `~^` exponentiation extension, `banner`, `time`, `Rat`, `LatLong2CTM`, `LatLong2UTM`).
2. **Implement Math & DSL Primitives**: Build `Bool.scala` (`and`, `or`, `xor`, `not`), `CommonFunctions.scala` (elementary inline helpers, `lroot`, `pow_`), `Complex.scala` (`Fractional`, `Ordered`, polar geometry, `sqrt`, `signum`, string parsers), `Calc.scala`, and `Fib.scala`.
3. **Implement Core Collections & Utilities**: Build `Counter.scala`, `BiMap.scala`, `CircularQueue.scala` (both strict and overwriting ring policies), `DoublyLinkedList.scala` (with `ahead`, `behind`, `NodeIterator`, `ListIterator`), and `GetterSetter.scala`.
4. **Implement Input, Output, and Spatial Utilities**: Build `FileReader.scala` (`readFile`, `readFileIntoArray`, `readFileIter`), `EasyWriter.scala` (dual file and stdout routing), `Coordinates.scala` (CTM projection and vertical-flip canvas scaling), and `GenIndexHtml.scala` (recursive HTML indexer skipping `"old"`).
5. **Implement Higher Domain Packages**: Layer `mathstat`, `random`, `calculus`, `optimization`, `modeling`, `database` (consuming Java `.ser` tables), `dynamics`, `scala2d`, `animation`, and `simulation` (process-interaction actors, `Route`, `Junction`, `Ramp`, `VSource`, `Sink`, `GippsDynamics`), plus `.par` parallel variants.
6. **Verify Against Drivers and Datasets**: Execute every `@main` driver above and validate file parsing and projection against `data/gps_mainline.txt`, `data/15min_US101_N_Willow_to_Marsh_2miles_ML/gps_mainline.txt`, `data/15Min_US101_N_Willow_to_Marsh_Ramps/gps_ramp.txt`, `data/Mainline_VDS_Donald_Doyle/1-401112ML.csv`, `data/Ramps_VDS_Donald_Doyle/1-403157OR.csv`, `data/covid.json`, and the serialized stores in `store/cinema.ser` through `store/studio.ser`.

### Grounded Source Provenance
- **Inspected Source Modules**: `src/main/scala/scalation/BiMap.scala`, `src/main/scala/scalation/Bool.scala`, `src/main/scala/scalation/Calc.scala`, `src/main/scala/scalation/CircularQueue.scala`, `src/main/scala/scalation/CommonFunctions.scala`, `src/main/scala/scalation/Complex.scala`, `src/main/scala/scalation/Coordinates.scala`, `src/main/scala/scalation/Counter.scala`, `src/main/scala/scalation/DoublyLinkedList.scala`, `src/main/scala/scalation/EasyWriter.scala`, `src/main/scala/scalation/Fib.scala`, `src/main/scala/scalation/FileReader.scala`, `src/main/scala/scalation/GenIndexHtml.scala`, `src/main/scala/scalation/GetterSetter.scala`.
- **Inspected Documentation, Build, Config, and Data Assets**: `README.html`, `LICENSE.html`, `build.sbt`, `project/build.properties`, `build_all.sh`, `open.sh`, `release.sh`, `runMain`, `where_is_jar.txt`, `src/index.html`, `hs_err_pid31912.log`, `.bsp/sbt.json`, `.idea/misc.xml`, `.idea/copilotDiffState.xml`, `.idea/sbt.xml`, `.idea/scala_compiler.xml`, `.idea/scala_settings.xml`, `.idea/codeStyles/Project.xml`, `.idea/codeStyles/codeStyleConfig.xml`, `.idea/libraries/gson_2_10.xml`, `.idea/libraries/gson_2_11.xml`, `.idea/libraries/inc_compile_3.xml`, `.idea/libraries/sbt__scala_sdk_3_6_3.xml`, `.idea/libraries/scala3_library_3_3_6_3.xml`, `.idea/libraries/scala3_library_3_3_6_4.xml`, `.idea/libraries/scala_library_2_13_15.xml`, `.idea/libraries/scala_library_2_13_16.xml`, `.idea/libraries/scalation_3_0_1_0_SNAPSHOT.xml`, `.idea/modules/scalation_2.0/scalation.iml`, `.idea/modules/scalation_2.0/scalation.main.iml`, `.idea/modules/scalation_2.0/scalation.test.iml`, `old/README.html.bak`, `old/README.html.bak2`, `old/build.sbt.bak`, `old/build.sbt.bak2`, `old/build.sbt.bak3`, `old/build_all.sh`, `data/covid.json`, `data/covid_19_weekly.csv.bak`, `data/covid_19_weekly.csv.bak2`, `data/gps_mainline.txt`, `data/15min_US101_N_Willow_to_Marsh_2miles_ML/gps_mainline.txt`, `data/15Min_US101_N_Willow_to_Marsh_Ramps/gps_ramp.txt`, `data/Mainline_VDS_Donald_Doyle/1-401112ML.csv`, `data/Mainline_VDS_Donald_Doyle/2-401104ML.csv`, `data/Mainline_VDS_Donald_Doyle/3-400712ML.csv`, `data/Ramps_VDS_Donald_Doyle/1-403157OR.csv`, `data/Ramps_VDS_Donald_Doyle/2-403108OR.csv`, `store/cinema.ser`, `store/movie.ser`, `store/movieExec.ser`, `store/movieStar.ser`, `store/po_line.ser`, `store/product.ser`, `store/professor.ser`, `store/professor2.ser`, `store/purchase.ser`, `store/starsIn.ser`, `store/studio.ser`.
- **Inspected Primary Symbols**: `BiMap`, `BiMap.put`, `BiMap.apply`, `BiMap.from`, `BiMap.contains`, `biMapTest`, `and`, `or`, `xor`, `not`, `boolTest`, `f2`, `runCalc`, `runCalcHelp`, `CircularQueue`, `CircularQueue.size`, `CircularQueue.newBuilder`, `CircularQueue.isEmpty`, `CircularQueue.isFull`, `CircularQueue.enqueue`, `CircularQueue.dequeue`, `CircularQueue.dequeueOrNull`, `CircularQueue.toString`, `circularQueueTest`, `id`, `max0`, `recip`, `sq`, `cb`, `sec`, `csc`, `cot`, `log2`, `lroot`, `pow2`, `pow10`, `pow_`, `powTo`, `ihs`, `logb`, `commonFunTest`, `Complex`, `Complex.isInfinity`, `Complex.isNaN`, `Complex.unary_-`, `Complex.negate`, `Complex.plus`, `Complex.minus`, `Complex.times`, `Complex.div`, `Complex.pow`, `Complex.pow_`, `Complex.near_eq`, `Complex.radius`, `Complex.angle`, `Complex.polar`, `Complex.bar`, `Complex.abs`, `Complex.max`, `Complex.min`, `Complex.isIm`, `Complex.isRe`, `Complex.compare`, `Complex.in`, `Coordinates`, `Coordinates.getCentral`, `Coordinates.calcAniCoords`, `Coordinates.getCtmCoords`, `Coordinates.findNSEW`, `Coordinates.dist`, `coordinatesTest`, `coordinatesTest2`, `coordinatesTest3`, `coordinatesTest4`, `Counter`, `Counter.reset`, `Counter.inc`, `Counter.dec`, `Counter.get`, `Counter.toString`, `counterTest`, `DoublyLinkedList`, `DoublyLinkedList.Node`, `DoublyLinkedList.NodeIterator`, `DoublyLinkedList.nodeIterator`, `DoublyLinkedList.getAhead`, `DoublyLinkedList.getBehind`, `DoublyLinkedList.ListIterator`, `DoublyLinkedList.iterator`, `DoublyLinkedList.elemAt`, `DoublyLinkedList.head`, `DoublyLinkedList.headNode`, `DoublyLinkedList.last`, `DoublyLinkedList.lastNode`, `DoublyLinkedList.isEmpty`, `DoublyLinkedList.addFirst`, `DoublyLinkedList.add`, `DoublyLinkedList.remove`, `DoublyLinkedList.clear`, `DoublyLinkedList.toList`, `doublyLinkedListTest`, `doublyLinkedListTest2`, `redirectOutTest`, `EasyWriter`, `EasyWriter.off`, `EasyWriter.toggle`, `EasyWriter.print`, `EasyWriter.println`, `EasyWriter.write`, `EasyWriter.flush`, `EasyWriter.close`, `EasyWriter.finish`, `easyWriterTest`, `fib`, `fibTest`, `readFile`, `readFileIntoArray`, `readFileIter`, `readFileTest`, `readFileTest2`, `genIndexHtml`, `width`, `SetterOnly`, `SetterOnly.setLength`, `getterSetterTest`.
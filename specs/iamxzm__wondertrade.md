# iamxzm/wondertrade — Reimplementation Specification

- **Rank**: 97
- **Repository**: `iamxzm/wondertrade`
- **URL**: https://github.com/iamxzm/wondertrade
- **Commit / Snapshot**: `ea0690e65db59f399baaddc83438fb2336830fed` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`iamxzm/wondertrade` is a snapshot of **WonderTrader**, an institutional-grade quantitative trading framework implemented primarily in C and C++ under the MIT license. It addresses end-to-end algorithmic trading across all asset classes and markets, spanning real-time market data ingestion, cleaning, memory-mapped storage, historical backtesting, live portfolio execution, and multi-layer risk control.

Core capabilities include:
- **Three strategy engines**: synchronous event-plus-time **CTA**, asynchronous scheduled **SEL** (multi-factor and stock selection), and low-latency event-driven **HFT** (ticks and Level-2 order book streams).
- **Signal-execution decoupling**: strategies output target positions into isolated per-strategy contexts with independent theoretical accounting; the portfolio layer nets positions across strategies and dispatches orders via pluggable execution units in dedicated threads.
- **1+N market data and execution topologies**: a standalone `QuoteFactory` daemon broadcasts cleaned ticks over UDP to multiple strategy portfolios, while one base portfolio scales target volumes across multiple trading accounts with independent risk controls.
- **Unified C-ABI backtest and live facades**: C-compatible Porter libraries expose core engines to external languages.

**Explicit non-goals**: The Python application framework (`wtpy`) and its web monitoring console (`WtMonSvr`), remote auto-deployment, and online graphical backtest analytics live in a separate companion project (`https://github.com/wondertrader/wtpy`). This repository provides no built-in HTTP REST API server.

## 2. Tech Stack, Runtime, and Dependencies

The codebase totals ~9.07 MB across 742 files: 309 C files (4.52 MB), 189 C++ files (4.49 MB), 46 CMake files (53 KB), 7 Bash scripts, and 1 Dockerfile. It targets Linux (UNIX-like OS via CMake and GCC or Clang) and Windows (Win32 and x64 via Visual Studio 2017, solution format 12.00, `VisualStudioVersion = 15.0.28307.1169`).

| Dependency or Tool | Version or Variant | Role in System | Source Evidence |
| --- | --- | --- | --- |
| CMake | `>= 2.6` | Cross-platform build graph (`PROJECT(WTSOtp)`, `PROJECT(WTSDemo)`) | `src/CMakeLists.txt`, `demos/CMakeLists.txt` |
| Visual Studio MSBuild | VS 15 (2017) | Windows Win32 and x64 `Debug` and `Release` builds | `src/WonderTrader.sln`, `demos/WTSDemo.sln` |
| Boost (`asio`, `filesystem`) | External (`mydeps`) | Async IO event loop (`boost::asio::io_service`) and binary path resolution | `src/QuoteFactory/main.cpp`, `docker/Dockerfile` |
| RapidJSON | External | JSON parsing into `WTSVariant` configuration trees | `src/QuoteFactory/main.cpp` |
| `tsl` `robin_map` and `robin_set` | Vendored (`FasterLibs`) | Open-addressed hash sets (`faster_hashset`) for hot-path lookups | `src/Includes/FasterDefs.h`, `src/Includes/IBaseDataMgr.h` |
| Broker Trading SDKs | CTP (`CThostFtdcTraderSpi`), CTP Mini, CTP Opt, Femas, iTap, XTP | Native market data parser, contract loader, and order execution channels | `src/CTPLoader/TraderSpi.h`, `src/CTPOptLoader/TraderSpi.h`, `src/CMakeLists.txt` |
| MongoDB C and C++ Drivers | `mongo-c-driver-1.20.0`, `mongo-cxx-driver-r3.6.6` | Optional `bsoncxx` and `mongocxx` database bindings in container builds | `docker/Dockerfile`, `docker/install_mongo.sh`, `docker/install_mongocxx.sh` |
| System Native Libraries | `zlib1g-dev`, `libssl-dev`, `libsasl2-dev`, `ca-certificates` | Compression, TLS, and SASL prerequisites for storage and drivers | `docker/Dockerfile` |
| Storage Backends | POSIX and Win32 `mmap` (`.dsb` files), optional MySQL | Zero-copy real-time persistence and optional research DB storage | `README.md`, `src/TestDtPorter/main.cpp` |
| Docs Toolchain | GitBook `3.2.3`, Jekyll `jekyll-theme-cayman` | Static Chinese documentation site generation | `docs/book.json`, `docs/_config.yml` |

## 3. Architecture, Directory Layout, and Module Structure

The architecture separates **Shared Interfaces and Utilities**, **DataKit (Market Data Plane)**, **Live Trading Engine (`WtCore`)**, **Backtesting Engine (`WtBtCore`)**, **Pluggable Broker and Strategy Factories**, **C-ABI Porters and Messaging**, and **Demo Plugins**.

| Layer | Logical Modules | Responsibility | Grounded Paths |
| --- | --- | --- | --- |
| Public Headers & Crash Diagnostics | `Includes`, `Common`, `Share` | Abstract plugin interfaces, zero-copy slice contracts, hash typedefs, Windows minidump (`CMiniDumper`) | `src/Includes/CtaStrategyDefs.h`, `src/Includes/ExecuteDefs.h`, `src/Includes/FasterDefs.h`, `src/Includes/HftStrategyDefs.h`, `src/Includes/IBaseDataMgr.h`, `src/Includes/ICtaStraCtx.h`, `src/Includes/IDataFactory.h`, `src/Includes/IDataManager.h`, `src/Includes/IDataReader.h`, `src/Includes/IDataWriter.h`, `src/Includes/IExpFactory.h`, `src/Common/mdump.h`, `src/WonderTrader.sln` |
| Core Utilities & Tools | `WTSUtils`, `WTSTools` | Signal hooks (`install_signal_hooks`), logger (`WTSLogger`), base metadata (`WTSBaseDataMgr`), dominant contract rules (`WTSHotMgr`) | `src/WTSUtils/CMakeLists.txt`, `src/WTSTools/CMakeLists.txt` |
| Contract Loaders | `CTPLoader`, `CTPOptLoader`, `MiniLoader` | Fetch exchange contract definitions via CTP, CTP Options, and CTP Mini fronts (`CTraderSpi`) | `src/CTPLoader/CMakeLists.txt`, `src/CTPLoader/TraderSpi.h`, `src/CTPOptLoader/CMakeLists.txt`, `src/CTPOptLoader/TraderSpi.h`, `src/MiniLoader/CMakeLists.txt` |
| Market Data Parsers | `ParserCTP`, `ParserCTPMini`, `ParserCTPOpt`, `ParserFemas`, `ParseriTap`, `ParserXTP`, `ParserUDP` | Broker quote feed adapters plus UDP receiver (`ParserUDP`) for 1+N local quote distribution | `src/ParserCTP/CMakeLists.txt`, `src/ParserCTPMini/CMakeLists.txt`, `src/ParserCTPOpt/CMakeLists.txt`, `src/ParserFemas/CMakeLists.txt`, `src/ParseriTap/CMakeLists.txt`, `src/ParserXTP/CMakeLists.txt`, `src/ParserUDP/CMakeLists.txt` |
| DataKit Storage & Serving | `WtDataWriter`, `WtDataReader`, `WtDtCore`, `WtDtHelper`, `WtDtPorter`, `WtDtServo`, `QuoteFactory` | Tick and bar persistence, `mmap` reads, bar resampling, UDP broadcast (`UDPCaster`), session state monitoring (`StateMonitor`) | `src/WtDataWriter/CMakeLists.txt`, `src/WtDataReader/CMakeLists.txt`, `src/QuoteFactory/CMakeLists.txt`, `src/QuoteFactory/main.cpp`, `src/CMakeLists.txt` |
| Order Gateways | `TraderCTP`, `TraderCTPMini`, `TraderCTPOpt`, `TraderFemas`, `TraderiTap`, `TraderXTP`, `TraderMocker` | Broker order routing plugins (`ITraderApi`, `ITraderSpi`) and simulated execution gateway (`TraderMocker`) | `src/TraderCTP/CMakeLists.txt`, `src/TraderCTPMini/CMakeLists.txt`, `src/TraderCTPOpt/CMakeLists.txt`, `src/TraderFemas/CMakeLists.txt`, `src/TraderiTap/CMakeLists.txt`, `src/TraderXTP/CMakeLists.txt`, `src/TraderMocker/CMakeLists.txt` |
| Live Core, Risk & Execution | `WtCore`, `WtExeFact`, `WtRiskMonFact`, `WtExecMon`, `WtCtaStraFact`, `WtRunner`, `WtPorter` | CTA, SEL, and HFT live engines, execution units, risk monitors, standalone runner, and C-ABI live export | `src/WtCore/CMakeLists.txt`, `src/WtCtaStraFact/CMakeLists.txt`, `src/WtRunner/main.cpp`, `src/CMakeLists.txt` |
| Backtesting Suite | `WtBtCore`, `WtBtPorter`, `WtBtRunner`, `BackTest` | Unified C++ backtesting simulator, C-ABI backtest export, CLI runner, and HFT C++ bridge header | `src/WtBtCore/CMakeLists.txt`, `src/WtBtPorter/CMakeLists.txt`, `src/WtBtRunner/CMakeLists.txt`, `src/BackTest/backtest.h` |
| Messaging & Harnesses | `WtMsgQue`, `TestPorter`, `TestDtPorter`, `TestMQ`, `TraderTester` | IPC and TCP pub-sub message queue and interactive verification executables | `src/TestPorter/CMakeLists.txt`, `src/TestDtPorter/main.cpp`, `src/TestMQ/main.cpp`, `src/TraderTester/main.cpp`, `src/CMakeLists.txt` |
| Demo Plugin Factories | `WtCtaStraFact`, `WtExeFact`, `WtHftStraFact`, `WtSelStraFact` | Reference DualThrust CTA, Simple and TWAP execution units, HFT demo, and minute-frequency SEL strategy factories | `demos/CMakeLists.txt`, `demos/WTSDemo.sln`, `demos/README.md`, `demos/WtCtaStraFact/CMakeLists.txt`, `demos/WtExeFact/CMakeLists.txt`, `demos/WtHftStraFact/CMakeLists.txt`, `demos/WtSelStraFact/CMakeLists.txt` |

## 4. Entry Points and Execution Flow

Six distinct runtime entry points and integration harnesses define how the system boots and runs:

1. **Live Trading Engine (`src/WtRunner/main.cpp`)**:
   - Enables Windows crash dump capture via `CMiniDumper::Enable("WtRunner.exe", true)`.
   - Instantiates `WtRunner`, calls `runner.init()`, loads portfolio, channel, parser, and strategy configuration via `runner.config("config.json")`, and enters the blocking event loop via `runner.run(false)`.
2. **Market Data Daemon (`src/QuoteFactory/main.cpp`)**:
   - Initializes logging (`WTSLogger::init()`), Windows console close hook (`ConsoleCtrlhandler`), crash dumper (`QuoteFactory.exe`), and POSIX signal hooks (`install_signal_hooks`).
   - `initialize()` registers the binary directory (`WtHelper::set_module_dir(getBinDir())`), parses `QFConfig.json` into a `WTSVariant`, enforces a Windows single-instance named event check when `id` is set, loads `basefiles` (`session`, `commodity`, `contract`, `holiday` into `g_baseDataMgr`; `hot`, `second` into `g_hotMgr`), initializes `g_udpCaster`, `g_dataMgr` (`initDataMgr`), `g_stateMon` (`statemonitor.json`), and active parser adapters (`initParsers`), then releases `config`.
   - Posts an async task to `g_asyncIO` that executes `g_parsers.run()`, sleeps 5 ms, and calls `g_stateMon.run()`. Main thread blocks in `g_asyncIO.run()` kept alive by `boost::asio::io_service::work`.
3. **DataKit Porter and Resampler Harness (`src/TestDtPorter/main.cpp`)**:
   - `main()` calls `test_porter()`, invoking `WtDtPorter` C exports `initialize("dtcfg.json", "logcfgdt.json")` and `start()`.
   - `testDtHelper()` demonstrates offline `.dsb` bar resampling via `resample_bars("IC2009.dsb", on_get_bar, on_bar_cnt, 202001010931, 202009181500, "m1", 5, session_str, on_log)`.
4. **Message Queue Harness (`src/TestMQ/main.cpp`)**:
   - Registers log callback via `regiter_callbacks(on_log)`, instantiates a subscriber via `create_client(..., on_message)`, invokes `start_client(cid)`, filters incoming topics in `on_message` (ignoring `BT_LOG`, printing `BT_GETBAR`), and blocks on `getchar()`.
5. **Interactive Broker Gateway Tester (`src/TraderTester/main.cpp`)**:
   - Loads `config.ini` from `getBaseFolder()`, populates `g_bdMgr`, dynamically loads a broker DLL (`LoadLibrary`, `GetProcAddress` for `createTrader`), binds `TraderSpi`, connects, logs in on `WTE_Connect`, and executes fund, order, trade, position, settlement, limit order, market order, and cancel operations synchronized by `g_mtxOpt` and `g_condOpt`.
6. **HFT Backtest Wrapper (`src/BackTest/backtest.h`)**:
   - `init(const char* stdcode, int count)` dynamically loads `WtBtPorter.dll` (Windows) or `libWtBtPorter.so` (Linux) via `DLLHelper::load_library`, normalizes `stdcode` with `.HOT`, registers 11 HFT callbacks via `register_hft_callbacks`, creates the HFT mocker (`init_hft_mocker("test", true)`), and initializes the backtester (`init_backtest("logcfg.json", true)`).

```text
[QuoteFactory] -> QFConfig.json -> ParserAdapterMgr -> DataManager (mmap writer)
                                                    -> UDPCaster (1+N broadcast)
                                                         |
[WtRunner]     -> config.json   -> ParserUDP ----------->+-> WtCore (CTA, SEL, HFT)
                                                             -> Signal Netting -> ExecuteUnit -> Trader*
[WtBtCore]     -> .dsb History  -> IDataReader -------------> Strategy Mocker -> WtBtPorter callbacks
```

## 5. Core Data Models, Schemas, and State

### Market Data Structs and Zero-Copy Slices

Market events use flat POD structures in `WTSStruct` and `WTSDataDef` wrapped by reference-counted data classes (`WTSTickData`, `WTSOrdDtlData`, `WTSOrdQueData`, `WTSTransData`) and contiguous memory-mapped slice views (`WTSKlineSlice`, `WTSTickSlice`, `WTSOrdQueSlice`, `WTSOrdDtlSlice`, `WTSTransSlice`) to avoid copying during strategy reads. `src/BackTest/backtest.h` defines mirror C++ structs and enums for external HFT consumers:

```cpp
enum BSDirectType { Buy, Sell, /* Borrow, Lend mapped from BDT_* */ };
enum TransType { Match, TCancel /* mapped from TT_Match, TT_Cancel */ };
enum OrdDetailType { /* order detail categories */ };

struct BarStruct {
    uint32_t date; uint32_t time;
    double open, high, low, close, settle, money, vol, hold;
};
struct TickStruct {
    char exchg[16]; char code[32];
    double price, open, high, low, settle_price, upper_limit, lower_limit;
    double total_volume, volume, total_turnover, turn_over, open_interest;
};
struct OrdDtlStruct {
    char exchg[16]; char code[32];
    uint32_t trading_date, action_date, action_time; uint64_t index;
    BSDirectType side; /* plus price, volume, order type */
};
struct OrdQueStruct {
    char exchg[16]; char code[32];
    uint32_t trading_date, action_date, action_time; BSDirectType side;
};
struct TransStruct {
    char exchg[16]; char code[32];
    uint32_t trading_date, action_date, action_time; uint64_t index; TransType ttype;
};
```

### Metadata, Containers, and Configuration Schemas

| Symbol | Underlying Type or Definition | Role | Source File |
| --- | --- | --- | --- |
| `ContractSet` | `faster_hashset<std::string>` | Fast lookup set of contract identifiers | `src/Includes/IBaseDataMgr.h` |
| `HolidaySet` | `faster_hashset<uint32_t>` | `YYYYMMDD` trading holiday set | `src/Includes/IBaseDataMgr.h` |
| `CodeSet` | `faster_hashset<std::string>` | Subscribed or persisted instrument code set | `src/Includes/IDataWriter.h` |
| `TradingDayTpl` | `struct _TradingDayTpl` | Trading day calendar template definition | `src/Includes/IBaseDataMgr.h` |
| `OrderIDs`, `OrderMap` | `std::vector<uint32_t>`, `WTSMap<uint32_t>` | Local execution order ID list and active order registry | `src/Includes/ExecuteDefs.h` |
| `WTSObjectMap` | `WTSHashMap<std::string>` | Broker order ID to `WTSOrderInfo` registry (`m_mapOrds`) | `src/TraderTester/main.cpp` |
| `WTSVariant` | Reference-counted JSON-like tree | Hierarchical runtime config (`createObject`, `retain`, `release`, `get`, `getBoolean`, `getCString`, `size`) | `src/QuoteFactory/main.cpp`, `src/Includes/ExecuteDefs.h` |
| `WTSSessionInfo`, `WTSCommodityInfo`, `WTSContractInfo` | Base metadata objects | Exchange session windows, tick size, multiplier, and contract mapping | `src/Includes/IBaseDataMgr.h`, `src/Includes/IDataFactory.h` |
| `WTSExpressParams`, `WTSExpressData`, `WTSHisTrendData` | Indicator and trend containers | Expression evaluation inputs, outputs, and historical trend series | `src/Includes/IExpFactory.h` |

Trading session JSON schema (grounded in `src/TestDtPorter/main.cpp`) and `QFConfig.json` top-level structure (grounded in `src/QuoteFactory/main.cpp`):

```json
{
  "name": "Stock0930",
  "offset": 0,
  "auction": { "from": 929, "to": 930 },
  "sections": [
    { "from": 930, "to": 1130 },
    { "from": 1300, "to": 1500 }
  ]
}
```

```json
{
  "id": "optional_singleton_event_name",
  "basefiles": {
    "session": "sessions.json", "commodity": "commodities.json",
    "contract": "contracts.json", "holiday": "holidays.json",
    "hot": "hots.json", "second": "seconds.json"
  },
  "broadcaster": { },
  "writer": { },
  "parsers": [ { "id": "parser1", "active": true } ]
}
```

### State Invariants

- **Reference-counted memory ownership**: `WTSVariant`, `WTSParams`, `WTSOrderInfo`, and slice containers use manual reference counting (`retain()` on capture, `release()` on teardown); every `WTSVariant::createObject()` must be paired with `release()`.
- **Isolated theoretical strategy state**: Each `ICtaStraCtx` instance owns an isolated theoretical position book (enumerated via `FuncEnumCtaPosCallBack`) and persistent string key-value storage (`stra_save_user_data`, `stra_load_user_data`), independent of actual broker fills.
- **Standardized continuous contract keys**: Dominant contracts append `.HOT` (e.g., `code += ".HOT"` in `src/BackTest/backtest.h`), resolved to physical front-month contracts via `IHotMgr` (`loadHots`, `loadSeconds`).
- **Live order liveness invariant**: `TraderSpi` inserts orders into `m_mapOrds` only when `orderInfo->getOrderState() != WOS_Canceled` and `strlen(orderInfo->getOrderID()) > 0`, and during `onRspOrders` clears and repopulates only entries where `ordInfo->isAlive()` holds.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This core repository does not implement HTTP routes; external integration occurs through **C-ABI Porter shared libraries**, **dynamically loaded C++ plugin factories**, **UDP and IPC or TCP sockets**, and **native CLI binaries**.

### C-ABI Porter and Helper Interfaces

| Library | Function or Callback Signature | Semantics | Source Evidence |
| --- | --- | --- | --- |
| `WtBtPorter` | `register_hft_callbacks(on_init, on_tick, on_bar, cbChnl, cbOrd, cbTrd, cbEntrust, cbOrdDtl, cbOrdQue, cbTrans, on_session_event)` | Registers all 11 HFT backtest event callbacks | `src/BackTest/backtest.h` |
| `WtBtPorter` | `init_hft_mocker(const char* name, bool tickHook)` | Instantiates an HFT strategy simulator context (`CtxHandler`) | `src/BackTest/backtest.h` |
| `WtBtPorter` | `init_backtest(const char* logProfile, bool isFile)` | Initializes backtest logging and runtime state | `src/BackTest/backtest.h` |
| `WtBtPorter` | `Hft_Buy`, `Hft_Sell`, `Hft_Cancel`, `Hft_Cancel_All` | Wrapper calls submitting or canceling HFT orders by `stdCode`, `price`, `qty`, `userTag`, or `localid` | `src/BackTest/backtest.h` |
| `WtDtPorter` | `initialize(const char* cfgFile, const char* logCfg)`, `start()` | Boots DataKit recorder and broadcaster from C-ABI host | `src/TestDtPorter/main.cpp` |
| `WtDtHelper` | `resample_bars(barFile, on_get_bar, on_bar_cnt, fromTime, endTime, period, times, sessionJson, on_log)` | Streams resampled `WTSBarStruct` bars from binary `.dsb` files | `src/TestDtPorter/main.cpp` |
| `WtMsgQue` | `regiter_callbacks(on_log)` | Registers MQ log handler (`id`, `message`, `bServer`); note exact spelling without `s` | `src/TestMQ/main.cpp` |
| `WtMsgQue` | `create_client(url, on_message)`, `subscribe_topic(cid, topic)`, `start_client(cid)` | Connects subscriber to an `ipc://` socket endpoint or `tcp://127.0.0.1:8080` and receives `(id, topic, data, dataLen)` | `src/TestMQ/main.cpp` |
| `WtMsgQue` | `create_server(url)`, `publish_message(sid, topic, data, len)` | Publishes topic-framed payloads to subscribers | `src/TestMQ/main.cpp` |

### Dynamic Plugin Factory Contracts

| Plugin Domain | Interface Class | Exported C Factory Symbols | Source File |
| --- | --- | --- | --- |
| CTA Strategy | `ICtaStrategyFact`, `CtaStrategy` | `FuncCreateStraFact`, `FuncDeleteStraFact`, `FuncEnumStrategyCallback` | `src/Includes/CtaStrategyDefs.h` |
| HFT Strategy | `IHftStrategyFact`, `HftStrategy` | `FuncCreateHftStraFact`, `FuncDeleteHftStraFact`, `FuncEnumHftStrategyCallback` | `src/Includes/HftStrategyDefs.h` |
| Execution Unit | `IExecuterFact`, `ExecuteUnit`, `ExecuteContext` | `FuncCreateExeFact`, `FuncDeleteExeFact`, `FuncEnumUnitCallback` | `src/Includes/ExecuteDefs.h` |
| Data Writer | `IDataWriter`, `IDataWriterSink` | `FuncDeleteWriter` (`void(*)(otp::IDataWriter*&)`) | `src/Includes/IDataWriter.h` |
| Trader Gateway | `ITraderApi`, `ITraderSpi` | `createTrader` (`FuncCreateTrader` via `GetProcAddress`) | `src/TraderTester/main.cpp` |

### CLI Executables and Network Protocols

| Executable or Channel | Input Config or Endpoint | Protocol and Lifecycle Behavior | Source Evidence |
| --- | --- | --- | --- |
| `QuoteFactory` | `QFConfig.json`, `statemonitor.json` | Connects active market parsers, writes local `mmap` storage, broadcasts ticks via `UDPCaster`; exits `0` on duplicate Windows instance | `src/QuoteFactory/main.cpp` |
| `WtRunner` | `config.json` | Runs live portfolio engine synchronously (`runner.run(false)`) and exits `0` on clean shutdown | `src/WtRunner/main.cpp` |
| `TraderTester` | `config.ini` | Connects single broker DLL via `TraderSpi`; exits early (`g_exitNow = true`) on connect or login failure | `src/TraderTester/main.cpp` |
| `UDPCaster` and `ParserUDP` | Configured UDP host and port | 1+N local quote broadcast from `QuoteFactory` to multiple strategy runners without per-client broker connections | `README.md`, `src/QuoteFactory/main.cpp`, `src/ParserUDP/CMakeLists.txt` |
| Broker Gateways | Configured broker `front` URI | Native CTP, CTP Mini, CTP Opt, Femas, iTap, and XTP TCP sessions | `src/TraderTester/main.cpp`, `src/CMakeLists.txt` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. QuoteFactory Boot, Data Ingestion, and 1+N Broadcast

`QuoteFactory` centralizes market data cleaning and distribution on a single `boost::asio::io_service` event loop (`g_asyncIO`), decoupling exchange connections from downstream trading runners:

```cpp
void run_quote_factory() {
    WTSLogger::init();
    install_signal_hooks(log_error);
    WtHelper::set_module_dir(getBinDir());
    WTSVariant* cfg = parse_json_to_variant("QFConfig.json");
    enforce_windows_singleton_event(cfg->getCString("id"));
    load_basefiles(cfg->get("basefiles"), g_baseDataMgr, g_hotMgr);
    g_udpCaster.init(cfg->get("broadcaster"), &g_baseDataMgr, &g_dataMgr);
    g_dataMgr.init(cfg->get("writer"), &g_baseDataMgr, &g_stateMon, &g_udpCaster);
    g_stateMon.initialize("statemonitor.json", &g_baseDataMgr, &g_dataMgr);
    for (WTSVariant* item : cfg->get("parsers")) {
        if (!item->getBoolean("active")) continue;
        auto adapter = make_adapter(&g_baseDataMgr, &g_dataMgr);
        adapter->init(item->getCString("id"), item);
        g_parsers.addAdapter(item->getCString("id"), adapter);
    }
    cfg->release();
    g_asyncIO.post([] {
        g_parsers.run();
        sleep_ms(5);
        g_stateMon.run();
    });
    boost::asio::io_service::work keep_alive(g_asyncIO);
    g_asyncIO.run();
}
```

When ticks arrive at a `ParserAdapter`, `g_dataMgr` validates trading-session status via `g_stateMon`, persists ticks and bars to `mmap` files via `IDataWriter`, and broadcasts normalized frames over UDP via `g_udpCaster`. `ParserUDP` inside each `WtRunner` subscribes to this stream so N portfolios consume identical ticks simultaneously.

### 2. Multi-Engine Strategy Dispatch and Zero-Copy Data Slicing

- **CTA Engine (`CtaStrategy`, `ICtaStraCtx`)**: Event-plus-time synchronous execution. The engine fires `on_init`, `on_session_begin(ctx, uTDate)`, `on_tick(ctx, stdCode, newTick)`, `on_bar(ctx, stdCode, period, newBar)`, scheduled bar-close recomputations `on_schedule(ctx, uDate, uTime)` followed by `on_schedule_done`, and `on_session_end`. Contexts notify `on_tick_updated` and serve zero-copy slices through `IDataManager`: `get_kline_slice(stdCode, period, times, count, etime)` and `get_tick_slice(stdCode, count, etime)`.
- **SEL Engine (`demos/WtSelStraFact/CMakeLists.txt`, `README.md`)**: Asynchronous time-driven scheduling supporting intraday, daily, weekly, and monthly triggers. Suited for high-latency cross-sectional factor computation over thousands of equities without blocking market-data ingestion or order routing threads.
- **HFT Engine (`HftStrategy`, `IHftStraCtx`)**: Purely event-driven low-latency dispatch delivering ticks plus Level-2 streams via `on_order_queue`, `on_order_detail`, and `on_transaction`, paired with `IDataManager` slice queries (`get_order_queue_slice`, `get_order_detail_slice`, `get_transaction_slice`, `grab_last_tick`) and direct order commands (`Hft_Buy`, `Hft_Sell`, `Hft_Cancel`, `Hft_Cancel_All`).

### 3. Signal-Execution Decoupling, Position Netting, and 1+N Account Scaling

1. **Theoretical signal capture**: Strategies declare target positions rather than raw exchange orders; theoretical positions and performance are recorded per strategy inside `ICtaStraCtx`.
2. **Portfolio netting**: For each instrument, the portfolio sums target positions across all member strategies into a single net target position, preventing internal self-crossing and reducing margin and commission expenses.
3. **1+N account scaling**: A portfolio defines base capital (`BaseCapital`) and unit strategy lots. Account `k` applies a volume multiplier computed as `AccountCapital` divided by `BaseCapital`, scaled by the account's relative drawdown tolerance ratio, with independent risk rules per account.
4. **Execution unit handoff**: Net scaled target positions pass across a thread boundary to an `ExecuteUnit` (e.g., Simple or TWAP from `demos/WtExeFact/CMakeLists.txt`). `ExecuteUnit::init(ctx, stdCode, cfg)` binds an `ExecuteContext` supporting `registerTimer(stdCode, elapse)` for timed order slicing and chasing, plus `clear_all_position(stdCode)` for emergency liquidation.
5. **Clutch risk disengagement**: When portfolio drawdown, channel compliance flow limits (total cancels, short-window order and cancel rate limits), account drawdown, or manual emergency overrides trigger, the risk monitor opens the clutch—halting order execution while allowing strategies to keep computing theoretical signals and PnL.

### 4. Trader Gateway State Machine and Backtest Struct Marshaling

In `src/TraderTester/main.cpp`, `TraderSpi` implements an async-callback to synchronous-caller coordination loop guarded by `g_mtxOpt` and `g_condOpt`:

```text
INIT -> loadLibrary(module) -> createTrader -> registerSpi -> init(params) -> connect()
  |-- handleEvent(WTE_Connect, ec == 0) --> login(user, pass, "")
  |     |-- onLoginResult(true, date)   --> m_bLogined = true; notify(g_condOpt)
  |     |-- onLoginResult(false, msg)   --> g_exitNow = true; notify(g_condOpt)
  |-- handleEvent(WTE_Connect, ec != 0) --> g_exitNow = true; notify(g_condOpt)
  |-- onPushOrder(ord)  --> if !WOS_Canceled && non-empty ID: insert into m_mapOrds; notify
  |-- onRspPosition(ay) --> if g_riskAct && totalPos > 0: add code to g_blkList
  |-- onTraderError(e)  --> on WEC_ORDERCANCEL or WEC_ORDERINSERT: log; notify(g_condOpt)
```

For offline bar resampling (`src/TestDtPorter/main.cpp`), `resample_bars` reads raw `.dsb` bars within `[fromTime, endTime]`, aligns bar boundaries to the `auction` and `sections` windows and `offset` defined in the `WTSSessionInfo` JSON string, aggregates `period` by multiplier `times` (e.g., `"m1"` by `5`), reports total bar count via `on_bar_cnt`, and streams results via `on_get_bar(..., isLast)`. In `src/BackTest/backtest.h`, `BarStrTras`, `TickStrTras`, `OrdStrTrans`, `OrdQueSTras`, and `TranstrTras` translate internal `WTS*Struct` pointers into external bridge structs, mapping side enums (`BDT_Buy`, `BDT_Sell`, `BDT_Borrow`) and transaction types (`TT_Match`, `TT_Cancel`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Files and Environment Variables

| File or Env Var | Consumer | Format and Required Keys | Source Evidence |
| --- | --- | --- | --- |
| `QFConfig.json` | `QuoteFactory` | JSON: `id`, `basefiles` (`session`, `commodity`, `contract`, `holiday`, `hot`, `second`), `broadcaster`, `writer`, `parsers` (`id`, `active`) | `src/QuoteFactory/main.cpp` |
| `statemonitor.json` | `QuoteFactory` (`StateMonitor`) | JSON trading-session state machine rules | `src/QuoteFactory/main.cpp` |
| `config.json` | `WtRunner` | JSON live trading engine, parser, trader, portfolio, and risk config | `src/WtRunner/main.cpp` |
| `dtcfg.json`, `logcfgdt.json` | `WtDtPorter` (`TestDtPorter`) | JSON DataKit configuration and logger profile | `src/TestDtPorter/main.cpp` |
| `logcfg.json` | `WtBtPorter` (`BackTest`) | JSON backtest logging configuration | `src/BackTest/backtest.h` |
| `config.ini` | `TraderTester` | INI (`[config]` section: `session`, `commodity`, broker `user`, `pass`, `front`) | `src/TraderTester/main.cpp` |
| `MyDepends141` | Windows CMake (`src`) | Path to VS2017 (v141) third-party dependencies | `src/CMakeLists.txt` |
| `MyDepends12`, `MyX64Deps12` | Windows CMake (`demos`) | Paths to x86 and x64 third-party dependencies | `demos/CMakeLists.txt` |

### Error Taxonomy, Diagnostics, and Edge Cases

- **Trader error codes**: `WTSError` surfaces structured failures including `WEC_ORDERINSERT` (order rejection) and `WEC_ORDERCANCEL` (cancel rejection); connection events surface `WTSTraderEvent::WTE_Connect` with non-zero error codes aborting session startup.
- **Signal and crash handling**: Linux and cross-platform fatal signals route through `install_signal_hooks` to `WTSLogger::error`. Windows enables `CMiniDumper::Enable` (writing minidumps for `QuoteFactory.exe` and `WtRunner.exe`), CRT debug reporting to stderr, and `ConsoleCtrlhandler` intercepting `CTRL_CLOSE_EVENT` to flush `g_dataMgr.release()` before posting `WM_QUIT`.
- **Observed edge cases and compatibility quirks**:
  1. *Linux singleton gap*: `QuoteFactory` checks `id` via Win32 `CreateEvent` (`ERROR_ALREADY_EXISTS`), but on Linux logs `"Single instance mode of QuoteFactory is not OK on linux yet."` and continues running; a production reimplementation should add POSIX `flock` or PID-file locking.
  2. *Exact C symbol spelling*: `WtMsgQue` exports `regiter_callbacks` (missing `s`) in `src/TestMQ/main.cpp`; ABI-compatible reimplementations must preserve this symbol or provide an alias.
  3. *`TickStrTras` copy bug*: In `src/BackTest/backtest.h`, `TickStrTras` assigns only `tick->exchg[0] = wttick->exchg[0]` and `tick->code[0] = wttick->code[0]` (whereas `OrdStrTrans`, `OrdQueSTras`, and `TranstrTras` copy full C strings via `strcpy`); a clean reimplementation should perform bounded full-string copies for `exchg` and `code`.
  4. *Cross-platform shared library naming*: Dynamic plugin loading uses `.dll` on Windows (`WtBtPorter.dll`) and `lib*.so` on Linux (`libWtBtPorter.so`) abstracted through `DLLHelper::load_library`.
  5. *Risk-triggered open-position blacklist*: In `src/TraderTester/main.cpp`, when `g_riskAct` is active, any instrument returning `posItem->getTotalPosition() > 0` during `onRspPosition` is inserted into `g_blkList` to block new openings.

### Packaging and Container Deployment

`docker/Dockerfile` builds on the `wondertrader` base image (`base` tag), installs `ca-certificates`, `zlib1g-dev`, `cmake`, `libssl-dev`, and `libsasl2-dev`, compiles `mongo-c-driver-1.20.0` (`docker/install_mongo.sh`) and `mongo-cxx-driver-r3.6.6` (`docker/install_mongocxx.sh`), copies `mydeps` and `bsoncxx` plus `mongocxx` headers into system include paths, invokes `src/build_debug.sh`, stages runtime configuration into the tester output directory, and launches `bash` running `src/run.sh` as container `CMD`. Note that `docker/Dockerfile` contains an internal Bitbucket clone URL from the fork author's environment and should be parameterized for local context builds when reimplementing.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands

```bash
cd src && bash build_debug.sh
cd src && bash build_release.sh
cd demos && bash build_release.sh
bash docker/docker_build.sh
cd src && bash run.sh
```

- **Windows build**: Set `MyDepends141` (and `MyDepends12` or `MyX64Deps12` for demos), then open and build `src/WonderTrader.sln` and `demos/WTSDemo.sln` in Visual Studio 2017 (`Debug` or `Release`, `Win32` or `x64`).
- **Smoke verification harnesses**: Run compiled binaries corresponding to `src/TestDtPorter/main.cpp` (with `dtcfg.json`, `logcfgdt.json`, or `IC2009.dsb`), `src/TestMQ/main.cpp` (with an active `WtMsgQue` IPC or TCP publisher), `src/TraderTester/main.cpp` (with `config.ini` and `TraderMocker` or broker sandbox), `src/TestPorter/CMakeLists.txt`, `src/QuoteFactory/main.cpp` (with `QFConfig.json` and `statemonitor.json`), and `src/WtRunner/main.cpp` (with `config.json`).

### Ordered Reimplementation Steps

1. **Core Primitives and Utilities**: Implement reference-counted object base, `WTSVariant`, `WTSArray`, `WTSMap`, `WTSHashMap`, `faster_hashset` wrappers (`src/Includes/FasterDefs.h`), `WTSLogger`, `DLLHelper`, `StdFile`, `StrUtil`, `install_signal_hooks`, and Windows `CMiniDumper`.
2. **Metadata and Market Data Types**: Implement `WTSSessionInfo`, `WTSCommodityInfo`, `WTSContractInfo`, `IBaseDataMgr` (`WTSBaseDataMgr`), `IHotMgr` (`WTSHotMgr`), POD structs (`WTSBarStruct`, `WTSTickStruct`, Level-2 structs), and zero-copy slice classes.
3. **Storage and DataKit Plane**: Implement `mmap`-backed `IDataWriter` (`WtDataWriter`) and `IDataReader` (`WtDataReader`), `IDataFactory`, `WtDtHelper` (`resample_bars`), `StateMonitor`, `UDPCaster`, `ParserUDP`, and the `QuoteFactory` daemon (`src/QuoteFactory/main.cpp`).
4. **Broker Adapters and Mock Gateway**: Implement `ITraderApi` and `ITraderSpi` plugins starting with `TraderMocker`, then broker gateways (`TraderCTP`, `TraderXTP`, etc.), `Parser*` plugins, and contract loaders (`CTPLoader`, `CTPOptLoader`, `MiniLoader`).
5. **Execution, Risk, and Live Core (`WtCore`)**: Implement `ExecuteContext`, `ExecuteUnit`, `IExecuterFact` (Simple and TWAP units), `WtRiskMonFact` (drawdown, flow throttling, and clutch controls), portfolio position netting, 1+N scaling, CTA, SEL, and HFT strategy contexts, and `WtRunner`.
6. **Backtesting Core (`WtBtCore`)**: Reuse strategy and execution interfaces over historical `IDataReader` replay for CTA, SEL, HFT, and execution-unit simulation, plus `WtBtRunner`.
7. **C-ABI Porters, Message Queue, and Demos**: Implement `WtPorter`, `WtBtPorter`, `WtDtPorter`, `WtMsgQue` (IPC and TCP pub-sub), `IExpFactory`, and the four demo plugin factories in `demos/CMakeLists.txt`.

### Grounded Source Provenance

- **Inspected Repository Files**: `.gitignore`, `LICENSE`, `README.md`, `updatelog.md`, `demos/.gitignore`, `demos/CMakeLists.txt`, `demos/README.md`, `demos/WTSDemo.sln`, `demos/build_release.sh`, `demos/WtCtaStraFact/CMakeLists.txt`, `demos/WtExeFact/CMakeLists.txt`, `demos/WtHftStraFact/CMakeLists.txt`, `demos/WtSelStraFact/CMakeLists.txt`, `docker/Dockerfile`, `docker/docker_build.sh`, `docker/install_mongo.sh`, `docker/install_mongocxx.sh`, `docs/README.md`, `docs/SUMMARY.md`, `docs/_config.yml`, `docs/book.json`, `docs/datakit.md`, `docs/devenv.md`, `docs/execunit.md`, `docs/histdata.md`, `docs/interfaces.md`, `docs/moreexchg.md`, `docs/morelan.md`, `docs/mystrategy.md`, `docs/optimizer.md`, `docs/product.md`, `docs/riskmon.md`, `docs/structure.md`, `docs/tutorial.md`, `src/.gitignore`, `src/CMakeLists.txt`, `src/README.md`, `src/WonderTrader.sln`, `src/build_debug.sh`, `src/build_release.sh`, `src/run.sh`, `src/BackTest/backtest.h`, `src/CTPLoader/CMakeLists.txt`, `src/CTPLoader/TraderSpi.h`, `src/CTPOptLoader/CMakeLists.txt`, `src/CTPOptLoader/TraderSpi.h`, `src/MiniLoader/CMakeLists.txt`, `src/Common/mdump.h`, `src/Includes/CtaStrategyDefs.h`, `src/Includes/ExecuteDefs.h`, `src/Includes/FasterDefs.h`, `src/Includes/HftStrategyDefs.h`, `src/Includes/IBaseDataMgr.h`, `src/Includes/ICtaStraCtx.h`, `src/Includes/IDataFactory.h`, `src/Includes/IDataManager.h`, `src/Includes/IDataReader.h`, `src/Includes/IDataWriter.h`, `src/Includes/IExpFactory.h`, `src/ParserCTP/CMakeLists.txt`, `src/ParserCTPMini/CMakeLists.txt`, `src/ParserCTPOpt/CMakeLists.txt`, `src/ParserFemas/CMakeLists.txt`, `src/ParserUDP/CMakeLists.txt`, `src/ParserXTP/CMakeLists.txt`, `src/ParseriTap/CMakeLists.txt`, `src/QuoteFactory/CMakeLists.txt`, `src/QuoteFactory/main.cpp`, `src/TestDtPorter/main.cpp`, `src/TestMQ/main.cpp`, `src/TestPorter/CMakeLists.txt`, `src/TraderCTP/CMakeLists.txt`, `src/TraderCTPMini/CMakeLists.txt`, `src/TraderCTPOpt/CMakeLists.txt`, `src/TraderFemas/CMakeLists.txt`, `src/TraderMocker/CMakeLists.txt`, `src/TraderTester/main.cpp`, `src/TraderXTP/CMakeLists.txt`, `src/TraderiTap/CMakeLists.txt`, `src/WTSTools/CMakeLists.txt`, `src/WTSUtils/CMakeLists.txt`, `src/WtBtCore/CMakeLists.txt`, `src/WtBtPorter/CMakeLists.txt`, `src/WtBtRunner/CMakeLists.txt`, `src/WtCore/CMakeLists.txt`, `src/WtCtaStraFact/CMakeLists.txt`, `src/WtDataReader/CMakeLists.txt`, `src/WtDataWriter/CMakeLists.txt`, `src/WtRunner/main.cpp`.
- **Key Grounded Symbols**: `main`, `initialize`, `initDataMgr`, `initParsers`, `getBinDir`, `ConsoleCtrlhandler`, `CMiniDumper`, `CTraderSpi`, `TraderSpi`, `TraderType`, `WTSObjectMap`, `CtaStrategy`, `ICtaStrategyFact`, `ICtaStraCtx`, `ICtaTickStraCtx`, `FuncEnumCtaPosCallBack`, `HftStrategy`, `IHftStrategyFact`, `IHftStraCtx`, `ExecuteContext`, `ExecuteUnit`, `IExecuterFact`, `OrderIDs`, `OrderMap`, `IBaseDataMgr`, `IHotMgr`, `ContractSet`, `HolidaySet`, `CodeSet`, `TradingDayTpl`, `IDataManager`, `IDataReader`, `IDataReaderSink`, `IDataWriter`, `IDataWriterSink`, `IDataFactory`, `IExpFactory`, `WTSVariant`, `WTSArray`, `WTSSessionInfo`, `WTSCommodityInfo`, `WTSContractInfo`, `WTSBarStruct`, `WTSTickStruct`, `WTSTickData`, `WTSOrdDtlData`, `WTSOrdQueData`, `WTSTransData`, `WTSKlineSlice`, `WTSTickSlice`, `WTSOrdQueSlice`, `WTSOrdDtlSlice`, `WTSTransSlice`, `WTSHisTickData`, `WTSHisTrendData`, `WTSExpressParams`, `WTSExpressData`, `BarStruct`, `TickStruct`, `OrdDtlStruct`, `OrdQueStruct`, `TransStruct`, `BSDirectType`, `TransType`, `OrdDetailType`, `BarStrTras`, `TickStrTras`, `OrdStrTrans`, `OrdQueSTras`, `TranstrTras`, `Hft_Buy`, `Hft_Sell`, `Hft_Cancel`, `Hft_Cancel_All`, `on_init`, `on_tick`, `on_bar`, `on_calc`, `on_calc_done`, `on_getbar`, `on_gettick`, `on_session_event`, `cbChnl`, `cbOrd`, `cbTrd`, `cbEntrust`, `cbOrdDtl`, `cbOrdQue`, `cbTrans`, `on_get_bar`, `on_bar_cnt`, `on_log`, `on_message`, `testDtHelper`, `test_porter`.
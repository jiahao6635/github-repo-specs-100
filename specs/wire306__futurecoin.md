# wire306/futurecoin — Reimplementation Specification

- **Rank**: 11
- **Repository**: `wire306/futurecoin`
- **URL**: https://github.com/wire306/futurecoin
- **Commit / Snapshot**: `b90ae4358e8fe3d1251e8e1812e70c347aff34af` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

`wire306/futurecoin` is a decentralized, peer-to-peer proof-of-work cryptocurrency node, wallet, and desktop client (`futurecoin V1 BETA` in `README.md`; `futurecoin 0.6 BETA` in `doc/README`) distributed under the MIT (X11) license (`COPYING`, `LICENSE`). Its codebase descends directly from Bitcoin 0.6 through Litecoin and Digitalcoin, preserving Digitalcoin's multi-stage difficulty retargeting schedule, Scrypt proof-of-work mining heritage (`doc/README_ScryptMiner.txt`), and inherited configuration and build naming (`digitalcoin.conf`, `digitalcoin-qt.pro`).

**Core capabilities**:
- Irreversible UTXO-based value transfer with double-spend prevention via a proof-of-work blockchain.
- Full transaction and block validation, unconfirmed transaction memory pool (`CTxMemPool`), chain reorganization (`Reorganize`), and hardcoded checkpoint enforcement (`src/checkpoints.cpp`).
- Peer-to-peer gossip networking, address management (`src/addrman.cpp`), and IRC peer bootstrapping (`src/irc.cpp`).
- Encrypted local key storage (`src/keystore.cpp`, `src/crypter.cpp`), headless daemon operation (`src/noui.cpp`), Qt4 desktop GUI (`digitalcoin-qt.pro`), HTTP JSON-RPC server (`src/bitcoinrpc.cpp`), and Python mining and RPC utilities.

**Explicit scope and non-goals**:
- Single-asset UTXO ledger supporting standard Bitcoin-style scripts and strict Pay-to-Script-Hash (`P2SH`); no Turing-complete smart-contract virtual machine or central server.
- No browser or Node.js runtime: repository statistics classify 35 `.ts` files as TypeScript, but inspection confirms those files under `src/qt/locale/bitcoin_en.ts` (and sibling locale catalogs) are UTF-8 Qt Linguist XML translation files.

## 2. Tech Stack, Runtime, and Dependencies

The core node and GUI compile to native 32-bit and 64-bit executables (`futurecoind` headless daemon and `futurecoin-qt` Qt4 desktop wallet) across Linux, Windows (`doc/README_windows.txt`), and macOS (`contrib/macdeploy/fancy.plist`). Across 531 total repository files (404 filtered), the executable codebase comprises 130 C++ source files (1,988,057 bytes), 131 C source files (121,108 bytes), 7 Python tooling scripts, 2 Bash scripts, and 1 Objective-C macOS integration file; the 3,810,608 bytes attributed to TypeScript are Qt Linguist XML catalogs.

| Dependency | Role in System | Grounded Evidence |
|---|---|---|
| C++ and C toolchain | Core consensus, P2P, RPC, wallet, and vendored LevelDB compilation | `src/main.cpp`, `src/leveldb/db/builder.cc`, `src/compat.h` |
| OpenSSL Toolkit | ECDSA keys, hashing, AES wallet encryption, arbitrary-precision math (`CBigNum`) | `README.md`, `doc/README`, `src/key.cpp`, `src/crypter.cpp`, `src/bignum.h` |
| Boost C++ Libraries | Filesystem IO, string replacement, `BOOST_FOREACH`, threading and network helpers | `src/main.cpp` |
| Embedded LevelDB | Vendored key-value storage engine and SSTable builder | `src/leveldb.cpp`, `src/leveldb.h`, `src/leveldb/README`, `src/leveldb/db/builder.cc` |
| Transactional DB Layer | Block index, `CTxDB`, and wallet persistence abstraction | `src/db.cpp`, `src/db.h` |
| JSON Spirit | Embedded C++ JSON parser and serializer for RPC payloads | `src/json/json_spirit.h`, `src/bitcoinrpc.cpp` |
| Qt 4 (`libqtgui4`, qmake) | Cross-platform desktop GUI, Designer `.ui` forms, `.ts` localization | `doc/README`, `digitalcoin-qt.pro`, `src/qt/overviewpage.cpp`, `src/qt/forms/overviewpage.ui` |
| MiniUPnPc (UPnP) | Optional automatic NAT port forwarding (Thomas Bernard attribution) | `src/qt/locale/bitcoin_en.ts`, `src/net.cpp` |
| Crypto++ SHA-256 Transform | Internal double-SHA-256 nonce scanner (`ScanHash_CryptoPP`) | `src/main.cpp` |
| Python runtime | External CPU miner, RPC client, wallet passphrase tool, i18n scripts | `contrib/pyminer/pyminer.py`, `contrib/bitrpc/bitrpc.py`, `contrib/wallettools/walletchangepass.py`, `contrib/qt_translations.py`, `share/qt/extract_strings_qt.py` |

## 3. Architecture, Directory Layout, and Module Structure

The application follows a single-process monolithic C++ node architecture. Startup orchestration (`src/init.cpp`) initializes persistence, cryptographic keystores, P2P networking, consensus state, and the HTTP JSON-RPC server, while decoupling presentation through a global `uiInterface` event bus bound either to headless logging (`src/noui.cpp`) or Qt4 widgets (`src/qt/overviewpage.cpp`).

| Subsystem | Inspected File Paths | Responsibilities |
|---|---|---|
| Consensus & Mempool | `src/main.cpp`, `src/main.h` | Transaction and block verification, `CTxMemPool`, UTXO input fetching and connection, PoW checks, difficulty retargeting, chain reorganization, wallet callbacks, `ScanHash_CryptoPP` |
| Checkpoints | `src/checkpoints.cpp`, `src/checkpoints.h`, `src/checkpoints-old.cpp` | Hardcoded trusted block hashes preventing deep forks (`Checkpoints::GetLastCheckpoint`); historical checkpoint archive |
| Initialization & UI Bridge | `src/init.cpp`, `src/init.h`, `src/noui.cpp` | Configuration parsing, subsystem boot and teardown, headless console `uiInterface` bindings |
| Cryptography & Security | `src/key.cpp`, `src/key.h`, `src/keystore.cpp`, `src/keystore.h`, `src/crypter.cpp`, `src/crypter.h`, `src/base58.h`, `src/bignum.h`, `src/allocators.h`, `src/compat.h` | ECDSA key management, encrypted keystore, AES wallet cipher, Base58Check encoding, `CBigNum` target math, locked-memory allocators, OS socket portability |
| Persistence & LevelDB | `src/db.cpp`, `src/db.h`, `src/leveldb.cpp`, `src/leveldb.h`, `src/leveldb/README`, `src/leveldb/db/builder.cc` | `CTxDB` and wallet storage interfaces backed by embedded LevelDB wrappers and SSTable builder |
| P2P Networking | `src/net.cpp`, `src/net.h`, `src/netbase.cpp`, `src/netbase.h`, `src/addrman.cpp`, `src/addrman.h`, `src/irc.cpp`, `src/irc.h`, `src/mruset.h` | `CNode` peer connections, socket and proxy transport, peer address bucketing, IRC seed discovery, bounded MRU deduplication |
| JSON-RPC Server | `src/bitcoinrpc.cpp`, `src/bitcoinrpc.h`, `src/json/json_spirit.h` | Authenticated HTTP JSON-RPC request parsing, command routing, and response serialization |
| Qt4 GUI & Localization | `digitalcoin-qt.pro`, `src/qt/overviewpage.cpp`, `src/qt/overviewpage.h`, `src/qt/forms/overviewpage.ui`, `src/qt/locale/bitcoin_en.ts` (plus 23 sibling locale `.ts` files), `share/pixmaps/bitcoin32.xpm` | Qt project definition, wallet overview widget, 24 inspected UTF-8 Qt Linguist translation catalogs, icon asset |
| External Tooling & Scripts | `contrib/pyminer/pyminer.py`, `contrib/pyminer/example-config.cfg`, `contrib/pyminer/README`, `contrib/bitrpc/bitrpc.py`, `contrib/wallettools/walletchangepass.py`, `contrib/qt_translations.py`, `share/qt/extract_strings_qt.py`, `share/genbuild.sh`, `contrib/bitcoind.bash-completion` | Multi-threaded Python RPC miner, RPC CLI client, wallet passphrase utility, Qt string extraction, build version generator, Bash completions |
| Config, Packaging & Docs | `digitalcoin.conf`, `contrib/debian/gbp.conf`, `contrib/debian/bitcoin-qt.desktop`, `contrib/debian/bitcoin-qt.install`, `contrib/macdeploy/fancy.plist`, `contrib/macdeploy/LICENSE`, `doc/Doxyfile`, `doc/README`, `doc/README_ScryptMiner.txt`, `doc/README_windows.txt`, `doc/readme-qt.rst`, `doc/translation_process.md`, `Get Started.txt`, `INSTALL`, `README`, `README.md`, `COPYING`, `LICENSE`, `src/obj-test/.gitignore` | Seed peer and RPC configuration, Debian and macOS packaging metadata, API documentation config, build and miner manuals, test object ignore marker |

## 4. Entry Points and Execution Flow

The repository exposes two native runtime entry modes plus standalone Python utilities:

1. **Headless Daemon (`futurecoind`)**: Boots via `src/init.cpp` (`src/init.h`), binds non-interactive console handlers in `src/noui.cpp`, reads `digitalcoin.conf` and command-line flags, initializes `CTxDB` (`src/db.cpp`, `src/leveldb.cpp`), opens and decrypts key storage (`src/keystore.cpp`, `src/crypter.cpp`), registers active wallets via `RegisterWallet`, launches P2P networking and discovery (`src/net.cpp`, `src/addrman.cpp`, `src/irc.cpp`), and starts the JSON-RPC HTTP listener (`src/bitcoinrpc.cpp`) when `server=1` or in daemon mode.
2. **Qt4 Desktop GUI (`futurecoin-qt`)**: Compiled from `digitalcoin-qt.pro`, runs the identical core initialization in `src/init.cpp` while wiring `uiInterface` notifications (such as `uiInterface.NotifyBlocksChanged()`) to Qt views including `src/qt/overviewpage.cpp` (`src/qt/forms/overviewpage.ui`) and localized dialogs (`AboutDialog`, `AddressBookPage`, `AddressTableModel`).
3. **Auxiliary Python Entry Points**: `contrib/pyminer/pyminer.py` reads an INI-style file (`contrib/pyminer/example-config.cfg`) to mine against JSON-RPC; `contrib/bitrpc/bitrpc.py` dispatches RPC calls; `contrib/wallettools/walletchangepass.py` updates wallet passphrases; `share/qt/extract_strings_qt.py` and `contrib/qt_translations.py` maintain `.ts` catalogs.

End-to-end block and transaction ingestion flows through `src/main.cpp`:

```text
[P2P Block Message (CNode)]
  -> ProcessBlock(pfrom, pblock)
     -> Deduplicate(mapBlockIndex, mapOrphanBlocks)
     -> CBlock::CheckBlock() -> CheckProofOfWork(GetPoWHash(), nBits)
     -> Checkpoints::GetLastCheckpoint(mapBlockIndex)
     -> If parent missing: store in mapOrphanBlocks (GetOrphanRoot)
     -> CBlock::AcceptBlock() -> CBlock::AddToBlockIndex(nFile, nBlockPos)
     -> CBlock::SetBestChain(txdb, pindexNew)
        -> CBlock::SetBestChainInner() OR Reorganize(txdb, pindexNew)
           -> DisconnectBlock() + CTransaction::DisconnectInputs()
           -> ConnectBlock() -> FetchInputs() -> ConnectInputs()
        -> SyncWithWallets() -> SetBestChain(CBlockLocator) -> uiInterface.NotifyBlocksChanged()

[Loose Transaction (P2P or RPC)]
  -> CTransaction::AcceptToMemoryPool(txdb, fCheckInputs, pfMissingInputs)
     -> CTxMemPool::accept() -> CheckTransaction() -> FetchInputs() -> ConnectInputs()
     -> CTxMemPool::addUnchecked(hash, tx) -> SyncWithWallets() -> Inventory(hash)
```

## 5. Core Data Models, Schemas, and State

All consensus structures serialize deterministically over `CDataStream` using `(SER_NETWORK, PROTOCOL_VERSION)` for wire transport and disk encoding.

```cpp
struct CTxOut { int64 nValue; /* scriptPubKey */ };
struct CTxIn  { COutPoint prevout; /* scriptSig, nSequence */ };

class CTransaction {
  std::vector<CTxIn> vin;
  std::vector<CTxOut> vout;
  unsigned int nLockTime;
  bool CheckTransaction() const;
  bool IsStandard() const;
  bool AreInputsStandard(const MapPrevTx& mapInputs) const;
  unsigned int GetLegacySigOpCount() const;
  unsigned int GetP2SHSigOpCount(const MapPrevTx& inputs) const;
  bool FetchInputs(CTxDB& txdb, const std::map<uint256, CTxIndex>& mapTestPool,
                   bool fBlock, bool fMiner, MapPrevTx& inputsRet, bool& fInvalid);
  bool ConnectInputs(MapPrevTx inputs, std::map<uint256, CTxIndex>& mapTestPool,
                     const CDiskTxPos& posThisTx, const CBlockIndex* pindexBlock,
                     bool fBlock, bool fMiner, bool fStrictPayToScriptHash);
};

class CMerkleTx : public CTransaction { /* SetMerkleBranch, GetDepthInMainChain, GetBlocksToMaturity */ };
class CWalletTx : public CMerkleTx    { /* AcceptWalletTransaction */ };
class CBlock    { uint256 hashPrevBlock; unsigned int nBits; std::vector<CTransaction> vtx; };
class CBlockIndex { const uint256* phashBlock; int nHeight; CBigNum bnChainWork; };
```

| State Store | Key and Value Structure | Persistence and Lifecycle |
|---|---|---|
| `mapBlockIndex` | `map<uint256, CBlockIndex*>` keyed by `CBlock::GetHash()` | In-memory index mirrored to `CTxDB` (`src/db.cpp`, `src/leveldb.cpp`); `phashBlock` points to map key |
| `hashBestChain` | `uint256` active chain tip hash | Updated atomically inside `CBlock::SetBestChain` and persisted in `CTxDB` |
| `bnBestInvalidWork` | `CBigNum` highest invalid chain work | Updated and written via `CTxDB().WriteBestInvalidWork(bnBestInvalidWork)` in `InvalidChainFound` |
| `CTxMemPool` | Unconfirmed `CTransaction` map indexed by `uint256` | Volatile; mutated via `accept`, `addUnchecked`, `remove`, queried via `queryHashes` |
| `mapTestPool` | `map<uint256, CTxIndex>` ephemeral UTXO spent overlay | Scoped to block connection (`ConnectBlock`) or miner block template assembly |
| `mapOrphanBlocks` | Blocks keyed by `uint256` awaiting `hashPrevBlock` | Volatile; parent chains traced via `GetOrphanRoot` when ancestors arrive |
| Orphan Tx Pool | Serialized `CDataStream` transactions awaiting inputs | Volatile; managed via `AddOrphanTx`, `EraseOrphanTx`, bounded by `LimitOrphanTxSize` |
| Registered Wallets | Set of `CWallet*` pointers | Managed by `RegisterWallet` and `UnregisterWallet`; updated by `SyncWithWallets`, `EraseFromWallets`, `UpdatedTransaction`, `SetBestChain(CBlockLocator)` |
| Encrypted Keystore | ECDSA private keys and encrypted master key | Managed by `src/keystore.cpp` and `src/crypter.cpp` using page-locked `src/allocators.h` |

**Core State Invariants**:
- Every valid `CTransaction` has non-empty `vin` and `vout`, network serialized size `<= MAX_BLOCK_SIZE`, `txout.nValue >= 0` for all outputs, and non-overflowing total output value.
- Coinbase transactions (`IsCoinBase()`) are prohibited in `CTxMemPool` and cannot be spent until `CMerkleTx::GetBlocksToMaturity()` reaches zero.
- Every accepted `CBlock` satisfies `vtx.size() >= 1`, `vtx.size() <= MAX_BLOCK_SIZE`, serialized block size `<= MAX_BLOCK_SIZE`, `CheckProofOfWork(GetPoWHash(), nBits) == true`, and `GetBlockTime() <= GetAdjustedTime() + 7200`.
- Active best chain selection maximizes cumulative `CBlockIndex::bnChainWork` while forbidding forks that diverge prior to `Checkpoints::GetLastCheckpoint(mapBlockIndex)`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### 1. Peer-to-Peer Network Protocol (`src/net.cpp`, `src/netbase.cpp`, `src/addrman.cpp`, `src/irc.cpp`)
- **Transport**: TCP connections using binary `CDataStream` framing (`SER_NETWORK`, `PROTOCOL_VERSION`). Primary seed nodes in `digitalcoin.conf` listen on port `7999` (12 explicit `:7999` peers), alongside legacy port `9333` seeds (3 entries), custom ephemeral ports (8 entries), 20 default-port IPv4 seeds, and DNS seed `crypto-expert.com`.
- **Peer Discovery**: Static `addnode` configuration (`digitalcoin.conf`), address manager persistence and bucket rotation (`src/addrman.cpp`), and IRC channel bootstrapping (`src/irc.cpp`), plus optional UPnP port mapping (`src/net.cpp`).
- **Relay and Synchronization**: Transactions and blocks announce via `Inventory(uint256)` with MRU deduplication (`src/mruset.h`). Initial sync status derives from `GetNumBlocksOfPeers()` and `IsInitialBlockDownload()`.

### 2. HTTP JSON-RPC Interface (`src/bitcoinrpc.cpp`, `src/bitcoinrpc.h`, `src/json/json_spirit.h`)
- **Endpoint**: `POST http://127.0.0.1:8332` (default RPC host and port configured in `contrib/pyminer/example-config.cfg`; enabled in daemon mode or via `server=1` in `digitalcoin.conf`).
- **Authentication**: HTTP Basic authentication validated against `rpcuser` and `rpcpassword` from `digitalcoin.conf` (`rpcpass` in `contrib/pyminer/example-config.cfg`).
- **Payload Contract**: JSON-RPC 1.0 request objects (`method`, `params`, `id`) and responses (`result`, `error`, `id`) serialized via `src/json/json_spirit.h`. Consumed by CLI RPC invocations (`contrib/bitcoind.bash-completion`), `contrib/bitrpc/bitrpc.py`, and external miners (`contrib/pyminer/pyminer.py`).

### 3. Desktop Qt4 GUI Surface (`digitalcoin-qt.pro`, `src/qt/overviewpage.cpp`, `src/qt/locale/bitcoin_en.ts`)
- **Overview View (`src/qt/overviewpage.cpp`, `src/qt/overviewpage.h`, `src/qt/forms/overviewpage.ui`)**: Displays confirmed balance, unconfirmed balance, and recent wallet transactions refreshed via `uiInterface.NotifyBlocksChanged()`.
- **Address Book (`AddressBookPage`, `AddressTableModel`)**: Create receiving addresses (Base58Check via `src/base58.h`), edit labels, copy addresses and labels to clipboard, show QR codes, sign and verify messages proving address ownership, delete sending addresses only, and export address books to `.csv`.
- **About Dialog (`AboutDialog`)**: Displays client version, MIT (X11) license terms, OpenSSL attribution, and UPnP attribution across 24 inspected locale catalogs (`src/qt/locale/bitcoin_bg.ts` through `src/qt/locale/bitcoin_pl.ts`).

### 4. Auxiliary Scripts and CLI Surface

| Interface Artifact | Invocation Role | Input and Output Contract |
|---|---|---|
| `contrib/bitcoind.bash-completion` | Shell autocomplete for daemon CLI | Completes daemon flags and JSON-RPC method names |
| `contrib/bitrpc/bitrpc.py` | Python JSON-RPC client | Reads RPC credentials, submits HTTP JSON-RPC calls, prints JSON responses |
| `contrib/pyminer/pyminer.py` | Multi-threaded Python CPU miner | Reads `contrib/pyminer/example-config.cfg`, polls JSON-RPC work, submits solved nonces |
| `contrib/wallettools/walletchangepass.py` | Wallet encryption helper | Updates local wallet passphrase |
| `share/genbuild.sh` | Build metadata generator | Emits commit and build date header values for compilation |
| `share/qt/extract_strings_qt.py`, `contrib/qt_translations.py` | Localization tooling | Extracts translatable C++ strings and compiles Qt `.ts` XML catalogs |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Transaction Validation and Mempool Admission
`CTransaction::AcceptToMemoryPool` delegates to `CTxMemPool::accept(txdb, tx, fCheckInputs, pfMissingInputs)`:
1. Initialize `*pfMissingInputs = false` if non-null.
2. Run context-free `CTransaction::CheckTransaction()`: reject empty `vin` (DoS `10`), empty `vout` (DoS `10`), serialized size `> MAX_BLOCK_SIZE` (DoS `100`), negative `CTxOut::nValue`, or `nValueOut` overflow.
3. Reject coinbase transactions (`tx.IsCoinBase()`) with DoS `100`.
4. Reject `(int64)tx.nLockTime > std::numeric_limits<int>::max()` to maintain compatibility with legacy v0.1.5 clients that treat locktimes past year 2038 as negative.
5. Enforce standardness (`IsStandard`, `AreInputsStandard`) and signature operation limits (`GetLegacySigOpCount`, `GetP2SHSigOpCount`).
6. When `fCheckInputs` is true, call `CTransaction::FetchInputs(txdb, mapTestPool, false, false, mapInputs, fInvalid)`:
   - If inputs are missing and `fInvalid == false`, set `*pfMissingInputs = true` so callers queue the transaction via `AddOrphanTx` and prune with `LimitOrphanTxSize`.
   - If `fInvalid == true`, drop the transaction immediately.
7. Execute `CTransaction::ConnectInputs(mapInputs, mapTestPool, pos, pindex, fBlock=false, fMiner=false, fStrictPayToScriptHash)` to verify input signatures, compute `nValueIn = GetValueIn(mapInputs)` and `nFees`, and verify fee sufficiency.
8. Insert via `CTxMemPool::addUnchecked(hash, tx)`, notify wallets (`SyncWithWallets`), and announce via `Inventory(hash)`.

### 2. Block Processing, Orphan Resolution, and Chain Reorganization
```python
def ProcessBlock(pfrom, pblock):
    h = pblock.GetHash()
    if h in mapBlockIndex or h in mapOrphanBlocks:
        return False
    if not pblock.CheckBlock():  # size <= MAX_BLOCK_SIZE, PoW, time <= adjusted + 7200
        return False
    pcheckpoint = Checkpoints.GetLastCheckpoint(mapBlockIndex)
    if pcheckpoint and pblock.hashPrevBlock != hashBestChain:
        if fork_violates_checkpoint(pblock, pcheckpoint):
            return False
    if pblock.hashPrevBlock not in mapBlockIndex:
        mapOrphanBlocks[h] = pblock
        request_missing_blocks(pfrom, GetOrphanRoot(pblock))
        return True
    if not pblock.AcceptBlock():  # validates context, calls AddToBlockIndex & SetBestChain
        return False
    recursively_process_dependent_orphans(h)
    return True
```

Inside `CBlock::AddToBlockIndex(nFile, nBlockPos)`, a new `CBlockIndex` is inserted into `mapBlockIndex`, its `phashBlock` points to the map key, and it links to `mapBlockIndex.find(hashPrevBlock)`. `CBlock::SetBestChain` updates the active chain via `CBlock::SetBestChainInner` for direct extensions or `Reorganize(txdb, pindexNew)` for competing forks with higher `bnChainWork`. `Reorganize` rolls back the old branch via `CBlock::DisconnectBlock` and `CTransaction::DisconnectInputs`, connects the new branch via `CBlock::ConnectBlock`, `FetchInputs`, and `ConnectInputs`, persists the new tip, notifies wallets (`SyncWithWallets`, `SetBestChain(CBlockLocator)`), and refreshes UI (`uiInterface.NotifyBlocksChanged()`). If connecting a higher-work fork fails validation, `InvalidChainFound(pindexNew)` updates `bnBestInvalidWork`, persists it via `CTxDB().WriteBestInvalidWork(bnBestInvalidWork)`, logs diagnostics, and notifies the UI.

### 3. Multi-Stage Difficulty Retargeting and Block Subsidy
`GetNextWorkRequired(const CBlockIndex* pindexLast, const CBlock* pblock)` computes `nProofOfWorkLimit = bnProofOfWorkLimit.GetCompact()` and `nHeight = pindexLast->nHeight + 1`, then activates three sequential Digitalcoin protocol thresholds (all immediately active when `fTestNet` is true):

| Height Constant | Threshold (`nHeight`) | Activation Flag |
|---|---|---|
| `nDifficultySwitchHeight` | `476280` | `fNewDifficultyProtocol = (nHeight >= 476280 \|\| fTestNet)` |
| `nInflationFixHeight` | `523800` | `fInflationFixProtocol = (nHeight >= 523800 \|\| fTestNet)` |
| `nDifficultySwitchHeightTwo` | `625800` | `fDifficultySwitchHeightTwo = (nHeight >= 625800 \|\| fTestNet)` |

Difficulty floor calculation uses `ComputeMinWork(nBase, nTime)`, header timestamps clamp via `CBlock::UpdateTime(pindexPrev)`, and block subsidy plus collected transaction fees are computed by `GetBlockValue(nHeight, nFees)`.

### 4. Proof-of-Work Verification and Nonce Scanning
- **Consensus PoW Check**: `CBlock::CheckBlock()` verifies `CheckProofOfWork(GetPoWHash(), nBits)`, separating the Scrypt proof-of-work digest (`GetPoWHash()`, aligned with `doc/README_ScryptMiner.txt`) from the SHA-256d block header identity hash (`GetHash()`).
- **Internal Hash Scanner (`ScanHash_CryptoPP`)**: Increments the 32-bit `nNonce` at `*(unsigned int*)(pdata + 12)`, computes `SHA256Transform(phash1, pdata, pmidstate)` followed by `SHA256Transform(phash, phash1, pSHA256InitState)`, and returns `nNonce` whenever `((unsigned short*)phash)[14] == 0` for caller target checking.
- **Wallet Confirmation & Resend**: `CMerkleTx::SetMerkleBranch` attaches Merkle proofs; `CMerkleTx::GetDepthInMainChain` and `CTxIndex::GetDepthInMainChain` compute confirmation counts; `ResendWalletTransactions` periodically rebroadcasts unconfirmed wallet transactions (`CWalletTx::AcceptWalletTransaction`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters

| File | Key | Observed Value or Default | Semantics |
|---|---|---|---|
| `digitalcoin.conf` | `rpcuser` | `yourusername` | Username for HTTP JSON-RPC Basic auth |
| `digitalcoin.conf` | `rpcpassword` | `yourpassword` | Password for HTTP JSON-RPC Basic auth |
| `digitalcoin.conf` | `server` | `1` | Enables JSON-RPC HTTP server alongside GUI or daemon |
| `digitalcoin.conf` | `addnode` | 44 entries (`:7999`, `:9333`, ephemeral ports, bare IPs, `crypto-expert.com`) | Repeatable static peer bootstrap addresses |
| `contrib/pyminer/example-config.cfg` | `host`, `port` | `127.0.0.1`, `8332` | Target JSON-RPC endpoint for external Python miner |
| `contrib/pyminer/example-config.cfg` | `rpcuser`, `rpcpass` | `myusername`, `mypass` | Miner JSON-RPC credentials |
| `contrib/pyminer/example-config.cfg` | `threads`, `scantime`, `hashmeter`, `logdir` | `4`, `60`, `0`, temporary directory path | Worker thread count, work refresh seconds, hashrate logging toggle, unused log directory |
| `contrib/debian/gbp.conf` | `pristine-tar`, `sign-tags` | `True`, `True` | Debian `git-buildpackage` release packaging settings |

### Error Taxonomy, DoS Scoring, and Boundary Conditions

| Failure Condition | Handler and Action | DoS Score |
|---|---|---|
| Serialized tx or block `> MAX_BLOCK_SIZE`, `vtx.empty()`, or `vtx.size() > MAX_BLOCK_SIZE` | `CheckTransaction` or `CheckBlock` returns `false` | `100` |
| Coinbase transaction submitted to `CTxMemPool::accept` | Rejected as standalone transaction | `100` |
| Proof-of-work mismatch (`CheckProofOfWork(GetPoWHash(), nBits)`) | `CBlock::CheckBlock` rejects block | `50` |
| Empty `vin` or empty `vout` in `CTransaction::CheckTransaction` | Context-free rejection | `10` |
| Block timestamp `> GetAdjustedTime() + 7200` (2 hours) | `CheckBlock` rejects without DoS penalty | `0` |
| `nLockTime > INT32_MAX` (post-2038) | `CTxMemPool::accept` rejects without DoS penalty | `0` |
| Missing parent block or tx inputs (`pfMissingInputs = true`, `fInvalid = false`) | Buffered in `mapOrphanBlocks` or orphan tx pool (`LimitOrphanTxSize`) | `0` |
| Invalid competing chain with higher work | `InvalidChainFound` persists `bnBestInvalidWork` and updates UI | `0` |

**Deployment & Packaging**: Linux desktop packaging uses `contrib/debian/bitcoin-qt.desktop`, `contrib/debian/bitcoin-qt.install`, and `contrib/debian/gbp.conf`, requiring `libqtgui4` on Debian and Ubuntu (`doc/README`). macOS disk image layout uses `contrib/macdeploy/fancy.plist` (license in `contrib/macdeploy/LICENSE`). Windows installation notes reside in `doc/README_windows.txt` and `Get Started.txt`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Procedures
1. **Dependencies**: Install a C++ compiler toolchain, OpenSSL, Boost, and Qt4 runtime and development libraries (`sudo apt-get install libqtgui4` on Debian and Ubuntu per `doc/README`; see `INSTALL` and `doc/readme-qt.rst`).
2. **Build Metadata & Translations**: Run `share/genbuild.sh` to generate build version metadata; optionally update Qt `.ts` files via `share/qt/extract_strings_qt.py` and `contrib/qt_translations.py` (`doc/translation_process.md`).
3. **Build Targets**:
   - Qt4 GUI (`futurecoin-qt`): run `qmake digitalcoin-qt.pro` followed by `make`.
   - Headless daemon (`futurecoind`) and C++ test suite (test build artifacts tracked under `src/obj-test/.gitignore`): compile the C++ sources (`src/main.cpp`, `src/init.cpp`, `src/noui.cpp`, `src/bitcoinrpc.cpp`, `src/net.cpp`, `src/db.cpp`, `src/leveldb.cpp`, and vendored LevelDB sources) per `INSTALL`.
   - API documentation: generate via `doxygen doc/Doxyfile`.
4. **Run**: Copy and customize `digitalcoin.conf` with non-default `rpcuser` and `rpcpassword`, launch `futurecoind` or `futurecoin-qt`, and optionally verify RPC via `contrib/bitrpc/bitrpc.py` or run external mining with `contrib/pyminer/pyminer.py` against `contrib/pyminer/example-config.cfg`.

### Ordered From-Scratch Reimplementation Steps
1. **Primitives and Cryptography**: Implement `uint256`, `CBigNum` (`src/bignum.h`), Base58Check (`src/base58.h`), locked allocators (`src/allocators.h`), ECDSA keys (`src/key.cpp`), AES keystore encryption (`src/crypter.cpp`, `src/keystore.cpp`), and `CDataStream` serialization.
2. **Persistence Layer**: Implement embedded LevelDB bindings (`src/leveldb.cpp`, `src/leveldb/db/builder.cc`) and `CTxDB` (`src/db.cpp`) storing block headers, `CTxIndex`, `hashBestChain`, and `bnBestInvalidWork`.
3. **Transaction, UTXO, and Mempool Engine**: Implement `CTransaction`, `CMerkleTx`, `CWalletTx`, `CheckTransaction`, standardness and sigop counting, `FetchInputs`, `ConnectInputs`, `DisconnectInputs`, `CTxMemPool`, and bounded orphan tx pools.
4. **Block Validation, PoW, and Difficulty Protocol**: Implement `CBlock`, `CBlockIndex`, `CheckProofOfWork` (Scrypt `GetPoWHash`), `CheckBlock`, `GetBlockValue`, `ComputeMinWork`, `GetNextWorkRequired` with the three Digitalcoin switch heights (`476280`, `523800`, `625800`), `Checkpoints::GetLastCheckpoint`, `AddToBlockIndex`, `SetBestChain`, `Reorganize`, and `InvalidChainFound`.
5. **P2P Networking and Discovery**: Implement `src/compat.h`, `src/netbase.cpp`, `src/mruset.h`, `src/addrman.cpp`, `src/irc.cpp`, and `src/net.cpp` supporting port `7999`, `addnode`, inventory gossip, and DoS scoring.
6. **Wallet Hooks and JSON-RPC Server**: Implement `RegisterWallet`, `SyncWithWallets`, `ResendWalletTransactions`, and authenticated HTTP JSON-RPC (`src/bitcoinrpc.cpp`, `src/json/json_spirit.h`).
7. **Startup, Headless Mode, and Qt4 GUI**: Wire `src/init.cpp`, `src/noui.cpp`, `src/qt/overviewpage.cpp` (`src/qt/forms/overviewpage.ui`), Qt Linguist `.ts` translations, and Python RPC and miner tools.

### Grounded Source Provenance
- **Inspected Files**: `COPYING`, `Get Started.txt`, `INSTALL`, `LICENSE`, `README`, `README.md`, `digitalcoin-qt.pro`, `digitalcoin.conf`, `contrib/bitcoind.bash-completion`, `contrib/bitrpc/bitrpc.py`, `contrib/debian/bitcoin-qt.desktop`, `contrib/debian/bitcoin-qt.install`, `contrib/debian/gbp.conf`, `contrib/macdeploy/LICENSE`, `contrib/macdeploy/fancy.plist`, `contrib/pyminer/README`, `contrib/pyminer/example-config.cfg`, `contrib/pyminer/pyminer.py`, `contrib/qt_translations.py`, `contrib/wallettools/walletchangepass.py`, `doc/Doxyfile`, `doc/README`, `doc/README_ScryptMiner.txt`, `doc/README_windows.txt`, `doc/readme-qt.rst`, `doc/translation_process.md`, `share/genbuild.sh`, `share/pixmaps/bitcoin32.xpm`, `share/qt/extract_strings_qt.py`, `src/addrman.cpp`, `src/addrman.h`, `src/allocators.h`, `src/base58.h`, `src/bignum.h`, `src/bitcoinrpc.cpp`, `src/bitcoinrpc.h`, `src/checkpoints-old.cpp`, `src/checkpoints.cpp`, `src/checkpoints.h`, `src/compat.h`, `src/crypter.cpp`, `src/crypter.h`, `src/db.cpp`, `src/db.h`, `src/init.cpp`, `src/init.h`, `src/irc.cpp`, `src/irc.h`, `src/json/json_spirit.h`, `src/key.cpp`, `src/key.h`, `src/keystore.cpp`, `src/keystore.h`, `src/leveldb.cpp`, `src/leveldb.h`, `src/leveldb/README`, `src/leveldb/db/builder.cc`, `src/main.cpp`, `src/main.h`, `src/mruset.h`, `src/net.cpp`, `src/net.h`, `src/netbase.cpp`, `src/netbase.h`, `src/noui.cpp`, `src/obj-test/.gitignore`, `src/qt/forms/overviewpage.ui`, `src/qt/overviewpage.cpp`, `src/qt/overviewpage.h`, and 24 Qt Linguist locale files (`src/qt/locale/bitcoin_bg.ts`, `src/qt/locale/bitcoin_ca_ES.ts`, `src/qt/locale/bitcoin_cs.ts`, `src/qt/locale/bitcoin_da.ts`, `src/qt/locale/bitcoin_de.ts`, `src/qt/locale/bitcoin_el_GR.ts`, `src/qt/locale/bitcoin_en.ts`, `src/qt/locale/bitcoin_es.ts`, `src/qt/locale/bitcoin_es_CL.ts`, `src/qt/locale/bitcoin_et.ts`, `src/qt/locale/bitcoin_eu_ES.ts`, `src/qt/locale/bitcoin_fa.ts`, `src/qt/locale/bitcoin_fa_IR.ts`, `src/qt/locale/bitcoin_fi.ts`, `src/qt/locale/bitcoin_fr.ts`, `src/qt/locale/bitcoin_fr_CA.ts`, `src/qt/locale/bitcoin_he.ts`, `src/qt/locale/bitcoin_hr.ts`, `src/qt/locale/bitcoin_hu.ts`, `src/qt/locale/bitcoin_it.ts`, `src/qt/locale/bitcoin_lt.ts`, `src/qt/locale/bitcoin_nb.ts`, `src/qt/locale/bitcoin_nl.ts`, `src/qt/locale/bitcoin_pl.ts`).
- **Inspected Symbols (`src/main.cpp`)**: `RegisterWallet`, `UnregisterWallet`, `IsFromMe`, `GetTransaction`, `EraseFromWallets`, `SyncWithWallets`, `SetBestChain`, `UpdatedTransaction`, `PrintWallets`, `Inventory`, `ResendWalletTransactions`, `AddOrphanTx`, `EraseOrphanTx`, `LimitOrphanTxSize`, `CTransaction::ReadFromDisk`, `CTransaction::IsStandard`, `CTransaction::AreInputsStandard`, `CTransaction::GetLegacySigOpCount`, `CMerkleTx::SetMerkleBranch`, `CTransaction::CheckTransaction`, `CTxMemPool::accept`, `CTransaction::AcceptToMemoryPool`, `CTxMemPool::addUnchecked`, `CTxMemPool::remove`, `CTxMemPool::queryHashes`, `CMerkleTx::GetDepthInMainChain`, `CMerkleTx::GetBlocksToMaturity`, `CMerkleTx::AcceptToMemoryPool`, `CWalletTx::AcceptWalletTransaction`, `CTxIndex::GetDepthInMainChain`, `CBlock::ReadFromDisk`, `GetOrphanRoot`, `GetBlockValue`, `ComputeMinWork`, `GetNextWorkRequired`, `CheckProofOfWork`, `GetNumBlocksOfPeers`, `IsInitialBlockDownload`, `InvalidChainFound`, `CBlock::UpdateTime`, `CTransaction::DisconnectInputs`, `CTransaction::FetchInputs`, `CTransaction::GetOutputFor`, `CTransaction::GetValueIn`, `CTransaction::GetP2SHSigOpCount`, `CTransaction::ConnectInputs`, `CTransaction::ClientConnectInputs`, `CBlock::DisconnectBlock`, `CBlock::ConnectBlock`, `Reorganize`, `CBlock::SetBestChainInner`, `CBlock::SetBestChain`, `CBlock::AddToBlockIndex`, `CBlock::CheckBlock`, `CBlock::AcceptBlock`, `ProcessBlock`, `ScanHash_CryptoPP`.
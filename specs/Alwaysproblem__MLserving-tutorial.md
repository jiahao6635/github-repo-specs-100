# Alwaysproblem/MLserving-tutorial — Reimplementation Specification

- **Rank**: 9
- **Repository**: `Alwaysproblem/MLserving-tutorial`
- **URL**: https://github.com/Alwaysproblem/MLserving-tutorial
- **Commit / Snapshot**: `121cfddbfbf41a7cc70cd3c803c8babb73b4699f` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

`Alwaysproblem/MLserving-tutorial` is a polyglot reference repository demonstrating machine learning model serving workflows across TensorFlow Serving and PyTorch LibTorch custom operators. It provides runnable client libraries, server configuration templates, SavedModel warmup tooling, and C++ custom operator packages so engineers can connect Go, C++, and Python services to TensorFlow ModelServer or extend TensorFlow and TorchScript runtimes with compiled native kernels.

**Observed Capabilities:**
- **TensorFlow Serving operations**: Containerized and CLI `tensorflow_model_server` serving patterns for single models, multi-model configurations, explicit version control, gRPC version alias labels, dynamic batching, Prometheus monitoring, and SavedModel warmup records.
- **Polyglot TensorFlow Serving clients**: Five gRPC client workflows (prediction, prediction logging, model metadata lookup, model status inspection, and hot configuration reload) implemented in Go, Python, and four C++ build layouts (CMake direct, CMake static library, Make direct, Make static library), plus a Python REST client.
- **Custom operator extensions**: CPU C++ custom operators (`add_index` and `zero_out`) packaged for TensorFlow via GNU Make, Bazel, and Python wheels, a SavedModel export script for custom-op serving, and a LibTorch TorchScript C++ custom operator (`add_index`) built via CMake and verified via Python CTest suites.

**Explicit Non-Goals and Scope Boundaries:**
- Although `README.md` mentions BentoML, no BentoML source modules or configurations exist in this snapshot.
- No model training pipelines, persistent databases, graphical user interfaces, TLS transport encryption, or authentication middleware are implemented; all gRPC clients use insecure channels.

## 2. Tech Stack, Runtime, and Dependencies

The repository spans Go (module mode enabled), C++17 (TensorFlow custom ops), C++14 (LibTorch custom ops and C++ gRPC clients), Python 3, Bash, CMake, GNU Make, Bazel, and Docker.

| Subsystem | Runtime or Dependency | Version or Constraint | Governing File |
| :--- | :--- | :--- | :--- |
| TF Serving Server | TensorFlow ModelServer (Docker container) | gRPC port `8500`, REST port `8501` | `TFserving/README.md` |
| Go Client & Codegen | Go (`GO111MODULE=on`), `protoc`, `protoc-gen-go` | TF `r1.15` & TF Serving `r1.14` protos | `TFserving/ClientAPI/go/src/build-api.sh` |
| Go gRPC & Utility Deps | gRPC (`https://pkg.go.dev/google.golang.org/grpc`), Protobuf (`https://github.com/golang/protobuf`), context (`https://pkg.go.dev/golang.org/x/net/context`), ratelimit (`https://go.uber.org/ratelimit`) | Resolved via `go get -u -v` and local module replacements | `TFserving/ClientAPI/go/src/basic-run-env.sh`, `TFserving/ClientAPI/go/src/go.mod` |
| C++ gRPC Clients | gRPC++, Protobuf, Boost `program_options`, Abseil, BoringSSL, zlib, c-ares, pthreads | CMake `>= 3.0.0`, project `tfclient` `0.1.0` | `TFserving/ClientAPI/cpp/cmake-static-lib/src/cmake-static-lib/CMakeLists.txt` |
| Python TF Clients | Python 3, `grpcio`, `tensorflow-serving-api`, `requests` | Types checked with `types-requests` | `TFserving/ClientAPI/python/README.md`, `.pre-commit-config.yaml` |
| TF Custom Ops | `g++` (`-std=c++17`), optional CUDA `nvcc` (`-std=c++11`), Bazel, `setuptools` | `tensorflow >= 2.1.0`, pkg `tensorflow-custom-ops` `0.0.1` | `TFserving/CustomOp/custom-op/Makefile`, `TFserving/CustomOp/custom-op/setup.py` |
| Torch Custom Op | LibTorch (`find_package(Torch REQUIRED)`), C++14, Python interpreter | CMake `>= 3.1`, CTest runner | `TorchServing/CustomOp/CMakeLists.txt`, `TorchServing/CustomOp/src/CMakeLists.txt` |
| Lint, Format & CI | `pre-commit-hooks` `v4.3.0`, `pylint` `v2.15.5`, `yapf` `v0.32.0`, `mypy` `v0.982`, `clang-format` `v14.0.6`, `jupytext` `v1.14.1`, `cmake-format` `v0.6.10`, `golangci-lint` | GitHub Actions on `ubuntu-latest` | `.pre-commit-config.yaml`, `.github/workflows/golinter.yaml`, `.github/workflows/pre-commit.yaml` |

## 3. Architecture, Directory Layout, and Module Structure

The codebase is organized as a monorepo of loosely coupled vertical tutorials sharing repository-level formatting, linting, and CI enforcement. Every TensorFlow Serving client language mirrors the same five RPC workflows (`predict-service`, `predict-log`, `model-metadata`, `model-status`, `model-reload`), while custom-op modules provide standalone compilation and verification harnesses.

| Subsystem | Responsibilities | Authoritative Files |
| :--- | :--- | :--- |
| Root Docs & Tooling | Project overview, contribution rules, MIT license, editor and linter settings, GitHub CI | `README.md`, `CONTRIBUTE.md`, `LICENSE`, `.gitignore`, `.clang-format`, `.style.yapf`, `pylintrc`, `.pre-commit-config.yaml`, `.vscode/settings.json`, `.github/workflows/golinter.yaml`, `.github/workflows/pre-commit.yaml`, `tests/.git-keep` |
| TF Serving Server Configs & Warmup | Serving instructions, multi-model, version policy, version label, batching, monitoring configs, warmup generator and TFRecord asset | `TFserving/README.md`, `TFserving/ClientAPI/README.md`, `TFserving/ClientAPI/config/Toy.config`, `TFserving/ClientAPI/config/versionctrl.config`, `TFserving/ClientAPI/config/versionlabels.config`, `TFserving/ClientAPI/batch/batchpara.config`, `TFserving/ClientAPI/monitor/monitor.config`, `TFserving/ClientAPI/warmup/warmup.py`, `TFserving/ClientAPI/warmup/tf_serving_warmup_requests` |
| Go gRPC Client & Protobuf Codegen | Protoc wrapper, module bootstrap scripts, Dockerfile, tensor & request builder helpers, 5 gRPC client executables | `TFserving/ClientAPI/go/README.md`, `TFserving/ClientAPI/go/grpcgo.dockerfile`, `TFserving/ClientAPI/go/protoc.sh`, `TFserving/ClientAPI/go/src/protoc.go`, `TFserving/ClientAPI/go/src/build-api.sh`, `TFserving/ClientAPI/go/src/basic-run-env.sh`, `TFserving/ClientAPI/go/src/env.sh`, `TFserving/ClientAPI/go/src/run.sh`, `TFserving/ClientAPI/go/src/version-label-test.sh`, `TFserving/ClientAPI/go/src/go.mod`, `TFserving/ClientAPI/go/src/proto/tensorflow/core/go.mod`, `TFserving/ClientAPI/go/src/proto/tensorflow/serving/go.mod`, `TFserving/ClientAPI/go/src/utils/log.go`, `TFserving/ClientAPI/go/src/utils/model.go`, `TFserving/ClientAPI/go/src/utils/request.go`, `TFserving/ClientAPI/go/src/utils/utils.go`, `TFserving/ClientAPI/go/src/main/predict-service.go`, `TFserving/ClientAPI/go/src/main/predict-log.go`, `TFserving/ClientAPI/go/src/main/predict-model-metadata.go`, `TFserving/ClientAPI/go/src/main/model-status.go`, `TFserving/ClientAPI/go/src/main/model-reload.go` |
| C++ gRPC Clients (CMake Static Lib) | Containerized static `tfclient` library compiling generated protos once, linked by 5 C++ binaries | `TFserving/ClientAPI/cpp/cmake-static-lib/README.md`, `TFserving/ClientAPI/cpp/cmake-static-lib/grpc-cpp-static.dockerfile`, `TFserving/ClientAPI/cpp/cmake-static-lib/build-cpp-api.sh`, `TFserving/ClientAPI/cpp/cmake-static-lib/src/cmake-static-lib/CMakeLists.txt`, and paired `CMakeLists.txt` plus `main.cc` for `model-metadata`, `model-reload`, `model-status`, `predict-log`, and `predict-service` |
| C++ gRPC Clients (CMake Direct) | 5 C++ gRPC clients compiling generated protobuf sources directly without an intermediate static archive | `TFserving/ClientAPI/cpp/cmake/build-cpp-api.sh`, plus `CMakeLists.txt` and `main.cc` for `model-metadata`, `model-reload`, `model-status`, `predict-log`, and `predict-service` |
| C++ gRPC Clients (Make Static Lib & Direct) | GNU Make equivalents with a dedicated static library target (`static-lib`) or direct per-binary compilation, plus a scratch `tmp` target | `TFserving/ClientAPI/cpp/make-static-lib/build-cpp-api.sh`, `TFserving/ClientAPI/cpp/make-static-lib/src/static-lib/Makefile`, `TFserving/ClientAPI/cpp/make/build-cpp-api.sh`, `TFserving/ClientAPI/cpp/make/src/tmp/Makefile`, `TFserving/ClientAPI/cpp/make/src/tmp/main.cc`, and paired `Makefile` plus `main.cc` for all 5 RPC clients under both variants |
| Python TF Serving Clients | 5 gRPC client scripts and 1 HTTP REST client script | `TFserving/ClientAPI/python/README.md`, `TFserving/ClientAPI/python/grpc_request.py`, `TFserving/ClientAPI/python/grpc_request_log.py`, `TFserving/ClientAPI/python/grpc_metadata.py`, `TFserving/ClientAPI/python/grpc_model_status.py`, `TFserving/ClientAPI/python/grpc_reload_model.py`, `TFserving/ClientAPI/python/post_request.py` |
| TF Custom Ops & Custom-Op Serving | Dual Make and Bazel builds, pip wheel packaging, `add_index` and `tensorflow_zero_out` C++ ops, Python wrappers, unit tests, and custom-op SavedModel export | `TFserving/CustomOp/README.md`, `TFserving/CustomOp/custom-op/README.md`, `TFserving/CustomOp/custom-op/LICENSE`, `TFserving/CustomOp/custom-op/Makefile`, `TFserving/CustomOp/custom-op/setup.py`, `TFserving/CustomOp/custom-op/MANIFEST.in`, `TFserving/CustomOp/custom-op/build_pip_pkg.sh`, `TFserving/CustomOp/custom-op/configure.sh`, `TFserving/CustomOp/custom-op/.bazelrc`, `TFserving/CustomOp/custom-op/WORKSPACE`, `TFserving/CustomOp/custom-op/BUILD`, `TFserving/CustomOp/custom-op/tf/BUILD`, `TFserving/CustomOp/custom-op/tf/BUILD.tpl`, `TFserving/CustomOp/custom-op/tf/tf_configure.bzl`, `add_index` & `tensorflow_zero_out` C++ ops, kernels, Python ops, and tests, `TFserving/CustomOpServing/README.md`, `TFserving/CustomOpServing/custom_op_model.py` |
| TorchServing Custom Op | LibTorch C++14 shared library registering `my_ops` `add_index`, CMake build and test harness, Python verification tests | `TorchServing/README.md`, `TorchServing/CustomOp/CMakeLists.txt`, `TorchServing/CustomOp/build.sh`, `TorchServing/CustomOp/test.sh`, `TorchServing/CustomOp/src/CMakeLists.txt`, `TorchServing/CustomOp/src/add_index.cpp`, `TorchServing/CustomOp/tests/CMakeLists.txt`, `TorchServing/CustomOp/tests/add_index_test.py`, `TorchServing/CustomOp/tests/add_index_float_test.py` |

## 4. Entry Points and Execution Flow

### Executable Entry Points

| Entry Point File | Entry Symbol or Mechanism | Role |
| :--- | :--- | :--- |
| `TFserving/ClientAPI/go/src/protoc.go` | `main`, `ProtocCmd.Run` | Generates Go protobuf and gRPC stubs from cloned TensorFlow and Serving `.proto` globs |
| `TFserving/ClientAPI/go/src/main/predict-service.go` | `main` | Runs `PredictionService` `Predict` RPC against TensorFlow Serving |
| `TFserving/ClientAPI/go/src/main/predict-log.go` | `main` | Executes `Predict` RPC and wraps request and response via `NewPredictionLog` |
| `TFserving/ClientAPI/go/src/main/predict-model-metadata.go` | `main` | Queries `PredictionService` `GetModelMetadata` RPC |
| `TFserving/ClientAPI/go/src/main/model-status.go` | `main` | Queries `ModelService` `GetModelStatus` RPC |
| `TFserving/ClientAPI/go/src/main/model-reload.go` | `main` | Invokes `ModelService` `HandleReloadConfigRequest` RPC |
| `TFserving/ClientAPI/cpp/cmake-static-lib/src/predict-service/main.cc` (and matching `main.cc` across all 4 C++ variants) | `main` | C++ gRPC client executables using Boost `program_options` and insecure `ClientContext` |
| `TFserving/ClientAPI/python/grpc_request.py`, `grpc_request_log.py`, `grpc_metadata.py`, `grpc_model_status.py`, `grpc_reload_model.py`, `post_request.py` | Top-level Python scripts | Python gRPC and REST clients targeting ports `8500` and `8501` |
| `TFserving/ClientAPI/warmup/warmup.py` | Top-level Python script | Produces TFRecord warmup requests (`TFserving/ClientAPI/warmup/tf_serving_warmup_requests`) |
| `TFserving/CustomOp/custom-op/build_pip_pkg.sh` & `setup.py` | Shell wrapper & `setuptools.setup` | Builds platform-specific binary wheels for `tensorflow-custom-ops` |
| `TFserving/CustomOpServing/custom_op_model.py` | Top-level Python script | Exports a SavedModel referencing a compiled TensorFlow custom operator |
| `TorchServing/CustomOp/build.sh`, `test.sh`, `src/add_index.cpp` | Shell scripts & `TORCH_LIBRARY` | Compiles shared library `add_index`, registers `my_ops`, executes CTest Python suites |

### End-to-End Execution Flows

1. **Go Protobuf Bootstrapping Flow**: `TFserving/ClientAPI/go/src/build-api.sh` clones upstream TensorFlow (`r1.15`) and Serving (`r1.14`) repositories, invokes `TFserving/ClientAPI/go/src/protoc.go` (`main` iterates `cmds` and calls `ProtocCmd.Run`), initializes `TFserving/ClientAPI/go/src/go.mod` (`module client`), rewrites module paths with `replace` directives targeting `TFserving/ClientAPI/go/src/proto/tensorflow/core/go.mod` and `TFserving/ClientAPI/go/src/proto/tensorflow/serving/go.mod`, initializes those sub-modules, and deletes the temporary upstream checkouts.
2. **gRPC Client Invocation Flow (Go and C++)**: Each binary parses CLI flags (Go `flag.Parse()` or C++ Boost `variables_map`), establishes an insecure gRPC channel to `serverAddr` (`server_addr`), allocates a bounded context deadline (30 s for Go prediction calls, 20 s for Go model management calls, 5 s for C++ calls), builds the protobuf request (defaulting `SignatureName` to `"serving_default"` and attaching version or version label only when requested), executes the unary RPC against `PredictionService` or `ModelService`, and prints tensor outputs or status details to stdout.
3. **Custom Op Build and Verification Flow**: For TensorFlow, `TFserving/CustomOp/custom-op/Makefile` extracts compiler and linker flags from `tf.sysconfig`, compiles C++ ops and kernels into shared libraries, runs Python unit tests (`add_index_ops_test.py` and `zero_out_ops_test.py`), and packages wheels via `build_pip_pkg.sh`. For PyTorch, `TorchServing/CustomOp/build.sh` configures CMake against LibTorch to produce the shared `add_index` library, and `TorchServing/CustomOp/test.sh` runs CTest to execute `add_index_test.py` and `add_index_float_test.py` against the loaded `my_ops` TorchScript namespace.

## 5. Core Data Models, Schemas, and State

All clients and custom operators are stateless in-process components; long-lived model state resides solely inside the external TensorFlow ModelServer process configured via declarative protobuf text files and optional TFRecord warmup payloads (`TFserving/ClientAPI/warmup/tf_serving_warmup_requests`).

### Go and C++ In-Memory Data Models

- **`ProtocCmd` (`TFserving/ClientAPI/go/src/protoc.go`)**: Struct driving code generation with fields `PkgDir` (target Go package directory), `GoOpts` (options passed to `--go_out`), and `Inputs` (slice of glob patterns matching `.proto` files).
- **TensorFlow Serving Request, Response, and Log Models (`TFserving/ClientAPI/go/src/utils/model.go`, `request.go`, `log.go`, `utils.go`)**:
  - `ModelSpec`: `Name` (`string`), `SignatureName` (`string`, default `"serving_default"`), and optional `VersionChoice` oneof set via `ModelVersion(version int64)` (`*pb.ModelSpec_Version` wrapping `Int64Value`) or `ModelVersionLabel(label string)` (`*pb.ModelSpec_VersionLabel`).
  - `PredictRequest`: `ModelSpec`, `Inputs` (`map[string]*framework.TensorProto`), `OutputFilter` (`[]string`).
  - `GetModelMetadataRequest`: `ModelSpec` and `MetadataField` (`[]string`).
  - `GetModelStatusRequest`: wraps `ModelSpec`.
  - `ReloadConfigRequest`: wraps `ModelServerConfig`, whose `Config` oneof accepts `ModelServerConfig_ModelConfigList` (holding `[]*pb.ModelConfig`, each with `Name`, `BasePath`, `ModelPlatform`) or `ModelServerConfig_CustomModelConfig`.
  - `PredictionLog`: pairs `LogMetadata` (`ModelSpec`, optional `SamplingRate`, optional `SavedModelTags`) with `PredictionLog_PredictLog` wrapping `PredictLog{Request, Response}`.
  - `TensorProto`: `Dtype` (`framework.DataType`), `TensorShape` (`[]*TensorShapeProto_Dim` with `Size` and optional `Name`), and dtype-specific flat value arrays (`HalfVal`, `FloatVal`, `DoubleVal`, `IntVal`, `StringVal`, etc.).
- **C++ Typedef Contracts (`main.cc` across all 4 C++ variants)**:
  - `MetadataMap`: `google::protobuf::Map<std::string, google::protobuf::Any>` (`model-metadata`).
  - `RepeatModelConfig`: `google::protobuf::RepeatedPtrField<tensorflow::serving::ModelConfig>` (`model-reload`).
  - `OutMap`: `google::protobuf::Map<std::string, tensorflow::TensorProto>` (`predict-service`, `predict-log`).

### Protobuf Configuration and REST Payload Schemas

```protobuf
// Declarative multi-model schema used by TFserving/ClientAPI/config/Toy.config
message ModelConfigList {
  repeated ModelConfig config = 1;
}
message ModelConfig {
  string name = 1;           // e.g., "Toy", "Toy_double"
  string base_path = 2;      // container directory containing numeric version subdirs
  string model_platform = 3; // "tensorflow"
}
```

```json
// Row-oriented REST payload ("instances") and column-oriented REST payload ("inputs")
{"instances": [{"a": [390], "b": [25]}, {"a": [345], "b": [34]}]}
{"inputs": {"a": [[390], [345]], "b": [[25], [34]]}}
// Prediction response shape
{"predictions": [[0.999035]]}
```

### Key State Invariants

1. `NewModelSpec`, `NewPredictRequest`, `NewGetModelMetadataRequest`, and all C++ clients initialize `signature_name` to `"serving_default"` and leave `VersionChoice` unset unless an explicit version (`> -1`) or label is provided.
2. `MakeTensorProto` and `AddInput` enforce that `tensor` has reflection kind `reflect.Slice` before constructing `TensorProto`.
3. `add_index` (`TorchServing/CustomOp/src/add_index.cpp`) preserves the exact input tensor shape, rank, and scalar dtype, writing into a newly allocated zero-filled tensor and returning `output.clone()`.
4. TensorFlow SavedModel directories served by `tensorflow_model_server` must contain numeric version subdirectories (such as version `1` or `2`) holding the SavedModel protobuf, variables, and optional warmup assets.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### TensorFlow Serving HTTP REST Endpoints (Port `8501`)

Documented in `TFserving/README.md` and exercised by `TFserving/ClientAPI/python/post_request.py`:

| Method & Full Example URL | Request Body | Response Body | Notes |
| :--- | :--- | :--- | :--- |
| `POST http://localhost:8501/v1/models/half_plus_two:predict` | `{"instances": [1.0, 2.0, 5.0]}` | `{"predictions": [2.5, 3.0, 4.5]}` | Demo single-model serving |
| `POST http://localhost:8501/v1/models/Toy:predict` | `{"instances": [[1.0, 2.0]]}` | `{"predictions": [[0.999035]]}` | Default latest served version |
| `POST http://localhost:8501/v1/models/Toy_double:predict` | `{"instances": [[1.0, 2.0]]}` | `{"predictions": [[6.80301666]]}` | Multi-model config target (`Toy.config`) |
| `POST http://localhost:8501/v1/models/Toy/versions/2:predict` | `{"instances": [[1.0, 2.0]]}` | `{"predictions": [[0.999035]]}` | Explicit version routing; version labels are unsupported on REST |

### TensorFlow Serving gRPC Protocol (Port `8500`, Insecure Channel)

| gRPC Service | RPC Method | Request Proto | Response Proto | Client Implementations |
| :--- | :--- | :--- | :--- | :--- |
| `PredictionService` | `Predict` | `PredictRequest` | `PredictResponse` | `predict-service.go`, `predict-log.go`, `grpc_request.py`, `grpc_request_log.py`, C++ `predict-service` and `predict-log` `main.cc` |
| `PredictionService` | `GetModelMetadata` | `GetModelMetadataRequest` | `GetModelMetadataResponse` | `predict-model-metadata.go`, `grpc_metadata.py`, C++ `model-metadata` `main.cc` |
| `ModelService` | `GetModelStatus` | `GetModelStatusRequest` | `GetModelStatusResponse` | `model-status.go`, `grpc_model_status.py`, C++ `model-status` `main.cc` |
| `ModelService` | `HandleReloadConfigRequest` | `ReloadConfigRequest` | `ReloadConfigResponse` | `model-reload.go`, `grpc_reload_model.py`, C++ `model-reload` `main.cc` |

### CLI Interfaces and Server Flags

| Tool or Script | Flags & Arguments | Behavior |
| :--- | :--- | :--- |
| `tensorflow_model_server` | `--port=8500`, `--rest_api_port=8501`, `--model_name`, `--model_base_path`, `--model_config_file`, `--model_config_file_poll_wait_seconds=60`, `--monitoring_config_file` | Starts TensorFlow Serving with single or multi-model config polling and Prometheus metrics |
| `TFserving/ClientAPI/python/grpc_request.py` | `-m <model_name>`, `-v <version>`, `-l <version_label>` | Sends gRPC `Predict` request (e.g., `-m Toy -v 2` or `-m Toy -l canary`) and prints protobuf response |
| Go clients (`TFserving/ClientAPI/go/src/main/*.go`) | Standard `flag` bindings (`serverAddr`, `modelName`, `modelVersion`, etc.) | Connects via `grpc.Dial` with `grpc.WithInsecure()` and invokes target RPC |
| C++ clients (`TFserving/ClientAPI/cpp/.../main.cc`) | Boost `program_options` populating `server_addr`, `model_name` (`"Toy"`), `model_version` (`-1`), `model_version_label` (`""`) | Connects via insecure gRPC channel with `timout_in_sec = 5` and invokes target RPC |
| `TFserving/CustomOp/custom-op/Makefile` | Targets: `add_index_op`, `add_index_test`, `add_index_pip_pkg`, `zero_out_op`, `zero_out_test`, `zero_out_pip_pkg`, `time_two_gpu_only`, `time_two_op`, `time_two_test`, `clean` | Builds CPU and GPU shared objects, runs Python unit tests, builds pip wheels, or removes artifacts |

### Internal Library & Custom Operator Contracts

- **Go Utility API** (`TFserving/ClientAPI/go/src/utils/log.go`, `model.go`, `request.go`, `utils.go`):
  - `NewLogMetadata() *pb.LogMetadata`
  - `NewPredictionLog(request *pb.PredictRequest, response *pb.PredictResponse) *pb.PredictionLog`
  - `ModelVersion(version int64) *pb.ModelSpec_Version`
  - `ModelVersionLabel(label string) *pb.ModelSpec_VersionLabel`
  - `NewModelSpec() *pb.ModelSpec`
  - `NewGetModelStatusRequest() *pb.GetModelStatusRequest`
  - `NewModelConfig() *pb.ModelConfig`
  - `ModelServerConfigModelConfigList() *pb.ModelServerConfig_ModelConfigList`
  - `ModelServerConfigCustomModelConfig()`
  - `NewReloadConfigRequest() *pb.ReloadConfigRequest`
  - `NewPredictRequest() *pb.PredictRequest`
  - `NewGetModelMetadataRequest(field []string) *pb.GetModelMetadataRequest`
  - `MakeTensorProto(tensor interface{}, dataType string, shapeSize []int64) (*framework.TensorProto, error)`
  - `AddInput(pr *pb.PredictRequest, tensorName string, dataType framework.DataType, tensor interface{}, shapeSize []int64, shapeName []string) error`
  - `PrintTP(tp *framework.TensorProto, dim, idx int, indexes []int) int`
  - `PrintTensorProto(tp *framework.TensorProto)`
- **TorchScript Custom Op API** (`TorchServing/CustomOp/src/add_index.cpp`):
  - Registered via `TORCH_LIBRARY(my_ops, m) { m.def("add_index", &add_index); }`, exposing `torch::Tensor add_index(torch::Tensor input_tensor)` to Python and TorchScript as `torch.ops.my_ops.add_index(tensor)`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Go Protobuf Staging and Generation (`ProtocCmd.Run`, `main`)

`TFserving/ClientAPI/go/src/protoc.go` isolates `protoc` code generation per package using temporary sibling directories so failed runs do not corrupt existing stubs:

```go
func (pc *ProtocCmd) Run() error {
  root := filepath.Dir(pc.PkgDir)
  os.MkdirAll(root, 0777)
  tmp, err := ioutil.TempDir(root, filepath.Base(pc.PkgDir)+".")
  if err != nil { return err }
  defer os.RemoveAll(tmp)

  cmd := exec.Command("protoc", opts...)
  cmd.Args = append(cmd.Args, "--go_out="+pc.GoOpts+":"+tmp)
  for _, pattern := range pc.Inputs {
    files, err := filepath.Glob(pattern)
    if err != nil { return err }
    cmd.Args = append(cmd.Args, files...)
  }
  // Execute protoc and move generated package tree from tmp into pc.PkgDir
}
```

In `main()`, iterating over `cmds` logs `"==>"` plus `cmd.PkgDir` to `os.Stderr`. If `cmd.Run()` fails with `*exec.ExitError`, `main()` returns immediately (exit code `0`); for all other errors it writes `err` to `os.Stderr` and terminates via `os.Exit(1)`.

### 7.2 Go TensorProto Encoding and Recursive Traversal (`utils.go`)

`TFserving/ClientAPI/go/src/utils/utils.go` provides reflection-based tensor marshaling and output printing:

1. **String-to-Byte Conversion (`str2bytes`)**: Performs `str, ok := tensor.([]string)`. On type mismatch, prints `"error: string to byte failed."` and returns `(nil, false)`. Otherwise allocates `[][]byte` of `len(str)` and copies `[]byte(s)` per element.
2. **Typed TensorProto Creation (`MakeTensorProto` and `AddInput`)**:
   - Inspects `v := reflect.ValueOf(tensor)`. Rejects non-slice inputs (`v.Kind() != reflect.Slice`) with `errors.New("tensor must be slice")`.
   - `MakeTensorProto` translates string dtype keys (`"DT_HALF"`, `"DT_FLOAT"`, `"DT_DOUBLE"`, `"DT_INT16"`, `"DT_INT32"`, `"DT_INT8"`, `"DT_UINT8"`, `"DT_STRING"`, etc.) through `frameworkprotoMap` into `framework.DataType` enum constants, populates the matching typed slice field on `TensorProto`, and sets `TensorShape` dimensions from `shapeSize`.
   - `AddInput` switches directly on `framework.DataType` (mapping `DataType_DT_HALF` to `tp.HalfVal` via `[]int32`, `DataType_DT_FLOAT` to `tp.FloatVal`, `DataType_DT_STRING` via `str2bytes`, etc.), attaches `shapeSize` and optional `shapeName` labels, and stores `tp` under `pr.Inputs[tensorName]`.
3. **Recursive Row-Major Output Printing (`PrintTensorProto` and `PrintTP`)**:
   - `PrintTensorProto(tp)` invokes `PrintTP(tp, 0, 0, nil)`.
   - `PrintTP` recurses across `tp.TensorShape.Dim` from dimension `0` to `len(Dim)-1`, advancing flat cursor `idx` and printing `tp.FloatVal[idx]` with `fmt.Printf("%f\n", ...)` at leaf indices.

### 7.3 gRPC Client Request Construction and Timeout Control

- **Go Clients (`TFserving/ClientAPI/go/src/main/*.go`)**: Dial with `grpc.WithInsecure()`, fail fast via `grpclog.Fatalf`, defer `conn.Close()`, and scope each call with `context.WithTimeout` (`30` seconds for `predict-service.go`, `predict-log.go`, and `predict-model-metadata.go`; `20` seconds for `model-status.go` and `model-reload.go`). In `predict-log.go`, `NewPredictRequest()` initializes `SignatureName = "serving_default"`, attaches a numeric version only when `*modelVersion > -1`, executes `Predict`, and wraps request and response pairs through `NewPredictionLog`.
- **C++ Clients (`TFserving/ClientAPI/cpp/.../main.cc`)**: Parse CLI flags via Boost `variables_map`, configure a 5-second timeout (`timout_in_sec = 5`) on `ClientContext`, populate protobuf request objects (`PredictRequest`, `GetModelMetadataRequest`, `GetModelStatusRequest`, `ReloadConfigRequest`), and dispatch unary RPCs over an insecure channel.

### 7.4 LibTorch `add_index` Custom Operator (`TorchServing/CustomOp/src/add_index.cpp`)

The TorchScript operator computes element-wise addition of each element's flat zero-based linear index across arbitrary tensor ranks and all LibTorch numeric scalar types:

```cpp
template <typename T>
void add_index_kernel(T* input_data_ptr, int64_t sizes, T* output_data_ptr) {
  for (size_t i = 0; i < sizes; i++) {
    output_data_ptr[i] = input_data_ptr[i] + (T)i;
  }
}

torch::Tensor add_index(torch::Tensor input_tensor) {
  auto output = torch::zeros_like(input_tensor);
  int64_t dims = 1;
  for (size_t i = 0; i < input_tensor.dim(); ++i) {
    dims *= input_tensor.size(i);
  }
  AT_DISPATCH_ALL_TYPES(input_tensor.scalar_type(), "add_index", ([&] {
    add_index_kernel<scalar_t>(
        input_tensor.data_ptr<scalar_t>(), dims, output.data_ptr<scalar_t>());
  }));
  return output.clone();
}

TORCH_LIBRARY(my_ops, m) { m.def("add_index", &add_index); }
```

### 7.5 TensorFlow Custom Op Compilation and Packaging

`TFserving/CustomOp/custom-op/Makefile` queries the active Python TensorFlow installation for ABI-compatible flags (`tf.sysconfig.get_compile_flags()` and `tf.sysconfig.get_link_flags()`), compiles C++ op definitions and kernels with `g++ -fPIC -O2 -std=c++17 -shared`, and exposes a parallel Bazel build configured via `TFserving/CustomOp/custom-op/tf/tf_configure.bzl` and `configure.sh`. For distribution, `TFserving/CustomOp/custom-op/setup.py` overrides `Distribution` (`BinaryDistribution` returning `has_ext_modules() == True` and `is_pure() == False`) and `install` (`InstallPlatlib` forcing `install_lib = install_platlib`) so compiled `.so` extensions produce platform-tagged wheels under package name `tensorflow-custom-ops` (`0.0.1`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Parameters

| Parameter or File | Default or Scope | Purpose | Source |
| :--- | :--- | :--- | :--- |
| `GOPATH`, `GOBIN`, `GO111MODULE`, `PATH` | Parent dir, `GO111MODULE=on` | Configures Go workspace and binary path before running scripts | `TFserving/ClientAPI/go/src/env.sh` |
| `MODEL_NAME` | Set via Docker `-e` | Single-model name exposed by TensorFlow Serving container | `TFserving/README.md` |
| `server_addr` (C++) | `172.17.0.2:8500` (CMake variants) or `172.17.0.3:8500` (Make variants) | Default Docker bridge address for TensorFlow Serving gRPC port | C++ `main.cc` across all 4 variants |
| RPC Timeouts | Go predict `30` s, Go model service `20` s, C++ `5` s (`timout_in_sec`) | Per-RPC deadline guarding hung gRPC calls | Go `main/*.go`, C++ `main.cc` |
| `Toy.config`, `versionctrl.config`, `versionlabels.config` | Protobuf text format | Multi-model routing, explicit version selection, and gRPC version alias labels | `TFserving/ClientAPI/config/Toy.config`, `versionctrl.config`, `versionlabels.config` |
| `batchpara.config`, `monitor.config` | Protobuf text format | Server batching limits and Prometheus metrics endpoint configuration | `TFserving/ClientAPI/batch/batchpara.config`, `TFserving/ClientAPI/monitor/monitor.config` |
| Code Quality Configs | Tab size `2`, `yapf`, `pylint`, `mypy`, `clang-format`, `cmake-format` | Enforces formatting and static checks locally and in CI | `.pre-commit-config.yaml`, `.vscode/settings.json`, `pylintrc`, `.clang-format`, `.style.yapf` |

### Error Taxonomy and Edge Cases

- **Go Tensor Input Validation**: Passing a non-slice value to `MakeTensorProto` or `AddInput` returns `errors.New("tensor must be slice")`. Passing a non-`[]string` to `str2bytes` prints `"error: string to byte failed."` and returns `(nil, false)`.
- **gRPC Connection and RPC Failures**: Go clients exit fatally via `grpclog.Fatalf` if `grpc.Dial` fails. Server batching limit violations (configured via `TFserving/ClientAPI/batch/batchpara.config`) surface as gRPC `INVALID_ARGUMENT` (status code `3`), such as `"Task size 2 is larger than maximum batch size 1"`.
- **Protoc Runner Exit-Code Quirk**: In `TFserving/ClientAPI/go/src/protoc.go`, `main()` returns normally when `ProtocCmd.Run()` yields an `*exec.ExitError`, while calling `os.Exit(1)` for non-exit errors; reimplementers should preserve or intentionally tighten exit propagation based on compatibility needs.
- **Float-Only Output Printer**: `PrintTP` in `TFserving/ClientAPI/go/src/utils/utils.go` indexes `tp.FloatVal[idx]` unconditionally and assumes at least one shape dimension; calling `PrintTensorProto` on non-float or empty-shape tensors will panic with an out-of-range index.
- **Contiguous Memory Assumption in LibTorch Op**: `add_index` in `TorchServing/CustomOp/src/add_index.cpp` reads `input_tensor.data_ptr<scalar_t>()` directly without calling `.contiguous()`; non-contiguous strided views would read underlying storage sequentially rather than logical tensor order.
- **Protocol Feature Asymmetry**: Version alias labels configured in `TFserving/ClientAPI/config/versionlabels.config` (and queried via `-l canary`) work only on gRPC, not on the REST endpoint.
- **Incomplete GPU Makefile Target**: `TFserving/CustomOp/custom-op/Makefile` defines `time_two_gpu_only`, `time_two_op`, and `time_two_test` CUDA rules, but only `add_index` and `tensorflow_zero_out` source directories exist in the repository tree.

### Packaging and Deployment

- **TensorFlow Serving Container**: Official TensorFlow Serving image (`https://hub.docker.com/r/tensorflow/serving`) exposing port `8500` (gRPC) and port `8501` (REST), bind-mounting SavedModel directories and protobuf config files with optional polling (`--model_config_file_poll_wait_seconds=60`).
- **Client Build Containers**: Dedicated Dockerfiles are supplied for Go gRPC (`TFserving/ClientAPI/go/grpcgo.dockerfile`) and C++ static-library gRPC (`TFserving/ClientAPI/cpp/cmake-static-lib/grpc-cpp-static.dockerfile`).
- **Python Custom-Op Distribution**: Platform-specific wheel (`tensorflow-custom-ops` `0.0.1`, Apache 2.0) built via `TFserving/CustomOp/custom-op/build_pip_pkg.sh` and `TFserving/CustomOp/custom-op/setup.py`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Generate Go protobuf stubs and run Go client tests (from Go src directory)
bash TFserving/ClientAPI/go/src/basic-run-env.sh
bash TFserving/ClientAPI/go/src/build-api.sh
bash TFserving/ClientAPI/go/src/run.sh
bash TFserving/ClientAPI/go/src/version-label-test.sh

# 2. Query TensorFlow Serving via Python gRPC and REST clients
python3 TFserving/ClientAPI/python/grpc_request.py -m Toy -v 2
python3 TFserving/ClientAPI/python/grpc_request.py -m Toy -l canary
python3 TFserving/ClientAPI/python/post_request.py

# 3. Build, test, and package TensorFlow CPU custom ops
make -f TFserving/CustomOp/custom-op/Makefile add_index_op add_index_test
make -f TFserving/CustomOp/custom-op/Makefile zero_out_op zero_out_test
make -f TFserving/CustomOp/custom-op/Makefile add_index_pip_pkg

# 4. Build and test TorchServing LibTorch custom op
bash TorchServing/CustomOp/build.sh
bash TorchServing/CustomOp/test.sh
```

For C++ gRPC clients, execute the build helper for the chosen build system: `TFserving/ClientAPI/cpp/cmake-static-lib/build-cpp-api.sh`, `TFserving/ClientAPI/cpp/cmake/build-cpp-api.sh`, `TFserving/ClientAPI/cpp/make-static-lib/build-cpp-api.sh`, or `TFserving/ClientAPI/cpp/make/build-cpp-api.sh`.

### Ordered Reimplementation Steps

1. **Bootstrap Workspace & Quality Gates**: Create repository lint and CI configs (`.pre-commit-config.yaml`, `.clang-format`, `.style.yapf`, `pylintrc`, `.vscode/settings.json`, `.github/workflows/golinter.yaml`, `.github/workflows/pre-commit.yaml`).
2. **Author TensorFlow Serving Configs & Warmup**: Implement `TFserving/ClientAPI/config/Toy.config`, `versionctrl.config`, `versionlabels.config`, `TFserving/ClientAPI/batch/batchpara.config`, `TFserving/ClientAPI/monitor/monitor.config`, and `TFserving/ClientAPI/warmup/warmup.py` to generate `tf_serving_warmup_requests`.
3. **Implement Go Protobuf Generator & Client Suite**: Build `TFserving/ClientAPI/go/src/protoc.go` (`ProtocCmd`, `Run`, `main`) and bootstrap scripts (`build-api.sh`, `basic-run-env.sh`, `env.sh`), implement the four helper modules (`log.go`, `model.go`, `request.go`, `utils.go`), and wire the five binaries under `TFserving/ClientAPI/go/src/main/predict-service.go`, `predict-log.go`, `predict-model-metadata.go`, `model-status.go`, and `model-reload.go`.
4. **Implement C++ and Python Clients**: Create the five Boost-parsed C++ gRPC clients (`MetadataMap`, `RepeatModelConfig`, `OutMap`) across the four build layouts (CMake static `tfclient`, CMake direct, Make static, Make direct) and the six Python client scripts (`grpc_request.py`, `grpc_request_log.py`, `grpc_metadata.py`, `grpc_model_status.py`, `grpc_reload_model.py`, `post_request.py`).
5. **Implement TensorFlow Custom Ops & Serving Export**: Write `add_index` and `tensorflow_zero_out` C++ ops, kernels, Python wrappers, and unit tests; configure GNU Make (`Makefile`), Bazel (`WORKSPACE`, `BUILD`, `tf_configure.bzl`), and wheel packaging (`setup.py`, `build_pip_pkg.sh`); implement `TFserving/CustomOpServing/custom_op_model.py`.
6. **Implement LibTorch Custom Op**: Write `TorchServing/CustomOp/src/add_index.cpp` (`add_index_kernel`, `add_index`, `TORCH_LIBRARY`), wire root, `src`, and `tests` `CMakeLists.txt` files, add `add_index_test.py` and `add_index_float_test.py`, and verify with `build.sh` and `test.sh`.

### Grounded Source Provenance

- **Inspected Documentation & Configs**: `README.md`, `CONTRIBUTE.md`, `LICENSE`, `.gitignore`, `.clang-format`, `.style.yapf`, `pylintrc`, `.pre-commit-config.yaml`, `.vscode/settings.json`, `.github/workflows/golinter.yaml`, `.github/workflows/pre-commit.yaml`, `tests/.git-keep`, `TFserving/README.md`, `TFserving/ClientAPI/README.md`, `TFserving/ClientAPI/config/Toy.config`, `TFserving/ClientAPI/config/versionctrl.config`, `TFserving/ClientAPI/config/versionlabels.config`, `TFserving/ClientAPI/batch/batchpara.config`, `TFserving/ClientAPI/monitor/monitor.config`, `TFserving/ClientAPI/warmup/warmup.py`, `TFserving/ClientAPI/warmup/tf_serving_warmup_requests`, `TFserving/CustomOp/README.md`, `TFserving/CustomOp/custom-op/README.md`, `TFserving/CustomOp/custom-op/LICENSE`, `TFserving/CustomOpServing/README.md`, `TorchServing/README.md`.
- **Inspected Go Modules**: `TFserving/ClientAPI/go/README.md`, `TFserving/ClientAPI/go/grpcgo.dockerfile`, `TFserving/ClientAPI/go/protoc.sh`, `TFserving/ClientAPI/go/src/go.mod`, `TFserving/ClientAPI/go/src/proto/tensorflow/core/go.mod`, `TFserving/ClientAPI/go/src/proto/tensorflow/serving/go.mod`, `TFserving/ClientAPI/go/src/protoc.go`, `TFserving/ClientAPI/go/src/basic-run-env.sh`, `TFserving/ClientAPI/go/src/build-api.sh`, `TFserving/ClientAPI/go/src/env.sh`, `TFserving/ClientAPI/go/src/run.sh`, `TFserving/ClientAPI/go/src/version-label-test.sh`, `TFserving/ClientAPI/go/src/main/model-reload.go`, `TFserving/ClientAPI/go/src/main/model-status.go`, `TFserving/ClientAPI/go/src/main/predict-log.go`, `TFserving/ClientAPI/go/src/main/predict-model-metadata.go`, `TFserving/ClientAPI/go/src/main/predict-service.go`, `TFserving/ClientAPI/go/src/utils/log.go`, `TFserving/ClientAPI/go/src/utils/model.go`, `TFserving/ClientAPI/go/src/utils/request.go`, `TFserving/ClientAPI/go/src/utils/utils.go`.
- **Inspected C++ & Python Clients**: `TFserving/ClientAPI/cpp/cmake-static-lib/README.md`, `TFserving/ClientAPI/cpp/cmake-static-lib/grpc-cpp-static.dockerfile`, `TFserving/ClientAPI/cpp/cmake-static-lib/build-cpp-api.sh`, `TFserving/ClientAPI/cpp/cmake-static-lib/src/cmake-static-lib/CMakeLists.txt`, `TFserving/ClientAPI/cpp/cmake/build-cpp-api.sh`, `TFserving/ClientAPI/cpp/make-static-lib/build-cpp-api.sh`, `TFserving/ClientAPI/cpp/make-static-lib/src/static-lib/Makefile`, `TFserving/ClientAPI/cpp/make/build-cpp-api.sh`, `TFserving/ClientAPI/cpp/make/src/tmp/Makefile`, `TFserving/ClientAPI/cpp/make/src/tmp/main.cc`, all 20 client `main.cc` and paired `CMakeLists.txt` or `Makefile` files across `cmake-static-lib`, `cmake`, `make-static-lib`, and `make`, plus `TFserving/ClientAPI/python/README.md`, `grpc_metadata.py`, `grpc_model_status.py`, `grpc_reload_model.py`, `grpc_request.py`, `grpc_request_log.py`, and `post_request.py`.
- **Inspected Custom Op Modules**: `TFserving/CustomOp/custom-op/Makefile`, `TFserving/CustomOp/custom-op/setup.py`, `TFserving/CustomOp/custom-op/MANIFEST.in`, `TFserving/CustomOp/custom-op/build_pip_pkg.sh`, `TFserving/CustomOp/custom-op/configure.sh`, `TFserving/CustomOp/custom-op/.bazelrc`, `TFserving/CustomOp/custom-op/WORKSPACE`, `TFserving/CustomOp/custom-op/BUILD`, `TFserving/CustomOp/custom-op/tf/BUILD`, `TFserving/CustomOp/custom-op/tf/BUILD.tpl`, `TFserving/CustomOp/custom-op/tf/tf_configure.bzl`, `TFserving/CustomOp/custom-op/add_index/BUILD`, `TFserving/CustomOp/custom-op/add_index/__init__.py`, `TFserving/CustomOp/custom-op/add_index/cc/kernels/add_index_kernels.cc`, `TFserving/CustomOp/custom-op/add_index/cc/ops/add_index_ops.cc`, `TFserving/CustomOp/custom-op/add_index/python/__init__.py`, `TFserving/CustomOp/custom-op/add_index/python/ops/__init__.py`, `TFserving/CustomOp/custom-op/add_index/python/ops/add_index_ops.py`, `TFserving/CustomOp/custom-op/add_index/python/ops/add_index_ops_test.py`, `TFserving/CustomOp/custom-op/tensorflow_zero_out/BUILD`, `TFserving/CustomOp/custom-op/tensorflow_zero_out/__init__.py`, `TFserving/CustomOp/custom-op/tensorflow_zero_out/cc/kernels/zero_out_kernels.cc`, `TFserving/CustomOp/custom-op/tensorflow_zero_out/cc/ops/zero_out_ops.cc`, `TFserving/CustomOp/custom-op/tensorflow_zero_out/python/__init__.py`, `TFserving/CustomOp/custom-op/tensorflow_zero_out/python/ops/__init__.py`, `TFserving/CustomOp/custom-op/tensorflow_zero_out/python/ops/zero_out_ops.py`, `TFserving/CustomOp/custom-op/tensorflow_zero_out/python/ops/zero_out_ops_test.py`, `TFserving/CustomOpServing/custom_op_model.py`, `TorchServing/CustomOp/CMakeLists.txt`, `TorchServing/CustomOp/build.sh`, `TorchServing/CustomOp/test.sh`, `TorchServing/CustomOp/src/CMakeLists.txt`, `TorchServing/CustomOp/src/add_index.cpp`, `TorchServing/CustomOp/tests/CMakeLists.txt`, `TorchServing/CustomOp/tests/add_index_test.py`, `TorchServing/CustomOp/tests/add_index_float_test.py`.
- **Grounded Symbols**: `main`, `ProtocCmd`, `ProtocCmd.Run`, `Run`, `NewLogMetadata`, `NewPredictionLog`, `ModelVersion`, `ModelVersionLabel`, `NewModelSpec`, `NewGetModelStatusRequest`, `NewModelConfig`, `ModelServerConfigModelConfigList`, `ModelServerConfigCustomModelConfig`, `NewReloadConfigRequest`, `NewPredictRequest`, `NewGetModelMetadataRequest`, `str2bytes`, `MakeTensorProto`, `AddInput`, `PrintTP`, `PrintTensorProto`, `add_index_kernel`, `add_index`, `TORCH_LIBRARY`, `MetadataMap`, `RepeatModelConfig`, `OutMap`, `InstallPlatlib`, `BinaryDistribution`.
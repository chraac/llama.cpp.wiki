## Summary 

This fork is based on zhouwg's [initial PR](https://github.com/ggml-org/llama.cpp/pull/6869) and performs further refactoring and improvements to introduce support for the Qualcomm QNN backend to GGML.

This backend is organized into three distinct integration layers:

```mermaid
graph TB
    subgraph GGML Adaptation Layer
        A1[Graph Caching, Mapping, and Execution]
        A2[Tensor Binding and Execution Flow]
    end

    subgraph QNN Object Layer
        B1[QNN System and Instance Management]
        B2[Dynamic Resource Handling]
    end

    subgraph Utility Layer
        C1[Dynamic Library Loading & Search Path Management]
        C2[General Utilities]
    end

    %% Relations to illustrate stack dependency
    A1 -->|Uses| B1
    A2 -->|Uses| B1
    B1 -->|Relies on| C1
```

1. GGML Adaptation Layer

   - **Graph Caching, Mapping, and Execution:**
     - Provides a robust mechanism to map a GGML computation graph into a corresponding QNN graph, allowing efficient offloading of operations to the QNN accelerator.
     - Implements graph caching strategies (in [`backend-ops.cpp`](https://github.com/chraac/llama.cpp/blob/84328ffbda6bd3955a7019dc53e8fb59a6fa416b/ggml/src/ggml-qnn/backend-ops.cpp#L159)) to minimize redundant graph creation and boost execution performance.
     - Seamlessly translates GGML operations into corresponding QNN op objects using specialized op constructors and configuration functions (configured in [`op-config-caps.cpp`](https://github.com/chraac/llama.cpp/blob/dev-refactoring/ggml/src/ggml-qnn/op-config-caps.cpp) and [`op-config-impl.cpp`](https://github.com/chraac/llama.cpp/blob/dev-refactoring/ggml/src/ggml-qnn/op-config-impl.cpp)).

   - **Tensor Binding and Execution Flow:**
     - Adapts GGML tensor objects to the QNN backend (see [`tensor.hpp`]([tensor.hpp](https://github.com/chraac/llama.cpp/blob/84328ffbda6bd3955a7019dc53e8fb59a6fa416b/ggml/src/ggml-qnn/tensor.hpp#L23)) and [`graph.hpp`](https://github.com/chraac/llama.cpp/blob/84328ffbda6bd3955a7019dc53e8fb59a6fa416b/ggml/src/ggml-qnn/graph.hpp#L15)), managing both host and RPC memory via buffer interfaces like [`qnn_buffer_interface`](https://github.com/chraac/llama.cpp/blob/84328ffbda6bd3955a7019dc53e8fb59a6fa416b/ggml/src/ggml-qnn/buffer.hpp#L16C7-L16C28).
     - Ensures proper data flow between GGML graphs and QNN execution contexts through carefully handled [tensor binding/unbinding](https://github.com/chraac/llama.cpp/blob/84328ffbda6bd3955a7019dc53e8fb59a6fa416b/ggml/src/ggml-qnn/tensor.hpp#L171) procedures.

2. QNN Object Layer

   - **QNN System and Instance Management:**
     - Encapsulates the QNN system via the [`qnn_system_interface`](https://github.com/chraac/llama.cpp/blob/84328ffbda6bd3955a7019dc53e8fb59a6fa416b/ggml/src/ggml-qnn/qnn-lib.hpp#L44) class, originally derived from [executorch](https://github.com/pytorch/executorch/blob/b6bd89df5cc9c4d36fa1f7e6cb9d85b1899ce1fc/backends/qualcomm/runtime/backends/QnnSysFunctionInterface.h#L26), to create and free the QNN system context.
     - Manages QNN instance creation and initialization via the [`qnn_instance`](https://github.com/chraac/llama.cpp/blob/84328ffbda6bd3955a7019dc53e8fb59a6fa416b/ggml/src/ggml-qnn/qnn-lib.hpp#L175) class
     - Implements backend loading routines (e.g., `load_backend()` and `load_system()`) that retrieve provider lists and choose valid QNN interfaces based on API version checks.
     - Uses caching mechanisms for loaded backends and tracks library handles to guarantee proper cleanup during finalization.

   - **Dynamic Resource Handling:**
     - Integrates fallback mechanisms in [`load_lib_with_fallback()`](https://github.com/chraac/llama.cpp/blob/84328ffbda6bd3955a7019dc53e8fb59a6fa416b/ggml/src/ggml-qnn/qnn-lib.cpp#L66) to reliably load both the system and RPC libraries.
     - Manages RPC memory allocation and deallocation via function pointer resolution from the loaded RPC library.

3. Utility Layer

   - **Dynamic Library Loading & Search Path Management:**
     - Implements functions in [`qnn-lib.cpp`](https://github.com/chraac/llama.cpp/blob/84328ffbda6bd3955a7019dc53e8fb59a6fa416b/ggml/src/ggml-qnn/qnn-lib.cpp#L1) to manage dynamic library loading with fallbacks.
     - Uses helper routines such as `insert_path()` and `set_qnn_lib_search_path()` to configure environment variables (like `LD_LIBRARY_PATH` on Linux and `ADSP_LIBRARY_PATH` on Android) based on a custom library search path.

   - **General Utilities:**
     - Provides detailed error and debug logging through QNN logging macros.

## Key Features and Improvements

- **Graph Mapping Mechanism:**
  - Efficient mapping of GGML graphs into QNN graphs is a standout feature, enabling the offloading and execution of computation graphs on hardware accelerators (see [graph.hpp](https://github.com/chraac/llama.cpp/blob/84328ffbda6bd3955a7019dc53e8fb59a6fa416b/ggml/src/ggml-qnn/graph.hpp#L22) and [backend-ops.cpp](https://github.com/chraac/llama.cpp/blob/84328ffbda6bd3955a7019dc53e8fb59a6fa416b/ggml/src/ggml-qnn/backend-ops.cpp#L532)).
  - Graph caching strategies help reuse QNN graphs to reduce redundancy and enhance performance.
  - The translation of GGML operations into corresponding QNN ops supports various data types and parameter configurations.

- **Backend Context and Device Management:**
  - Comprehensive QNN instance initialization supports API negotiation, enhanced error handling, and detailed device property logging.
  - Detailed logs (chipset description, HTP architecture, VTCM memory size) facilitate debugging and performance tuning.

## Build

For build instructions please refer to [this page](https://github.com/chraac/llama.cpp/wiki/How-to-Build)

## Testing

- Basic functionality of the QNN backend has been verified on Android, Linux, and Windows platforms using `test-backend-ops`—this is integrated into the [pipeline](https://github.com/chraac/llama-cpp-qnn-builder) for each commit node of the `dev-refactoring` branch.

  | Platform | test-backend-ops | full console output |
  | -- | -- | - |
  | Android | ![2ac8fce111ee0047a5a8b43808047ff2](https://github.com/user-attachments/assets/8a534661-c9b1-4e98-8128-27ed00a7b971) | [test-backend-ops_all_android_ff033e1.log](https://drive.google.com/file/d/1LbOH0jkFSNJfZ4Nog2ifyXKdW5ZQbEVh/view?usp=sharing) |
  | Linux | ![image](https://github.com/user-attachments/assets/695a358e-b0ee-4f4b-b74c-7901533a76fa) | [test-backend-ops_all_linux_ff033e1.log](https://drive.google.com/file/d/1WWlO4y4tbuuBUogana9lBWomUI4aR_c1/view?usp=sharing) |
  | Windows | To be Fill |


- Proper graph creation and execution paths are confirmed through detailed log messages.
- Memory registration and cleanup within tensor binding functions have been thoroughly checked.
- Table below shows GIFs of qnn backend running on different platforms
  | Platform | Soc | Model | Gif | Origin video |
  | -- | -- | -- | -- | -- |
  | Android | 8 Gen 2 | llama-3-8B-Instruct-Q4_K_M | ![Recording_Muted_hevc_14_126_640](https://github.com/user-attachments/assets/44941527-0256-44f8-9a6a-a6ae35de5c95) | [Recording_Muted_hevc.mp4](https://drive.google.com/file/d/1tn66yHr4IlTDLgnrGi49Lize8n-OTSIW/view?usp=sharing) |
  | Windows | To be Fill | 

## Current state

- The test-backend-ops suite passes on all platforms, including support for both qnn-npu and qnn-gpu devices.
- Testing with llama3.2-1b/3b-f16/32 models yields expected results.
- Quantized matrix multiplication is under development; for quantized modules, the CPU backend may be used as a fallback.

## Future development

- Further feature support and device-specific optimizations are planned (see also the [project backlog](https://github.com/users/chraac/projects/2/views/3)).
- Future iterations will add support for quantization data types, with efforts underway to map GGML's block quantization structure into QNN.

## Resources

### Project 
[qnn backend](https://github.com/users/chraac/projects/2)

### [Pipeline](https://github.com/chraac/llama-cpp-qnn-builder) 
[![Build and run tests](https://github.com/chraac/llama-cpp-qnn-builder/actions/workflows/build_and_run_tests.yml/badge.svg)](https://github.com/chraac/llama-cpp-qnn-builder/actions/workflows/build_and_run_tests.yml)

---
title: TensorRT
---
[TensorRT](https://developer.nvidia.com/tensorrt) optimizes a trained model for NVIDIA GPUs and runs it. It combines layers and selects the fastest kernels for your GPU. The result is an **engine** file. This guide is for TensorRT 11.5.

## Ways to Convert a Model

- **ONNX file**: use the TensorRT API or the `trtexec` tool. The conversion is all or nothing.
- **Network Definition API**: build the network layer by layer in C++ or Python.
- **PyTorch**: [Torch-TensorRT](https://github.com/pytorch/TensorRT) converts models inside PyTorch.
- **TensorFlow**: TF-TRT ended with TensorFlow 2.17. For a newer version, export the model to ONNX.

An operator that TensorRT does not support needs a plugin. NVIDIA Triton Inference Server can serve the engines.

## Workflow

### Export the Model

Save the model as an ONNX file, for example with `torch.onnx.export` in PyTorch.

### Select a Batch Size

A small batch size gives low latency. A large batch size gives high throughput.

The batch size is part of the input shape of the ONNX model. For a variable size, export the model with a dynamic first dimension. Then give TensorRT the minimum, optimal, and maximum shapes.

### Select a Precision

TensorRT supports FP32, TF32, FP16, and INT8, among others. A lower precision is faster and uses less memory, but it can lose accuracy.

The precision is part of the ONNX model. [Model Optimizer](https://github.com/NVIDIA/Model-Optimizer) changes it before the conversion:

Install it in its own virtual environment:

```bash
pip install "nvidia-modelopt[onnx]"
```

**FP16**
```bash
python -m modelopt.onnx.autocast --onnx_path model.onnx --output_path model_fp16.onnx --low_precision_type fp16
```

**INT8**
```bash
python -m modelopt.onnx.quantization --onnx_path model.onnx --quantize_mode int8 --output_path model_int8.onnx
```

The FP16 model has FP16 inputs and outputs. The [[#Python|Python]] script converts the input to the type that the engine needs.

Without calibration data, Model Optimizer uses random data. For good accuracy, give it real inputs with `--calibration_data_path`.

### Convert and Deploy

Convert the ONNX model to an engine with [[#Python|Python]] or [[#trtexec|trtexec]]. Then load the engine with the TensorRT runtime, in C++ or Python.

An engine works with the GPU type and the TensorRT version that built it. Build it again after an update.

## Install

### pip

The wheels need Python 3.11 to 3.14 and an NVIDIA driver 580 or newer. They do not have `trtexec`.

```bash
python -m venv .venv
source .venv/bin/activate
pip install tensorrt "cupy-cuda13x[ctk]" numpy
```

In fish, use `source .venv/bin/activate.fish`. CuPy holds the input and output in GPU memory. The downloads are some gigabytes.

### NGC Container

The [NGC](https://catalog.ngc.nvidia.com/) container of TensorRT has `trtexec`. Docker needs the NVIDIA Container Toolkit to give the container your GPU.

```bash
sudo pacman -S docker nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

Start the container in the folder with your model:

```bash
docker run --gpus all -it --rm -v "$PWD":/workspace/model -w /workspace/model nvcr.io/nvidia/tensorrt:26.12-py3
```

## Usage

### trtexec

Run this in the container:

```bash
trtexec --onnx=model.onnx --saveEngine=engine.trt
```

For a dynamic batch size (here the input has the name `input`):

```bash
trtexec --onnx=model.onnx --saveEngine=engine.trt --minShapes=input:1x3x224x224 --optShapes=input:8x3x224x224 --maxShapes=input:16x3x224x224
```

Old precision options such as `--fp16` and `--int8` are gone. `trtexec` stops with `Unknown option`.

### Python

This script builds an engine from `model.onnx`, saves it, loads it, and runs it one time. The example model has one input with the name `input` and the shape `1x3x224x224`. Change the last lines for your model.

```python
import cupy as cp
import numpy as np
import tensorrt as trt

logger = trt.Logger(trt.Logger.WARNING)


def build_engine(onnx_path, engine_path):
    builder = trt.Builder(logger)
    network = builder.create_network(0)
    parser = trt.OnnxParser(network, logger)
    if not parser.parse_from_file(onnx_path):
        errors = [str(parser.get_error(i)) for i in range(parser.num_errors)]
        raise RuntimeError("\n".join(errors))

    config = builder.create_builder_config()
    engine_bytes = builder.build_serialized_network(network, config)
    if engine_bytes is None:
        raise RuntimeError("The engine build failed.")
    with open(engine_path, "wb") as file:
        file.write(engine_bytes)


def load_engine(engine_path):
    runtime = trt.Runtime(logger)
    with open(engine_path, "rb") as file:
        return runtime.deserialize_cuda_engine(file.read())


def run_engine(engine, inputs):
    context = engine.create_execution_context()
    stream = cp.cuda.Stream()
    buffers = {}
    output_names = []

    with stream:
        # Each input and output needs a buffer in GPU memory.
        for i in range(engine.num_io_tensors):
            name = engine.get_tensor_name(i)
            dtype = trt.nptype(engine.get_tensor_dtype(name))
            if engine.get_tensor_mode(name) == trt.TensorIOMode.INPUT:
                buffers[name] = cp.ascontiguousarray(cp.asarray(inputs[name], dtype=dtype))
            else:
                shape = tuple(context.get_tensor_shape(name))
                buffers[name] = cp.empty(shape, dtype=dtype)
                output_names.append(name)
            context.set_tensor_address(name, buffers[name].data.ptr)

        if not context.execute_async_v3(stream.ptr):
            raise RuntimeError("The inference failed.")
        stream.synchronize()
        return {name: cp.asnumpy(buffers[name]) for name in output_names}


if __name__ == "__main__":
    build_engine("model.onnx", "engine.trt")
    engine = load_engine("engine.trt")
    image = np.random.rand(1, 3, 224, 224).astype(np.float32)
    for name, value in run_engine(engine, {"input": image}).items():
        print(name, value.shape, value.dtype)
```

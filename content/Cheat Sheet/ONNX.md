---
title: ONNX Cheat Sheet
tags:
  - CheatSheet
---
## Change a Model

**Load a model**
```python
import onnx

model = onnx.load("model.onnx")
```

**Change the op set**
```python
from onnx import version_converter

model = version_converter.convert_version(model, version)
```

**Set the first dimension (the batch size) of each input and output to 1**
```python
for input_layer in model.graph.input:
    input_dim = input_layer.type.tensor_type.shape.dim
    input_dim[0].dim_value = 1
for output_layer in model.graph.output:
    output_dim = output_layer.type.tensor_type.shape.dim
    output_dim[0].dim_value = 1
```

**Save the model**
```python
onnx.save(model, "model-new.onnx")
```

## ONNX Runtime

**Check that CUDA is available**
```bash
python -c "import onnxruntime as ort; print('ONNX Runtime CUDA available:', 'CUDAExecutionProvider' in ort.get_available_providers())"
```

**Get the layers**
```python
import onnxruntime

session = onnxruntime.InferenceSession(model_path)
input_layers = session.get_inputs()
output_layers = session.get_outputs()
```

**Get the name, shape, and type of a layer**
```python
# Name
input_layers[0].name
# Shape
input_layers[0].shape
# Type
input_layers[0].type
```

**Run inference**
```python
input_name = input_layers[0].name
output_name = output_layers[0].name

result = session.run([output_name], {input_name: input_data})
```

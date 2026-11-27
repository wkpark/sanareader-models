# Notices

Each model here is a format conversion of someone else's work, redistributed under its license.

## flattener_dewarp_712x488_fp16.tflite, flattener_gate_192x144_fp16.tflite

- Source: DevWorld/flattener 1.1.0 (https://huggingface.co/DevWorld/flattener,
  https://github.com/deveworld/flattener), Apache License 2.0. The dewarp model is derived from
  UVDoc (https://github.com/tanguymagne/UVDoc), whose portions are under the MIT License.
- Changes: the PyTorch weights (dewarp) and the ONNX model (gate) were converted to TFLite with
  fp16 weights (ONNX export, onnx2tf). The weights were not retrained or otherwise changed;
  fp16 rounding changes the outputs by a fraction of a pixel.
- License texts: LICENSES/Flattener.txt (Apache-2.0, then UVDoc's MIT).

## dewarp_sdoc31_720x512_fp16.tflite

- Source: SyntheticDoc original_31x45 checkpoint, MIT License.
- Changes: only the backward-map head was exported (ONNX), then converted to TFLite with fp16
  weights. The weights were not retrained.
- License text: LICENSES/SyntheticDoc.txt.

## corners_docaligner_lc100_256_fp16.tflite

- Source: DocsaidLab/DocAligner LC100 (https://github.com/DocsaidLab/DocAligner), Apache License 2.0.
- Changes: the released ONNX model's graph was adjusted so that it converts, then converted to
  TFLite with fp16 weights. The weights were not retrained.
- License text: LICENSES/DocAligner.txt.

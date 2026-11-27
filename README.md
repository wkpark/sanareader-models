# Sana Reader models

TFLite (fp16) conversions of public document-flattening models, as used by the Sana Reader
Android app. The files are in this repository's releases; the weights are the authors' own,
converted without retraining.

| File | What it does | Source | License |
|---|---|---|---|
| `flattener_dewarp_712x488_fp16.tflite` | page unwarping grid (45 × 31) from a 712 × 488 photo | [DevWorld/flattener](https://huggingface.co/DevWorld/flattener) 1.1.0 `dewarp` ([code](https://github.com/deveworld/flattener)), derived from [UVDoc](https://github.com/tanguymagne/UVDoc) | Apache-2.0; UVDoc portions MIT |
| `flattener_gate_192x144_fp16.tflite` | how likely each point of a 192 × 144 photo is page | DevWorld/flattener 1.1.0 `gate` | Apache-2.0 |
| `dewarp_sdoc31_720x512_fp16.tflite` | page unwarping backward map (31 × 45) from a 720 × 512 photo | SyntheticDoc `original_31x45` checkpoint | MIT |
| `corners_docaligner_lc100_256_fp16.tflite` | page corner heatmaps from a 256 × 256 photo | [DocsaidLab/DocAligner](https://github.com/DocsaidLab/DocAligner) LC100 | Apache-2.0 |

Download and check:

```sh
gh release download v1 --repo wkpark/sanareader-models
sha256sum -c SHA256SUMS.txt
```

See [NOTICE.md](NOTICE.md) for what was changed, and [LICENSES](LICENSES) for the license texts.
These are conversions for on-device inference; for training or the original models, use the
sources above.

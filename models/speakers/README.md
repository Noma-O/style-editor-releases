# Speaker finder models (used by Style Editor's speaker-coloured captions)

| File | What it is | Source | Licence |
|---|---|---|---|
| segmentation.onnx | Splits sound into speaker turns (pyannote segmentation 3.0, int8 ONNX) | https://huggingface.co/pyannote/segmentation-3.0, converted by k2-fsa/sherpa-onnx | MIT (see LICENSE-segmentation.txt), Copyright (c) 2022 CNRS |
| voice.onnx | Voice prints (CAM++ trained on VoxCeleb, 3D-Speaker) | https://github.com/modelscope/3D-Speaker, ONNX from k2-fsa/sherpa-onnx release "speaker-recongition-models" | Apache License 2.0 |

Both run on the user's own Mac through sherpa-onnx (Apache-2.0). Nothing is sent anywhere.

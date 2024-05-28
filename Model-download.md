This page documents multiple sources of models for the ControlNet extension.

### Introduction
ControlNets allow yout to guide the image generation with user supplied images. 
The original implentation with examples can be found in https://github.com/lllyasviel/ControlNet.

### Installation
After you download models, please put them under `models/ControlNet`.
You need to download model files ending with ".pth" / ".safetensors" / ".bin".
Do not right-click the filenames in HuggingFace website to download. Some users right-clicked those HuggingFace HTML websites and saved those HTML pages as PTH/YAML files. They are not downloading correct files. Instead, please click the small download arrow “↓” icon in HuggingFace to download.

### Stable Diffusion 1.5 / 2.0
#### Official ControlNet 1.1 models
Stable Diffusion 1.5 and Stable Diffusion 2.0 ControlNet models are compatible with each other.
There are three different type of models available of which one needs to be present for ControlNets to function
- **LARGE** - these are the original models supplied by the author of ControlNet. Each of them is 1.45 GB large and can be found [here](https://huggingface.co/lllyasviel/ControlNet-v1-1/tree/main).
- **MEDIUM** - these have been shrunk to half their size by converting them to 16 bit. Each of them is 723 MB large and can be found [here](https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main).
- **SMALL** - these are LoRa implementations that only use 136 MB each and can be found [here](https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main).

#### ControlNet++ models
[ControlNet++](https://liming-ai.github.io/ControlNet_Plus_Plus/) offers better alignment of output against input condition by replacing the latent space loss function with pixel space cross entropy loss between input control condition and control condition extracted from diffusion output during training. You can download models in following sources:
- **LARGE (fp32)** - https://huggingface.co/spaces/limingcv/ControlNet-Plus-Plus/tree/main/checkpoints
- **MEDIUM (fp16)** - https://huggingface.co/huchenlei/ControlNet_plus_plus_collection_fp16/tree/main 

### Stable Diffusion XL
There is no official SDXL ControlNet model. All models come from Stable Diffusion community. Here are some collections of SDXL models:
#### [Lvmin's collection](https://huggingface.co/lllyasviel/sd_control_collection/tree/main)
- diffusers ControlNet
- Controllllite
- Stability AI Control LoRA
- T2I Adapter
#### [Qinglong's Controllllite SDXL models](https://huggingface.co/bdsqlsz/qinglong_controlnet-lllite/tree/main)
- Normal Dsine(NEW)
- Tile realistic
- Tile anime
- MLSD
- DW pose
- Normal
- Recolor Luminance
- Softedge
- Segment animeface
#### [TTPLanet Tile Realistic](https://civitai.com/models/330313/ttplanetsdxlcontrolnettilerealistic)
A realistic tile model trained by community for SDXL.

#### [2vXpSwA7 cnlllite](https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet)
grey2color and anystyle

#### [MistoLine](https://huggingface.co/TheMistoAI/MistoLine/tree/main)
mistoLine SDXL softedge model

#### [Kataragi's SDXL models](https://huggingface.co/kataragi/)
Kataragi has several SDXL models trained. Half precision models (2.5G) and rank128 LoRAs (400MB) are provided.
- [Inpaint](https://huggingface.co/kataragi/controlnetXL_inpaint/tree/main)
- [Recolor](https://huggingface.co/kataragi/ControlNet-recolorXL/tree/main)
- [Lineart](https://huggingface.co/kataragi/ControlNet-LineartXL/tree/main)
- [Line2Color](https://huggingface.co/kataragi/controlnetXL_line2color/tree/main)

#### [Xinsir's SDXL models](https://huggingface.co/xinsir)
- [Canny](https://huggingface.co/xinsir/controlnet-canny-sdxl-1.0)
- [Openpose](https://huggingface.co/xinsir/controlnet-openpose-sdxl-1.0)
- [Scribble](https://huggingface.co/xinsir/controlnet-scribble-sdxl-1.0)
- [Scribble-Anime](https://huggingface.co/xinsir/anime-painter)

### Extensions
Other models supported in the ControlNet extension.

**Animal Openpose [SD1.5]** [Original Project repo](https://github.com/Mikubill/sd-webui-controlnet/discussions/2351) - [Models](https://huggingface.co/huchenlei/animal_openpose/tree/main)

**IPAdapter [SD1.5 / SDXL]** [Original Project repo](https://github.com/tencent-ailab/IP-Adapter) - [Models](https://huggingface.co/h94/IP-Adapter/tree/main)

**IPAdapter FaceID [SD1.5 / SDXL]** [Original Project repo](https://huggingface.co/h94/IP-Adapter-FaceID) - [Models](https://huggingface.co/h94/IP-Adapter-FaceID/tree/main)

**IPAdapter Composition [SD1.5 / SDXL]** [Models](https://huggingface.co/ostris/ip-composition-adapter/tree/main) [Note: need to rename model files to `ip-adapter_plus_composition_sd15.safetensors` and `ip-adapter_plus_composition_sdxl.safetensors`]

**PhotoMaker [SDXL]** [Original Project repo](https://github.com/TencentARC/PhotoMaker) - [Models](https://github.com/TencentARC/PhotoMaker#-download-models)

**InstantID [SDXL]** [Original Project repo](https://github.com/InstantID/InstantID) - Follow instruction in [here](https://github.com/Mikubill/sd-webui-controlnet/discussions/2589)

**Fooocus Inpaint [SDXL]**  [patch](https://huggingface.co/lllyasviel/fooocus_inpaint/resolve/main/inpaint_v26.fooocus.patch) - Needs a little more explanation

### T2I Adapter
https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models
## Requirements
### Software
* [CUDA](https://developer.nvidia.com/cuda-downloads) - Nvidia GPUs
* [ROCm](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/install/quick-start.html) - AMD GPUs
* Python3 _(Recommended: **3.14**)_
* Git

### Hardware
| Device     | Backend     | Minimum |
| ---------- | ----------- | ------ |
| Nvidia GPU | CUDA/Vulkan | RTX 3000 Series |
| AMD GPU    | ROCm/Vulkan | RX 7000 Series  |
| GPU        | Vulkan      | Any GPU  |
| iGPU       | Vulkan      | Ryzen 5000 or Intel 10th Gen |
| CPU        | CPU         | Ryzen 5000 or Intel 10th Gen |

## Installation
To install WebSearch AI, run the following commands:
1. Open a terminal where you want to install the project
2. `git clone https://github.com/Drinkingpants74/WebSearchAI`
3. `cd WebSearchAI/`

### Linux/MacOS
Run `start.sh` or `install.sh` and follow the instructions.

### Windows
Run `start.ps1` or `install.ps1` and follow the instructions.
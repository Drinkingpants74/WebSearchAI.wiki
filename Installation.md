# Installation

To install WebSearch AI, run the following commands:
1. Open a terminal where you want to install the project
2. `git clone https://github.com/Drinkingpants74/WebSearchAI`
3. `cd WebSearchAI/`

### Linux/MacOS
Run `start.sh` or `install.sh` and follow the instructions.

### Windows
Run `start.bat` or `install.bat` and follow the instructions.

## ROCm Installation Note
If the installer script doesn't work on your system, try running these commands:
1. `source .venv/bin/activate`
2. `pip uninstall llama-cpp-python`
3. `HIPCXX="$(hipconfig -l)/clang" HIP_PATH="$(hipconfig -R) CMAKE_ARGS="-DGGML_HIPBLAS=on" pip install llama-cpp-python`

If step 3 gives you an error message, directly path to `hipconfig` for the command. So on Linux Mint:

`HIPCXX="$(/opt/rocm-<VERSION>/bin/hipconfig -l)/clang" HIP_PATH="$(/opt/rocm-<VERSION>/hipconfig -R) CMAKE_ARGS="-DGGML_HIPBLAS=on" pip install llama-cpp-python`

Adjust the path as necessary for your ROCm install path. To find it, run `find / -name hipconfig`
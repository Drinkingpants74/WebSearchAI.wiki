### Choosing an AI Model
The best place to find an AI Model is on [Hugging Face](https://huggingface.co).

Use these guidelines to help you choose the best model for your needs
* It must be a [Text Generation LLM](https://huggingface.co/models?pipeline_tag=text-generation&sort=trending)
* It must fit inside your computers resources (More on that below)
* It should be fairly recent (Within 2 years of initial release)

### Does this Model fit in my computer?
There are 3 ways to determine this:
1. GPU Only - How much VRAM your GPU has. Ex: AMD RX 7800 XT = 16GB
2. CPU Only - How much System RAM you have. Ex: 32GB System Memory
3. GPU & CPU - The total of both your VRAM and System RAM. Ex: 7800 XT + RAM = 48GB Total

Once you know how much space you have, take a look at the size of the Model file. Using the 48GB total I calculated above:
| Model    | Does it Fit?  | GPU/CPU   | 
| -------- | ------------- | --------- |
| [Llama 3.1 8B](https://huggingface.co/mradermacher/Meta-Llama-3.1-8B-i1-GGUF) | Yes           | GPU       |
| [Llama 3.3 70B](https://huggingface.co/mradermacher/Llama-3.3-70B-Instruct-i1-GGUF) | Split      | GPU & CPU |
| [Grok 2](https://huggingface.co/mradermacher/grok-2-i1-GGUF) | No            | N/A       |

#### It is *NOT* recommended to use GPU & CPU. Prefer models that fit exclusively inside your GPU.

### Which Quantization should I use?
I personally would not use anything smaller than a Q4. If the model won't fit at Q4 on your system, I recommend you look for a smaller model. Below is a basic chart explaining the differences between quants:

| Quantization  | Quality  | Notes |
| ------------- | -------- | ----- |
| Q8_0          | 99-100%  | Overkill for most tasks |
| Q6_K          | 95-99%   | Prefer this if possible |
| Q4_K_M        | 90-95%   | Use if Q6_K doesn't fit |

### My Setup
You _**DO NOT**_ need super large models to run this project. For testing, I use a Gemma 3 4B Q6_K on a MacBook and it performs _VERY WELL_.

### Recommended Models
**Gemma 3**
* [4B](https://huggingface.co/mradermacher/gemma-3-4b-it-i1-GGUF)
* [12B](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF)

**Llama 3**
* [3B](https://huggingface.co/unsloth/Llama-3.2-3B-Instruct-GGUF)
* [8B](https://huggingface.co/unsloth/Llama-3.1-8B-Instruct-GGUF)

**Qwen3**
* [4B](https://huggingface.co/bartowski/Qwen_Qwen3-4B-Instruct-2507-GGUF)
* [8B](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct-GGUF)

## Loading the Model
Once you have a model downloaded, place it inside the `Models` folder inside the project directory. From there, launch the application and using the "Load Model" button, select the model you want to load.

## Switching between Chat and Web Search
The application starts with Web Search disabled. To enable the feature, toggle the Magnifying Glass Icon next to the Submit Button.

| Toggle  | Icon |
| ------- | --- |
| Off     | <img width=48 src="https://github.com/Drinkingpants74/WebSearchAI/blob/main/Icons/Search_OFF.svg" /> |
| On      | <img width=48 src="https://github.com/Drinkingpants74/WebSearchAI/blob/main/Icons/Search_ON.svg" /> |

### How Web Searching works
An Embedding model will take your prompt and create a search prompt based off of it. Web pages are scraped and chunked, then passed back into the Embedding model to determine if the new information is enough to answer your prompt. If it does not, it will search again. If it does have enough information, it will then generate a response using the LLM model.

### Speed of Searching
This is entirely dependent on your hardware. On my hardware, the time between me sending my initial prompt to first token is faster than Claude and Grok.
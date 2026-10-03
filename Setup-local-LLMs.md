# Setup local LLMs

## Step 1: Install llama.cpp

- Option 1:
  - Download ready-made release binaries for your system https://github.com/ggml-org/llama.cpp/releases
- Option 2:
  - Use `brew install llama.cpp` or your favorite package manager
- Option 3:
  - Clone [llama.cpp](https://github.com/ggml-org/llama.cpp) repository.
  - Select your runtime (CUDA, Metal, Vulkan, etc) and follow build instructions: https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md
  - Example compilation command for CUDA:
  ```
  > cmake -G Ninja -B build \
      -DGGML_CUDA=ON \
      -DGGML_NATIVE=ON \
      -DCMAKE_BUILD_TYPE=Release
  > cmake --build build --config Release
  ```
  - Example compilation command for Apple silicon:
  ```
  > cmake -G Ninja -B build
  > cmake --build build --config Release
  ```

Building from source has the potential to have the best performance on your specific machine. For example, when using CUDA, build will be different for each GPU generation, so a ready-made binary will not be ideal, and you should build from source. You may need to install things like Vulkan SDK, CUDA Toolkit, cmake or other dependencies depending on your machine specifications.

## Step 2: Selecting a model

- Primary source of models: https://huggingface.co
- Search for "GGUF" models - they are compatible with llama.cpp.

#### Suggested dense models:

> Dense models use all of their parameters to generate each token. Usually the whole model needs to fit into your available VRAM or unified memory.

Memory size suggestions are approximate. You can always download the model and try it yourself.

- **Small** (8GB+ VRAM):
  - [Ornith 1.0 9B](https://huggingface.co/bartowski/deepreinforce-ai_Ornith-1.0-9B-GGUF)
  - [Gemma-4 E4B](https://huggingface.co/unsloth/gemma-4-E4B-it-GGUF)
- **Medium** (20GB+ VRAM):
  - [Qwen-3.6 27B](https://huggingface.co/unsloth/Qwen3.6-27B-MTP-GGUF) - considered to be one of the best local models for coding
  - [Gemma-4 31B](https://huggingface.co/unsloth/gemma-4-31B-it-GGUF) - better for general tasks, worse at coding

#### Suggested MoE (mixture-of-experts) models:

> MoE models have more total parameters than active parameters. Only active parameters are used for each token. As a result, only the active parameters need to fit into VRAM, and the rest (sparsely used experts) can be loaded into system RAM. They are also faster than comparable dense models.

Memory size suggestions are approximate. You can always download the model and try it yourself.

- **Small** (8GB+ VRAM, 32GB+ RAM):
  - [Ornith 1.0 35B](https://huggingface.co/bartowski/deepreinforce-ai_Ornith-1.0-35B-GGUF) - benchmarks around the level of Qwen 3.6 27B, very capable
  - [Qwen 3.6 35B-A3B](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF) - a bit worse than Ornith, same architecture
- **Medium** (16GB+ VRAM, 64GB+ RAM):
  - Still Ornith 1.0 35B, but now you can use Q6_K or Q8_0
- **Big** (32GB+ VRAM, 128GB+ RAM):
  - [Ornith 1.0 397B](https://huggingface.co/bartowski/deepreinforce-ai_Ornith-1.0-397B-GGUF) at low quants
- **Huge** (256-512GB+ in total):
  - [Ornith 1.0 397B](https://huggingface.co/bartowski/deepreinforce-ai_Ornith-1.0-397B-GGUF)
  - [GLM-5.2](https://huggingface.co/unsloth/GLM-5.2-GGUF) - one of the smartest big models, Opus 4.7 level, but very big
  - [Minimax M3](https://huggingface.co/unsloth/MiniMax-M3-GGUF)
  - Deepseek V4 Flash, Mimo V2.5, Kimi K2.6, Kimi K2.7 Code, etc


#### How to choose a quant:

<img src="https://raw.githubusercontent.com/wiki/HelixoidLLC/idlc-template/uploads/7ce02430d17716b52483f3e638a5c603/image.png" alt="image" width="441" height="341">

Quantization is a process of decreasing the precision of model weights to decrease the memory footprint of the model. This decreases model quality but allows you to use bigger models on consumer hardware.

Always pick the biggest sized quant you still can fit on your system. Bigger quant = better quality. The size of the GGUF file is roughly the size of the model weights. You will also need to store context cache (KV Cache) and some buffers in your VRAM/RAM, but how much memory this takes depends on the model architecture. For starters you can add +1-3GB to any model and try running it with a small context window like 4K tokens.

**Example:** 122B-A10B quantized to [Q4_K_XL](https://huggingface.co/unsloth/Qwen3.5-122B-A10B-GGUF/tree/main/UD-Q4_K_XL) is 71.7GiB on disk. When loaded with 160k context, it can take \~14GiB VRAM plus \~67GiB RAM (\~81GiB total). Smaller models need less space for context KV cache.

## Step 3: Running llama.cpp with your chosen model:

#### `llama-server` runs the server locally. Opening localhost:8080 opens llama-server Web UI.

#### `llama-server -hf unsloth/Qwen3.5-35B-A3B-GGUF:Q4_K_M` automatically downloads and runs Q4_K_M quant of `unsloth/Qwen3.5-35B-A3B-GGUF` from huggingface.co.

Helpful command arguments:

- `--ctx-size` or `-c`: context size
- `--fit on`: enable automatic allocation of model weights across VRAM and RAM (enabled by default)
- `-fitc`: minimum context size when fitting
- `-fitt N`: minimum VRAM to leave empty
- `--no-mmap`: load model weights into memory directly - improves performance drastically for MoE models when system RAM is used to offload expert weights
- `--no-mmproj`: do not use multimodal capabilities (saved 1-2GB VRAM if vision is not needed for a vision model)
- `--temp`, `--top-p`, `--top-k`, `--min-p`: sampling params - customized per model - see model description on huggingface for suggested values
- `--cache-ram N` how many MiB of RAM to use for cached prompts - can be decreased to save RAM usage
- `--parallel N` how many parallel requests to allow - setting to 1 can save RAM with some models
- `-ctv`, `-ctk` - quantization of KV cache, can use `-ctv q8_0 -ctk q8_0` to decrease KV cache memory requirements by 2x. Can decrease quality of outputs when set to below q8_0
- `--cpu-moe` offloads all MoE expert weights to RAM - usually not needed and `--fit` can do the magic
- `-b`, `-ub` size of a batch in tokens. `-ub` is the actual batch of tokens sent to the GPU. Increasing this value increases VRAM usage and can increase prompt processing speed.

All arguments: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md#model-presets

Example command (16GB VRAM):

```bash
llama-server -hf unsloth/Qwen3.5-35B-A3B-GGUF:UD-Q6_K_XL \
  -fitt 512 -fitc 131072 --no-mmap --no-mmproj --parallel 1 \
  -b 4096 -ub 2048 \
  --temp 0.6 --top-p 0.95 --top-k 20 --min-p 0.0
```

This command uses `--fit` (enabled by default), allocates minimum 131k context, then `llama-server` automatically fits some MoE experts into free VRAM, and offloads some to RAM. `-ub 2048` is used for faster prompt processing. `--temp` and other sampling parameters are recommended by Qwen for coding and tool calling.

Results in \~15GB VRAM and \~22GB RAM usage.

## Step 4: Setup your OpenCode or Claude Code to use `http://localhost:8080` as your LLM API host

Depends on your editor harness of choice.

#### OpenCode:

- opencode.json

```json
{
  "$schema": "https://opencode.ai/config.json",
  "formatter": false,
  "provider": {
    "llama.cpp": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "llama-server",
      "options": {
        "baseURL": "http://127.0.0.1:8080/v1"
      },
      "models": {
        "default": {
          "name": "default",
          "modalities": {
            "input": [
              "text",
              "image"
            ],
            "output": [
              "text"
            ]
          }
        }
      }
    }
  }
}
```

#### Claude Code

`ANTHROPIC_BASE_URL="http://localhost:8080" claude`
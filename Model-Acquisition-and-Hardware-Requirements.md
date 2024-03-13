## Model Acquisition
Project Netherworld was in particular built around the [ConvoGPT-series](https://huggingface.co/hakurei/convogpt-staging/tree/main) and [Lotus](https://huggingface.co/hakurei/lotus-12B), however, other models with either a [GPT-J](https://huggingface.co/EleutherAI/gpt-j-6b) or [GPT-NEO](https://huggingface.co/EleutherAI/gpt-neo-2.7B)/[NEOX](https://huggingface.co/EleutherAI/gpt-neox-20b)-based architecture should also work.

To gather the model URL, click the copy icon when visiting the model card on Huggingface and paste it into the settings builder. In most cases, the Tokenizer URL will be the same as the model URL.   
![Placeholder](https://github.com/Project-Netherworld/.github/blob/main/images/image21.png?raw=true) 

Be sure you meet the hardware requirements of the model before attempting to run it. If you are utilizing multiple GPUs, `GPU Number` is index 0 based. For instance, the GPU in the first slot will be GPU #0, the GPU in the second slot will be GPU #1, etc.. 


## Hardware Requirements of Models 
The hardware requirements for each of the models can be quite lofty. A table of the hardware requirements can be listed here: 

| Model Name    | VRAM Req. (32 Bit) | VRAM Req. (16 Bit) | VRAM Req. (8 Bit) | VRAM Req. (4 Bit) | CPU RAM Req. (Full) | CPU RAM Req. (low_memory_usage = True) |
| ------------- | ------------------ | ------------------ | ----------------- | ----------------- | ------------------- | -------------------------------------- |
| [ConvoGPT 1.3B](https://huggingface.co/hakurei/convogpt-staging/tree/main/1.3b-uft) | ~5.2 GB             | ~3 GB              | ~1.5 GB           | ~1 GB             | 2x Model Size       | 1x Model Size                          |
| [ConvoGPT 2.7B](https://huggingface.co/hakurei/convogpt-staging/tree/main/2.7b-uft) | ~11 GB             | ~5.4 GB            | ~2.7 GB           | ~1.5 GB           | 2x Model Size       | 1x Model Size                          |
| [ConvoGPT 6B](https://huggingface.co/hakurei/convogpt-staging/tree/main/6b-uft)   | ~24 GB             | ~12 GB             | ~6 GB             | ~3 GB             | 2x Model Size       | 1x Model Size                          |
| [Lotus 12B](https://huggingface.co/hakurei/lotus-12B)     | ~48 GB             | ~ 24 GB            | ~ 12 GB           | ~6 GB             | 2x Model Size       | 1x Model Size                          |
| [GPT-NEOX 20B](https://huggingface.co/EleutherAI/gpt-neox-20b)  | ~80 GB             | ~ 40 GB            | ~ 20 GB           | ~ 10 GB           | 2x Model Size       | 1x Model Size                          |

A good rule of thumb is that the total VRAM requirement for running can be approximated by the number of bytes the data type you plan to use times the parameters. So, for example, a 1.3 Billion Parameter model times 4 Bytes(Represents a 32 bit Floating Point) is 5.2, meaning that you’d require 5.2 GB VRAM to run the 1.3 Billion Parameter model in Float 32. Float 16 is 2 bytes, Int 8 is one byte, etc.. 

### Misc Notes about Hardware Requirements 
* **The above requirements assume that the context length is 2048, which is the case for most of these models. For every extra power of 2 for the context length, multiply the VRAM requirement by 2.** 

* The requirements for the base GPT-J/GPT-Neo models of the same parameter size, (i.e. [GPT-NEO 2.7b](https://huggingface.co/EleutherAI/gpt-neo-2.7B) would have the same hardware requirements as  [ConvoGPT 2.7B](https://huggingface.co/hakurei/convogpt-staging/tree/main/2.7b-uft)).

* CPU RAM requirements are either 2x or 1x of their model size, **relative to their data type.** So, for instance, a 6B model loaded in 8-bit would require 6GB of VRAM and ~6GB of CPU RAM if loaded with `low_memory_usage`.

* Currently, 4-bit support is not implemented but will be soon. However, while `low_memory_usage` is not implemented, it can be manually added by editing the JSON file. See the page on [manually editing settings](https://github.com/Project-Netherworld/IdolaDeus/wiki/Manually-Editing-Settings).  
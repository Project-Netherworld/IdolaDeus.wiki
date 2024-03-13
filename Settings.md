# Complete Description of Netherworld-Related Settings

Below are all of the settings provided in the Settings Builder, excluding the advanced prompt editors (W++ and SBF). To learn more about both, please click [here](https://github.com/KoboldAI/KoboldAI-Client/wiki/Pro-Tips#w). 

A small disclaimer is that many of the descriptions under the sampling settings heading are largely derived from [KoboldAI](https://github.com/KoboldAI/KoboldAI-Client/wiki/Settings#sampling-techniques) and [oogabooga UI](https://github.com/oobabooga/text-generation-webui/wiki/03-%E2%80%90-Parameters-Tab)'s descriptions on samplers, and it is recommended to read from these sources instead, as they provide a much more succinct description of the samplers provided below. 

Each of the below headers will correspond to their settings group in the settings builder, so Backend Settings will correspond to a header of the same name. Note that each setting will appear as its variable counterpart as it is in the JSON for easier debugging, so, for instance, `Memory Cycler` would appear as `Memory_cycler` below. 

## Backend Settings 
* **url**: the URL string from which to ping the backend with. Be sure if you’re not running locally to port forward, as otherwise pinging the server will not work as it will refuse traffic! 

## Netherworld Settings
* **Memory_cycler**: The string that determines what type of memory cycling will occur. Why do we need this? Because if not, eventually the backend/GPU will run out of VRAM as the conversation history increases. 

* **Pipeline**: Only string that defaults to conversational. Has no purpose yet, but will in the future. 

* **Device**: The string that represents the device. If its cuda, it will be in the format of which number of GPU it is starting at 0. (I.e. “cuda:0”)

* **Extra_budget**: The parameter that essentially allows for “breathing room” for the chat history during cycling. An integer.

## Provider Settings

* **provider_type**: String, either terminal or discord depending on what the user wishes to use. 
* **User_name**: The string representing the main user of the bot. This should match with the name in the prompt and example conversation. 
* **Bot_name**: The string representing the bot’s name. This should match with the name in the prompt and example conversation. 
* **Conditonal_response**: Bool depending on whether or not the bot should only be responded to conditionally, that is, only if the bot is mentioned, or the bot’s nickname is in a message.
* **Bot_nicknames**: a list of strings representing the bot’s nicknames. 
* **Status_type**: The type of status that can be set for the bot on Discord. Is a string. 
* **Status_body**: What the custom status of the Discord bot will say. Str.
* **Token**: String representing the token from which the bot can log into Discord. **NEVER SHARE THIS OR POST IT ONLINE**!
* **Main_guild_id**: Str representing the discord server in which the bot should use commands. Why str and not int? Because there are so many guilds aka discord servers, that it goes above the int’s maximum limit.

## Tokenizer Settings

* **tokenizer**: The URL or path for the tokenizer, string.
* **Add_prefix_space**: Whether or not to add a prefix space during tokenization. Recommended, as an otherwise bad worst list has no effect. Bool. 
* **Local_files_only**: Whether or not transformers should only look in local files to find the tokenizer.

## Model Settings 
* **model**: The url or path for the tokenizer, string.
* **Model_data_type**: String representing the data type the model should be loaded in. Only in float32, float16, int8 currently. 
* **Local_files_only**: Whether or not transformers should only look in local files to find the tokenizer.
* **Device_map**: The mapping for the device. Added as ‘auto’ by default, as most models experience a speedup with this parameter. 

## Sampler Settings 

* **Do_sample**: Bool of whether or not to use stochastic or multinomial sampling. “I should pick from some of the best answers, just not the utmost best!” is true basically. 
* **Top_p**: Float that choose randomly from all tokens that add up to less than or equal to the aforementioned float. A stochastic sampler.
* **Penalty_alpha**: The hyperparameter alpha in contrastive search. Penalizes homogenous text. Float. To learn more about contrastive search, click [here](https://huggingface.co/blog/introducing-csearch).
* **Top_k**: When not used in contrastive search, the best of int k tokens. If used in contrastive search, chooses randomly from the k best predictions from the probability distribution. A stochastic sampler.
* **Typical_p**: Similar to local typical sampling from statistics, get tokens that are more likely to appear next to each other in a chain so connotation and denotation are the same. Float. A stochastic sampler.
* **Temperature**: Float that skews the probability distribution of the most likely text by the threshold value. A stochastic sampler.
* **Repetition_penalty**: Float that ensures repetition happens less often. Recommend 1.3 for 1.3B parameter models, as low as 1.05 for 6B parameter models. 

## Syntax Settings 
* **Eos_token_id**: the token(word) with which to end the sentence. 198 is supposedly a new line for the GPT-J Tokenizer. int. 
* **Pad_token_id**: the token(word) with which to pad the sentence. 50256 aka <endoftext> will make open-ended generated, hence why it is defaulted here(For the GPT-J Tokenizer). Int. 
* **Max_length**: The maximum amount of tokens (words) that the model can generate. Also used to determine when to cycle the memory, this happens when this value is exceeded. int.
* **Min_length**: The minimum amount of length of tokens (words) that the model can generate. Int. 
* **Max_time**: The maximum amount of time for generation in float seconds.
* **Bad_words_ids**: The list of words the model should not generate. **Ever**. List of Strings.

## Input Settings 
* **Prompt**: The writing prompt, typically detailing a bot’s persona. Str.
* **Json_prompt**: The JSON string version of the prompt for easy access during editing.
* **Prompt-type**: The type of prompt which was saved. Used to reload during the loading of a JSON. Str.
* **Example_conversation**: An example conversation between the bot and the user. **The Bot: and User: should ALWAYS be replaced with the username and bot name you inputted in provider settings.**

## Experimental Processors 
* **Logit_bias**: a doubled nested list, where the inner nest is str, float representing the word to be biased and the float is the threshold. Only works with words that can only be 1 token. Check [here](https://help.openai.com/en/articles/5247780-using-logit-bias-to-define-token-probability) for more information.

## Experimental Warpers
* **Top_a**: The same as top_p, but times square the probability and then multiples the threshold. Float.  [Described here](https://github.com/BlinkDL/RWKV-LM/tree/4cb363e5aa31978d801a47bc89d28e927ab6912e#the-top-a-sampling-method).
* **Tfs**: A complicated sampler that typically increases creativity at the expense of coherency. Float. [Described here](https://www.trentonbricken.com/Tail-Free-Sampling/).

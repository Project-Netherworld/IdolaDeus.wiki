 
While the settings currently handle most common settings, it is inevitable that certain new settings will be added to the transformers library which will be useful. In such a case, the [Ayakashi Backend](https://github.com/Project-Netherworld/Ayakashi) allows for adding extra arguments via the way it extrapolates Sampling and Syntax Settings. 

## How Sampling and Syntax Settings are Stored
Internally, Sampling and Syntax Settings are combined into one Dictionary, called 'Generation Settings'. In the back end, a message is generated like such: 
` bot_message = self.model.generate(input_ids, **gen_settings, logits_processor=self.experimental_processors)`. 

In other words, every single argument in Sampling and Syntax settings is being utilized. Hence, to manually add/remove arguments, one can add/remove additional parameters in Syntax and Sampling Settings. For instance, if a user wanted to add in `low_cpu_memory=True` they would copy it into either Syntax or Sampling Settings in the JSON file, manually.

## Why Manual Editing Cannot be Done for Data Types 
Note that this does not currently work for data types due to the way data types are handled in the back end: 
```

        if "model_data_type" in a_model_settings:
            model_data_type = a_model_settings.pop("model_data_type")

            if model_data_type == "float32":
                a_model_settings['torch_dtype'] = torch.float32
            elif model_data_type == "float16":
                a_model_settings['torch_dtype'] = torch.float16
            elif model_data_type == "int8":
                # Loading in 8 bit is rather unique in the sense that you can't pass a torch data type. Instead,
                # you must pass an additional argument, as it's (supposedly) not standard yet, and uses 8bit adam.
                a_model_settings['load_in_8bit'] = True
            elif model_data_type == "int4":
                # int4 is similar to int8, ableit with even worse support. I haven't been able to find anything in
                # regards to it getting transformers library support quite yet.
                logging.error(
                    "int4 is currently not supported by the transformers library! Please use only the following data "
                    "types: float32, float16, or int8.")

```
Because the front end has no access to PyTorch (and intentionally, in case someone is running a weaker computer for the front end, and utilizing an external computer [e.g. a cloud instance] on the Backend), transforming data type settings is solely done on the backend. 

Hence, new data types will have to be added manually. In particular, int4 will be added with official support soon for this very reason.

## Why Even Allow Such a Feature? 
While this is a hack and perhaps bad practice, the field is rapidly changing, and attempting to update software can take time as a result. Hence, the backend was designed to accommodate such shortcomings by accepting arbitrary arguments and not verifying JSON file integrity, and instead relying on error checking for the front end and back end. 
### Comfy Data Types

| Data Type | Description |
| --- | --- |
| MODEL | Used for checkpoint models |
| LORA | Used for LoRA models |
| VAE | Used for VAE models |
| CONDITIONING | Used for conditioning. This is an output from the CLIP Text Encoder and an input to the Ksampler. |
| LATENT | Used for sampling. This is an output from the VAE Encoder and an input to the Ksampler.|
| IMAGE | Data type for image inputs or outputs. Can be RGB or RGBA. |
| STRING | Used for all text inputs and outputs|
| COMBO | Used for widgets that provide a dropdown list of options.<br>e.g. lists of checkpoints, schedulers, colors, etc. |

***
### ANY datatype

The ANY data type allows you to connect to any data type input.

It is especially useful for connecting to the COMBO data type.

Add the following at the top of your nodes file below the import statement.

```
class AnyType(str):
    """Can be connected to any data types. Credit to pythongosssss"""

    def __ne__(self, __value: object) -> bool:
        return False

ANY = AnyType("*")
```

In your node class you can then reference any_type as a data type in your RETURN_TYPES.

```
    RETURN_TYPES = (ANY, )
```

Examples of nodes using the ANY data type include:

* Repeater 🐍
* CR_StringToCombo
* Int2Any_AS

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/c8527e59-cef2-4823-84a1-3921543b29cf)


At a high level nodes are structured into two main sections:
* the class name followed by 
> * a definiton for the input types
> * core variables for the RETURN_TYPE, RETURN_NAME, FUNCTION and CATEGORY
* a definition for main function with a return statement

This is an example of the first section
```
class CR_ApplyControlNet:

    @classmethod
    def INPUT_TYPES(s):
        return {"required": {"conditioning": ("CONDITIONING", ),
                             "control_net": ("CONTROL_NET", ),
                             "image": ("IMAGE", ),
                             "switch": (["On","Off"],),
                             "strength": ("FLOAT", {"default": 1.0, "min": 0.0, "max": 10.0, "step": 0.01})
                             }
               }
               
    RETURN_TYPES = ("CONDITIONING", "STRING", )
    RETURN_NAMES = ("CONDITIONING", "show_help", )
    FUNCTION = "apply_controlnet"
    CATEGORY = icons.get("Comfyroll/ControlNet")
```

Some nodes are more complex than this but this structure is common to most nodes.

***
### **class name**

Class names usually use the Upper Camel Case or Pascal Case naming convention.

Example class names:
* CR_LatentInputSwitch
* LoadImageFromUrl_
* UnsamplerHookProvider
* WAS_Mask_Dilate_Region
* RgthreeLoraLoaderStack

***

@classmethod
def INPUT_TYPES(s):
* required
* optional
* hidden

***

RETURN TYPES

* must match return in the function
> RETURN_TYPES = ("LATENT",)

***
RETURN NAMES

* required if output names are different to the output types
> RETURN_TYPES = ("latent",)

***

**FUNCTION**

***

**CATEGORY**

* CATEGORY = "Comfyroll/Utils/Logic"
***

**define function**

***

**return statement**

* may use multiple returns but only one will execute
* should be a tuple
> (latent_out, )


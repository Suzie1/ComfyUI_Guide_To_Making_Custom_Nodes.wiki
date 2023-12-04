In this tutorial, we are going to build the Concatenate Hello World node below

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/7ccd39f4-042f-473d-a947-3f92b94fcb11)

```
class ConcatenateHelloWorld:     

    @classmethod
    def INPUT_TYPES(cls):
               
        return {"required": {       
                    "text1": ("STRING", {"multiline": False, "default": "Hello"}),
                    "text2": ("STRING", {"multiline": False, "default": "World"}),
                    }
                }

    RETURN_TYPES = ("STRING",)
    FUNCTION = "print_text"
    CATEGORY = "Tutorial Nodes"

    def print_text(self, text1, text2):

        text_out = text1 + " " + text2
        
        return (text_out,)
```


## Adding the node to the __init__.py file

### 1. Add a class mapping for the Hello World node in the __init__.py file

```
    "Concatenate Hello World": ConcatenateHelloWorld,
```
### 2. Check the updated __init__.py file
It should look like this:

```
from .nodes.tutorial_nodes import *

NODE_CLASS_MAPPINGS = {
    "Print Hello World": PrintHelloWorld,
    "Concatenate Hello World": ConcatenateHelloWorld,
    }
    
print("\033[34mComfyUI Tutorial Nodes: \033[92mLoaded\033[0m")
```

### 3. You can now start ComfyUI to test the node
## Steps

### 1. Make a file called nodes.py in your nodes subfolder

### 2. Open the file in Notepad++ or an IDE

Windows Notepad is not recommended.

### 3. Setup the class structure

```
class HelloWorld:

    @classmethod
    def INPUT_TYPES(cls):

    RETURN_TYPES = ()
    FUNCTION = "print_text"
    OUTPUT_NODE = True
    CATEGORY = "Tutorial Nodes"

    def print_text(self, text):
       
        return {}
```

* `RETURN_TYPES` defines the output types. In this there is an output to the console, but a output type is not required for this.
* `FUNCTION` is used to specify the main function 
* `OUTPUT_NODE` indicates this is the node that produces the ouput. A workflow must contain at least one output node to run. Usually this would be `Save Image` or `Preview Image`, but in this case there is no image output.
* `CATEGORY` specifies where the node will be included in the ComfyUI node menu
* The first parameter in the main function should always be `self`
* The return statement is used to specify the objects that are passed to the node outputs. In this case there are none.

## Adding the node to the `__init__.py` file

### 1. Make a file called `__init__.py` in your nodes subfolder

### 2. Add an empty NODE_CLASS_MAPPINGS dictionary
```
NODE_CLASS_MAPPINGS = {
    # Add mappings here
    }
```

### 3. Create an import statement in your `__init__.py` file to import all nodes in your `nodes.py` file

```
from .nodes.tutorial_nodes import *
```

### 4. Add a print statement to print a log message in the ComfyUI log console

```
print("\033[34mComfyUI Tutorial Nodes: \033[92mLoaded\033[0m")
```

### 5. Check the completed `__init__.py` file

It should look like this:

```
from .nodes.tutorial_nodes import *

NODE_CLASS_MAPPINGS = {
    # Add mappings here
    }
    
print("\033[34mComfyUI Tutorial Nodes: \033[92mLoaded\033[0m")    
```
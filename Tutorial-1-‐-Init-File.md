
## Create the `__init__.py` file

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
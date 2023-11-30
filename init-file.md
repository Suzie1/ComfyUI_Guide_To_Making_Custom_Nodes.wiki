The `__init__.py` file is used to launch the custom nodes. It controls which nodes will be imported.

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/6d67db43-96d9-4b8c-85fe-049ae62afff3)

The file has the following structue:

***

### import statements

The import section is used to import classes from the node files.

```
from .nodes.lora import *
from .nodes.controlnet import *
```

This example imports the node classes from two files in the nodes subfolder.

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/d48b013e-a7f5-48d5-8bd7-8e372011ee73)

***
### NODE_CLASS_MAPPINGS

The node class mappings section maps node names to node classes.

e.g. name `CR Latent Batch Size` to class `CR_LatentBatchSize`

```
LIVE_NODE_CLASS_MAPPINGS = {
    "CR Image Output": CR_ImageOutput,
    "CR Integer Multiple": CR_IntegerMultipleOf,
    "CR Latent Batch Size": CR_LatentBatchSize,   
    "CR Seed": CR_Seed
}
```

The node name is the name that will appear in the ComfyUI node search.
If no node display name mappings are used, then it will also be the name used on the node.

***
### NODE_DISPLAY_NAME_MAPPINGS (optional)

The node display name mappings section maps node names to display names.

e.g. name `CR Latent Batch Size` to class `⚙️ CR Latent Batch Size`

```
NODE_DISPLAY_NAME_MAPPINGS = {
    "CR Image Output": "💾 CR Image Output",
    "CR Integer Multiple": "⚙️ CR Integer Multiple",
    "CR Latent Batch Size": "⚙️ CR Latent Batch Size",
    "CR Seed": "🌱 CR Seed"
}

```

The node display name can include emojis.

***
### print statements (optional)

Print statements can be included to display a loading message in the ComfyUI log screen.

`print("\033[34mComfyroll Custom Nodes: \033[92mLoaded\033[0m")`

The print statement can display color text.

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/5185d5d0-4ca7-44a5-abce-2d876fe2f877)

Take care not to spam messages. Excessive messages may be annoying to users.

***
### other code (optional)

Other code may be included in the \_\_init\_\_ file.

For example code to install libraries or to launch js apps could be included. 

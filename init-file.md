### import statements

The import section is used to import classes from the node files.

```
from .nodes.nodes import *
from .nodes.lora import *
from .nodes.controlnet import *
```

This example imports the node classes from files in the nodes subfolder.

***
### NODE_CLASS_MAPPINGS

The node class mappings section maps node names to node classes.

e.g. name CR Latent Batch Size to class CR_LatentBatchSize

```
LIVE_NODE_CLASS_MAPPINGS = {
    ### Misc Nodes
    "CR Image Output": CR_ImageOutput,
    "CR Integer Multiple": CR_IntegerMultipleOf,
    "CR Latent Batch Size": CR_LatentBatchSize,   
    "CR Seed": CR_Seed}
```

The node name is the name that will appear in the ComfyUI node search.
If no node display name mappings are used, then it will also be the name used on the node.

***
### NODE_DISPLAY_NAME_MAPPINGS

The node display name mappings section maps node names  (e.g. **CR Latent Batch Size**) to display names (e.g. ⚙️ CR Latent Batch Size).

```
NODE_DISPLAY_NAME_MAPPINGS = {
    ### Misc Nodes
    "CR Image Output": "💾 CR Image Output",
    "CR Integer Multiple": "⚙️ CR Integer Multiple",
    "CR Latent Batch Size": "⚙️ CR Latent Batch Size",
    "CR Seed": "🌱 CR Seed"}

```

The node display name can include emojis.

***
### print statement

A print statement can be included to display a loading message in the ComfyUI log screen.

`print("\033[34mComfyroll Custom Nodes: \033[92mLoaded\033[0m")`

The print statement can display color text.

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/d0a0475c-1a65-4280-bb78-9930322feefe)



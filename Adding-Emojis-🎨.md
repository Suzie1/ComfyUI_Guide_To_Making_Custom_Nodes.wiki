The Noto Color Emojis can be used in node names, catergory names and also on your github README, github wiki, and CivitAI pages.

https://fonts.google.com/noto/specimen/Noto+Color+Emoji/glyphs

Example glyphs:

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/95f451ac-c43e-4090-950b-752c0efd3737)

Examples of node packs using emojis include:
* https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes
* https://github.com/alt-key-project/comfyui-dream-project
* https://github.com/Kosinkadink/ComfyUI-AnimateDiff-Evolved

***
## How to add emojis on your nodes

There are several ways emojis can be configured in ComfyUI. The Comfyroll method is described below:

### Steps

1. Create a categories.py file.

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/728ba308-9b39-48c2-be19-b8789ff10b5f)

```
icons = {
    "Comfyroll/Aspect Ratio": "🧩 Comfyroll/🔳 Aspect Ratio",
    "Comfyroll/Upscale": "🧩 Comfyroll/🔍 Upscale",
    "Comfyroll/Model Merge": "🧩 Comfyroll/⛏️ Model Merge",
    "Comfyroll/Utils/Logic": "🧩 Comfyroll/🛠️ Utils/🔀 Logic"
}
```

2. Add the following line to the imports section of each of your nodes files.

```
from ..categories import icons
```

3. Edit the CATEGORY on each of the nodes.

Change from:

```
CATEGORY = "Comfyroll/Aspect Ratio"
```

Change to:

```
CATEGORY = icons.get("Comfyroll/Aspect Ratio")
```

4. Add the emoji in DISPLAY_NAME_MAPPINGS in the \_\_init\_\_ file.

```
NODE_DISPLAY_NAME_MAPPINGS = {
    "CR Aspect Ratio": "🔳 CR Aspect Ratio",
}
```

The node will now show the emoji:

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/f5ed81b8-68f3-4e3b-ae53-0c663a801564)

The category menu will also show emojis for the node:

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/fa3e1a9c-55c6-4b8e-aede-ab8e8b860d53)

***

AnimDiff uses a slightly simpler method for creating categories. It doesn't use a categories.py file, but includes the emojis directly in the CATEGORY.

```
CATEGORY = "Animate Diff 🎭🅐🅓"
```


### import statements

The import section is used to import classes from the node files.

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/f5811052-f69b-4d8f-bec9-da4b67fa65ba)

This example imports the node classes from files in the nodes subfolder.

***
### NODE_CLASS_MAPPINGS

The node class mappings section maps node names  (e.g. CR Latent Batch Size) to node classes (e.g. CR_LatentBatchSize)

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/0cd36f11-cfe3-4b28-8c8d-d4e1992936e8)

The node name is the name that will appear in the ComfyUI node search.
If no node display name mappings are used, then it will also be the name used on the node.

***
### NODE_DISPLAY_NAME_MAPPINGS

The node display name mappings section maps node names  (e.g. CR Latent Batch Size) to display names (e.g. ⚙️ CR Latent Batch Size).

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/5db66f8c-0452-4b33-974f-1f7bea22d4b3)

The node display name can include emojis.

***
### print statement

A print statement can be included to display a loading message in the ComfyUI log screen.

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/74d879d1-4e84-41ae-8e4c-9de97e070b78)

> print("\033[34mComfyroll Custom Nodes: \033[92mLoaded\033[0m")

The print statement can display color text.

![image](https://github.com/Suzie1/ComfyUI_Guide_To_Making_Custom_Nodes/assets/42118269/70632bb1-ec20-495e-bd6c-7181c796ffa1)



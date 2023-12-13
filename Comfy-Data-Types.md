### Comfy Data Types

| Data Type | Description |
| --- | --- |
| MODEL | |
| LORA | |
| VAE | |
| CONDITIONING | |
| LATENT | |
| IMAGE | |
| STRING | |
| COMBO | |

***
### ANY datatype

```
class AnyType(str):
    """Can be connected to any data types. Credit to pythongosssss"""

    def __ne__(self, __value: object) -> bool:
        return False

any_type = AnyType("*")
```

```
    RETURN_TYPES = (any_type, )
```


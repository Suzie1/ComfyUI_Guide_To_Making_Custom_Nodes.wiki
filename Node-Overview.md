WIP Outline Page

**class name**
* must match class name in init file

***

define INPUT_TYPES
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


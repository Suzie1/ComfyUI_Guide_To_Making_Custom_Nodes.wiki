WIP Outline Page

Prototyping
***
## GPT

GPT is amazing for helping write functions.

Here is an example prompt used in Tutorial #4:

```
write a python function to draw centered text on a colored background using the PIL library
use the following input parameters
image_width, image_height, text, font_size, font_color, background_color
```

Here is the GPT3.5 output:

```
from PIL import Image, ImageDraw, ImageFont

def draw_centered_text(image_width, image_height, text, font_size, font_color, background_color):
    # Create a new image with the specified dimensions and background color
    image = Image.new("RGB", (image_width, image_height), background_color)
    draw = ImageDraw.Draw(image)

    # Load a font (you can adjust the font path as needed)
    font = ImageFont.load_default()

    # Calculate the position to center the text
    text_width, text_height = draw.textsize(text, font)
    x = (image_width - text_width) // 2
    y = (image_height - text_height) // 2

    # Draw the text on the image
    draw.text((x, y), text, font=font, fill=font_color)

    # Save or display the image
    image.save("centered_text_image.png")
    image.show()

# Example usage:
image_width = 500
image_height = 300
text = "Centered Text"
font_size = 30
font_color = "white"
background_color = "blue"

draw_centered_text(image_width, image_height, text, font_size, font_color, background_color)
```

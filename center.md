# center

This function's task is to find the center coordinates inside an image.

## center(img,roundPixel)

The "img" parameter references an image loaded into the script. This function does **NOT** accept paths to an image. To use the function, load the image into your script, then pass that image to the function.

The "roundPixel" parameter is a boolean _(true or false)_. If roundPixel is set to true, the coordinate of the center pixel is rounded to the nearest pixel value. If set to false, the coordinate will not be rounded to the nearest integer coordinate. **It is recommended to set this parameter to true, as pixels are integers in most circumstances.**

Returns: _tuple_ (x-coordinate, y-coordinate)

**If you don't specify an image, the function may error!**


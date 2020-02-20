# [DisplayElement](https://github.com/halexc/xplane-avionics/blob/master/DisplayElement.h)
This abstract/virtual class is the base class for all objects that are to be added to displays. It defines the most basic values and methods every DisplayElement needs to be drawn and updated by a [Display](https://github.com/halexc/xplane-avionics/wiki/Display) object. The bounds of a DisplayElement should be between `0` and the `x` or `y` resolution of the display respectively. Note that the bounds of the standard DisplayElement are only soft boundaries, meaning that the `draw()` function may draw exceeding the bounds. If this behavior is undesired, consider using [DisplayElementFBO](https://github.com/halexc/xplane-avionics/wiki/DisplayElement#displayelementfbo) instead. However, all DisplayElements defined here except for the simple text classes do not exceed their bounds when operated as intended.

## Documentation

### virtual void draw()
Any class inheriting from `DisplayElement` needs to have a draw function implemented. This function is called whenever the draw function of the [Display](https://github.com/halexc/xplane-avionics/wiki/Display) object to which this element is attached to is called.

### void update()
Any `DisplayElement` can have a customly implemented update function. This function is called whenever the update function of the [Display](https://github.com/halexc/xplane-avionics/wiki/Display) or [Container](https://github.com/halexc/xplane-avionics/wiki/Container) object to which this element is attached to is called. The custom update function can be assigned via `setUpdateFunction(...).`

### void setUpdateFunction(void(*f)());
This function assigns an action to do during the update process. Pass a parameter-less function pointer with a void return type. 

### void setBounds(int x, int y, int width, int height)
This function sets the bounds of a `DisplayElement` by setting its coordinates and dimensions. The coordinates should be between 0 and the x and y resolution, respectively, of a display. Most DisplayElements use these to determine the position and size of the element.

# [DisplayElementFBO](https://github.com/halexc/xplane-avionics/blob/master/DisplayElementFBO.h)
As mentioned, it sometimes is advantageous to use a framebuffer object to draw to before rendering to the [Display](https://github.com/halexc/xplane-avionics/wiki/Display). Potential scenarios where this is very useful are when complex elements that do not change in each frame need to be drawn or the drawn element is supposed to be constrained within the bounds.

## Documentation

### void draw()
Contrary to the 'regular' DisplayElement, the DisplayElementFBO class already has a defined draw function which simply draws the corresponding texture bound to the framebuffer object at the position specified. The actual rendering of the element is instead done in the `drawTex()` function.

### virtual void drawTex()
Every class inheriting from `DisplayElementFBO` needs to have this function implemented. Here, the texture is drawn to the framebuffer object. Make sure that the framebuffer object is set up correctly, either by calling the `DisplayElementFBO`'s `drawTex()` function, or by using the following code:
``` c++
if (!init) {
	if (!Utils::InitFBO(&fbo, &texFBO, width, height, GL_RGBA)) {
		XPLMDebugString("DisplayElementFBO.cpp: Error when setting up altitude framebuffer.");
	}
	else init = true;
}
```

### void setBounds(int x, int y, int width, int height)
This function sets the bounds of a `DisplayElementFBO` by setting its coordinates and dimensions. The coordinates should be between 0 and the x and y resolution, respectively, of a display. Sets `init = false`, meaning that before the texture is drawn, the framebuffer object is newly generated.

## Inherited from [DisplayElement](https://github.com/halexc/xplane-avionics/wiki/DisplayElement)

### void update()
Any `DisplayElement` can have a customly implemented update function. This function is called whenever the update function of the [Display](https://github.com/halexc/xplane-avionics/wiki/Display) or [Container](https://github.com/halexc/xplane-avionics/wiki/Container) object to which this element is attached to is called. The custom update function can be assigned via `setUpdateFunction(...).`

### void setUpdateFunction(void(*f)());
This function assigns an action to do during the update process. Pass a parameter-less function pointer with a void return type. 
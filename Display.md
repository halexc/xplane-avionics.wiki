# [Display](https://github.com/halexc/xplane-avionics/blob/master/Display.h)
The Display is the upmost component which contains and manages its display elements. Each display has its own framebuffer object in order to use render-to-texture on which the elements are drawn. Then, the resulting texture is drawn onto the panel at the corresponding position.
## Use
Before creating a Display object, you have to determine the bounds on the panel texture, going from `left=0.0` to `right=1.0` and `bottom=0.0` to `top=1.0`. After this, create a Display object using the constructor that best fits your needs: If you want the framebuffer object to have a certain resolution, you can specify it in the constructor. Otherwise, passing only the bounds will result in a default resolution of `width * 2048` by `height * 2048.`

Now, [DisplayElement](https://github.com/halexc/xplane-avionics/wiki/DisplayElement) objects may be added, which the Display object will automatically handle. Remember that the order in which the [DisplayElement](https://github.com/halexc/xplane-avionics/wiki/DisplayElement) objects are added is relevant to the order in which they will be drawn: The last object added will also be drawn after all other elements, potentially covering them.

In the plugin's draw callback, use this code to draw an array of `Display` objects during the `xplm_Phase_Gauges` phase:
``` c++
// Set up projection and modelview matrices:
XPLMSetGraphicsState(0, 1, 0, 0, 1, 0, 0);

glMatrixMode(GL_PROJECTION);
glPushMatrix();
glLoadIdentity();
glOrtho(0, 1, 0, 1, -1, 1);

glMatrixMode(GL_MODELVIEW);
glPushMatrix();
glLoadIdentity();

// Draw all displays:
for (Display * d : displays) {
	d->draw();
}

// Reset GL matrices:
glMatrixMode(GL_PROJECTION);
glPopMatrix();
glMatrixMode(GL_MODELVIEW);
glPopMatrix();
```
In your update loop, call the update function of each `Display`:
``` c++
for (Display * d : displays) {
	d->update();
}
```
## Documentation
### Display()
Default constructor. Bounds and resolution still have to be set before drawing.
### Display(float x, float y, float width, float height)
Constructor. The position `(x, y)` denotes the lower left corner texture position on the panel texture, bound to the interval [0,1] in both directions. The other corners are given by `width` and `height.` The texture resolution of the display is set to `width * 2048` by `height * 2048` by default. Note that this only influences the resolution of the texture bound to the Display object's framebuffer object, not the actual panel resolution which xPlane uses.
### Display(float x, float y, float width, float height, int pixelsX, int pixelsY)
Constructor. Works just as `Display(float x, float y, float width, float height)`, with the exception that the texture resolution is set manually using `pixelsX`and `pixelsY.` Note that this only influences the resolution of the texture bound to the Display object's framebuffer object, not the actual panel resolution which xPlane uses.
### void setBounds(float x, float y, float width, float height)
Manually sets the bounds of the Display object on the panel texture. Bounds should be within `0..1` in both directions. This function does NOT modify the resolution.
### void setResolution(int pixelsX, int pixelsY)
Manually sets the resolution of the framebuffer texture. This also leads to the framebuffer object being recreated during the next draw callback. Note that this only influences the resolution of the texture bound to the Display object's framebuffer object, not the actual panel resolution which xPlane uses.
### void addElement([DisplayElement](https://github.com/halexc/xplane-avionics/wiki/DisplayElement)* de)
Adds a DisplayElement to the Display object. During `draw()` and `update()` callbacks, the corresponding function of each element is called.
### void draw()
Draws the Display. Resets the texture and redraws every element onto the canvas.
### void update()
Updates all the elements.
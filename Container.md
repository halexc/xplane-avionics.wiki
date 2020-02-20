# [Container](https://github.com/halexc/xplane-avionics/blob/master/Container.h)
Sometimes, it is desired to group certain elements to collectively control them. The `Container` object, inheriting from the [`DisplayElementFBO` class](https://github.com/halexc/xplane-avionics/wiki/DisplayElement), helps with managing such groups of [`DisplayElement`](https://github.com/halexc/xplane-avionics/wiki/DisplayElement) objects. This [`DisplayElement`](https://github.com/halexc/xplane-avionics/wiki/DisplayElement) has similar properties to an actual [`Display`](https://github.com/halexc/xplane-avionics/wiki/Display) object, allowing to add its own elements to the container that are drawn and updated when the `Container` object is drawn, or updated, respectively.

## Documentation
### Container()
Default constructor. Before drawing a container object, set the bounds accordingly.

### void drawTex()
Renders the texture by drawing all contained elements. Any `DisplayElementFBO` objects have their `drawTex()` function called first.

### void update()
Additionally to calling the containers own update function, also all elements in this container are updated.

### void addElement([DisplayElement](https://github.com/halexc/xplane-avionics/wiki/DisplayElement) * element)
Adds a DisplayElement to the Container object. During draw() and update() callbacks, the corresponding function of each element is called.

### void setBounds(int x, int y, int width, int height)
This function sets the bounds of a DisplayElement by setting its coordinates and dimensions. The coordinates should be between 0 and the x and y resolution, respectively, of a display. This also implicitly sets the resolution to `width` by `height.`

### void setBounds(int x, int y, int width, int height, int resX, int resY)
This function sets the bounds of a DisplayElement by setting its coordinates and dimensions. The coordinates should be between 0 and the x and y resolution, respectively, of a display. Use this function to explicitly set the resolution of the texture.

## Inherited from [DisplayElement](https://github.com/halexc/xplane-avionics/wiki/DisplayElement)
### void [setUpdateFunction(void(*f)())](https://github.com/halexc/xplane-avionics/wiki/DisplayElement#void-setupdatefunctionvoidf)
## Inherited from [DisplayElementFBO](https://github.com/halexc/xplane-avionics/wiki/DisplayElement#displayelementfbo)
### void [draw()](https://github.com/halexc/xplane-avionics/wiki/DisplayElement#void-draw)
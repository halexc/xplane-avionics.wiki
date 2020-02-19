# [Utils](https://github.com/halexc/xplane-avionics/blob/master/Utils.h)
This is a collection of useful static functions and values to use at many points. For example, Utils contains functions to initialize [framebuffer objects](https://github.com/halexc/xplane-avionics/wiki/Utils#framebuffer-utility-functions), load and render TrueType [fonts](https://github.com/halexc/xplane-avionics/wiki/Utils#font-utility-functions), [load PNGs](https://github.com/halexc/xplane-avionics/wiki/Utils#texture-utility-functions) into OpenGL textures, [draw basic shapes](https://github.com/halexc/xplane-avionics/wiki/Utils#drawing-utility-functions), and some [math](https://github.com/halexc/xplane-avionics/wiki/Utils#math-utility-functions) that might be useful in x Plane plugin development. Additionally, a whole range of [RGB-Colors](https://github.com/halexc/xplane-avionics/wiki/Utils#predefined-colors) are defined for easy use.

## Framebuffer Utility Functions
These functions help with handling framebuffer objects.

### static bool InitFBO(GLuint * fb, GLint * texId, GLsizei width, GLsizei height, GLint format)
This function initializes a framebuffer object. The FBO is assigned to `GLuint * fb,` with its corresponding texture at `GLint * texId.` The parameters `width` and `height` are used to set the width and height of the texture in pixels, and `GLint format` defines the pixel format (Usually `GL_RGB` or `GL_RGBA`).

## Font Utility Functions
These functions help with loading fonts and rendering text to OpenGL.

### void InitFT()
Initialize the shaders and framebuffer objects neccessary to load a FreeType font. This function is also automatically called upon using the `LoadFont(...)` function if it has not been called before.

### void LoadFont(const char * path, int size, std::map<GLchar, Character> & Characters)
* const char * path: File path to the TTF file as c-string
* int size: Size of the render target. Increasing this increase the resolution of the drawn characters but also their size
* std::map<GLchar, Character> & Characters: font target

This function loads the TTF file at the path and generates a texture for each of the 128 ASCII characters and stores them in the `Characters` parameter.

### void RenderText(const char * string, const std::map<GLchar, Character> & Characters, float x, float y, float size, float color[3] = COLOR_WHITE)
* const char * string: Text to be rendered (as c-string)
* const std::map<GLchar, Character> & Characters: font
* float x: x coordinate at which the first character is drawn (in OpenGL space)
* float y: y coordinate at which the text baseline is. Some characters may be drawn partially under this line (in OpenGL space).
* float size: Scaling factor
* float color[3]: RGB color in which the text is drawn as float vector. Default is white (R=1, G=1, B=1).

This function draws the passed string using the specified font in OpenGL space beginning at the specified position (x, y).

### void RenderTextAngle(const char * string, const std::map<GLchar, Character> & Characters, float x, float y, float size, float angle, float color[3] = COLOR_WHITE)
* const char * string: Text to be rendered (as c-string)
* const std::map<GLchar, Character> & Characters: font
* float x: x coordinate at which the first character is drawn (in OpenGL space).
* float y: y coordinate at which the text baseline is (in OpenGL space).
* float size: Scaling factor
* float angle: Angle at which the text is drawn
* float color[3]: RGB color in which the text is drawn as float vector. Default is white (R=1, G=1, B=1).

This function draws the passed string using the specified font in OpenGL space beginning at the specified position (x, y). Instead of drawing the text horizontally, the text is drawn at an angle.

### float GetTextWidth(const char * string, const std::map<GLchar, Character> & Characters, float scale)
* const char * string: Text to determine the OpenGL width of (as c-string)
* const std::map<GLchar, Character> & Characters: font
* float scale: Scaling factor

Return value:
* float: Text width

This function can be used to calculate the OpenGL width of the specified string when rendered with the specified font and scale. This function comes in handy for alignment purposes.
## Texture Utility Functions
These functions help with loading texture files.
### void LoadTexturePNG(int * inTexID, const char * path)
* int * inTexID: Pointer to where the texture ID is to be stored.
* const char * path: File path to the PNG file (as c-string)

This function can be used to load a PNG file into an OpenGL texture.

## Drawing Utility Functions
### void DrawCircle(float r, float x, float y, float color[3], float width = 1, int segments = 32, bool smooth = true)
* float r: Cirlce radius
* float x: x coordinate of the center (in OpenGL space)
* float y: y coordinate of the center (in OpenGL space)
* float color[3]: Color of the circle as float vector
* float width: Width of the line
* int segments: Number of segments to approximate the circle
* bool smooth: Use anti-aliasing?

This function draws an approximated circle by drawing 'segments' many lines.

### void DrawPartCircle(float r, float x, float y, float startAngle, float endAngle, float color[3], float width = 1, int segments = 32, bool smooth = true)
* float r: Cirlce radius
* float x: x coordinate of the center (in OpenGL space)
* float y: y coordinate of the center (in OpenGL space)
* float startAngle: rad at which the arc starts
* float endAngle: rad at which the arc ends
* float color[3]: Color of the circle as float vector
* float width: Width of the line
* int segments: Number of segments to approximate the circle
* bool smooth: Use anti-aliasing?

This function draws an approximated arc between the specified angles. Here, the number of segments does not reflect the lines used to draw the arc but the number of segments a full circle would have. The angles are in radians and go CCW, where 0 represents the fully right position on the circle (as in the mathematical definition).

### void DrawCircleFilled(float r, float x, float y, float color[3], float width = 1, int segments = 32, bool smooth = true)
* float r: Cirlce radius
* float x: x coordinate of the center (in OpenGL space)
* float y: y coordinate of the center (in OpenGL space)
* float color[3]: Color of the circle as float vector
* int segments: Number of segments to approximate the circle

This function draws an approximated circle by drawing `segments` many triangles. Thus, this circle is filled.

### void DrawPartCircleFilled(float r, float x, float y, float startAngle, float endAngle, float color[3], float width = 1, int segments = 32, bool smooth = true)
* float r: Cirlce radius
* float x: x coordinate of the center (in OpenGL space)
* float y: y coordinate of the center (in OpenGL space)
* float startAngle: rad at which the arc starts
* float endAngle: rad at which the arc ends
* float color[3]: Color of the circle as float vector
* int segments: Number of segments to approximate the circle

This function draws an approximated arc between the specified angles. Here, the number of segments does not reflect the lines used to draw the arc but the number of segments a full circle would have. The angles are in radians and go CCW, where 0 represents the fully right position on the circle. The arc is filled along the center, NOT between the ends.

### void DrawLine(float x1, float y1, float x2, float y2, float color[3] = COLOR_WHITE, float width = 1, bool smooth = true)
* float x1: Starting x coordinate (in OpenGL space)
* float y1: Starting y coordinate (in OpenGL space)
* float x2: Ending x coordinate (in OpenGL space)
* float y2: Ending y coordinate (in OpenGL space)
* float color[3]: Color of the line
* float width: Width of the line
* bool smooth: Use anti-aliasing?

Use this function to quickly draw a line between the start (x1, y1) to the end (x2, y2).

### void DrawLine(float x1, float y1, float x2, float y2, float color[3] = COLOR_WHITE, float width = 1, bool smooth = true)
* float xs: x coordinates (in OpenGL space)
* float ys: y coordinates (in OpenGL space)
* int n: Number of vertices in xs/ys
* float color[3]: Color of the line
* float width: Width of the line
* bool smooth: Use anti-aliasing?

This function can be used to draw multiple lines more efficiently than by using DrawLine(...). The ends of each line should be passed in pairs of 2 such that: `xs[i/2],` `ys[i/2]` represent the starting points, and `xs[i/2 + 1],` `ys[i/2 + 1]` represent the starting points of each line for `0 <= i < n`. Thus, `n` should be even, as the coordinates come in pairs of 2.

### void DrawLinesConnected(float * xs, float * ys, int n, float color[3] = COLOR_WHITE, float width = 1, bool smooth = true)
* float xs: x coordinates (in OpenGL space)
* float ys: y coordinates (in OpenGL space)
* int n: Number of vertices in xs/ys
* float color[3]: Color of the line
* float width: Width of the line
* bool smooth: Use anti-aliasing?

This function can be used to draw multiple lines which are connected but do not neccessarily form a loop more efficiently than by using DrawLine(...). The lines form a path and may even form a loop if `xs[0] == xs[n-1]` and `ys[0] == ys[n-1].`

## Math Utility Functions
These functions might help with common math problems that do not have a corresponding function in the `<cmath>` library.

### void calcRotatedPoint(float px, float py, float rad, float * qx, float * qy, float cx = 0.0f, float cy = 0.0f)
* float px: Original x coordinate
* float py: Original y coordinate
* float rad: Angle to rotate by in radians
* float * qx: Target to store the rotated x coordinate
* float * qy: Target to store the rotated y coordinate
* float cx: Center of rotation, x coordinate
* float cy: Center of rotation, y coordinate

This function can be used to rotate a point (px, py) by the angle 'rad' around the point (cx, cy).

### float calcGreatCircleDistance(float lat1, float lon1, float lat2, float lon2, float r = 6371000)
* float lat1: Latitude of the origin
* float lon1: Longitude of the origin
* float lat2: Latitude of the target 
* float lon2: Longitude of the target
* float r: Radius (default: Earth radius)

Return value:
* float: Great circle distance

This function calculates the great circle distance from `(lat1, lon1)` to `(lat2, lon2)` on a globe with radius `r.`

## Predefined Colors

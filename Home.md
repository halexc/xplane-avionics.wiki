# xPlane Avionics Wiki
Welcome to the xplane-avionics wiki! Please notice that this plugin has currently only been tested with x-Plane 11.30+ on Windows, meaning that if you use Mac OS or Linux, do not expect this to work without modifications. If you successfully tested this on Mac OS or Linux, please contact me so that this project can be updated.

##  Scope
This x-Plane avionics project aims to simplify the development process of C++ cockpit UI plugins in x-Plane 11. Example use cases for this are advanced avionics systems, found on modern airliners such as the Airbus A220 (my demo project, check out [main.cpp](https://github.com/halexc/xplane-avionics/blob/master/main.cpp)) and A350, or the Boeing 787 and the new 777X. 

## Getting Started
To implement the avionics project into your plugin, add the files to your own plugin. Then, set up some [Displays](https://github.com/halexc/xplane-avionics/wiki/Display) at the correct positions in the panel texture (note that currently, only non-rotated rectangles are supported, so be sure to map your panel space correctly!). Add the desired elements to displays and apply the update and draw functions to the displays at the correct timings. This commented
[Image](https://drive.google.com/open?id=1lXjBgxuMqvcl3eFBhMIPX61UiuHijTkl) shows how the texture space might be mapped. Do also check out the utilities provided in the [Utils](https://github.com/halexc/xplane-avionics/wiki/Utils) file which might help you a great deal with certain aspects.

Also, check out the following links if you are interested in [demo pictures](https://drive.google.com/drive/folders/1Z9MwxGbaAn6KLbEQ0unK1YFYjiPnd1Ql) or even want to [try it out](https://drive.google.com/open?id=1OuqBDfoqqX4u9EepGHsWGPgsK04wjkCJ) in x-Plane 11 in the form I developed it (may not always be fully up-to-date).

## Current State
At the moment, many non-interactive elements have already been implemented. Basic primary flight display (PFD) elements, such as [speed indicator](https://github.com/halexc/xplane-avionics/blob/master/PFDIndicatorCAS.h), [altitude indicator](https://github.com/halexc/xplane-avionics/blob/master/PFDIndicatorAltitude.h), and [gyroscope](https://github.com/halexc/xplane-avionics/blob/master/PFDGyro.h), are operational. Simple elements such as [texts](https://github.com/halexc/xplane-avionics/blob/master/TextSimple.h) and [rectangles](https://github.com/halexc/xplane-avionics/blob/master/Rect.h) are also perfectly ready for use.

## To Do's
The next set of elements is going to be the interactive elements. Buttons will be implemented, allowing to register input directly via clicks on the cockpit screens. These will have various purposes, including Checkboxes for checklists, Tab switchers for Tabviews, Dropdown menus, etc.

Additionally, the elements are to be made more dynamic. By allowing the developers to implement custom update functions, a particular element's specific behavior may be precisely controlled. This enables the user to dynamically modify the characteristics of an element, e.g. changing a text string depending on DataRef values.

Finally, the plan is to also design an XML pattern so that a cockpit no longer has to be completely hard-coded but instead can be loaded from a file. This would also allow for a visual UI builder software which could simplify the cockpit building process a lot.
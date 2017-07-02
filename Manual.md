# Managing image properties
![properties](https://github.com/alexandrov-va/QVI/blob/master/screenshots/Selection_004.jpg)

**Note: after every change in any textbox you must press 'Enter' to apply changes!**

For every property you can change: name, type and value.

# Managing functions for shapes
![functions](https://github.com/alexandrov-va/QVI/blob/master/screenshots/Selection_005.jpg)

**Note1: after every change in textbox you must press 'Apply changes' to apply changes!**

**Note2: functional dependecies do not replace parameter values physically! They are just top-level after original parameter values**

Use JavaScript to write some functions! In textbox you must write **only function body**! That means: without function header and braces around body ("{" or "}").

Your functions **must return something**. For example:
1) Coordinates - return [num value];
2) Points for a path - return [array of nums];
3) Color - return {"r": [num value], "g": [num value], "b": [num value]};

List of preliminarily defined variables for every of your function:

* **shapes** - array of all shapes on image;
* **currentShape** - selected shape;
* **getProperty(propname)** - get image property with name: *propname*;
* **getFunctionResult(propname, num)** - get result of a functional dependency for property *propname* of a shape with number *num*.
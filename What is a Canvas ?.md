## Introduction

Following is a development guide for the ballerina composer and an explanation on what a Canvas is in composer context.

A canvas represents a main block that is being added to the editing panel. There are 2 types of canvases in the composer. They are Canvas and SVGCanvas. SVG canvas is inherited from Canvas and is designed specifically to draw content using an SVG.

Following are several canvases that are currently available in the editor.

![Image of Service](./images/canvas-service.png)
![Image of Function](./images/canvas-function.png)
![Image of Struct](./images/canvas-struct.png)

# Explanation

The first image represents an service-definition-view which represents a service-definition AST node. If you see the body of the canvas you can see that the content is drawn using SVG. Hence the service-definition-view inherits from SVGCanvas. The same goes for function-definition-view.

The third image, i.e the struct-definition-view inherits directly from Canvas instead from SVGCanvas as the content of the view does not use any SVG elements.

Following is a class diagram :
![Image of Canvas class diagram](./images/canvas-class-diagram.png)

# What to use and when.
If there is a need to draw SVG content, then use the SVGCanvas. If there is a need only to draw HTML elements, then use Canvas.

After inheriting the required class, invoke the `drawAccordionCanvas()` method to draw the body of the canvas.

# The UI structure of an SVGCanvas.
![Image of structure of SVGCanvas](./images/canvas-svgcanvas.png)

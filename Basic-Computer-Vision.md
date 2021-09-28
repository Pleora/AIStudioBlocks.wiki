![Basic Computer Vision Menu](menu-basic-vision.png)  

***

# Basic Computer Vision

These are the basic building blocks of standard machine vision applications. Many of them are either direct implementations of equivalent [OpenCV](https://docs.opencv.org/4.5.3/) and [Numpy](https://numpy.org/doc/stable/reference/) image manipulation functions or are constructed from them. By using these blocks one may construct many interesting applications to process images such as feature extraction, color isolation or drawing.

***

## Basic Objects
These are the basic objects or primitives that are used and returned by the various computer vision blocks. For example, a rectangle object may be returned from a function to find the bounding rectangle of a contour (blob) and could then be used to crop an image or draw a rectangle. There is also a block to extract information from these objects.

***

### Circle
![](BCV-BO-circle.png)  
Circle object with a center (x,y) and radius.

***

### Color
![](BCV-BO-color.png)  
Color object for a 1 or 3 channel color. Use dropdown to select RGB, BGR, HSV or GRAY.
![](BCV-BO-color-dropdown.png)

***

### Ellipse
![](BCV-BO-ellipse.png)  
Ellipse object with a center, major/minor axii lengths and an angle.

***

### Point
![](BCV-BO-point.png)  
Simple x,y object. Can also represent other pairs such as width/height.

***

### Rectangle
![](BCV-BO-rectangle.png)  
Rectangle object with upper left point as well as a width and height. This is the 'native' representation of a rectangle but the dropdown can also be used to input the bottom right point instead of width/height.
![](BCV-BO-rectangle-dropdown.png)  

***

### Shape Fields Access
![](BCV-BO-shape-fields.png)  
Use this block to access the various fields in a shape. Depending on the dropdown there will be different fields available. For example an ellipse:  
![](BCV-BO-shape-fields-dropdown1.png) ![](BCV-BO-shape-fields-dropdown2.png)  

***

## Drawing

***

### Draw Contours
![](BCV-draw-contours.png)  
Convenience block to draw an entire list of contours. The dropdown can be used to select various shapes such as plain, rectangle, polygon, ellipse or convex hull. ID may be used to draw only a particular index but -1 by default will draw them all. Thickness determines line weight with a value of -1 causing the contours to be filled.

***

### Draw Mark
![](BCV-draw-mark.png)  
Make a mark at a point in the image. This may be a cross, tilted cross, star, diamond, square or triangle. Use size and thickness to control the size and line weight of the mark

***

### Draw Shape
![](BCV-draw-shape.png)  
General purpose shape drawing block capable of drawing rectangles, circles, ellipses, contours and lines. Thickness determines line weight with -1 indicating the shape should be filled. Selecting a different type of object changes the inputs.

***

### Draw Text
![](BCV-draw-text.png)  
Draw text on the image at specified x,y coordinates. Several fonts may be chosen along with the scale and thickness of the text.

***

## image

***

### add-images
![](BCV-image-add-images.png)  

***

### convert-image
![](BCV-image-convert-image.png)  

***

### copy-image
![](BCV-image-copy-image.png)  

***

### copy-to
![](BCV-image-copy-to.png)  

***

### count-nonzero
![](BCV-image-count-nonzero.png)  

***

### create-blank
![](BCV-image-create-blank.png)  

***

### crop-image
![](BCV-image-crop-image.png)  

***

### flip-image
![](BCV-image-flip-image.png)  

***

### image-info
![](BCV-image-image-info.png)  

***

### image-operation
![](BCV-image-image-operation.png)  

***

### rotate-image
![](BCV-image-rotate-image.png)  

***

### scale-image
![](BCV-image-scale-image.png)  

***

## filters

***

### background-subtractor
![](BCV-filters-background-subtractor.png)  

***

### blur
![](BCV-filters-blur.png)  

***

### canny
![](BCV-filters-canny.png)  

***

### color-filter
![](BCV-filters-color-filter.png)  

***

### kernel
![](BCV-filters-kernel.png)  

***

### threshold
![](BCV-filters-threshold.png)  

***

### transform
![](BCV-filters-transform.png)  

***

## Blob (Contour) Analysis
In OpenCV a 'contour', often called a 'blob' is a structure that represents a region within an image. They can be detected and isolated in various ways such as by color thresholding and masking or edge detection. Once isolated they can be used in various ways such as by drawing a bounding circle or rectangle and extracting information from them such as their area or location.
***

### contour-info
![](BCV-blob-contour-info.png)  

***

### filter-contours
![](BCV-blob-filter-contours.png)  

***

### find-blob
![](BCV-blob-find-blob.png)  

***

### find-blob-expanded
![](BCV-blob-find-blob-expanded.png)  

***

### find-contours
![](BCV-blob-find-contours.png)  


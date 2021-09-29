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
Blocks used for drawing on an image.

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

## Images
Blocks for the creation and manipulation of images.

***

### Add Images
![](BCV-image-add-images.png)  
Used to add two images of the same size and number of channels together. The weights determine the amount of blending with an optional scale factor (gamma) added to each point.

***

### Convert Image
![](BCV-image-convert-image.png)  
Convert an image to a different color space.

***

### Copy Image
![](BCV-image-copy-image.png)  
Make a copy of an image. By default assignment of an image to another variable is a reference to the original image. The image may also be 'zeroed' meaning it will be blank.

***

### Copy Small Image to Big Image
![](BCV-image-copy-to.png)  
Copy a smaller image to a larger one at a certain point with an optional alpha blending factor from 0.0 - 1.0.
***

### Count Nonzero Pixels
![](BCV-image-count-nonzero.png)  
Return the number of non-zero pixels found in an image.

***

### Create Blank Image
![](BCV-image-create-blank.png)  
Create a new blank image.

***

### Crop Image
![](BCV-image-crop-image.png)  
Extract a rectangle from an image with the option to take one or all channels. Note that if a single channel is taken it is a 'slice' meaning that it is a reference to the channel which can be manipulated to change the original image. For example, the red channel could be extracted and then desaturated to remove red from an image.

***

### Flip Image
![](BCV-image-flip-image.png)  
Flip an image horizontally, vertically or in both directions.

***

### Image Information
![](BCV-image-image-info.png)  
Extract width, height or number of channels from an image.

***

### Image Operation
![](BCV-image-image-operation.png)  
Perform various bitwise operations on an image. The operations may be done in place or may make a copy into a new image. These are binary functions with the exception of the NOT operation and the second argument may be either a scalar or a vector such as another image. All of the operations other than '//' (floor division) may also be performed with a mask representing the regions which should be excluded from the operation.

***

### Rotate Image
![](BCV-image-rotate-image.png)  
Rotate image by 90, 180 or 270 degrees.

***

### Scale Image
![](BCV-image-scale-image.png)  
Scale an image either by percentage or into a fixed size. If aspect ratio is not preserved then different scale factors may be applied to width and height. Different algorithms may be chosen with INTER_AREA generally best for shrinking and either INTER_CUBIC (slow) or INTER_LINEAR (faster) working best for enlarging.

***

## Filters

***

### Background Subtractor
![](BCV-filters-background-subtractor.png)  
Creates a background subtractor. This is a long lived object so it should be created in the 'Source Init' block and assigned to a class variable. Once created new images can be applied to it and it will use a configurable history to determine which parts of the image are static and which parts have changed because of motion. The 'apply' block returns a mask which can be drawn or used for other image operations.  
![](BCV-filters-background-subtractor-apply.png)  

***

### Blur Image
![](BCV-filters-blur.png)  
Blur an image using various different algorithms.

***

### Canny Edge Detection
![](BCV-filters-canny.png)  
Perform Canny Edge Detection on an image. The thresholds determine how sensitive the algorithm is to edge transitions.

***

### Color Filter
![](BCV-filters-color-filter.png)  
Use a high and low color range to filter out parts of an image. Returns a mask where every pixels channel values are 0 or 1 if their value is within the range specified by the high and low colors.

***

### Kernel
![](BCV-filters-kernel.png)  
A kernel is simply a small two dimensional array used for image transformation operations. See the 'Transform' block.

***

### Threshold Image
![](BCV-filters-threshold.png)  
Perform thresholding on an image. Generally only useful on 1 channel (grey) images, this block will set pixels to zero or one if they are within the ranges specified. See the [OpenCV documentation](https://docs.opencv.org/3.4.15/d7/dd0/tutorial_js_thresholding.html)

***

### Transform Image
![](BCV-filters-transform.png)  
Perform morphological transforms of an image. See the [OpenCV documentation](https://docs.opencv.org/3.4.15/d4/d76/tutorial_js_morphological_ops.html) for more information.

***

## Blob (Contour) Analysis
In OpenCV a 'contour', often called a 'blob' is a structure that represents a region within an image. They can be detected and isolated in various ways such as by color thresholding and masking or edge detection. Once isolated they can be used in various ways such as by drawing a bounding circle or rectangle and extracting information from them such as their area or location.
***

### Contour Info
![](BCV-blob-contour-info.png)  
Extract information and objects from a contour.

***

### Filter Contours
![](BCV-blob-filter-contours.png)  
Given a list of contours return a filtered subset based on various criteria. Contour area, area of the bounding rectangle, length of the long and short sides are all given in pixels. Filtering by shape is a special case where the arc percentage can be used to tweak the sensitivity of what is considered a 'side' of a shape.

***

### Find Blobs
![](BCV-blob-find-blob.png)  
This is an example routine showing a general way of performing blob finding. Dragging this block into the workspace will create a method which can be used like so:  
![](BCV-blob-find-blob-usage.png)  
Since this is a method it is possible to right-click and select 'Expand block' to see the contents of the routine. This allows parameters such as the filter or thresholding to be changed.  
![](BCV-blob-find-blob-expanded.png)  

***

### Find Contours
![](BCV-blob-find-contours.png)  
Find contours, AKA 'blobs' in an image. For this to work properly an image should be grayscale and have previously had some form of thresholding or edge detection applied to it. For more information please see the [OpenCV documentation](https://docs.opencv.org/3.4.15/df/d0d/tutorial_find_contours.html).
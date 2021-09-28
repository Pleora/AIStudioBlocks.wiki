![Basic Computer Vision Menu](menu-basic-vision.png)  

***

# Basic Computer Vision

These are the basic building blocks of standard machine vision applications. Many of them are either direct implementations of equivalent [OpenCV](https://docs.opencv.org/4.5.3/) and [Numpy](https://numpy.org/doc/stable/reference/) image manipulation functions or are constructed from them. By using these blocks one may construct many interesting applications to process images such as feature extraction, color isolation or drawing.

***

## Basic Objects
These are the basic objects or primitives that are used and returned by the various computer vision blocks. For example, a rectangle object may be returned from a function to find the bounding rectangle of a contour (blob) and could then be used to crop an image or draw a rectangle. There is also a block to extract information from these objects.

***

### circle
![](BCV-BO-circle.png)  
Circle object with a center (x,y) and radius.

***

### color
![](BCV-BO-color.png)  
Color object for a 1 or 3 channel color. Use dropdown to select RGB, BGR, HSV or GRAY.
![](BCV-BO-color-dropdown.png)

***

### ellipse
![](BCV-BO-ellipse.png)  

***

### point
![](BCV-BO-point.png)  

***

### rectangle
![](BCV-BO-rectangle.png)  

***

### shape-fields
![](BCV-BO-shape-fields.png)  

***

## draw

***

### contours
![](BCV-draw-contours.png)  

***

### mark
![](BCV-draw-mark.png)  

***

### shape
![](BCV-draw-shape.png)  

***

### text
![](BCV-draw-text.png)  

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


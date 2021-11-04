![Advanced Computer Vision](menu-adv-vision.png)

***

# Advanced Computer Vision

These are tools which use more complex underlying implementations of various computer vision algorithms.

***
## Measurement
### Find Edge
![find-edge](ACV-find-edge.png)  
Use this block on an image to find the first non-zero pixel on a given line from a given edge. By finding edges from the left/right or top/bottom the size of an object can be calculated. Adjust thresholds to fine tune the edge detection.

***
## Image Alignment
### Image Align
![image-align](ACV-image-align.png)  
Creates an object which can align images to a reference. Store this object in a class variable for re-use. This uses feature detection algorithms such as [ORB](https://docs.opencv.org/3.4.15/d1/d89/tutorial_py_orb.html) or [AKAZE](https://docs.opencv.org/3.4.15/d8/d30/classcv_1_1AKAZE.html) to generate keypoints and then uses either a brute force or Flann based pattern matcher to create a homography map of the reference image for use in alignment. Once created a reference image can be set which will be aligned to subsequent images. Choose AKAZE for higher accuracy, but slower speed due to higher resourcing requirements. Choose ORB for the best tradeoff in speed and accuracy.

![image-align](ACV-image-align-set-ref.png)  

After a reference image has been set, pass the image to be aligned into this block. An aligned copy of the reference image will be returned.  
![image-align](ACV-image-align-align.png)  

***

## Movement Detection
### Init Movement Detector
![movement-detect-init](ACV-movement-detect-init.png)  
This is an example of how to initialize a 'movement detector' which uses a background subtractor to detect changes between frames based on history. This can be called from the 'Source Init' block.  
![movement-detect-init-expanded](ACV-movement-detect-init-expanded.png)  

***

### Detect Movement
![movement-detect-run](ACV-movement-detect-run.png)  
Movement detection algorithm implemented with the background subtractor. Returns a mask which should highlight features which have changed (movement) in the frame.  
![movement-detect-run-expanded](ACV-movement-detect-run-expanded.png)  

***
## Template Matching
### Find Copies
![find copies](ACV-template-matching.png)  
Search for copies of a small template image in a larger image. Returns a list of rectangles. This algorithm uses 'Non Max Suppression' to find the best match when there are multiple overlapping matches in a given region. Use the match threshold and overlap threshold to fine tune the results. See the [OpenCV documentation](https://docs.opencv.org/3.4.15/de/da9/tutorial_template_matching.html) for more information.

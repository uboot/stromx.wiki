## core

### Operations on Arrays

* abs
* absdiff
* add
* addWeighted
* bitwise_and
* bitwise_not
* bitwise_or
* bitwise_xor

## imgproc

### Image Filtering

* bilateralFilter
* blur
* boxFilter
* dilate
* erode
* _filter2D_
* GaussianBlur
* medianBlur
* morphologyEx
* Laplacian
* pyrDown
* pyrUp
* _sepFilter2D_
* Smooth
* Sobel
* Scharr

### Geometric Image Transformations

* _remap_
* resize
* warpAffine
* warpPerspective
* undistort
* undistortPoints

### Miscellaneous Image Transformations

* adaptiveThreshold
* distanceTransform
* floodFill: only single channel, no support for loDiff and upDiff
* integral
* threshold
* _watershed_

### Histograms

* calcHist: only one dimension, only uniform bins

### Structural Analysis and Shape Descriptors

* _moments_: only for contours or also for images? how to treat moment structure?
* _HuMoments_: how to treat moment structure?
* _findContours_: requires list of data as data type
* _drawContours_: draw a list of contours (as returned by findContours) or a single contour (as used by the functions below)? 
* _approxPolyDP_
* _arcLength_
* _boundingRect_
* _contourArea_
* _convexHull_
* _fitEllipse_
* _fitLine_
* _minAreaRect_: how to store a rotated rectangle?
* _minEnclosingCircle_
* _matchShapes_: only for contours or also for images?
* _pointPolygonTest_: measure distance and/or simple check?



### Feature Detection

* _Canny_
* _cornerEigenValsAndVecs_
* _cornerHarris_
* _cornerMinEigenVal_
* _cornerSubPix_
* _goodFeaturesToTrack_
* _HoughCircles_
* _HoughLines_
* _HoughLinesP_
* _preCornerDetect_

### Object Detection

* _matchTemplate_
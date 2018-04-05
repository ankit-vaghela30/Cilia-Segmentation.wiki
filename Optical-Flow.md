## Optical Flow

Optical flow is the pattern of apparent motion of objects, surfaces, and edges in a visual scene caused by the relative motion between an observer and a scene in two consecutive frames.

It works on several assumptions including:
- **Brightness Constancy:** 
<br/>One patch in frame 1 should look more or less the same as the corresponding patch in frame 2.

- **Spatial Smoothness:** 
<br/>Neighboring pixels in an image are likely to belong to the same surface

So if we consider a 2-D space (an image), the image pixel value at time `t` and location `(x, y)`. We have the image pixel intensity of `I(x,y,t)`. And between two frames, these values will move by ![](https://latex.codecogs.com/gif.latex?%5Cinline%20%5CDelta%20x), ![](https://latex.codecogs.com/gif.latex?%5Cinline%20%5CDelta%20y) and ![](https://latex.codecogs.com/gif.latex?%5Cinline%20%5CDelta%20t). Then because of the brightness constancy constrain, we have 
<p align="center">
<img src="https://latex.codecogs.com/gif.latex?\inline&space;I(x,y,t)&space;=&space;I(x&plus;\Delta&space;x,&space;y&plus;\Delta&space;y,&space;t&plus;\Delta&space;t)" title="I(x,y,t) = I(x+\Delta x, y+\Delta y, t+\Delta t)" />
</p>
Then, with Taylor series, we can have:
<p align="center">
<img src="https://latex.codecogs.com/gif.latex?\inline&space;I(x&plus;\Delta&space;x,&space;y&plus;\Delta&space;y,&space;t&plus;\Delta&space;t)&space;=&space;I(x,y,t)&space;&plus;\frac{\partial&space;I}{\partial&space;x}\Delta&space;x&plus;\frac{\partial&space;I}{\partial&space;y}\Delta&space;y&plus;\frac{\partial&space;I}{\partial&space;t}\Delta&space;t&space;&plus;&space;H.O.T." title="I(x+\Delta x, y+\Delta y, t+\Delta t) = I(x,y,t) +\frac{\partial I}{\partial x}\Delta x+\frac{\partial I}{\partial y}\Delta y+\frac{\partial I}{\partial t}\Delta t + H.O.T." />
</p>

From the two, we can see
<p align="center">
<img src="https://latex.codecogs.com/gif.latex?\inline&space;\frac{\partial&space;I}{\partial&space;x}\Delta&space;x&plus;\frac{\partial&space;I}{\partial&space;y}\Delta&space;y&plus;\frac{\partial&space;I}{\partial&space;t}\Delta&space;t=0" title="\frac{\partial I}{\partial x}\Delta x+\frac{\partial I}{\partial y}\Delta y+\frac{\partial I}{\partial t}\Delta t=0" />
</p>
or this also is the same as:
<p align="center">
<img src="https://latex.codecogs.com/gif.latex?\inline&space;\frac{\partial&space;I}{\partial&space;x}&space;\frac{\Delta&space;x}{\Delta&space;t}&plus;\frac{\partial&space;I}{\partial&space;y}\frac{\Delta&space;y}{\Delta&space;t}&plus;\frac{\partial&space;I}{\partial&space;t}\frac{\Delta&space;t}{\Delta&space;t}=0" title="\frac{\partial I}{\partial x} \frac{\Delta x}{\Delta t}+\frac{\partial I}{\partial y}\frac{\Delta y}{\Delta t}+\frac{\partial I}{\partial t}\frac{\Delta t}{\Delta t}=0" />
</p>
Resulting in 
<p align="center">
<img src="https://latex.codecogs.com/gif.latex?\inline&space;\frac{\partial&space;I}{\partial&space;x}&space;V_{x}&plus;\frac{\partial&space;I}{\partial&space;y}V_{y}&plus;\frac{\partial&space;I}{\partial&space;t}=0" title="\frac{\partial I}{\partial x} V_{x}+\frac{\partial I}{\partial y}V_{y}+\frac{\partial I}{\partial t}=0" />
<br/>where <img src="https://latex.codecogs.com/gif.latex?\inline&space;V_{x}" title="V_{x}" /> and <img src="https://latex.codecogs.com/gif.latex?\inline&space;V_{y}" title="V_{y}" /> are horizontal and vertical components of the flow,
<br/>and <img src="https://latex.codecogs.com/gif.latex?\inline&space;\frac{\partial&space;I}{\partial&space;x}" title="\frac{\partial I}{\partial x}" />, <img src="https://latex.codecogs.com/gif.latex?\inline&space;\frac{\partial&space;I}{\partial&space;y}" title="\frac{\partial I}{\partial y}" /> and <img src="https://latex.codecogs.com/gif.latex?\inline&space;\frac{\partial&space;I}{\partial&space;t}" title="\frac{\partial I}{\partial t}" /> are derivatives of the image at (x, y, t) in the corresponding direction.
</p>

## Dense Optical Flow in OpenCV

The Dense optical flow in OpenCV is based on [Gunner Farneback's algorithm](http://www.diva-portal.org/smash/get/diva2:273847/FULLTEXT01.pdf). It computes the optical flow for all the points in the frame.

## Discussion of Optical Flow in this Project

* Why using Optical Flow?
<br/>This project is for segmenting cilia area from a sequence of frames.  Cilia are microscopic hairlike structures that protrude from literally every cell in your body. And normally cilia has this beating motion that could be captured by optical flow. 

* What we did that worked?
<br/> - We used dense optical flow method in OpenCV to capture the motion of cilia between two frames. Then for a video with `n frame pictures`, we can get `(n-1) flow values` with shape `(dim1, dim2, 2)`. (dim1, dim2) is the shape of the original frame images. 
<br/> - From those flow values we can calculate the magnitude and angle. These two values can then be used to create the `dominant wavelength` and `value` in `HSV color space`. Then converting HSV images to grayscale images, we can have `raw images` where light areas are those that have some motion between two frames namely the object that moves.
<br/> - Then applying binary threshold, cilia areas could be separated from the reset of the image for each of the `n-1` grayscale images. Then we sum all the thresholded images together and apply the binary threshold with super high threshold value again so that we can remove the noise from all the sub images.

* Results

| Threshold values | IoU |
|------------------|-----|
| 110              |16.02|
| 100              |17.73|
| 90               |18.97|
| 85               |19.34|
| 81               |19.48142|
| 80               |19.48875|
| 79               |19.48135|
| 78               |19.47|
| 75               |19.40|
| 70               |19.00|

* Discussion of the results
<br/>The results are fairly okay given that we only used optical flow and some simple threshold and blurring filter. However, since optical flow is only capturing the motion between frames, it will not segment the cilia that don't move. Also, the bad focus of the video and unstable shooting (the camera drifting or the cells are moving in the video) leads to bad results. Also, bubbles in the background moves a lot in the video which introduces a lot of noise that's hard to remove in the final segmentation as well.

## Other Ideas of Using Optical Flow

We had this idea of using optical flow to increase one more label for the ground truth mask image. Because the upper part of cilia and lower part of cilia might have different motions. Also, there are cilia that moves dramatically and there are also cilia that don't really move. If, as what ground truth did, we assign the same label to all those cilia and use those masks for training the neural network, this could be problematic because those two different kinds of cilia are quite different pixel-wise.

Then, if we make the use of optical flow to find the patches that move dramatically, then by finding the overlapping areas between ground truth and the one found by optical flow, we could be able to produce a forth label.

### Reference:
[1] https://docs.opencv.org/3.3.1/db/d7f/tutorial_js_lucas_kanade.html
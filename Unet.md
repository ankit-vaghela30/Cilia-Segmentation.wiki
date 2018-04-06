## Unet model

<img src="https://github.com/dsp-uga/Hastings-p4/blob/master/media/u-net-architecture.png" width='500'>

Our model is based on above Unet architecture. Unet is a deep learning network best suited for quick segmentation tasks.

## Preprocessing

### Mask creation

We were given masks with three labels cilia (value = 2), cell and background. We converted this mask images to cilia-only images by hiding cell and background pixels.

### Image resizing and augmentation

We resized images to (256, 256) and normalized them by subtracting them by mean and dividing them by standard deviation

## Our results:

We got below sample prediction for our model:

<img src="https://github.com/dsp-uga/Hastings-p4/blob/master/media/frame0000.png" width="200"> <img src="https://github.com/dsp-uga/Hastings-p4/blob/master/media/unet_prediction_sample.png" width="200">

## References:




## Unet model

<img src="https://github.com/dsp-uga/Hastings-p4/blob/master/media/u-net-architecture.png" width='500'>

Our model is based on above Unet architecture. Unet is a deep learning network best suited for quick segmentation tasks.

We built our Unet model using Keras functional API which is based on the research paper 'U-Net: Convolutional Networks for Biomedical Image Segmentation' by Ronneberger et al.[2], we added a few modification, which are, adding dropout layers in each block of Unet to avoid overfitting and adding batch normalization layer after each convolution layers to control large shift in data points. The strategy to add batch normalization and dropout is inspired from the paper 'Fast, Simple Calcium Imaging Segmentation with Fully Convolutional Networks' by Klibisz et al.[1]

## Preprocessing

### Mask creation

We were given masks with three labels cilia (value = 2), cell and background. We converted this mask images to cilia-only images by hiding cell and background pixels.

### Image resizing and augmentation

We resized images to (256, 256) and normalized them by subtracting them by mean and dividing them by standard deviation

## Our results:

We got below sample prediction for our model:

<img src="https://github.com/dsp-uga/Hastings-p4/blob/master/media/frame0000.png" width="300"> <img src="https://github.com/dsp-uga/Hastings-p4/blob/master/media/unet_prediction_sample.png" width="300">

## References:

[[1]](https://arxiv.org/pdf/1707.06314.pdf) Fast, Simple Calcium Imaging Segmentation with Fully Convolutional Networks 

[[2]](https://arxiv.org/abs/1505.04597) U-Net: Convolutional Networks for Biomedical Image Segmentation 
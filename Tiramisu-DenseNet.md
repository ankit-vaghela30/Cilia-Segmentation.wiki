## Tiramisu DenseNet model

<img src="https://github.com/dsp-uga/Hastings-p4/blob/master/media/tiramisu_model.png" width='500'>

Above model was used to create one hundred layer Tiramisu architecture. The implementation model used in this project is a keras implementation of tiramisu by Jeremy Howard in one of his Fast.ai MOOC [1]

## The pipeline

The tiramisu architecture we borrowed was supposed to segment RGB images from video, so we converted our images to RGB and made appropriate changes in reshaping.

We save numpy array of images while preparing the data and then this array can be loaded from disk and fed to the model.

The implementation of the model is such that both Unet and Tiramisu use the same inputs and produce same outputs.

Preprocessing was same as that of Unet implementation and details can be found [here](https://github.com/dsp-uga/Hastings-p4/wiki/Unet#preprocessing)

## Sample Prediction

A sample prediction of the Tiramisu network trained on just one dataset and prediction on the same dataset is as below:

<img src="https://github.com/dsp-uga/Hastings-p4/blob/master/media/frame0098.png" width='300'> <img src="https://github.com/dsp-uga/Hastings-p4/blob/master/media/tiramisu.png" width='300'>

## References

[[1]](https://github.com/fastai/courses/blob/master/deeplearning2/tiramisu-keras.ipynb) Tiramisu model of Jeremy Howard

[[2]](http://www.shortscience.org/paper?bibtexKey=journals/corr/1611.09326) Model image link

[[3]](https://arxiv.org/pdf/1611.09326.pdf) Original paper
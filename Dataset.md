## About Dataset
The data-set consists of 325 videos of which we used 211 for training and 114 for testing. Each video was in the form of 100 frames stored in a folder titled by a hash value. For each hash folder the training data-set has a corresponding mask image in .png format.
The train.txt file had hash value information of each hash folders to be trained which had mask with the same hash value as the name stored in masks folder and the test.txt had information about the hash folders to be used for testing whose mask was not provided.

Each video was of different dimensions and therefore had to be resized to the same dimension which could be trained in the unet and tiramisu model. We resized every frame and the corresponding mask to dimensions (256x256) while preparing data for training and stored each frame into a single numpy array. The predicted images were later resized back to the original dimensions for submission.

We did not use all 100 frames for training unet and tiramisu, instead we just used the first 16 images from each hash folder to train.
# Summary

In this project, we are aiming to a developed method for OCR using Fourier transform and Euclidian distance measurement. while designing the model
we have divided the program structure into two parts one for Data Processing and dataset preparation and 2nd one is the actual code of the OCR
model for character recognition. 1. In the first part of data preparation, the
dataset of 3410 bitonal and greyscale images of English alphabets and digits
are taken. here each alphabet and digit has 55 different types of sample
images which are written by a different person. after that image dataset is
split into training and testing datasets such that the training dataset contains 40 images of alphabet characters and the testing dataset contains 10
images of each alphabet character. As each sample of the image is of size
1200*900 pixel for better calculation and data-handling each image sample
is resized to 64*64 pixel. after reshaping each image sample each image is
pre-processed. 

in pre-processing Median filtering followed by edge detection
is performed. after that take Fourier transforms of each image sample in
training and testing dataset and store them in a separate matrix for further
use for the character recognition part. we know Fourier Transform means
that an image of size N x M can be decomposed into frequencies (of various
wavelength j) in the directions of u or v. u corresponds to the horizontal
direction, while v corresponds to the vertical direction. x and y are the
measurements along u and v. these 4 matrices of Training data its FT matrix (Training dataFT), Testing data, and its FT (Testing dataFT) matrix
is saved for future use in OCR as it will reduce complexity while testing
operation. 2. In the second part Program reads the prepared dataset and
then we have plotted the samples of each digit and its Fourier transform
and also some samples of each alphabet character and its Fourier transform.
and we can see that the same alphabet and digit have similar structure FT.
By using principle as mentioned in solution, for the testing model, input
is taken from the user and Fourier transform of this input image is taken
and compared with each sample of training images FT matrix and returned
the index of character who gives minimum error between FT of the input
image and each character of a Training sample dataset. A similar process is
carried on the self-generated data of the alphabet. while testing the model,
a total of 10 samples are given to input and able to recognize 4 characters
correctly. So, Precision = (Number of correctly detected text / Number of
3detected text) will be is near about 29.5%.

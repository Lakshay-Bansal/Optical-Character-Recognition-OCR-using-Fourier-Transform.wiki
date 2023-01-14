# Introduction

**Optical Character Recognition (OCR)** is a technology to convert handwritten, typed, scanned text, or text inside images to machine-readable text. It
is one of the benchmark problems for pattern recognition and artificial intelligence and considers a hot topic for research because of its challenges, difficulty, and its potential for commercial use. So wide range of research has been conducted in this area and a large number of papers, patents,
and books have been published on this subject. OCR is employed in certain applications, such as reading devices for the blind and telecommunication devices for the deaf or dumb. In data entry from checks and for signature verification in banks and so on. The ultimate objective of any OCR system is to simulate human reading capabilities so that the computer can read, understand, edit and do similar activities as humans do with the text. So lots of different techniques in OCR for recognizing letters and digits for different languages have already been implemented. Here we are aiming to develop an OCR technique for recognizing English alphabetical character letters and digits using Fourier Transform (FT) and Euclidean distance measurement techniques.

# Solution

Fourier Transform (FT) and Euclidean distance measurement techniques can be used as OCR methods. Compared to the Machine Learning and Deep learning approach, Fourier Transform is a very simple and fast algorithm. It Extracts the frequency features of a character such as digits, rather than analyzing the image pattern using a convolutional network. Fourier Transform means that an image of size N x M can be decomposed into frequencies (of various wavelength j) in the directions of u or v. u corresponds to the horizontal direction, while v corresponds to the vertical direction. x and y are the measurements along u and v. It is mentioned in some research that images of similar structure and shape will have somewhat similar Fourier transform and all the alphabets character and digits have similar predefined structures this principle is used for designing the OCR model using FT. 

Here Dataset of 3410 English alphabet and digits are taken for this project from Kaggle (available at the following link: https://www.kaggle.com/dhruvildave/english-handwrittencharacters-dataset). MATLAB has been used as an implementation tool for different preprocessing techniques like cropping, resizing, Edge detection, and filtering purposes. FT of this preprocessed training data images is calculated and stored in an array for testing purposes. To recognize the character from the input image, the FT of this input image is calculated and Euclidian distance (Minimum error) is measured w.r.t FT of each character image in the training dataset. The minimum value of Euclidean distance (Error) for a character in the input is used to recognize the targeted character from the training data set.

# Method

While designing the model we have divided the program structure into two parts one for data processing and dataset preparation and the second part of the program corresponds to the code of the OCR model for character recognition.

* In the first part of data preparation following steps are performed:
1. The dataset of 3410 bitonal and greyscale images of English alphabets and digits are taken. Here each alphabet and digit has 55 different types of sample images which are written by a different person. 
2. After that image dataset is split into training and testing datasets such that the training dataset contains 40 images of alphabet characters and the testing dataset contains 10 images of each alphabet character. 
3. As each sample of the image is of size 1200*900 pixels for better calculation and data handling each image sample is resized to 64*64 pixel. After reshaping each image sample each image is pre-processed. 
4. In pre-processing Median filtering followed by edge detection is performed. 
5. After that take Fourier transforms of each image sample in the training and testing dataset and store them in a separate matrix for further use for the character recognition part. 


* In the second part Program reads the prepared dataset as discussed below:
1. We have plotted the samples of each digit and its Fourier transform and also some samples of each alphabet character and its Fourier transform. 
2. By using the principle as mentioned in the solution, for the testing model, input is taken from the user, and the Fourier transform of this input image is taken and compared with each sample of training images FT matrix and returned the index of character who gives minimum error between FT of the input image and each character of a Training sample dataset. 

A similar process is carried out on the self-generated data of the alphabet. While testing the model, a total of 10 samples are given to input and able to recognize 4 characters correctly. Precision can be obtained by:

> Precision = (Number of correctly detected text / Number of test characters).

# Conclusion

FT and Euclidian distance measurement methods can be used as Optical Character Recognition methods. This method is faster and easier than the complex Deep learning methods in OCR. But the accuracy of OCR using FT and ED is much lower than the Machine learning and Deep Learning methods. Because it is finding the most variant frequency in the training data set so there could be a mismatch when noise and orientation are different. By using FT and ED we got an accuracy near about 29.5 % which is very low compared to DL methods. This model works very well when the input images are bitonal (Black & White) without noise. In noisy images, FT is highly affected by the noise so it will decrease the accuracy of the model.
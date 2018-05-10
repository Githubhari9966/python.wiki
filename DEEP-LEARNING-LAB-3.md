                                    DEEP LEARNING LAB ASSIGNMENT 3

********Introduction********:

perform the Text classification using the deeplearninig methods of CNN, RNN, LSTM.

********Objective:********

the main objective for this task is observe the results of the each three models with respect to those 
performance metrics like accuracy loss,..etc. 

********CNN Model:********

one of the desirable property of CNN is that it preserves 2D spatial orientation in computer vision.but the text is one dimensional.the input to the network is divided into the matrix formation.

after that the convolution operation is performed with the designed filters. the feature mapping technique will convert max pooling operation and gives the max value appeared in those pixels after performing the convolution.
basically max pooling performed with 1-max.

after performing 1-max pooling we are certain to have fixed length vector of filters size used in the CNN model.
the fixed length vector can be feed into softmax layer to perform the classification. the error from the classification is then back propagated.

![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/CNN%20image.JPG)

code for the CNN model is:

![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/CNN%20code1.JPG)

![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/CNN%20code%202.JPG)


![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/CNN%20code%203.JPG)

![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/CNN%20output.JPG)




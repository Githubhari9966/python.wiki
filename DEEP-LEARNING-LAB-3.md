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


********RNN model:********

the Recurrent neural network is able to process the sequence of arbitrary length by recursively applying a transition function to its hidden state vector of the input sequence. the activation function in the RNN model Is zero when Time t=0 
and function of f(ht1,xt) when t!=0.

here the mapping the input sequence to the fixed size vector using one RNN and the feed to the vector of softmax layer for classification or other tasks.

![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/RNN%20image.JPG)


the code snippets for the RNN text classification is:

![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/RNN%20code%201.JPG)

![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/RNN%20code%202.JPG)

the output for RNN text classification, as the steps are increasing the better accuracy.

![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/RNN%20out2.JPG)


********LSTM text Classification:********

Long Short Term Memory network was introduced to specifically address the issue of learning long-term dependencies which 
were encountered in RNN model.The LSTM maintains the separate memory cell inside it that updates and exposes the content
only when deemed necessary.


![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/LSTM%20image.JPG)

the code snippets are :

![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/LSTM%20code1.JPG)
 

![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/LSTM%20code%202.JPG)

the output are:

![](https://github.com/Githubhari9966/python/blob/master/DEEPLEARNING%20LAB%20ASSIGNMENT%203/Documentation/LSTM%20out2.JPG)


********conclusion:********

by observing the three methods for text classification CNN have the better results in accuracy. loss also decreased when
the number of steps is increases.
in LSTM compared with RNN the performance is better because the problem occurred in the RNN is overcome by LSTM.


                                         ******* thank you*******






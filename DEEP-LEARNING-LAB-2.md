Welcome to Deep-learning lab assignment-2 wiki:


                                                                name: hari naga raju velivela

Objective:

To perform the text classification using the CNN model in Tensorflow:

CNN model:
   
      one of the desirable property of CNN is that it preserves 2D spatial orientation
 in Computer vision,but the texts applied to the CNN model is one dimensional structure.

the structure of the CNN model is:

![](https://github.com/Githubhari9966/python/blob/master/DEEP%20LEARNING%20LAB%202/DOCUMENTATION/snip.JPG)


steps: 
> the first step is fetch the labeled training data of the sentences, process them into set of vectors and split them into training and testing sets.

> tokenize the sentence and generate the labels

> padding.

>build the vocabulary mapping from token to index based on the sentences

  returns vocabulary mapping and inverse vocabulary mapping.

>map the sentences and labels to vectors based on the vocabulary.

>train the data

>setup some placeholders for input and output of the network, then define first layer and then embedding layer, which learns map word vectors into lower dimensional vector space.

>define the Convolution filter size


the tensorflow output is:

![](https://github.com/Githubhari9966/python/blob/master/DEEP%20LEARNING%20LAB%202/DOCUMENTATION/TENSOR_1.JPG)

the accuracy and loss plots are:


![](https://github.com/Githubhari9966/python/blob/master/DEEP%20LEARNING%20LAB%202/DOCUMENTATION/ACCURACY_2.JPG)

![](https://github.com/Githubhari9966/python/blob/master/DEEP%20LEARNING%20LAB%202/DOCUMENTATION/LOSS.JPG)


the iterations with loss and accuracy are:


![](https://github.com/Githubhari9966/python/blob/master/DEEP%20LEARNING%20LAB%202/DOCUMENTATION/ITERATION_6.JPG)

![](https://github.com/Githubhari9966/python/blob/master/DEEP%20LEARNING%20LAB%202/DOCUMENTATION/ITEARTION_8.JPG)


                                            thank you



                 
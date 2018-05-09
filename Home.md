Welcome to the Deep-Learning-_LAB3 wiki!
## CS5590 APS - Deep Learning Programming


Abdoh Jabbari

## Introduction
In deep learning, CNN is models has inputs of layers to start the processing to outputs layers. In between those two steps, there are also hidden layers that are convolutional layers such as pooling and fully connected layers.
![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/CNN_Dig.PNG)
RNN is the well-known model for text classification in which it uses its internal memory to do the output process in which allow it to remember impotent details about the inputs to use in a loop for the output process.  
![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/RNN_Diag.png)
LSTM, which it was designed to solve the problem of long-term dependency which makes it remember the input for longer to predict the output. 
![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/LSTM_Dia.png)  
## Objectives
In this lab, we are going to use TensorFlow with CNN, RNN and LSTM models to analyze text file. Our objective in this lab to use CNN, RNN, and LSTM for text file classification to compare the results we get from them to check which one better for our datasets with higher accuracy and less loss.   	   
## Approaches/Methods
In this lab, we use TensorFlow to run the three models CNN, RNN, and LSTM. The method is using text classification with word embedding.     
* loading the datasets 
* Read the datasets and analyze it.
* Determining the number of features, and classes on the datasets.
* Defining variables and placeholders. 
* Setting the parameters of the model. 
* Training and testing the model.
* Optimizing to minimize the loss or error 
* Optimizing to increase the accuracy 
### RNN approach 
Data loading and building. 

![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/RNN_LoadingDatat.PNG)

The parameters and the number of Hadden layers.
  
![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/ParametersRNN_LSTM.PNG)

Creating placeholders and the variables 

![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/RNN_Placeholders.PNG)

Creating the RNN function 

![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/RNN%20Fun.PNG)

Running Basic RNN 

![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/RNN_Basic.PNG)

Loss optimizing and the model evaluation 

![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/Loss_OPT.PNG)

### LSTM approach

Using LSTM model (basic with a single layer)

![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/LSTM_L1.PNG)

Using LSTM model (basic with 2-layers)

![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/LSTM_ML.PNG)

### CNN approach
For CNN, please refer to the code files for details. 

## Datasets
In this lab, I used my datasets, because I find it default to have one text datasets that can work for all the three models. I tried to keep the text datasets short so that the code can execute faster. 
## Evaluation & Discussion
Starting with RNN, I execute the basic RNN with no LSTM, the result showing in figure1 is achieving 44%. That is because with basic RNN the model has no memory to use that allows it to save some useful details about the inputs to get better outputs. However, running the same data through the RNN with LSTM it has changed the accuracy to 89% as shown in figure 2. With the same dataset we use it to test it on CNN, as the results shown in figure 3, the accuracy is 100%, and loss is 2. That is due the datasets types and style.

Figure1

![Figure1](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/RNN_No_LSTM.PNG)

Figure2

![Figure2](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/RNN_With_BASIC_LSTM.PNG)

Figure3

![Figure3](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/CNN.PNG)

## Workflow

### The RNN and LSTM workflow 

![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/RNN_graph_with_ML_LSTM.PNG)

### CNN FlowWork
![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/CNN_G.PNG)

## Parameters

### RNN and LSTM Parameters 
![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/ParametersRNN_LSTM.PNG)

### CNN Parameters 
![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/CNN_Para.png)

## Conclusion
After running CNN, RNN, and SLTM with the same datasets to classify the text in the file and to check which model is better for my text datasets. Based on the results we got using RNN with LSTM give better accuracy and less loss comparing to the other models. Also, I run the RNN with multiple layers LSTM, and I got a little bit better result than RNN with basic LSTM, Figure 4. However, to decide which models are better for text classification, it will depend on the text dataset style, negative and positive reviews, yes or no kind of reviews, story, etc. 

![](https://github.com/jabbarigit/Deep-Learning-_LAB3/blob/master/PICS/PICS/RNN_with_MutiLayer_LSTM.PNG)

## References 
* http://colah.github.io/posts/2015-08-Understanding-LSTMs/
* http://www.wildml.com/2015/12/implementing-a-cnn-for-text-classification-in-tensorflow/
* https://github.com/dennybritz/cnn-text-classification-tf/tree/master/data/rt-polaritydata
* https://github.com/jiegzhan/multi-class-text-classification-cnn
* https://towardsdatascience.com/how-to-do-text-classification-using-tensorflow-word-embeddings-and-cnn-edae13b3e575

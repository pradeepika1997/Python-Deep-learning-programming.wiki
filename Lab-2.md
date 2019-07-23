# Lab Assignment - 2

**Team Member-1** : Sindhusha Tiyyagura   
**Class id** : 39   
**Team Member-2** : Pradeepika Kolluru   
**Class id** : 15   
**Team Member-3** : Sravan Kumar Pagadala   
**Class id** : 31   

## Objective : 
The main objective of this lab assignment is get handsome experience on Keras library by using neural networks like LSTM, CNN and also machine learning algorithms like Logistic regression and Linear regression.

### Task-1 : Implementing linear regression

**Work flow** : The dataset we used is crime data set. It contains around 500 records with 15 columns. The first 13 columns are chosen as features and the last column 'medv' is given as target. Keras sequential model is constructed with train data 70 % and test data 30%. We added three layers with activation functions tanh, relu and relu. The optimizer we used is SGD() with learning rate 0.1 and with epochs as 25.  

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/1.1.png)   
   
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/1.2.png)  

** A.Plot for Loss and MAE using Tensor Board**  

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/Loss(Adam%2C%200.1%2C%20256).png)  
   
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/MAE%20(Adam%2C0.1%2C256).png)  

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/Val-loss(Adam%2C%200.1%2C%20256).png)  

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/Val-MAE(Adam%2C%200.1%2C%20256).png)  

**B**   
** a.Visualizing graph by changing learning rate from 0.1 to 0.01**     
  
When learning rate changed from 0.1 to 0.01 Loss and accuracy decreased slightly.    
 
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/lr/Loss%20lr%3D0.01.png)  

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/lr/MAE%20lr%3D0.01.png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/lr/Val-loss%20lr%3D0.01.png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/lr/Val%20MAE%20lr%3D0.01.png)   

**b. Visualizing graph by changing batch size from 256 to 64**    
    
When batch size changed from 256 to 64, Accuracy got increased and loss decreased.
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/Batch%20size/Loss%20BS%3D64.png)    

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/Batch%20size/MAE%20BS%3D64.png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/Batch%20size/Val-loss%20BS%3D64.png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/Batch%20size/Val-MAE%20BS%3D64.png)  

**c. Visualizing graph by changing Optimizer from Adam to SGD**    
   
When optimizer changed from adam to sgd, loss increased and accuracy decreased.   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/loss%20sgd.png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/MAE%20sgd.png)   
  
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/Val-loss%20sgd.png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/Val-MAE%20sgd.png)   

**d. Visualizing graph by changing activation function from tanh to sigmoid**       
  
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/sigmoid/Loss%20Sigmoid.png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/sigmoid/MAE%20Sigmoid.png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/sigmoid/Val-loss%20Sigmoid.png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/1/sigmoid/Val_MAE%20sigmoid.png)   

###2.  Implementing Logistic Regresssion
**Work flow** : The dataset we used is heart dataset.This heart dataset contains 300 records with 14 columns. Last columns is given as target and the remaining columns are given as features. Before giving to the model, the data is normalized between [0,1]. Later on, categorical data is converted into numerical data. Keras sequential model is created with train data 75% and test data 25%. We added four layers with activation functions as relu, tanh, relu, softmax. The optimizer we used for this model is Adam's optimizer with learning rate and epochs as 0.01 and 100 respectively.   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Softmax/Accuracy.png)   

**A. Plots for Loss and Accuracy using Tensorboard**    

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Softmax/Loss.png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Softmax/val_acc.png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Softmax/Val_loss.png)   

**C. Observing the trends of accuracy by changing parameters like Activation function, epochs and optimizer**   

**Visualization when activation function is changed from softmax to sigmoid**     

When we change the activation function from softmax to sigmoid, accuracy increased and loss got decreased   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Sigmoid/Screenshot%20(243).png)    

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Sigmoid/Screenshot%20(244).png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Sigmoid/Screenshot%20(246).png)   

**Visualization when epochs changed from 100 to 50**   
   
When we reduced epochs to half, accuracy increased and loss decreased.   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Epochs/Screenshot%20(248).png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Epochs/Screenshot%20(249).png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Epochs/Screenshot%20(251).png)   

**Visualization when optimizer changed from adam to sigmoid**   

When we changed optimizer from adam to sigmoid, accuracy decreased and loss increased.
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Sigmoid/Screenshot%20(243).png)   
   
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Sigmoid/Screenshot%20(244).png)   

![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-2/Screenshots/2/Sigmoid/Screenshot%20(246).png)   



# Lab Assignment - 3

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

**Plot for Loss and MAE using Tensor Board**
**Visualizing graph by changing learning rate from 0.1 to 0.01**   
**Visualizing graph by changing batch size from 256 to 64**  
**Visualizing graph by changing Optimizer from Adam to SGD**    
**Visualizing graph by activation function from tanh to sigmoid**   

### Implementing Logistic Regresssion
**Work flow** : The dataset we used is heart dataset.This heart dataset contains 300 records with 14 columns. Last columns is given as target and the remaining columns are given as features. Before giving to the model, the data is normalized between [0,1]. Later on, categorical data is converted into numerical data. Keras sequential model is created with train data 75% and test data 25%. We added four layers with activation functions as relu, tanh, relu, softmax. The optimizer we used for this model is Adam's optimizer with learning rate and epochs as 0.01 and 100 respectively.

**Plots for Loss and Accuracy using Tensorboard**    
**Observing the trends of accuracy by changing parameters like Activation function, epochs and optimizer**   
**Visualization when activation function is changed from softmax to sigmoid**   
**Visualization when epochs changed from 100 to 50**    
**Visualization when optimizer changed from adam to sigmoid**   
   



# Python and Deep learning programming LAB-1

### Team members
Sindhusha Tiyyagura       
Pradeepika Kolluru        
Sravan Kumar Pagadala    

## Introduction
This report is about python and machine learning basic concepts

## Objective
The main objective of this lab work is to get handsome experience on some of the concepts in python like lists, tuples, sets, dictionaries, performing various string operations and OOPS concepts. This lab work also contains the application of some of the machine learning algorithms like Navie Bayes, SVM, KNN, Multiple regression and K-Means clustering.

## Problem-1 : Creating a dictionary with key as names and values as list of (subjects, marks) in sorted order
### Approach 
* The input is given in the program itself
* Displaying the dictionary before sorting
* Getting the values of the dictionary and storing then in separate list (dict_values)
* Each value in dict_values is a list of tuples. Sorting the list based on the marks field in the tuple and storing them in another list (sorted_list)
* Replacing the old values in the dictionary with new sorted values based on marks to their respective keys
* Displaying the dictionary after sorting based on marks.
### Workflow
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-1/Screenshots/Screenshot%20(180).png)
### Output
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-1/Screenshots/Screenshot%20(186).png)
## Problem-2 : Finding longest substring without repeating characters
### Approach
* Read the input string(str) from console
* longestString() is defined which prints the longest substrings without repeating characters with their lengths. str is passed as input parameter to the function.
* loops through each character in it string. If it is present in the list, a copy of it is stored. Later on, substring is extracted from starting character to the scanned character and this process continues.
* b[] contains list of all possible substrings without repeating characters. Max length of each substring in list b is calculated and substring with max length is displayed 
### Workflow
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-1/Screenshots/Screenshot%20(187).png)
### Output
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-1/Screenshots/Screenshot%20(188).png)
## Problem - 3 : Airline Booking Reservation System
### Approach
We have created five classes Flight, passenger, Employee, Fare, Baggage, Ticket. Each class members are intialized by using init constructor.
**Flight class** : Flight class contains the flight details like Airlines and flight number.    
**Employee Class** : In the employee class the data members are initialized during object creation. emp_display() displays the details of employee like name, age, emp_id, gender.     
**Passenger class** : In Passenger class the data members are initialized by reading the input from the console.    
**Baggage Class** : Cabin_bag and bag_fare are class the class members, Checked bag is the data member which is initialized while object creation. If the number of checked bags are greater than 2 then bag_fare is increased by 100.      
**Fare Class** : Fare class inherits the Baggage class. It generates the fare by including all costs like bag_fare, transaction type.    
**Ticket Class** : Ticket class shows multiple inheritance. It inherits both Passenger and Fare class. Fare class inherits the Baggage class.Depending upon the class type it gives the overall fare for the itinerary.    
### Workflow
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-1/Screenshots/Screenshot%20(189).png)
### Output
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-1/Screenshots/Screenshot%20(190).png)

## Problem - 4 : Multiple Regression
### Approach
* Boston dataset is chosen from pandas
* Data is checked for the null values. If there are any null values then they will be replaced by mean. In this data set there are no null values.
* Finding the correlation between the target class MEDV and features. Most correlated features are used and remaining all features are dropped.
* Splitting the data into training and test data using train_test_split
* Creating the regression model and training it by providing the train data
* Predicting the target class. In multiple regression, model evaluation is performed by using Mean square error and r2_score
* Calculating the Mean Square Error and R2 score
* A multiple regression model is evaluated as good if its Mean Square Error is low and R2_score is high. What we observed from this program is before performing EDA Mean Square Error is high and R2 score is low. After performing EDA, Mean Square Error is low and R2_score is high.
### Workflow
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-1/Screenshots/Screenshot%20(191).png)
### Output
![](https://github.com/pradeepika1997/Python-Deep-learning-programming/raw/master/LAB-1/Screenshots/Screenshot%20(192).png)





###  **CS 5542 Fall, Big Data Analytics and Application**

###  **ICP 1**

###  **Name: Divyanshi Kothari**

###  **Student ID: 12574897**

### **Description:**

This is the first ICP for Big Data Analytics and Application. Here we are familiarizing with Google Colab, GitHub and performing 3 Data Analysis tasks.

### **Objective:**

Perform 3 data analysis tasks on the data. Analysis tasks are the task that give you insight about data. It could be visualization tasks, class distribution in the data, or anything that provides more information about the data. You need to use python to interpret data set, paying particular attention to trends and patterns that could be valuable for diagnostic and predictive analytics efforts.

### **Design/ Implementation:**

So here we are performing three data analysis task to understand and determine the type of data and what conclusions we can make from it.

Initially here the data is mounted from Google drive to Colab and then loaded the data on the file. 
Basic analysis such as displaying the first 10 rows, the shape and printing of columns is performed. 

Below are the 3 tasks that are done to determine the dataset:

## **Data Analysis Task 1: Diagnosing the Breast Cancer**

Here there are two types of results that are determined from a Breast Cancer. That is, if the cancer is Malign or Benign. 
Benign is denoted by B here and Malign is denoted by M.
To determine the number of B and M given in the data set, this can be determined by using the .groupby function. This will give the result in int type. 

Below is the screen shot of the code and the data analysis that is made:
Screenshots of Code and Data Analysis:

![](https://github.com/divyanshikgit/Big-Data-Analytics-ICP1/blob/main/Screen%20Shot/1.png)
![](https://github.com/divyanshikgit/Big-Data-Analytics-ICP1/blob/main/Screen%20Shot/2.png)
![](https://github.com/divyanshikgit/Big-Data-Analytics-ICP1/blob/main/Screen%20Shot/3.png)

From this we can determine that the number of Benign case in the dataset are 357 and the number of Malign cases are 212 in the given dataset.

## **Data Analysis Task 2: Visualization**

Here we have used the Visualization technique to show how we can make the dataset a bit more interesting and easier to understand.

To use visualization, I have imported Seaborn and used the countplot function to determine the plot for the diagnosis column present in the dataset. Since the column consists of two types, hence here we can see the Benign and Malign cases in Yellow and Blue respectively.

From this we can determine that B has more cases than M. 

Below is the screen shot of the code and the data analysis that is made:
Screenshots of Code and Data Analysis:
![](https://github.com/divyanshikgit/Big-Data-Analytics-ICP1/blob/main/Screen%20Shot/4.png)
![](https://github.com/divyanshikgit/Big-Data-Analytics-ICP1/blob/main/Screen%20Shot/5.png)


## **Data Analysis Task 3: Using a Scatterplot**

For the third task I have used Scatterplot function to determine the plot between A. texture and smoothness, B. radius_worst and perimeter_worst data columns and see what relationship do they have in them.
To use the scatterplot , I have imported Seaborn and used the relplot function to determine the plot.
The first one is between texture_se and Smoothness_se. From this graph we can determine that both of them are more concentrated in the lower points of the graph. We see that if the smoothness is low then the texture of it is low as well with few exceptions.

The second one is between radius_worst and perimeter_worst. From this graph we can determine that the perimeter of the cancer linearly increases with the radius of the cancer. This shows that they are linearly proportional from the given dataset.

Below is the screen shot of the code and the data analysis that is made:
Screenshots of Code and Data Analysis:
![](https://github.com/divyanshikgit/Big-Data-Analytics-ICP1/blob/main/Screen%20Shot/6.png)
![](https://github.com/divyanshikgit/Big-Data-Analytics-ICP1/blob/main/Screen%20Shot/7.png)
![](https://github.com/divyanshikgit/Big-Data-Analytics-ICP1/blob/main/Screen%20Shot/8.png)


### **Video Link:**

The video link for the ICP 1 is as below:

https://youtu.be/q6Q9fySndU0


### **Conclusion:**

From this ICP, we have determined how to use various Analysis and Visualization techniques. I have learnt how to use Google Colab and GitHub for the ICPs. 
Challenges faced initially were on how to use GitHub but now it has been resolved. 

Thank you



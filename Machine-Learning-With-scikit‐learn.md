# Pre-processing Data

Traditional ML Models

_Regression_: These are the mostly used regression models - Linear, Lasso, Ridge, SVR
_Classification Models_: These are the mostly used models - Naive Bayes, SVMs, Decision Trees

## General Terms
* **Mean**: The average of the continuous values.
* **Mean variance**: This tells how much every value is far away from the Mean (average) value. It's calculated by **subtracting each value with mean.** 
* **Squared Mean variance**: It's just **square of the Mean variance.**
* **Variance**: It measures how the values are spread across. Its value is calculated by dividing the **Mean Squared variance by (n-1)**, where n is number of values. It's also called _Barres Correction_
* **Standard Deviation**: This talks about how much values are jump around. Its **square root of the variance** .

Data is standardized before the model training like example. In this example, values are represented as 0, 1.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/5a1f565b-75c4-474e-a14f-8ff73479d834)

Machine learning algorithm only deals with numbers. So, in case of the numerical data, we can do similar above proposed approach. 

But for the categorical data, One-hot Encoding algorithm is used and is depicted for the Day names representation below,
![image](https://github.com/hareesh996/learning-notes/assets/10321830/b0c5bcb9-0c40-4677-b451-4e211de5ec60)


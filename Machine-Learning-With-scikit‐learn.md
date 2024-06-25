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

## Standardizing Data

1. Machine learning algorithm only deals with numbers. So, in case of the numerical data, we can do similar above proposed approach. 
2. But for the categorical data, One-hot Encoding algorithm is used and is depicted for the Day names representation below,
![image](https://github.com/hareesh996/learning-notes/assets/10321830/b0c5bcb9-0c40-4677-b451-4e211de5ec60)
3. In case of natural text, the encoding of the text is called as **Emebeddings**. There are 3 kinds of embeddings mainly
    - One-hot Encoding - But this will be problematic in case of long sentences or more corpus.
    - Frequence based Encoding - This embedding comes with below two approaches
         * Count: In this embedding, the each words are counted and represented as vector. But if the number of words the length of the vector increases and becomes more complex. In some times Bucket Count concept is being used, where one or words grouped within a bucket. And count is calculated against the bucket.
         * TF-IDF (Total Frequence - Inverse Document Frequency): Mostly used approach for larger/medium range text length. This done using the Tensor tokenization. The wight for a word will be high in case if this word occurs more in a document, but rarely occurs in another document. Only problem is that context is not captured.
     - Prediction based Encoding - This used in larger models like Neural Network Models.

# Regression Model

In this model, the value is predicted out of the continuous values.

* **Minimizing Least Square Error**: Minimizing the Least Square error involves finding minimum sum of the squared length of each point from the Regression Line, which we also can call it as Minimizing the error.
* **Residuals**: Residuals of a regression are the difference between **actual** and **fitted** values of the dependent variable.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/13563b2b-7794-42fc-a729-e3c12a521185)

* Regression Line is that line that represents the minimal variance of the residuals.
* We can call Regression Model overfitting if it has very High variance (model varies much with test data) and Low Bias (fewer assumptions or parameters). If it has Low variance (model is not sensitive to test data) and High Bias (More assumptions or parameters), the regression model will not have any changes.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/6a73a1fa-6619-4a60-bf47-e921ec93704c)

* Overall, we can assume like below. We need to have trade off between the High Variance and High Bias based on the cases.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/ea8b655a-8719-46a7-829f-761010d77f8a)


## R-squared Linear Regression Model

* R-squared is calculated by dividing the variance of the fitted values residuals with variance of the actual values residuals.
* The percentage of total variance explained by the regression. Usually, the higher the R-squared, the better the quality of the regression (upper bound is 100%).
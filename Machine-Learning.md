In machine learning below algorithms are very popular,

1. Supervised Learning
2. Unsupervised Learning
3. Reinforcement learning

# Supervised Learning

In supervised learning, the training set consists of the input and expected output values. Examples where this algorithm is being used,

* Machine Translation
* Spam filtering
* Audio Transcription (Speech Recognition)
* Online Advertising
***

* Self Driving Car
* Visual Inspection

**Regression**: Predict a output(number) from a several infinitely many possible outputs.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/1e9e4a14-5ea8-45f8-89d4-1de71f7d1418)

**Classification**: Predict a category from a small number of possible outputs.
![image](https://github.com/hareesh996/learning-notes/assets/10321830/3a972443-4899-43a5-bfa3-60caa9f16beb)

# Unsupervised learning

Unsupervised learning finds something interesting in the _unlabeled_ data. 
Data only comes from the input as x but does not output the labels y. Algorithm has to find the structure in the data.

1. **Clustering**: Trys to automatically group the data into a clusters. Group similar data together.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/f96e5a54-199d-4d8c-ba15-cf6b96771199)

2. **Anomaly Detection**: Find unusual data points.

3. **Dimensionality reduction**: Compress data using fewer numbers.

# Linear Regression:

Predicting the number using the slope online on the graph an example is as below. This supervised learning, because we are providing the right answers and then predicting the value for a input (x)

`f(x) = wx + b` - Linear regression with one variable - _Univariate_ linear regression.

Find w, b:

`Y^ is close to y(i) for all (x(i), y(i)).`

To find w, b cost function is used. For linear regression Squared error cost function is used,

![image](https://github.com/hareesh996/learning-notes/assets/10321830/826eaf90-f82e-4719-b1ec-1fac8c8fc0ae)

When the const function is nearer value J(w,b), the prediction of the output (y^) is better.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/3d3685e6-ec61-4560-9e39-f062486f1f72)

 If the cost function value is small that means the value of the w, b fits the training set well. So prediction of the output label would effective.

# Gradient Descent

* Gradient Descent function is used to determine the minimal value for the cost function.
* Below Gradient Descent functions are used to determine the values for the _w_, _b_ in a step manner. The values are calculated simultaneously. The _w_ and _b_ values are calculated newly in step by step manner to reach the minimum error cost function value J(w,b). That means the calculation is continued for w, b until the convergence is reached for the J(w,b).

![image](https://github.com/hareesh996/learning-notes/assets/10321830/ca654a55-2f37-4b4d-9b52-6de74b921ce8)

The value for the alpha is used to take a minimal step for both _w_, and _b_.

J(w,b) is near a local minimum value,
 - Derivative values become smaller
 - Update step becomes smaller

![image](https://github.com/hareesh996/learning-notes/assets/10321830/8b746f1f-df3b-424f-8f67-7b100e93c61c)

`Note: Can reach minimum value without decreasing the learning rate alpha`

The overall summary of the functions is depicted below,

![image](https://github.com/hareesh996/learning-notes/assets/10321830/73409242-3b50-4714-be71-cdba8fdd852d)

The gradient descent process of determining the values is called as 'Batch' gradient descent. Because, for each step the whole training set is applied to determine the new next steps.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/108880d0-b4a1-48dd-9bbc-08917a7598b8)

# Linear Regression with Multiple variables

The various notations that will be used in the Multiple variable linear regression is as below,

![image](https://github.com/hareesh996/learning-notes/assets/10321830/91fcc723-9601-4dba-a195-e1c7b24a9a93)

Expressions for singular and multiple variables regression

![image](https://github.com/hareesh996/learning-notes/assets/10321830/dd50e90a-1606-4c15-a554-c93efa465abf)

Vector representation of the multiple variable's regression

![image](https://github.com/hareesh996/learning-notes/assets/10321830/4170e0ef-7143-46b4-bb58-a37f92802071)

Vectorization of the formula: Vectorization makes the expression simple and readable. _NumPy_ uses the hardware API's to efficiently calculate the vectorization.
![image](https://github.com/hareesh996/learning-notes/assets/10321830/930c5432-cd55-45b1-aadf-bb6279479f6a)

`_NumPy_ Vectorization is faster than summation (calculating via for loop sum). `

Notations that are used during the development,

| Notation | Description | Python(if Applicable) |
|----------|-------------|-----------------------|
| a | Scalar, non bold | |
| **a** | Vector, bold | |
| **A** | Matrix bold capital | |

| Regression | Description | Python (if Applicable) |
|------------|-------------|------------------------|
| **X** | training matrix example | `X_training`|
| **y** | training example targets (vector) | `y_train`|
| **X**(i), **y**(i) | i'th training example | `X[i], y[i]` |
| m | number of training examples | `m`|
| n | number of features in each example | `n` |
| **w** | parameter: weight | `w`|
| b | parameter: bias | `b`|
| ** f <sub>w,b</sub> (X <sup>(i)</sup> ** ) | The result of the model evaluation at x <sup>(i)</sup> parameterized by **w**, **b** : **f <sub>w,b</sub> (X <sup>(i)</sup> )** - **w** **.** **X** <sup>(i)</sup> + b |

# Gradient Feature Scaling

## Feature scaling
The scaling is calculated using the max and min values, an example is as below

![image](https://github.com/hareesh996/learning-notes/assets/10321830/7193647c-f04a-406f-b309-00b7d48a18af)

![image](https://github.com/hareesh996/learning-notes/assets/10321830/20523992-cbd5-4986-9ea9-ac7708a8136b)


## Mean normalization
The expression considers subtracting each training sample with its mean value Example is 👍.
![image](https://github.com/hareesh996/learning-notes/assets/10321830/ccad6241-949c-4a97-8c2c-62fc475835cd)

## Z-scalar normalization
In this normalization the standard deviation is being used. The expression is as below
![image](https://github.com/hareesh996/learning-notes/assets/10321830/4442de35-5e73-483c-aa8a-02f1a53f62e2)

## Gradient Descent Convergence
Determining the convergence for the gradient descent, that goal is to reach the minimum value.  The plot demonstrates the Gradient descent value against the number of iterations. As it depicted the gradient value converged at 300 iterations, thereafter the value did not change much.
This will happen only if the Gradient is working correctly.
![image](https://github.com/hareesh996/learning-notes/assets/10321830/8411e43d-be1b-42d7-9e33-38ab4ca15c17)

## Choosing the learning rate
In the below pic as you could see, when there is a problem with gradient descent calculation. That means there is bug in the implementation.
![image](https://github.com/hareesh996/learning-notes/assets/10321830/094811a9-d7f3-4734-aaf6-c9cdbb55676a)

Always start with smaller value for learning rate and then increase it continuously, till the value convergence. Choosing small value as well, will result in more number of iterations. Example on choosing the right learning right is discussed below,
![image](https://github.com/hareesh996/learning-notes/assets/10321830/57b3b8f7-cfc7-4eec-a03b-e19a950bf5de)

## Feature engineering
Feature engineering, a new feature is introduced either by transforming or combining the multiple original features. In the below example, a new feature x <sub>3</sub> is introduced.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/549cde66-8d95-43a4-b6e1-a4d38a068eb0)

## Polynomial regression
In this approach a new feature is introduced by powering up/square rooting the sample data. An example is depicted below.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/5bbcff3b-3764-498d-b6ca-d1267a1839a8)

![image](https://github.com/hareesh996/learning-notes/assets/10321830/9fbbaaae-55e7-4268-8836-d222b90179fa)



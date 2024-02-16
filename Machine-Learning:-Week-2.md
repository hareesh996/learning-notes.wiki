# Classification
In classification, we group the data points into categories. Examples of classification problems are things like: identifying email as Spam or Not Spam or determining if a tumor is malignant or benign. In particular, these are examples of binary classification where there are two possible outcomes. Outcomes can be described in pairs of 'positive'/'negative' such as 'yes'/'no, 'true'/'false' or '1'/'0'.

Plots of classification data sets often use symbols to indicate the outcome of an example. In the plots below, 'X' is used to represent the positive values while 'O' represents negative outcomes.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/5fc07674-c7df-4daa-a629-f7b0452fcd0a)

If we attempt to apply the linear regression on the cases of classification, we will have issues that are depicted below.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/d4c3b774-28a9-4d49-ab82-cdc8e7e7117f)

`The Logistic regression used in the classification, please note that this approach is nothing to do the linear regression. `

The sigmoid(Logistic) function is depicted below along with formula. This function is extended by applying the linear regression, resulting in the Logistic regression.
![image](https://github.com/hareesh996/learning-notes/assets/10321830/a3eda395-e708-4973-a028-27ebce36982c)

![image](https://github.com/hareesh996/learning-notes/assets/10321830/ebf53896-92c0-4f5d-8f5d-8b2f14942a6d)

Interpreting the output of the logistic regression.
![image](https://github.com/hareesh996/learning-notes/assets/10321830/286b3431-a37b-47c3-8338-0aa5cd44d21b)

## How to compute the Sigmoid function?

### Logistic regression model

1. Suppose you'd like to train a logistic regression model on this data which has the form


  𝑓(𝑥)=𝑔(𝑤0𝑥0+𝑤1𝑥1+𝑏) where 𝑔(𝑧)= 1 /1+𝑒<sup>−𝑧</sup> which is the sigmoid function


2. Let's say that you trained the model and get the parameters as 𝑏 =−3, 𝑤0 =1, 𝑤1 =1 That is,


   𝑓(𝑥)=𝑔(𝑥0+𝑥1−3)


3. Let's try to understand what this trained model is predicting by plotting its decision boundary.

#### Refresher on logistic regression and decision boundary

4. Recall that for logistic regression, the model is represented as
  
    𝑓<sub>𝐰,𝑏</sub>(𝐱(𝑖)) =𝑔(𝐰 . 𝐱<sup>(𝑖)</sup> + 𝑏)
  
  1. where 𝑔(𝑧) is known as the sigmoid function and it maps all input values to values between 0 and 1: 

     𝑔(𝑧)= 1/1+𝑒<sup>-z</sup>

  2. and 𝐰⋅𝐱 is the vector dot product:

   𝐰⋅𝐱 = 𝑤0 𝑥0 + 𝑤1 𝑥1

5. We interpret the output of the model (𝑓𝐰, 𝑏(𝑥)) as the probability that 𝑦=1 given 𝐱 and parameterized by 𝐰 and 𝑏. Therefore, to get a final prediction (𝑦 = 0 or 𝑦 = 1) from the logistic regression model, we can use the following heuristic -

if 𝑓<sub>𝐰,𝑏</sub>(𝑥) >= 0.5, predict 𝑦=1
 
if 𝑓<sub>𝐰,𝑏</sub>(𝑥) < 0.5, predict 𝑦=0

## Cost function

`
Loss is a measure of the difference of a single example to its target value while the
Cost is a measure of the losses over the training set.
`

Cost function expression derivation is as follows,

![image](https://github.com/hareesh996/learning-notes/assets/10321830/fed66278-e1ac-4328-b63f-14e89a179312)

The loss function above can be rewritten to be easier to implement.

𝑙𝑜𝑠𝑠(𝑓<sub>w,b</sub>(𝐱<sup>(𝑖)</sup>),𝑦<sup>(𝑖)</sup>)=(−𝑦<sup>(𝑖)</sup>log(𝑓<sub>w,b</sub>(𝐱<sup>(𝑖)</sup>))−(1−𝑦<sup>(𝑖)</sup>)log(1−𝑓<sub>w,b</sub>(𝐱<sup>(𝑖)</sup>))
 
This is a rather formidable-looking equation. It is less daunting when you consider 𝑦(𝑖) can have only two values, 0 and 1. One can then consider the equation in two pieces:

When y<sup>(𝑖)</sup>=0, the left-hand term is eliminated:

𝑙𝑜𝑠𝑠(𝑓<sub>𝐰,𝑏</sub>(𝐱<sup>(𝑖)</sup>),0) = (−(0)log(𝑓<sub>𝐰,𝑏</sub>(𝐱<sup>(𝑖)</sup>)) − (1−0)log(1−𝑓<sub>𝐰,𝑏</sub>(𝐱<sup>(𝑖)</sup>)) = −log(1−𝑓<sub>𝐰,𝑏</sub>(𝐱<sup>(𝑖)</sup>))

And when 𝑦<sup>(𝑖)</sup>=1, the right-hand term is eliminated:

𝑙𝑜𝑠𝑠(𝑓<sub>𝐰,𝑏</sub>(𝐱<sup>(𝑖)</sup>),1) = (−(1)log(𝑓<sub>𝐰,𝑏</sub>(𝐱<sup>(𝑖)</sup>)) − (1−1)log(1−𝑓<sub>𝐰,𝑏</sub>(𝐱<sup>(𝑖)</sup>)) = −log(𝑓<sub>𝐰,𝑏</sub>(𝐱<sup>(𝑖)</sup>))

OK, with this new logistic loss function, a cost function can be produced that incorporates the loss from all the examples.

## Gradient Descent

We had seen a similar expression for the Linear regression as well, the only difference is that the expression for calculating the output label is different, as depicted below.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/3157fb33-87a5-48ea-bad8-f0fcd04ad4df)

# The problem of Overfitting

The function may 
1. Overfit the model (High variance)
2. Underfit the model (High bias)

In both cases, the prediction of the output will not be effective or error-prone. To fit the function into a generalized model, a regularization is applied to the cost function. Choosing the regularized parameter \lambda will benefit to fit the model in a generalized way. Choosing the high value will result in a flat line(in the case of linear regression). Choosing the low value will result in no-effect on the model.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/751ce531-ce5c-42a4-96bd-4428cf8910c5)

We also have tor choose the right input _features_ as well. The choosing of the features also effects the resultant.

__ For linear regression __:

![image](https://github.com/hareesh996/learning-notes/assets/10321830/77a42c74-9b6d-4b28-b686-fd0605a7f035)

__ For Logistic regression __:
![image](https://github.com/hareesh996/learning-notes/assets/10321830/a32edbe6-0625-426e-bbaf-492bfbfc1eba)

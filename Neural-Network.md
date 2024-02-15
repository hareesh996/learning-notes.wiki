# Neural Network Intuition

Neural network name is actually named considering the brain neural network. Our brain has network of Neural, where each Neural are processing the data and feeding to other Neural. The latest Machine learning Neural Network concept also based on this approach. Artificial neural networks use a very simplified mathematical model of what a biological neuron does.

In the pic below, as you could see it is talking about a prediction of selling a T-shirt. There are two Neural here, first one takes set of feature inputs $(\overrightarrow{x} )$ that are fed, to derive another set of outputs $(\overrightarrow{a})$ , and these outputs are fed to the Final single Neural, that predicts the selling of T-shirt. And also note that each Neural will have access to all the input variables, so for this reason the values are represented with _vectors_.

First layer is hidden layer. This is simple example in the real application we will come across multiple hidden layers. 

![image](https://github.com/hareesh996/learning-notes/assets/10321830/f23ec02e-77b2-4053-85c7-1738b1b09c11)

An Example of the image recognition with Neural network is as below,
![image](https://github.com/hareesh996/learning-notes/assets/10321830/24c13d9e-5c81-4689-9fd6-cb3d9b63eaf3)

## Neural Network model

Each layer value output and parameter labels are represented as superscript of square brackets. In the below example, the layer-1 parameters and output labels are represented with superscript of [1]. Same is applied to the layer-2 as well with superscript of [2].

![image](https://github.com/hareesh996/learning-notes/assets/10321830/40274e7b-51c2-4676-a720-860636c897db)

The generalized notation in case of the classification algorithm (logistic regression) is as below,
![image](https://github.com/hareesh996/learning-notes/assets/10321830/6205298e-c9aa-4267-9738-36805b325f01)

# Tensor Flow

In below example, we are building Neural network that predicts whether coffee beans are roasted properly to have good coffee.
The input a<sup>[0]</sup> (x<sup>[0]</sup>) has temperature and amount of time roasted. The final layer output outputs the Probability that coffee bean is roasted properly or not.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/ed443675-57dd-4e39-b0c7-9ee10a4e579c)

The implementation with two layers implementation using the TensorFlow library is depicted below.

1. Use the Dense layer and create each layer by providing the number of units and activation name.
2. Create the model with Keras Sequential, that helps to create an interface among these created layers.
3. Then apply the compile, that tells which type of cost function to be used for the model.
4. Finally provide the training samples and call the _fit_ function.
5. The resultant is ready now, to predict the new output labels for the give input.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/2771a7fd-66c0-4e93-966a-aa039f7b1f3e)

### Matrix multiplication

The below example explains, how we can multiply matrix's (Vector[Single column matrix] multiplication).

![image](https://github.com/hareesh996/learning-notes/assets/10321830/eb72bcd8-4c6e-46a5-b877-6260d2a3fdf9)

The detailed steps on the Tensor implementation is as below, 
![image](https://github.com/hareesh996/learning-notes/assets/10321830/d6683f44-dc54-4124-90a9-2637af8e0706)

Choosing the cost function based on the user cases, 
![image](https://github.com/hareesh996/learning-notes/assets/10321830/197b9dc1-d63a-48ea-ad28-6c262b9e3a67)

The final step gradient descent to derive the W<sub>i</sub>, b parameters
![image](https://github.com/hareesh996/learning-notes/assets/10321830/2147d16e-ee95-4f70-a4d5-15c0b0be29e8)
 
## Activation functions

Below are the most commonly used activation functions,

1. Linear Regression Activation function
2. Sigmoid (Binary classification) Activation function
3. Rectified Linear Unit (ReLu) Activation function.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/8f7e8625-15b8-4e51-b697-f756d2d92d6b)

### Choosing the Activation Summary:

![image](https://github.com/hareesh996/learning-notes/assets/10321830/f48c74b0-4f17-401e-814d-b91fe368f44d)

when we use hidden the linear regression model, then in general whole neural network can be put it as single neural itself. So its always better to with ReLU in general, majority of the ML developers use ReLu.
![image](https://github.com/hareesh996/learning-notes/assets/10321830/ecc22b66-0073-46fb-8147-6d4a86a9ea56)

# Multiple Classifications

we had seen many examples on the 2 possible outputs values. In the example below for 2 possible outputs says that probability of y being _1_ is 0.71, so its left with 0.29 probability for the _0_ . Similarly, when there are multiple outcomes the probability is divided among the output probabilities. In case of multiple output labels, Softmax regression is used. Sample examples includes the probability of the output label amount _1,2,3,4_

The generalization is also put in the group, as well. As you see in the note, the total some finally becomes __1__ .

![image](https://github.com/hareesh996/learning-notes/assets/10321830/f4e5136b-4997-4059-9a59-433c15e96717)

![image](https://github.com/hareesh996/learning-notes/assets/10321830/a9f71cb0-da78-4e68-ac58-96e00c88996a)

Similarly cost function computation is as below.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/c02982bc-638b-4181-a054-b42b69079153)

![image](https://github.com/hareesh996/learning-notes/assets/10321830/1b141e7f-86bb-4dc0-88fd-632212ba2f27)

The highlighted pink color talks about the output expression of the Softmax regression. In the final, notice the logistic regression compared with Softmax. It includes all the output labels expression.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/c791b277-77a8-4e67-b5a1-73f0d869a1eb)


### SparseCategorialCrossEntropy or CategoricalCrossEntropy

TensorFlow has 2 potential formats for target values and the selection of the loss defines which is expected.
* SparseCategorialCrossEntropy: We can use this cost function, when we are expecting multiple different output labels. Example if we are expecting 10 output numerical values then it should be 0 to 9.
* CategoricalCrossEntropy: Expects the target value of an example to be on-hot encoded where the value at the target index is 1 while the other N-1 entries are zero. An example with 1- potential target values, where the target is 2 would be [0,0,1,0,0,0,0,0,0]/

## Numerical Roundoff Errors

When computing the numeric values, there could be loss of decimal values. 

Example: even though both represents same expression, but the computed values are different due to the processor computation.

$2/10000$ = 0.00002

$(1+1/10000) - (1 - 1/10000)$ = 0.000199999978

In order to avoid these kind of Round of errors, we can simplify it to be more accurate in the TensorFlow. The example implementation for the _Logistic regression_ is as follows. The same applied for the _softmax- as well. Make note that the cost function used for Softmax compared to the Logistic regression. But this is more needed for the _Softmax_, as we have the multiple output labels. As there lot of numerical sum division is involved for each computation.: 

![image](https://github.com/hareesh996/learning-notes/assets/10321830/b7c961b8-0849-48a9-961d-204c09224cda)

Note that the final activation function is replaced with _linear_.
![image](https://github.com/hareesh996/learning-notes/assets/10321830/b13bf682-970d-4c7d-9392-3f703763ee7a)

MINST for both _Logistic_ and _Softmax_ are below. Notice the final output, its not predicting a single value but multiple values.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/177d5dca-b398-46fb-aeb3-6e9df12209e0)

![image](https://github.com/hareesh996/learning-notes/assets/10321830/1697bdd0-702a-4170-89ff-5a87014a5169)

An example of multi label classification outputs, where you want to predict whether a image has _Pedestrians_, -Car_ and a _Bus_. One way of development is to have three different machine algorithms, its not efficient way. Other way is using multi-class classification approach as discussed previously. Example is as below.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/76c7d675-934d-40ec-958a-00fe91590c86)

# Adam (Adoptive Moment Estimation)

Adam Algorithm Intuition
An algorithm that helps to monitor the _w_ and _b_ value oscillation, and keep these value going in right direction. An example below, If _w_ and _b_ are moving in same direction without any much oscillation, then increase the _\alpha value.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/81b071f4-cbbc-45a5-bc08-ae2edf595246)

A code example is as below,

![image](https://github.com/hareesh996/learning-notes/assets/10321830/73ca381d-c6fd-487b-a28c-154f0795132f)

# Convolutional Layer

So far we were discussing where each neuran process or knows all the features. But in Convolution network, all the features are not fed to the Neuran instead a group of features are fed. In Below example, x<sub>1</sub> to x<sub>20</sub> are passed to first Neuran and is next set is passed is passed to next one, and so on.

and in the second layer as we all the data is grouped and processed independently by each Neurans. Final output is processed by Sigmoid function, to predict the Heart disease.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/9f5269ea-e9a1-4e2d-a505-78ad9b3ccdea)

# Derivatives

The derivative of a function defines how an output of the function changes where there is small change in input variable.

Let's use the cost function $J(w)$ as an example. The cost $J$ is the output and $w$ is the input variable.  
Let's give a 'small change' a name *epsilon* or $\epsilon$. We use these Greek letters because it is traditional in mathematics to use *epsilon*($\epsilon$) or *delta* ($\Delta$) to represent a small value. You can think of it as representing 0.001 or some other small value.  

$$
\begin{equation}
\text{if } w \uparrow \epsilon \text{ causes }J(w) \uparrow \text{by }k \times \epsilon \text{ then}  \\
\frac{\partial J(w)}{\partial w} = k \tag{1}
\end{equation}
$$

This just says if you change the input to the function $J(w)$ by a little bit and the output changes by $k$ times that little bit, then the derivative of $J(w)$ is equal to $k$.

# Back propagation using a computation graph

Working through this lab will give you insight into a key algorithm used by most machine learning frameworks. Gradient descent requires the derivative of the cost with respect to each parameter in the network. Neural networks can have millions or even billions of parameters. The back propagation algorithm is used to compute those derivatives. Computation graphs are used to simplify the operation. 

` A computation graph simplifies the computation of complex derivatives by breaking them into smaller steps. Let's see how this works. `



## What is Logistic Regression?

Logistic regression is a classification algorithm. The goal is to find the optimum parameters of the classification model. Classification takes Binary values between 0 and 1 (Multiple classification is also possible). The prediction values obtained from the model are considered as probabilities and the class prediction is made. Unlike linear regression, the relationship between variables in Logistic regression may not be linear. In linear relations, an activation function called the Sigmoid function is used to disrupt this linearity.

The Maximum Likelihood approach, which is used to obtain the parameters that make the probability of an event the greatest, is a method used for error estimation in logistic regression.

The logistic regression model can be used ready-made from the Sklearn library, or a model can be created by writing all functions explicitly.
The functions of the model are as follows and in order:
1. Defining the sigmoid function
2. Defining the initial values of the model parameters
3. Forward and backward propagation
4. Optimize
5. Prediction
6. Model

### 1. Defining the sigmoid function
The sigmoid function is taken from the model for a binary classification.
calculates the probability of which class the data belongs to by normalizing the predicted values. The x value in the function is the predictive value taken from the model.

As can be seen from the formula, the function has negative values cannot produce. Probability theory states that the sum of the probabilities of all events for an event should be 1 we know. The probability of an event not happening is 0.
The sigmoid function takes values between 0 and 1 Binary
allows for a classification.

![image](https://user-images.githubusercontent.com/93939758/235497996-c0b4337b-e1aa-4af4-a848-f427173507df.png)


### 2. Defining the initial values of the model parameters

In the logistic regression, the model parameters w (Weight, weight
matrices) and b (bias) were defined. As the initial condition
both are selected as 0. For this we created a function called initialize_with_zeros.

In image processing, we identify important and minor areas in the image using weight matrices. For example, by increasing the value of the pixels formed by a lung image, it allows the model to learn these parts well, while bone and so on. a hosting factor. Weight matrices are very important in terms of goal-oriented learning and good training of the model. Bias is used to avoid systematic errors made by the model.


### 3. Forward and backward propagation
After defining the parameters of the model, w and b, we calculate the values of these parameters by forward and backward propagation.
Dot multiplication is done because it's done with vectors.

To know the closeness of the predicted y's to the true value Y's, we need to know w and b, for this we train the model. The cost function shows the difference between the estimated value and the actual value.
To find the model parameters, the cost function is first calculated. The goal is to minimize the cost. What we've done so far is to calculate what's called "forward propagation", which describes the error between our guess and the ground truth.
At this point, we want to minimize this error, so we propagate back what we learned to set the parameters.

### 4. Optimize
This function optimizes w and b by running a gradient descent algorithm. We calculated the cost and gradient in the Propagate section, and in this section, we updated the w and b parameters to their optimum values using gradient descent.

### 5. Prediction
At this stage, after optimizing the model parameters (w and b), an estimation process is performed.
After finding the optimum values of the model parameters w and b of the logistic regression, we made the model prediction using these values. The x we get is the output of the model, the label it predicted. Class estimation is made by treating this estimation as a probability and applying the sigmoid function. In the last stage, it assigns a class by passing the prediction probability over the 0.5 threshold value in the For loop.

### 6. Model
We called all the functions we wrote to use within the model function and calculated their accuracy values.
When calculating accuracy, the absolute value of the difference between the predicted labels and the actual labels is averaged and the percentage of this value is calculated.
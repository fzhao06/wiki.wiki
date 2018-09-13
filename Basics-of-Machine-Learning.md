#### Overview
Machine learning is basically creating a function to match training data and hoping that the function generalizes to future data after it is trained. Essentially it's a complicated function that can change parameters called weights and biases to optimize it.
##### Weights and Biases
The input data is often treated as m samples of data with n features (a feature is one class of input data). We also have a column vector of a bias and then weights. We create a m x (n + 1) matrix (1 for the bias since it is not weighted) and multiply by the bias/weights vector. This will produce actual output we can compare with real output.
##### Adjusting Parameters
Obviously the parameters are likely to be 'bad' the first time you put inputs into the model and produce erroneous outputs. There is are two ways to adjust them:
###### Normal Function
`θ = (Xt * X)^(-1) * Xt * y` \

X is the m x (n + 1) matrix of inputs and y is the outputs. This will find the parameters for least cost, but the calculation of the inverse can be intensive for large data sets (like n > 10000). Advantages are no learning rate alpha or iterations are necessary
###### Gradient Descent
`θ = θ - alpha / m * sum((real - expected output) * input that is weighted by θ)` \
General equation: `Parameters = Parameters - alpha / num_input_ex * sum(dcost_function)`\
The idea of gradient descent is to create a cost function and find the (change in cost)/(change in parameter). This is done by calculating dcost/dreal_output and multiplying by the dreal_output/dparameter to get dcost/dparameter. If cost increases when parameter is increased, we want to decrease the parameter (and vice versa), so we subtract the derivative. We also scale the derivative with alpha so that we don't overshoot the minimum we want to reach. As the derivative approaches zero we adjust the parameters less and less until they are basically the same because the derivative is 0 (so we're at the minimum) \

Alpha is the **learning rate** that we must find out through experimenting. Too big will not telescope at the minimum, too small it'll be too slow. Generally if the cost goes up at all we want to decrease learning rate. Good values are 0.001, 0.01, 0.0001, etc.

NOTE: In order to improve gradient descent we might need **feature scaling**. If some inputs are too large, gradient descent will oscillate and slow down. Also, we don't want larger features to be more heavily weighted by default. A good range is around -1 to 1 or (0 to 1). We can also use mean normalization and divide by the range or standard deviation.
##### Linear Regression
This can produce a continuous range of outputs. Linear regression is represented as `h(x) = θ + θx`. Cost function is like `1/2 * (real - expected)^2`
##### Logistic Regression
This is for discrete values of outputs (classification). Logistic regression is represented as `h(x) = sigmoid(θ + θx)`. More complicated models can be represented by higher order polynomials. Cost function can't be the same as linear, since the sigmoid causes the it to have many minimums (can't tune parameters). Cost function is `-ylog(h(x)) - (1 - y)log(1 - h(x))`.

Logistic boundary works by deciding a threshold to classify an input as 'is something' or 'is not something'. Because the output is between 0 and 1 due to the sigmoid function, we'll use something like 0.5 typically. Therefore, if the net value equals 0 we are at the boundary between deciding the category for the input. Since net value is a function of inputs with decided parameters, we plot the function on a graph with axes of variable inputs. The function splits the graph into 2 parts, and each part represents a category. To extend this, if we have multiply categories we can find this function for each category vs. not that category and combine those functions together.
##### Overfitting
Overfitting occurs if we train using the same data too much or we have too many parameters/inputs, so the model doesn't generalize well to future data. We can reduce this by regularizing data. This involves reducing the number of parameters or scaling down the size of parameters. We can scale down the size by adding `λ * sum(θ^2)` to the cost function, which penalizes large values for parameters. By scaling down parameters, it somehow simplifies the model so that instead of specifically fitting certain data it seems simpler and more generalized. The dcost will include `λ/m * θ` for logistic and linear regression.
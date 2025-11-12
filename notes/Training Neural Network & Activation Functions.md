![[Pasted image 20251013212714.png]]
Nothing new here relative to what you saw last week. 

Second step is you're to ask TensorFlow to compile the model. The key step in asking TensorFlow to compile the model is to specify what is the loss function you want to use. In this case we'll use something that goes by the binary crossentropy loss function 

Then having specified the loss function, the third step is to call the fit function, which tells TensorFlow to fit the model that you specified in step 1 using the loss of the cost function that you specified in step 2 to the dataset X, Y.

Back in the first course when we talked about gradient descent, we had to decide how many steps to run gradient descent or how long to run gradient descent, so ==epochs is a technical term for how many steps of a learning algorithm like gradient descent you may want to run==. That's it. 

Step 1 is to specify the model, which tells TensorFlow how to compute for the inference.Step 2 compiles the model using a specific loss function, and step 3 is to train the model.

## Training Details
![[Pasted image 20251013213214.png]]
##### 1. Create the model
![[Pasted image 20251013213241.png]]
##### 2. Loss and Cost functions
![[Pasted image 20251013213543.png]]
##### 3. Gradient Descent
![[Pasted image 20251013213625.png]]
If you're using gradient descent to train the parameters of a neural network, then you are repeatedly, for every layer l and for every unit j, update wlj according to wlj minus the learning rate alpha times the partial derivative with respect to that parameter of the cost function j of wb and similarly for the parameters b as well. After doing, say, 100 iterations of gradient descent, hopefully, you get to a good value of the parameters. 

In order to use gradient descent, the key thing you need to compute is these partial derivative terms. What TensorFlow does, and, in fact, what is standard in neural network training, is to use an algorithm called backpropagation in order to compute these partial derivative terms. 

TensorFlow can do all of these things for you. It implements backpropagation all within this function called fit. 
All you have to do is call model.fit, x, y as your training set, and tell it to do so for 100 iterations or 100 epochs

## Activation functions

#### 1. ReLU
**ReLU** stands for **Rectified Linear Unit** — it’s one of the most common activation functions used in neural networks.

It just **keeps all positive values as they are**, and **turns all negative values into 0**.

It just **keeps all positive values as they are**, and **turns all negative values into 0**.

Mathematically:

f(x)=max(0,x)

That means:
- If x>0, output = x
- If x≤0x, output = 0

#### 2. Linear activation function
g(z)=z
![[Pasted image 20251013220810.png]]

## Choosing Activation functions
![[Pasted image 20251013221051.png]]

![[Pasted image 20251013221132.png]]
Even though we had initially described neural networks using the sigmoid activation function, and in fact, the field has evolved to use ReLU much more often and sigmoids hardly ever. the one exception that you do use a sigmoid activation function in the output layer if you have a binary classification problem. 

So why is that? Well, there are a few reasons.
- First, if you compare the ReLU and the sigmoid activation functions, the ReLU is a bit faster to compute because it just requires computing max of 0, z, whereas the sigmoid requires taking an exponentiation and then a inverse and so on, and so it's a little bit less efficient.
- the second reason which turns out to be even more important is that the ReLU function goes ==flat only in one part of the graph;== ==here on the left is completely flat,== ==whereas the sigmoid activation function,== ==it goes flat in two places.== ==It goes flat to the left of the graph and== it goes flat to the right of the graph. If you're using gradient descent to train a neural network, then when you have a function that is fat in a lot of places, gradient descents would be really slow.

 I know that gradient descent optimizes the cost function J of W, B rather than optimizes the activation function, but the activation function is a piece of what goes into computing, and that results in more places in the cost function J of W, B that are flats as well and with a small gradient and it slows down learning. I know that that was just an intuitive explanation, but researchers have found that using the ReLU activation function can cause your neural network to learn a bit faster
 ![[Pasted image 20251013221452.png]]

## Why do we need activation function
![[Pasted image 20251013221659.png]]
Recall this demand prediction example.
What would happen if we were to use a linear activation function for all of the nodes in this neural network? It turns out that this big neural network will become no different than just linear regression. 
So this would defeat the entire purpose of using a neural network because it would then just not be able to fit anything more complex than the linear regression model.
![[Pasted image 20251013221905.png]]
![[Pasted image 20251013222441.png]]

## Multiclass and Softmax
**Multiclass classification** means you’re trying to make the computer **choose one label out of many possible labels**.

It’s like asking:
> “Which category does this belong to?”
Let’s say you have a system that looks at pictures and decides what’s in them.  

You have **3 possible categories**:
- 🐶 Dog
- 🐱 Cat
- 🐦 Bird
If you show it a picture, it should pick **one of these** — that’s **multiclass classification**.
![[Pasted image 20251014132202.png]]
![[Pasted image 20251014132418.png]]
## Neural network with softmax output
![[Pasted image 20251014132812.png]]


**Multilabel classification** means the model can choose **more than one label** at the same time.  
So instead of picking _only one category_, it can say:
> “This belongs to **several categories** together.”

Let’s say you have a system that tags photos.
- 🐶 Dog
- 🐱 Cat
- 👩 Person
- 🌳 Tree
Now if you upload a photo showing **a person walking a dog under a tree**,  
the model might output:
```
Dog ✅ 
Cat ❌ 
Person ✅ 
Tree ✅
```
That’s **multilabel classification** — multiple labels can be “true” at once.
## SparseCategorialCrossentropy or CategoricalCrossEntropy

Tensorflow has two potential formats for target values and the selection of the loss defines which is expected.
- SparseCategorialCrossentropy: expects the target to be an integer corresponding to the index. For example, if there are 10 potential target values, y would be between 0 and 9. 
- CategoricalCrossEntropy: Expects the target value of an example to be one-hot encoded where the value at the target index is 1 while the other N-1 entries are zero. An example with 10 potential target values, where the target is 2 would be [0,0,1,0,0,0,0,0,0,0].
![[Pasted image 20251014140048.png]]
## Advanced Optimisation - Adams optimisation
![[Pasted image 20251016104423.png]]
## Additional Layer types

#### 1. Convolutional layer
![[Pasted image 20251016110833.png]]
#### Convolutional Neural Network Exanple
![[Pasted image 20251016111044.png]]

![[Pasted image 20251016113153.png]]
Logistic regression is a **machine learning algorithm used to predict a yes/no (binary) outcome**.
In simple terms:  
👉 It helps answer questions like **"Will it happen or not?"**, **"Is this spam or not spam?"**, **"Will the student pass or fail?"**
Here’s how it works:
- It looks at the **input features** (like hours studied, age, income, etc.).
- It then calculates the **probability** of an event happening (for example, passing an exam).
- The output is always between **0 and 1**, thanks to something called the **sigmoid function**.
    - Closer to **1 → yes (positive class)**
    - Closer to **0 → no (negative class)**
So, even though it’s called “regression,” it’s actually used for **classification** — deciding between two possible outcomes.
![[Pasted image 20251011203333.png]]
==Just let me cover up the left half of this diagram,== ==and see what we're left with.== ==What you see here is that there is== ==a logistic regression algorithm or== ==logistic regression unit that is taking as input,== affordability, awareness, and perceived quality of a t-shirt, and using these three features to estimate the probability of the t-shirt being a top seller. This is just logistic regression. But the cool thing about this is rather than using the original features, price, shipping cost, marketing, and so on, is using maybe better set of features, affordability, awareness, and perceived quality, that are hopefully more predictive of whether or not this t-shirt will be a top seller

#### Neural network Layer
![[Pasted image 20251013143946.png]]
EACH NEURON HAS IT'S OWN SET OF WEIGHTS AND BIASES
![[Pasted image 20251013144018.png]]
### 🧠 In short:

> **Yes — every neuron in a layer receives all outputs from the previous layer.**
> 
> Each neuron learns a _different combination_ or _pattern_ from the same input data because its weights and bias are unique.

That’s how the network gradually learns **different features or patterns** at different layers.

---
 ![[Pasted image 20251013144748.png]]
 So whereas in course one when we're working with linear regression and logistic regression, we use these 1D vectors to represent the input features x. With TensorFlow the convention is to use matrices to represent the data. And why is there this switching conventions? 

Well it turns out that TensorFlow was designed to handle very large datasets andby representing the data in matrices instead of 1D arrays, it lets TensorFlow be a bit more computationally efficient internally.
![[Pasted image 20251013144906.png]]
So remember I said at the start of this video that there's the TensorFlow way of representing the matrix and the NumPy way of representing matrix. ==This is an artifact of the history of how NumPy and== ==TensorFlow were created and unfortunately there are two ways of== ==representing a matrix that have been baked into these systems.== And in fact if you want to take a1 which is a tensor and want to convert it back to NumPy array, you can do so with this function a1.numpy. And it will take the same data and return it in the form of a NumPy array rather than in the form of a TensorFlow array or TensorFlow matrix. 
![[Pasted image 20251013145048.png]]
Now let's take a look at what the activations output the second layer would look like. Here's the code that we had from before, layer 2 is a dense layer with one unit and sigmoid activation and a2 is computed by taking layer 2 and applying it to a1 so what is a2? A2, maybe a number like 0.8 and technically this is a 1 x 1 matrix is a 2D array with one row and one column and so it's equal to this number 0.8

### Building a neural network
![[Pasted image 20251013145221.png]]
 Let me show you a different way of building a neural network in TensorFlow, which is that same as before you're going to create layer one and create layer two. 
 
 But now instead of you manually taking the data and passing it to layer one and then taking the activations from layer one and pass it to layer two. We can instead tell tensor flow that we would like it to take layer one and layer two and string them together to form a neural network. 
 
 That's what the sequential function in TensorFlow does which is it says, Dear TensorFlow, please create a neural network for me by sequentially string together these two layers that I just created. 
 ![[Pasted image 20251013145454.png]]
 If you want to train this neural network, all you need to do is call to functions you need to call model dot compile with some parameters.
![[Pasted image 20251013145634.png]]
#### Keras Normalisation Layer
The **`Normalization`** layer in Keras (from `tf.keras.layers.Normalization`) is used to **standardize** your input data — that is, to make it have a **mean of 0** and a **standard deviation of 1**.

In formula form:
![[Pasted image 20251013151047.png]]
where
- μ = mean of your data
- σ = standard deviation of your data

 ⚙️ Why We Use It
When features have very different scales (like one feature ranging from 1–1000 and another from 0–1), neural networks can **struggle to learn efficiently**.  
Normalization:

- Makes training faster 🏃‍♀️
- Helps gradients flow better
- Improves model stability and convergence
### 🧩 How It Works in Keras
```python
from tensorflow.keras.layers import Normalization
import numpy as np

# Suppose you have input data
data = np.array([[1, 2, 3],
                 [4, 5, 6],
                 [7, 8, 9]], dtype='float32')

# Create the layer
norm_layer = Normalization()

# "Adapt" it to the data — calculates mean & variance
norm_layer.adapt(data)

# Now normalize some input
normalized_data = norm_layer(data)
print(normalized_data)

```
https://chatgpt.com/share/68eccb16-bf94-8011-8ad5-6450ca33c27e
## 🧠 3. Intuitive Meaning

- **Each column of W** corresponds to **one neuron** in the layer.
    
    - For `W₁ (2×3)`, each of the 3 columns tells how that neuron weights the 2 inputs.
        
- **Each row of W** corresponds to how **one input feature** contributes to all neurons.
    
- **Bias (b)** allows each neuron to **shift its activation threshold** — even if all inputs are zero.
    

So:

- The **shape (inputs × neurons)** tells us _how many connections exist_.
    
- The **values inside** determine _how strongly each input influences each neuron_.
![[Pasted image 20251013153351.png]]
![[Pasted image 20251013154321.png]]
![[Pasted image 20251013154841.png]]
![[Pasted image 20251013154622.png]]

## Vectorization for greater efficiency
![[Pasted image 20251013205140.png]]
![[Pasted image 20251013205429.png]]
To recap, z equals the dot product between a and w is the same as z equals a transpose, that is a laid on the side, multiplied by w and this will be useful for understanding matrix multiplication.
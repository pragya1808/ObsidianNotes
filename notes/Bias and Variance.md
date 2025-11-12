![[Pasted image 20251018165739.png]]
![[Pasted image 20251018170942.png]]
 In particular, on the next slide I'd like to show you how J_train and J_cv variance as a function of the degree of the polynomial you're fitting. Let me draw a figure where the horizontal axis, this d here, will be the degree of polynomial that we're fitting to the data. Over on the left we'll correspond to a small value of d, like d equals 1, which corresponds to fitting straight line. Over to the right we'll correspond to, say, d equals 4 or even higher values of d. We're fitting this high order polynomial. So if you were to plot J train or W, B as a function of the degree of polynomial, what you find is that as you fit a higher and higher degree polynomial, here I'm assuming we're not using regularization, but as you fit a higher and higher order polynomial, the training error will tend to go down because when you have a very simple linear function, ==it doesn't fit the training data that well,== ==when you fit a quadratic function or== ==third order polynomial or fourth-order polynomial,== ==it fits the training data better and better.==

![[Pasted image 20251018172026.png]]
Let's now take a different view on bias and variance. In particular, on the next slide I'd like to show you how J_train and J_cv variance as a function of the degree of the polynomial you're fitting. Let me draw a figure where the horizontal axis, this d here, will be the degree of polynomial that we're fitting to the data. Over on the left we'll correspond to a small value of d, like d equals 1, which corresponds to fitting straight line. Over to the right we'll correspond to, say, d equals 4 or even higher values of d. We're fitting this high order polynomial. So if you were to plot J train or W, B as a function of the degree of polynomial, what you find is that as you fit a higher and higher degree polynomial, here I'm assuming we're not using regularization, but as you fit a higher and higher order polynomial, the training error will tend to go down because when you have a very simple linear function, ==it doesn't fit the training data that well,== ==when you fit a quadratic function or== ==third order polynomial or fourth-order polynomial,== ==it fits the training data better and better.====As the degree of polynomial increases,J train will typically go down

![[Pasted image 20251018172155.png]]
![[Pasted image 20251018174926.png]]

## Regularization and bias/variance
![[Pasted image 20251018201834.png]]
![[Pasted image 20251018231604.png]]
In fact, if you were to look at how J train varies as a function of Lambda, you find that J train will go up like this because in the optimization cost function, the larger Lambda is, the more the algorithm is trying to keep W squared small.

That is, the more weight is given to this regularization term, and thus the less attention is paid to actually do well on the training set. 

This term on the left is J train, so the most trying to keep the parameters small, the less good a job it does on minimizing the training error. That's why as Lambda increases, the training error J train will tend to increase like so. Now, how about the cross-validation error? Turns out the cross-validation error will look like this. ==Because we've seen that if== ==Lambda is too small or too large,== ==then it doesn't do well on the cross-validation set.==

![[Pasted image 20251018231701.png]]
If you compare this diagram to the one that we had in the previous video, where the horizontal axis was the degree of polynomial, these two diagrams look a little bit not mathematically and not in any formal way, but they look a little bit like mirror images of each other, and that's because when you're fitting a degree of polynomial, the left part of this curve corresponded to underfitting and high bias, the right part corresponded to overfitting and high variance. Whereas in this one, high-variance was on the left and high bias was on the right.

## Establishing a baseline level of performance
![[Pasted image 20251018232310.png]]
It turns out when judging if the training error is high is often useful to establish a baseline level of performance, and by baseline level of performance I mean what is the level of error you can reasonably hope your learning algorithm to eventually get to. 
==One common way to establish== ==a baseline level of performance is to measure how well== ==humans can do on this task because== ==humans are really good at understanding speech data,== ==or processing images or understanding texts.==


Human level performance is often a good benchmark when you are using unstructured data, such as: audio, images, or texts. Another way to estimate a baseline level of performance is if there's some competing algorithm, maybe a previous implementation that someone else has implemented or even a competitor's algorithm to establish a baseline level of performance if you can measure that, or sometimes you might guess based on prior experience. If you have access to this baseline level of performance that is, what is the level of error you can reasonably hope to get to or what is the desired level of performance that you want your algorithm to get to?


Then when judging if an algorithm has high bias or variance, you would look at the baseline level of performance, and the training error, and the cross-validation error. The two key quantities to measure are then: what is the difference between training error and the baseline level that you hope to get to.

This is 0.2, and if this is large then you would say you have a high bias problem. You will then also look at this gap between your training error and your cross-validation error, and if this is high then you will conclude you have a high variance problem.
![[Pasted image 20251018232904.png]]
## Learning Curves
![[Pasted image 20251018233459.png]]
To recap, when you have a very small number of training examples like one or two or even three, is relatively easy to get zero or very small training error, but when you have a larger training set is harder for quadratic function to fit all the training examples perfectly. 

==Which is why as the training set gets bigger,== ==the training error increases because it's== ==harder to fit all of the training examples perfectly.==

Notice one other thing about these curves, which is the cross-validation error, will be typically higher than the training error because you fit the parameters to the training set. You expect to do at least a little bit better or when m is small, maybe even a lot better on the training set than on the trans validation set.

Let's now take a look at what the learning curves will look like for an algorithm with high bias versus one with high variance

#### High Bias
![[Pasted image 20251018234813.png]]
We call it plateau, meaning flatten out after a while. That's because as you get more and more training examples when you're fitting the simple linear function, your model doesn't actually change that much more. 
It's fitting a straight line and even as you get more and more and more examples, there's just not that much more to change, which is why the average training error flattens out after a while. 
Similarly, your cross-validation error will come down and also fattened out after a while, which is why J_cv again is higher than J_train, but J_cv will tend to look like that. It's because beyond a certain point, even as you get more and more and more examples, not much is going to change about the straight line you're fitting.
It's just too simple a model to be fitting into this much data. Which is why both of these curves, J_cv, and J_train tend to flatten after a while.

#### High Variance
![[Pasted image 20251018234949.png]]
Let's now look at what a learning curve might look like in this high variance scenario. J train will be going up as the training set size increases, so you get a curve that looks like this, and J cv will be much higher, so your cross-validation error is much higher than your training error. 

The fact there's a huge gap here is what I can tell you that this high-variance is doing much better on the training set than it's doing on your cross-validation set. 

If you were to plot a baseline level of performance, such as human level performance, you may find that it turns out to be here, that J train can sometimes be even lower than the human level performance or maybe human level performance is a little bit lower than this. 

But when you're over fitting the training set, you may be able to fit the training set so well to have an unrealistically low error, such as zero error in this example over here, which is actually better than how well humans will actually be able to predict housing prices or whatever the application you're working on. 

But again, to signal for high variance is whether J cv is much higher than J train. When you have high variance, then increasing the training set size could help a lot, and in particular, if we could extrapolate these curves to the right, increase M train, then the training error will continue to go up, but then the cross-validation error hopefully will come down and approach J train.


## Debugging
![[Pasted image 20251019000111.png]]

## Bias/Variance and Neural Networks
![[Pasted image 20251019000419.png]]
 And there's this tradeoff between bias and variance, and in our example it was choosing a second order polynomial that helps you make a tradeoff and pick a model with lowest possible cross validation error.

if you have too simple a model, you have high bias, too complex a model high variance. And you have to find a tradeoff between these two bad things to find probably the best possible outcome.

But it turns out that neural networks offer us a way out of this dilemma of having to tradeoff bias and variance with some caveats. And it turns out that large neural networks when trained on small term moderate sized datasets are low bias machines.

And what I mean by that is, if you make your neural network large enough, you can almost always fit your training set well. So long as your training set is not enormous. And what this means is this gives us a new recipe to try to reduce bias or reduce variance as needed without needing to really trade off between the two of them.

So measure Jtrain and see if it is high and by high, I mean for example, relative to human level performance or some baseline level of performance and if it is not doing well then you have a high bias problem, high trains error. And one way to reduce bias is to just use a bigger neural network and by bigger neural network, I mean either more hidden layers or more hidden units per layer.
And you can then keep on going through this loop and make your neural network bigger and bigger until it does well on the training set.

Meaning that achieves the level of error in your training set that is roughly comparable to the target level of error you hope to get to, which could be human level performance
![[Pasted image 20251019000958.png]]
After it does well on the training set, so the answer to that question is yes. You then ask does it do well on the cross validation set? In other words, does it have high variance and if the answer is no, then you can conclude that the algorithm has high variance because it doesn't want to train set does not do on the cross validation set. So that big gap in Jcv and Jtrain indicates you probably have a high variance problem, and if you have a high variance problem, then one way to try to fix it is to get more data. To get more data and go back and retrain the model and just double-check, do you just want the training set?

If not, have a bigger network, or it does see if it does when the cross validation set and if not get more data. And if you can keep on going around and around and around this loop until eventually it does well in the cross validation set. Then you're probably done because now you have a model that does well on the cross validation set and hopefully will also generalize to new examples as well.


LIMITATIONS
 But even with hardware accelerators beyond a certain point, the neural networks are so large, it takes so long to train, it becomes infeasible. 

And then of course the other limitation is more data. Sometimes you can only get so much data, and beyond a certain point it's hard to get much more data.

![[Pasted image 20251019001654.png]]
![[Pasted image 20251019001719.png]]

![[Pasted image 20251021144616.png]]
![[Pasted image 20251021145155.png]]
![[Pasted image 20251021150329.png]]
![[Pasted image 20251021150745.png]]
## Measuring Purity
In this video, we'll look at the way of measuring the purity of a set of examples. If the examples are all cats of a single class then that's very pure, if it's all not cats that's also very pure, but if it's somewhere in between how do you quantify how pure is the set of examples?
![[Pasted image 20251021162353.png]]
![[Pasted image 20251021162613.png]]
To summarize, the entropy function is a measure of the impurity of a set of data. It starts from zero, goes up to one, and then comes back down to zero as a function of the fraction of positive examples in your sample.
## Choosing a split: Information Gain
When building a decision tree, the way we'll decide what feature to split on at a node will be based on what choice of feature reduces entropy the most. Reduces entropy or reduces impurity, or maximizes purity. ==In decision tree learning, the reduction of entropy is called information gain.==
![[Pasted image 20251021165300.png]]
The key question we need to answer is, given these three options of a feature to use at the root node, which one do we think works best? It turns out that rather than looking at these entropy numbers and comparing them, it would be useful to take a weighted average of them, and here's what I mean. If there's a node with a lot of examples in it with high entropy that seems worse than if there was a node with just a few examples in it with high entropy. ==Because entropy, as a measure of impurity,== ==is worse if you have== ==a very large and impure dataset compared to== ==just a few examples== ==and a branch of the tree that is very impure.== The key decision is, of these three possible choices of features to use at the root node, which one do we want to use?

> In **Machine Learning**, especially in **Decision Trees** and **Information Theory**, **entropy** is a measure of **uncertainty** or **impurity** in a dataset.

rather than computing this weighted average entropy, we're going to compute the reduction in ==entropy compared to if we hadn't split at all.== ==If we go to the root node,== ==remember that the root node we have started off with== ==all 10 examples in the root node== ==with five cats and dogs,== and so at the root node, we had p_1 equals 5/10 or 0.5. The entropy of the root nodes, entropy of 0.5 was actually equal to 1.

![[Pasted image 20251021165450.png]]
one of the stopping criteria for deciding when to not bother to split any further is ==if the reduction in entropy is too small.== ==In which case you could decide,== ==you're just increasing the size of the tree== ==unnecessarily and risking overfitting by== ==splitting and just decide to not bother if== the reduction in entropy is too small or below a threshold.

## Information Gain
![[Pasted image 20251021170005.png]]
#### putting it together
![[Pasted image 20251021171116.png]]
![[Pasted image 20251021171306.png]]
One intuition is, the larger the maximum depth, the bigger the decision tree you're willing to build. This is a bit like fitting a higher degree polynomial or training a larger neural network. It lets the decision tree learn a more complex model, but it also increases the risk of overfitting if this fitting a very complex function to your data

## [[One Hot Encoding]]
## Splitting on Continuous Values
![[Pasted image 20251021192041.png]]
 So to summarize to get the decision tree to work on continuous value features at every note. When consuming splits, you would just consider different values to split on, carry out the usual information gain calculation and decide to split on that continuous value feature if it gives the highest possible information gain. So that's how you get the decision tree to work with continuous value features. Try different thresholds, do the usual information gain calculation and split on the continuous value feature with the selected threshold if it gives you the best possible information gain out of all possible features to split on.

## [[Regression Trees]]

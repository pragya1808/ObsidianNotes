![[Pasted image 20251019002717.png]]
![[Pasted image 20251019002730.png]]
![[Pasted image 20251019002919.png]]
## Error Analysis
![[Pasted image 20251019175400.png]]
![[Pasted image 20251019181906.png]]
#### Adding Data
![[Pasted image 20251019182921.png]]
![[Pasted image 20251019183009.png]]
![[Pasted image 20251019184050.png]]
![[Pasted image 20251019184615.png]]
## Transfer Learning
![[Pasted image 20251020224008.png]]
You can then start by training a neural network on this large dataset of a million images with a thousand different classes and train the algorithm to take as input an image X, and learn to recognize any of these 1,000 different classes. In this process, you end up learning parameters for the first layer of the neural network W^1, b^1, for the second layer W^2, b^2, and so on, W^3, b^3, W^4, b^4, and W^5, b^5 for the output layer. To apply transfer learning, what you do is then make a copy of this neural network where you would keep the parameters W^1, b^1, W^2, b^2, W^3, b^3, and W^4, b^4. But for the last layer, you would eliminate the output layer and replace it with a much smaller output layer with just 10 rather than 1,000 output units. These 10 output units will correspond to the classes zero, one, through nine that you want your neural network to recognize. ==Notice that the parameters W^5,== ==b^5 they can't be copied over== ==because the dimension of this layer has changed,== ==so you need to come up with new parameters W^5,== ==b^5 that you need to train from== scratch rather than just copy it from the previous neural network. In transfer learning, what you can do is use the parameters from the first four layers, really all the layers except the final output layer as a starting point for the parameters and then run an optimization algorithm such as gradient descent or the Adam optimization algorithm with the parameters initialized using the values from this neural network up on top.

One restriction of pre-training though, is that the image type x has to be the same for the pre-training and fine-tuning steps. If the final task you want to solve is a computer vision tasks, then the pre-training step also has been a neural network trained on the same type of input, namely an image of the desired dimensions. Conversely, if your goal is to build a speech recognition system to process audio, then a neural network pre-trained on images probably won't do much good on audio. Instead, you want a neural network pre-trained on audio data, there you then fine tune on your own audio dataset and the same for other types of applications. You can pre-train a neural network on text data and If your application has a save feature input x of text data, then you can fine tune that neural network on your own data.

![[Pasted image 20251020224728.png]]
![[Pasted image 20251020224809.png]]
![[Pasted image 20251021122144.png]]


![[Pasted image 20251020231433.png]]
![[Pasted image 20251020231618.png]]


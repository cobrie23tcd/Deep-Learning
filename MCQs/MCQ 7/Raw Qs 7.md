Raw Qs 7

Question 1
1
 Point
Question 1
Why is data augmentation important for machine learning? (select all statements that are true)

Option A
It can improve the generalisation performance of models

Option B
It can reduce the computational cost of training

Option C
It can simplify the model architecture

Option D
It can reduce the need for feature engineering

Select up to 4 options

Question 2
Question 2
1
 Point
Question 2
What are some common data augmentation techniques for image data?

Option A
Flipping, rotation, and cropping

Option B
Adding noise and blurring

Option C
Colour jittering and contrast adjustment

Select up to 3 options

Question 3
Question 3
1
 Point
Question 3
What are some common techniques used to improve the performance of convolutional neural networks?

Option A
Deeper networks

Option B
Wider networks

Option C
Residual connections

Option D
Batch normalisation

Select up to 4 options

Question 4
Question 4
1
 Point
Question 4
Batch Normalisation rescales tensor value entries so as they have zero mean and variance 1 over the training set.

Option A
True

Option B
False

Question 5
Question 5
1
 Point
Question 5
Which of the following techniques can help with transfer learning?

Option A
using Batch Normalisation layers.

Option B
using residual connections.

Option C
using Inception modules.

Option D
using Adam instead of Stochastic Gradient Descent.

Select up to 4 options

Question 6
Question 6
1
 Point
Question 6
We want to classify on images whether pedestrians are on roller-blades or not. We want to start from a ResNet-50 network pre-trained on ImageNet. We have access to 250 images of pedestrian on roller-blades. Which of the following strategies is the most appropriate?

Option A
fine-tune the entire ResNet network.

Option B
fine-tune part of the ResNet network.

Option C
freeze the ResNet network and train a new dense layer.

Option D
pre-compute the ResNet visual features and use a shallow NN or a SVM with RBF kernel classiffier.

Question 7
Question 7
1
 Point
Question 7
Which answer can describe the following Keras code? (select one answer)

import torch.nn as nn
layer = nn.Linear(in_features, 32)
for param in layer.parameters():
  param.requires_grad = False
Option A
2D Convolution with fully fine-tuning.

Option B
Frozen Fully Connected layer.

Option C
Frozen 2D Convolution layer.

Option D
Code is not valid.

Question 8
Question 8
1
 Point
Question 8
In which of the following architectures, does weight sharing occur? (multiple choices possible)

Option A
Convolutional Neural Network

Option B
Fully Connected Neural Network

Option C
ResNet

Option D
VGG

Option E
GoogLeNet

Select up to 5 options

Question 9
Question 9
1
 Point
Question 9
We want to automatically analyse the customers' product reviews on online shop and predict, based on the text alone, their rating (out of 5 stars). Which of the following statements are true. (multiple possible choices)

Option A
The architecture could use some ResNet modules.

Option B
We could use the cross-entropy loss.

Option C
We could use the L1 loss.

Select up to 3 options

Question 10
Question 10
1
 Point
Question 10
What is the primary goal of He's initialisation?

Option A
To initialise the weights of a neural network to small random values.

Option B
To initialise the weights of a neural network to large random values.

Option C
To initialise the weights of a neural network in a way that speeds up convergence.

Option D
To initialise the weights of a neural network in a way that prevents vanishing or exploding gradients.

Question 11
Question 11
1
 Point
Question 11
Which of the following activation functions would benefit the most from He's initialisation?

Option A
Sigmoid

Option B
Tanh

Option C
ReLu

Option D
Leaky ReLU

Question 12
Question 12
1
 Point
Question 12
What is cosine annealing?

Option A
A technique for optimising hyperparameters.

Option B
A learning rate scheduling strategy.

Option C
A regularisation technique.

Option D
A data augmentation technique.



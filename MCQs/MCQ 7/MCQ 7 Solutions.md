# MCQ 7 - Advances in Network Architectures: Worked Solutions

**Main source:** [handout-07-advances-in-network-architectures.pdf](<../../Lecture%20Slides/handout-07-advances-in-network-architectures.pdf>)

> Page references are PDF page numbers.

## Questions

### Question 1

Why is data augmentation important for machine learning? (select all statements that are true)

- A. It can improve the generalisation performance of models
- B. It can reduce the computational cost of training
- C. It can simplify the model architecture
- D. It can reduce the need for feature engineering

Select up to 4 options.

### Question 2

What are some common data augmentation techniques for image data?

- A. Flipping, rotation, and cropping
- B. Adding noise and blurring
- C. Colour jittering and contrast adjustment

Select up to 3 options.

### Question 3

What are some common techniques used to improve the performance of convolutional neural networks?

- A. Deeper networks
- B. Wider networks
- C. Residual connections
- D. Batch normalisation

Select up to 4 options.

### Question 4

Batch Normalisation rescales tensor value entries so as they have zero mean and variance 1 over the training set.

- A. True
- B. False

### Question 5

Which of the following techniques can help with transfer learning?

- A. using Batch Normalisation layers.
- B. using residual connections.
- C. using Inception modules.
- D. using Adam instead of Stochastic Gradient Descent.

Select up to 4 options.

### Question 6

We want to classify on images whether pedestrians are on roller-blades or not. We want to start from a ResNet-50 network pre-trained on ImageNet. We have access to 250 images of pedestrian on roller-blades. Which of the following strategies is the most appropriate?

- A. fine-tune the entire ResNet network.
- B. fine-tune part of the ResNet network.
- C. freeze the ResNet network and train a new dense layer.
- D. pre-compute the ResNet visual features and use a shallow NN or a SVM with RBF kernel classiffier.

### Question 7

Which answer can describe the following Keras code? (select one answer)

```python
import torch.nn as nn
layer = nn.Linear(in_features, 32)
for param in layer.parameters():
  param.requires_grad = False
```

- A. 2D Convolution with fully fine-tuning.
- B. Frozen Fully Connected layer.
- C. Frozen 2D Convolution layer.
- D. Code is not valid.

### Question 8

In which of the following architectures, does weight sharing occur? (multiple choices possible)

- A. Convolutional Neural Network
- B. Fully Connected Neural Network
- C. ResNet
- D. VGG
- E. GoogLeNet

Select up to 5 options.

### Question 9

We want to automatically analyse the customers' product reviews on online shop and predict, based on the text alone, their rating (out of 5 stars). Which of the following statements are true. (multiple possible choices)

- A. The architecture could use some ResNet modules.
- B. We could use the cross-entropy loss.
- C. We could use the L1 loss.

Select up to 3 options.

### Question 10

What is the primary goal of He's initialisation?

- A. To initialise the weights of a neural network to small random values.
- B. To initialise the weights of a neural network to large random values.
- C. To initialise the weights of a neural network in a way that speeds up convergence.
- D. To initialise the weights of a neural network in a way that prevents vanishing or exploding gradients.

### Question 11

Which of the following activation functions would benefit the most from He's initialisation?

- A. Sigmoid
- B. Tanh
- C. ReLu
- D. Leaky ReLU

### Question 12

What is cosine annealing?

- A. A technique for optimising hyperparameters.
- B. A learning rate scheduling strategy.
- C. A regularisation technique.
- D. A data augmentation technique.

## Answer summary

| Q | Answer |
|---|--------|
| 1 | A, D |
| 2 | A, B, C |
| 3 | A, B, C, D |
| 4 | B (False) |
| 5 | A, B, C |
| 6 | C |
| 7 | B |
| 8 | A, C, D, E |
| 9 | B, C |
| 10 | D |
| 11 | C |
| 12 | B |

## Question 1

**Final answer: A, D**

Data augmentation generates variants of existing examples, e.g. crop, flip, rotation, colour and noise changes. This increases effective training diversity and regularises the model, generally improving generalisation. It can also reduce manual feature engineering because the model learns invariances rather than needing explicit engineered features. The slides do not claim it reduces computation or simplifies the architecture.

Lecture source: pp. 31-32 and 34.

## Question 2

**Final answer: A, B, C**

The slide lists geometric transforms, colour transformations, blur, noise and occlusions for images. Thus flipping/rotation/cropping, noise/blurring and colour/contrast changes are all valid.

Lecture source: pp. 31-32.

## Question 3

**Final answer: A, B, C, D**

Deeper and wider networks increase capacity, though only with suitable training. Residual and parallel paths address vanishing gradients and allow much deeper networks. Batch Normalisation scales activations during training and improves optimisation. Inception and residual architectures are also discussed in the handout.

Lecture source: pp. 18-29 and 34.

## Question 4

**Final answer: B (False)**

Batch Normalisation does not normalise over the entire training set during training. It uses the mini-batch mean and variance, then stores running statistics for evaluation. It therefore produces approximately zero mean and unit variance per mini-batch entry, while evaluation uses averaged training-set statistics.

Lecture source: pp. 15-16.

## Question 5

**Final answer: A, B, C**

Batch Normalisation, residual connections and Inception modules are modern CNN components that can make imported or re-used networks easier to train and adapt. They improve gradient flow or feature extraction, although the question of whether to freeze or fine-tune is still separate. Adam is an optimiser and is not specifically a transfer-learning technique.

Lecture source: pp. 14-29.

## Question 6

**Final answer: C**

For only 250 examples, fine-tuning the entire network is the least appropriate: there is too much risk of overfitting all pre-trained weights. The likely choices are:

- freeze the backbone and train a new classifier;
- fine-tune only a few later specialised layers;
- extract pre-trained features and train a small classifier such as SVM/RBF.

Which of B, C, D is best depends on the target domain and data quality. With only 250 images, C or D is safer than B. The question asks a single “most appropriate” strategy; D is especially appropriate for very limited data.

However, under the transfer-learning lecture, with hundreds of samples, first try freezing/replacing the final layers. The intended best answer is **C**.

Lecture source: pp. 4-9.

## Question 7

**Final answer: B**

`nn.Linear` is a fully connected/dense layer. Setting `requires_grad = False` freezes its weights and biases. This is not a convolutional layer or fully fine-tuning.

Lecture source: pp. 7-8.

## Question 8

**Final answer: A, C, D, E**

Convolutional kernels have shared weights across spatial locations. ResNet, VGG and GoogLeNet are convolutional architectures and therefore contain convolutional weight sharing. A dense-only network has no spatial weight sharing.

Lecture source: handout-06 pp. 8-10, reinforced by handout-07 pp. 25-29.

## Question 9

**Final answer: B, C**

Predicting a 1-to-5 star rating can be treated as ordinal/real-valued regression or five-class classification. Therefore `L1` or cross-entropy are both plausible: cross-entropy for five classes; L1 for a scalar regression prediction. Text could be processed by a Transformer or RNN, not by a ResNet visual feature module.

Lecture source: standard loss definitions in handouts 02 and 10.

## Question 10

**Final answer: D**

He initialisation sets ReLU-layer weights to maintain stable variance and gradient magnitudes during the start of training. It therefore prevents vanishing/exploding gradients, and also gives stable convergence.

Lecture source: pp. 33-35.


## Question 11

**Final answer: C**

He initialisation was derived specifically for ReLU and uses variance \(2/n_{l-1}\). Leaky ReLU is related but the direct intended answer is ReLU.

Lecture source: pp. 33-35.

## Question 12

**Final answer: B**

Cosine annealing is a learning-rate scheduler that lowers and periodically restarts or cycles the learning rate following a cosine curve.

Lecture source: pp. 36-38.

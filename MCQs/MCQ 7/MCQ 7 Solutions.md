# MCQ 7 - Advances in Network Architectures: Worked Solutions

**Main source:** [handout-07-advances-in-network-architectures.pdf](<../../Lecture%20Slides/handout-07-advances-in-network-architectures.pdf>)

> Page references are PDF page numbers.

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

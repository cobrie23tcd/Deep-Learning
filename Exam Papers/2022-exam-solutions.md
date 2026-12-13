# Deep Learning and its Applications - 2022 Exam Solutions

These are worked solutions to the [2022 exam](./EEU44C16-1_22.pdf), not an official marking scheme. Some multiple-choice questions depend on assumptions or use ambiguous wording; these are identified below. Answer letters refer to the circled letters in the PDF.

## MCQ answers

| Q | Answer | Explanation |
|---|--------|-------------|
| 1 | C, E; F is linear but problematic for ordinary least squares | C and E are linear in the weights, even though their input features are nonlinear. F is also algebraically linear in the weights, but its coefficient of $w_2$ is unobserved noise; see the note below. |
| 2 | A, C | The very wiggly prediction fits a small number of observations but departs sharply from the underlying curve: overfitting, potentially aggravated by insufficient training data. |
| 3 | E, with a qualification | The spread of the observations changes substantially with $x$, suggesting non-constant error variance. This is inconsistent with independent, identically distributed Gaussian errors of fixed variance, although the plot alone does not establish dependence or non-Gaussianity. |
| 4 | A, D | Logistic regression is commonly fitted by maximum likelihood. A smaller negative log-likelihood indicates a better fit when comparing models on the same data. The logit itself is unbounded, and logistic and SVM losses differ. |
| 5 | No unique answer; A, B, C, E and F are plausible | The classes are noisy and approximately separable by a broad diagonal boundary. Logistic regression, a random forest, an RBF SVM and k-nearest neighbours are reasonable candidates. A large RBF $\gamma$ (D) risks an overly local fit. The best choices depend on validation, scaling and hyperparameters. |
| 6 | C, D, E | RBF and polynomial kernel SVMs can produce smooth boundaries; logistic regression produces a linear boundary. Nearest-neighbour and tree-based methods generally produce piecewise or jagged boundaries. |
| 7 | B | Recall is $TP/(TP+FN)=41/(41+10)=80.39\%$. |
| 8 | A, B, D, E, F | CNNs share convolutional kernels spatially; RNNs reuse weights over time. ResNet, GoogLeNet and VGG include convolutional layers. A standard fully connected layer does not share weights in this sense. |
| 9 | E, under simplifying assumptions | Diagram (3) has two paths and no final sigmoid; (1) has one path with three sigmoids; (2) has two paths but another sigmoid after their merge. With comparable, non-cancelling weights, the intended order is $(3)<(1)<(2)$. Actual gradients depend on weights, activations and cancellation. |
| 10 | C | With `same` padding and stride 2, the output is $\lceil25/2\rceil\times\lceil11/2\rceil\times3=13\times6\times3$. |
| 11 | F | Three filters each have $5\times5\times5$ weights and one bias: $3(125+1)=378$ parameters. |
| 12 | C is the intended idealisation; F is strictly defensible | Dropout is inactive at inference, so it does not change the mathematical computation and the idealised time remains 50 ms. Exact wall-clock time cannot be guaranteed without implementation and hardware details. |
| 13 | A, C, D, with qualifications | BN is a layer and can be adapted to a target domain using its statistics. It normalises using batch statistics during training, approximately to zero mean and unit variance before its learned scale and shift; its final output is not necessarily standardised. |
| 14 | B, C | A standard VAE regularises its approximate posterior toward a normal prior; GANs may sample normal noise. An ordinary autoencoder does not require normally distributed latent codes. |
| 15 | A | Fine-tuning adapts pretrained weights to the target data and task. It is often useful, but not mathematically necessary for every transfer-learning problem. |
| 16 | C, D | GoogLeNet uses Inception modules, and CIFAR-10 has 60,000 colour images of size $32\times32$ in 10 classes. The original LSTM dates to 1997; standard ResNet skip connections are not recurrent layers. |
| 17 | A; C is possible in principle | The first RNN returns a 2D tensor, but the second expects a 3D sequence. The output has 3 classes, not 10. A loss is not specified; L1 or L2 can be applied to probabilities and one-hot labels, although categorical cross-entropy is the conventional choice. |
| 18 | B, C, F | This is a feed-forward sequence classifier with an embedding and a 1D convolution. The sigmoid and binary cross-entropy indicate binary classification; there is no recurrent layer or image input. |
| 19 | A | The added weight-dependent term is a regulariser. The exam has inconsistent summation indices; with the likely intended $\sum_j w_j\log w_j$ and positive normalised weights, it is negative entropy, not a cross-entropy or negative log-likelihood by itself. |
| 20 | A, B; D is possible | Softmax outputs are positive, and spatial dimensions halve at the pooling layer between the named convolutions. The output has `classes` entries, not necessarily 4096. Squared error is possible for classification, although cross-entropy is more conventional. |
| 21 | Not uniquely determined; B or C depending on vocabulary | One-hot vectors have one entry per vocabulary item, not per character. Thousands or around 100,000 entries could be reasonable choices for different word vocabularies; the question does not specify the vocabulary size. |
| 22 | B; D is conditional | L1 regularisation can produce exact zeros. L2 shrinks weights and can improve conditioning in some optimisation problems, but it does not guarantee faster convergence, nor usually produce exact zeros. |
| 23 | B, C, D, with qualifications | RNN time steps are sequential; standard full self-attention has quadratic cost in sequence length. The original Transformer has an encoder-decoder structure, though encoder-only and decoder-only Transformers also exist. “Input dimension” in C must mean sequence length for the quadratic claim. |
| 24 | C under an unrolled-depth convention; ambiguous | Six recurrent time steps followed by a dense output give a longest unrolled path of seven computational stages. As a Keras model it instead has two trainable layers (or three if the input is counted), so depth depends on the convention. |

### Q1: the noise coefficient

In F, $y=x_1w_1+w_2\epsilon$ is linear in $w_1,w_2$ for a fixed $\epsilon$, so F satisfies the wording “linear in the parameters”. However, $\epsilon$ is not an observed input feature, and the noise variance depends on $w_2$. Standard least squares cannot estimate $w_2$ by treating the unobserved noise as an ordinary design-matrix column. The paper does not distinguish these interpretations clearly.

---

## Q25. L2 regularisation and gradient descent

One valid convention is to add $\frac{\lambda}{2}\lVert\mathbf w\rVert_2^2$, where $\lambda\geq0$. Define $u=\mathbf w^\top\mathbf x-1$. The regularised loss is

$$
J(\mathbf w)=e^{-u^2}+\frac{\lambda}{2}\lVert\mathbf w\rVert_2^2.
$$

By the chain rule, since $\nabla_{\mathbf w}u=\mathbf x$,

$$
\nabla_{\mathbf w}J
=-2u e^{-u^2}\mathbf x+\lambda\mathbf w.
$$

Starting from an initial $\mathbf w^{(0)}$, choose a learning rate $\eta>0$. At each iteration compute $u_k=(\mathbf w^{(k)})^\top\mathbf x-1$ and update

$$
\mathbf w^{(k+1)}
=\mathbf w^{(k)}
-\eta\left[-2u_k e^{-u_k^2}\mathbf x+\lambda\mathbf w^{(k)}\right].
$$

Repeat until a stopping criterion, such as a small gradient norm or a maximum number of iterations, is reached. If the regulariser is written as $\lambda\lVert\mathbf w\rVert_2^2$ instead, its gradient is $2\lambda\mathbf w$.

**Caution:** The exponential term is non-convex; gradient descent is not guaranteed to find a global minimum.

---

## Q26. Nonlinearity in neural networks

Nonlinear activation functions, such as ReLU, sigmoid and tanh, make the network nonlinear. Without them, a composition of affine layers reduces to one affine transformation, so adding layers does not give the usual expressive advantage. Nonlinearity lets networks represent curved decision boundaries and complex relationships.

Potential difficulties include saturation and vanishing gradients with sigmoid or tanh, dead ReLU units, and a non-convex optimisation problem with potentially difficult training dynamics. Activation choice, appropriate initialisation and residual connections can help.

---

## Q27. Fraud detection accuracy

Accuracy alone is insufficient, particularly if fraud is rare. For example, if 5.33% of transactions are fraudulent, a classifier that predicts “not fraud” for every transaction achieves 94.67% accuracy but detects no fraud.

Ask for the confusion matrix, fraud prevalence, fraud recall, precision and the costs of false negatives and false positives. Evaluate on representative held-out data, and choose a decision threshold appropriate to those costs.

---

## Q28. CNN input sizes

Examples of classification architectures usually deployed with a fixed input size include **LeNet-5**, **AlexNet** and the standard **VGG16** classifier. Their conventional implementations use fully connected classification layers whose input size depends on the feature-map dimensions.

A classification CNN does **not** necessarily require a fixed spatial input size. Convolutions can process varying heights and widths; global average pooling can turn each final feature map into one value, giving a fixed-length vector for a classification head. Inputs still need compatible channel counts and sufficient spatial dimensions, and batches may require resizing or padding.

---

## Q29. Detecting engine anomalies

One possible system is a multivariate time-series autoencoder:

1. Split the 150 engines into training, validation and test sets **by engine**, avoiding overlapping windows from one engine across splits. Standardise sensor readings using training-set statistics.
2. Form fixed-length windows of temperature and pressure readings, optionally including operating conditions. Train a 1D CNN or LSTM autoencoder on windows known to represent normal operation.
3. Score each new window by its reconstruction error. Choose an alarm threshold on validation data, using labelled failures if available and considering acceptable false-alarm rates.
4. Evaluate on held-out engines using event-level recall, false alarms per operating hour and warning lead time. Monitor drift and investigate individual sensor errors when an alarm occurs.

If sufficient labelled anomalies exist, a supervised sequence classifier is another option. Windows and preprocessing must use only data available at prediction time.

---

## Q30. Object detection results

Each coloured rectangle is a predicted **bounding box**, and its label is the predicted object class, such as person, dog or car. A number such as `0.994` is the detector's confidence score for that class and box; it is not the percentage of the image occupied or necessarily a calibrated probability. Its exact definition depends on the detector, and it may combine objectness and class scores.

The underlying task is **object detection**: a model predicts both class scores and bounding-box coordinates, potentially for multiple objects. Detectors such as Faster R-CNN, SSD or YOLO can produce this kind of output, often followed by non-maximum suppression to remove overlapping duplicate detections. The figure alone does not identify which architecture generated it.

---

## Q31. Tuning sensitivity

For a selected positive class, sensitivity is

$$
\text{sensitivity}=\text{recall}=\frac{TP}{TP+FN}.
$$

Use the classifier's score for that class and vary the decision threshold on a labelled validation set. Lowering the threshold generally increases sensitivity but also increases false positives. Select a threshold meeting the desired sensitivity, then report the resulting specificity and precision; finally evaluate the fixed threshold on an independent test set.

For multiclass predictions, define the positive class and use a one-versus-rest decision rule. The achieved test sensitivity may differ from validation sensitivity, particularly with few positive examples.

---

## Q32. Networks, units, neurons and layers

- A **neuron** or **unit** is a computational element that typically forms a weighted sum plus a bias and applies an activation: $a=\phi(\mathbf w^\top\mathbf x+b)$.
- A **layer** groups units or operations at a stage of the network, such as a dense, convolutional or recurrent layer.
- A **deep neural network** composes multiple layers so that later layers can build on representations learned by earlier layers.

---

## Q33. Vanishing gradients

Backpropagation multiplies derivatives along a path. If many factors have magnitude below one, the gradient reaching early layers or distant recurrent time steps can become extremely small, making their parameters learn slowly.

Five mitigations are:

1. **Residual connections:** provide an identity path for gradients to flow across blocks.
2. **ReLU or related activations:** avoid sigmoid-like saturation on their active side.
3. **Appropriate initialisation:** Xavier or He initialisation helps keep activation and gradient scales reasonable across layers.
4. **Batch normalisation:** stabilises activation scales and can make optimisation of deep networks easier.
5. **LSTM or GRU:** gated recurrent paths help preserve information and gradients over longer time spans.

These reduce the risk; none guarantees that gradients will never vanish.

---

## Q34. Autoencoders and variational autoencoders

An **autoencoder** uses an encoder to map an input $\mathbf x$ to a latent representation $\mathbf z$ and a decoder to reconstruct the input. It is trained to reduce a reconstruction loss, often with a bottleneck or other constraint that encourages useful representations.

A **variational autoencoder** learns a distribution $q_\phi(\mathbf z\mid\mathbf x)$ rather than just a deterministic code. Its objective balances reconstruction quality with a KL-divergence penalty that encourages the approximate posterior to match a prior, commonly $\mathcal N(\mathbf 0,\mathbf I)$:

$$
\mathcal L
=\mathbb E_{q_\phi(\mathbf z\mid\mathbf x)}
  [-\log p_\theta(\mathbf x\mid\mathbf z)]
+D_{\mathrm{KL}}\!\left(q_\phi(\mathbf z\mid\mathbf x)\,\|\,p(\mathbf z)\right).
$$

This is the negative evidence lower bound for a standard VAE. The regularised latent space supports generation: sample $\mathbf z$ from the prior and decode it into a new example.

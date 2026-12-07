# MCQ 10 - Generative Models: Worked Solutions

**Main source:** [handout-10-generative-models.pdf](<../../Lecture%20Slides/handout-10-generative-models.pdf>)

## Questions

### Question 1

In GANs, the nature of the input noise does matter if we want to ensure that the generated samples follow the target dataset distribution.

- A. True
- B. False

### Question 2

What are the two main components of a Generative Adversarial Network (GAN)?

- A. A generator and a discriminator.
- B. An encoder and a decoder.
- C. A classifier and a regressor.
- D. A convolutional neural network and a recurrent neural network.

### Question 3

How does the adversarial training process in GANs work?

- A. The generator and discriminator are trained in a competitive process, with each network improving the other's performance.
- B. The generator and discriminator are trained sequentially, with the generator trained first and then the discriminator.
- C. The generator and discriminator are trained independently of each other.
- D. The generator and discriminator are trained using a supervised learning approach.

### Question 4

What are some common challenges in training GANs?

- A. Mode collapse, where the generator produces only a limited variety of samples.
- B. Vanishing gradients, where the gradients become too small to effectively update the model's parameters.
- C. Overfitting, where the model becomes too specialized to the training data.
- D. Underfitting, where the model fails to capture the underlying patterns in the data.

Select up to 4 options.

### Question 5

What are the two key components of an autoencoder? (choose one)

- A. An encoder and a decoder.
- B. An input layer and an output layer.
- C. A hidden layer and an output layer.
- D. A loss function and an optimizer.

### Question 6

What is the primary objective of training an autoencoder? (choose one)

- A. To minimize the reconstruction error between the input and the reconstructed output.
- B. To maximize the information content in the latent representation.
- C. To classify input data into different categories.
- D. To generate new data similar to the training data.

### Question 7

What is the role of the latent space in an autoencoder? (choose one)

- A. It is a high-dimensional space where the input data is represented.
- B. It is a low-dimensional space where the input data is compressed.
- C. It is a space where the input data is classified.
- D. It is a space where new data is generated.

### Question 8

What is the key potential issue of a poorly trained autoencoder in terms of latent space coverage? (choose one)

- A. The latent space may be too sensitive to noise in the input data.
- B. The latent space may not be well-explored, leading to limited diversity in generated samples.
- C. The latent space may be too large, making it difficult to train the model efficiently.
- D. The latent space may be too small, limiting the model's ability to capture complex data patterns.

### Question 9

How can regularizing the latent space help improve the performance of an autoencoder? (choose one)

- A. By encouraging the latent codes to be distributed more uniformly, preventing the model from focusing on specific regions of the space.
- B. By increasing the dimensionality of the latent space, allowing the model to capture more complex patterns.
- C. By adding noise to the input data, improving the model's robustness to variations.
- D. By using a more complex architecture for the encoder and decoder networks.

### Question 10

What is the role of the KL divergence loss in VAEs? (choose one)

- A. It penalizes the difference between the learned latent code distribution and a prior distribution, typically a standard normal distribution.
- B. It measures the reconstruction error between the input and the reconstructed output.
- C. It encourages the latent codes to be as diverse as possible.
- D. It prevents the model from overfitting to the training data.

### Question 11

How can VAEs be used for generating new data? (select all suitable answers)

- A. By sampling latent codes from the learned distribution and decoding them into new data samples.
- B. By adding noise to the latent codes of existing data points.
- C. By training a separate generative model on the latent codes.
- D. By interpolating between existing data points in the latent space.

Select up to 4 options.

### Question 12

What is the fundamental principle behind autoregressive models? (choose one)

- A. Predicting future values of a time series based on past values.
- B. Modeling the joint probability distribution of all variables in a dataset.
- C. Clustering data points into groups with similar characteristics.
- D. Reducing the dimensionality of high-dimensional data.

### Question 13

What is the order of an autoregressive model, and why is it important? (choose one)

- A. The number of hidden layers in the model's neural network architecture.
- B. The number of data points required to train the model.
- C. The number of future values the model can predict.
- D. The number of past values used to predict the current value, determining the complexity of the model.

### Question 14

How are autoregressive models commonly used in natural language processing? (choose one)

- A. To classify text documents into different categories.
- B. To extract semantic information from text.
- C. To predict the next word in a sequence given the previous words.
- D. To generate images from text descriptions.

## Answer summary

| Q | Answer |
|---|--------|
| 1 | B (False) |
| 2 | A |
| 3 | A |
| 4 | A, B, C, D |
| 5 | A |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | A |
| 11 | A, B, D |
| 12 | B |
| 13 | D |
| 14 | C |

## Question 1

**Final answer: B (False)**

A generative model can only learn a target distribution if its latent/noise space is transformed appropriately, but the question asks whether the nature of the input noise intrinsically determines the target distribution. The generator learns the mapping; continuous noise is usually a convenient prior.

Lecture source: p. 8.

## Question 2

**Final answer: A**

A GAN contains a generator that creates fake samples and a discriminator that distinguishes real from fake samples.

Lecture source: pp. 7-8.

## Question 3

**Final answer: A**

The networks are trained alternately. The discriminator improves its classification, and the generator uses that classifier as a loss to improve generated samples.

Lecture source: pp. 8-9.

## Question 4

**Final answer: A, B, C, D**

Slides mention difficult convergence and strong-discriminator failure. Common GAN issues also include mode collapse, vanishing gradients and over/underfitting. Therefore all general choices are defensible.

## Question 5

**Final answer: A**

An autoencoder has an encoder mapping input to latent code and a decoder mapping it back to reconstruction.

Lecture source: pp. 12-15.

## Question 6

**Final answer: A**

The standard autoencoder objective is reconstruction fidelity, commonly \(L_2\) for continuous data or cross-entropy for discrete data.

\[
L=\frac12\|\hat{x}-x\|^2
\]

Lecture source: p. 15.

## Question 7

**Final answer: B**

The latent space is a bottleneck representation with typically lower dimension than the input. The bottleneck forces compression.

Lecture source: pp. 12-14.

## Question 8

**Final answer: B**

An autoencoder reconstructs only where it has learned a useful latent coverage. Gaps or entangled regions can yield poor or non-diverse synthetic samples.

Lecture source: pp. 21-23.

## Question 9

**Final answer: A**

Latent regularisation imposes a compact and reasonably smooth distribution, preventing arbitrary gaps and entanglement.

Lecture source: pp. 23-29.

## Question 10

**Final answer: A**

The KL term penalises deviation of the encoded distribution \(p(z|x)\) from the prior \(p(z)=N(0,I)\). It acts as a latent-space regulariser.

\[
L_z=D_{\mathrm{KL}}(N(\mu,\Sigma)\,\|\,N(0,I)).
\]

Lecture source: pp. 24-27.

## Question 11

**Final answer: A, B, D**

VAEs generate from prior samples through the decoder, perturb existing latent codes or interpolate between latent codes. Training a separate generative model is unnecessary and is not the basic VAE method.

Lecture source: pp. 24-30.

## Question 12

**Final answer: B**

An autoregressive model factorises the joint sequence distribution into one-step conditional probabilities:
\[
p(x_1,\ldots,x_n)=\prod_{i=1}^{n}p(x_i|x_{<i})
\]

Lecture source: pp. 32-33.

## Question 13

**Final answer: D**

The order is the number of previous values in the conditional context. It controls model complexity and dependency length.

Lecture source: p. 33.

## Question 14

**Final answer: C**

Language modelling uses an autoregressive model to predict the next token conditioned on previous tokens.

Lecture source: pp. 32-33.

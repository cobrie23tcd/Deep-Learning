# MCQ 10 - Generative Models: Worked Solutions

**Main source:** [handout-10-generative-models.pdf](<../../Lecture%20Slides/handout-10-generative-models.pdf>)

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

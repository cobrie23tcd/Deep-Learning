Sample exam solutions...
to be done...

# Deep Learning and its Applications - Sample Exam Solutions

## MCQ answers

| Q | Answer | Explanation |
|---|--------|-------------|
| 1 | A, B, D, E | Linear in parameters even where terms involving noise are additive and coefficients are fixed in the features; C is nonlinear because \(w_1w_2\). |
| 2 | A | \(\sigma(z)=1/(1+e^{-z})\). |
| 3 | B | A larger log-likelihood (less negative log-likelihood) means a better statistical fit. |
| 4 | B, C, D | Underfitting gives poor training and validation performance; regularisation/noise regularisation can reduce overfitting. A reverses underfitting and overfitting. |
| 5 | B | SVMs find a maximum-margin separating boundary. |
| 6 | A | Harmonic mean: \(F_1=2PR/(P+R)\). |
| 7 | A | ROC plots TPR against FPR. |
| 8 | B | \(\mathrm{FPR}=FP/(FP+TN)=14/(14+18)=14/32=43.75\%\). |
| 9 | B | The blocky, axis-aligned boundary is characteristic of a Decision Tree. |
| 10 | B | Backpropagation uses the chain rule to compute parameter gradients; the next step is updating weights. |
| 11 | D | Activation functions introduce non-linearity. |
| 12 | B | Optimisation minimizes the loss. |
| 13 | C | The learning rate sets the gradient-descent step size. |
| 14 | A | Vanishing/exploding or otherwise poor gradients can make convergence slow or trap optimisation in poor minima. |
| 15 | B | Padding formula: \(H=\lfloor(18+4-5)/3\rfloor+1=6\), \(W=\lfloor(11+4-5)/3\rfloor+1=4\); output is \(1\times6\times4\). |
| 16 | D | \(7\times1\times5\times5+1=176\) trainable parameters. |
| 17 | B, C | Backpropagation was published in 1986, and AlexNet in 2012. The LeNet/VGG date options contain the publication-year inaccuracies. |
| 18 | A, B, C | Mode collapse, strong discriminator/vanishing generator gradients, and unstable convergence are common GAN problems. |
| 19 | B | Pre-training trains the model on a large corpus with a self-supervised objective. |
| 20 | C | Fine-tuning continues training a pre-trained model on narrower task-specific data. |

---

## Q21. What gives non-linearity to a neural network? What is its impact?

Activation functions in the hidden units give the network non-linearity. Examples include ReLU, sigmoid and tanh. Without them, every composition of affine layers would still be affine:

\[
\mathbf{W}_L(\cdots(\mathbf{W}_2(\mathbf{W}_1\mathbf{x}+\mathbf{b}_1)+\mathbf{b}_2)\cdots)+\mathbf{b}_L
\]

would reduce to one linear map \(\mathbf{W}\mathbf{x}+\mathbf{b}\).

Activation functions allow the network to learn curved decision boundaries and represent compositional features. ReLU's piecewise-linear form also creates piecewise-linear regions. The output activation is selected for the task, e.g. sigmoid for binary probabilities and softmax for multiclass probabilities.

Relevant sources: handout-05, “Activation Functions” and handout-01/02 for linear versus nonlinear models.

---

## Q22. Name 5 architecture designs specifically proposed to reduce vanishing gradients

Possible choices include:

1. **Residual/skip connections** (ResNet): add the input to a later block output.
2. **Inception/parallel paths** (GoogLeNet): preserve multiple paths and gradient routes.
3. **LSTM**: gated memory blocks replace the problematic simple recurrent state.
4. **GRU**: a simplified gated recurrent architecture with a similar benefit.
5. **Batch Normalisation**: controls layer activation/gradient distributions.

Residual equations make the local derivative contain an identity term:

\[
\mathbf{x}_{l+1}=\mathbf{x}_l+F(\mathbf{x}_l).
\]

Relevant sources: handout-07 pp. 18-29, handout-08 pp. 21-24.

---

## Q23. 94.67% accuracy for tax-fraud detection

Accuracy alone is not sufficient. It does not say whether fraud and normal transactions are balanced. If only \(5.33\%\) of cases are fraudulent, a classifier that predicts “not fraud” for every case could have 94.67% accuracy while detecting no fraud.

We need:

- confusion matrix;
- true-positive, false-positive and false-negative counts;
- precision and recall for fraud;
- \(F_1\) score;
- class prevalence and error cost.

In fraud detection, recall is particularly important because missed fraudulent cases are costly, while precision matters because false alarms waste investigation resources.

Relevant source: handout-04.

---

## Q24. Comment on the loss graph

The solid training loss decreases continuously, while the dashed validation loss decreases initially and then remains much higher and relatively flat. The persistent gap indicates that the model is beginning to fit training-specific patterns rather than improving on unseen validation data.

This is the characteristic **overfitting region**: continued training improves training loss but does not improve validation loss. The correct response is usually early stopping, stronger regularisation, dropout/noise, data augmentation or more training data.

Relevant sources: handout-04 pp. 35-38 and handout-07 pp. 31-34.

---

## Q25. What could cause the following loss graph?

The graph shows sharp spikes and oscillations, not smooth convergence. Likely causes include:

- learning rate too high;
- insufficiently small batch/large SGD noise;
- poorly chosen optimiser or missing learning-rate warm-up;
- unstable gradients, possibly recurrent/exploding gradients;
- poor scaling/initialisation or missing normalisation.

The best first diagnosis is that the optimisation update step is too large. Try lowering the learning rate or use warm restarts/cosine annealing, gradient clipping for recurrent networks, improved initialisation and/or normalisation.

Relevant sources: handout-05/07/08 on optimisation, initialisation and learning-rate schedules.

---

## Q26. Feature extraction versus fine-tuning

### Feature extraction

Treat the pre-trained network's convolutional backbone as a fixed encoder:

1. run images through the backbone;
2. extract embeddings;
3. freeze backbone weights;
4. train a new task-specific head.

This has fewer trainable parameters and is robust to limited data.

### Fine-tuning

Unfreeze some or all of the pre-trained network and continue backpropagation with a small learning rate so that imported features adapt to the new task.

### Decision criteria

- use feature extraction for very small datasets or a target task close to the pre-training data;
- fine-tune one or more later layers when sufficient data is available and the target domain differs;
- with abundant data and a large domain shift, fine-tune more deeply or train a specialised network.

Relevant source: handout-07 pp. 3-14.

---

## Q27. Multi-task training

### Mechanism

Multi-task learning trains several related tasks through a shared representation. A task with more data or a stronger gradient helps shape shared features used by the others. This acts as an inductive bias/regulariser and reduces the chance that each task-specific model overfits its own small dataset.

The loss is commonly:
\[
L=\sum_t \lambda_t L_t.
\]

### Resource-constrained benefit

If one task has scarce labels, it can reuse representations learned jointly from larger related tasks. This is more efficient than training and storing separate networks and can improve the scarce-task head from shared low-level features.

Relevant source: handout-07 transfer-learning and shared-representation concepts.

---

## Q28. Gradient and gradient descent

Let
\[
E(\mathbf w)=\exp\left[-(\mathbf w^\top\mathbf x-1)^2\right].
\]

Define \(u=\mathbf w^\top\mathbf x-1\). By the chain rule,
\[
\nabla_{\mathbf w}E
=e^{-u^2}\frac{d}{du}(-u^2)\frac{\partial u}{\partial\mathbf w}
=-2u e^{-u^2}\mathbf x.
\]

Therefore,
\[
\boxed{
\nabla_{\mathbf w}E=
-2(\mathbf w^\top\mathbf x-1)
e^{-(\mathbf w^\top\mathbf x-1)^2}\mathbf x
}.
\]

Gradient descent uses
\[
\mathbf w^{(k+1)}
=\mathbf w^{(k)}
\pm \eta
\,2(\mathbf w^{(k)\top}\mathbf x-1)
e^{-(\mathbf w^{(k)\top}\mathbf x-1)^2}\mathbf x
\]

depending on sign convention. For a minimisation update with \(\nabla E\),

\[
\boxed{
\mathbf w^{(k+1)}
=\mathbf w^{(k)}
-\eta\nabla E(\mathbf w^{(k)})
}.
\]

Thus
\[
\mathbf w^{(k+1)}
=\mathbf w^{(k)}
+2\eta
(\mathbf w^{(k)\top}\mathbf x-1)
e^{-(\mathbf w^{(k)\top}\mathbf x-1)^2}\mathbf x.
\]

Choose a small \(\eta\), initialise \(\mathbf w^{(0)}\), iterate until the gradient norm or loss change is small, and monitor convergence.

**Note:** \(E(w)=e^{-u^2}\) has maximum at \(u=0\) and tends to zero as \(|u|\) grows. It is therefore not a conventional convex training loss: gradient descent minimisation drives the model toward large \(|w^\top x-1|\), not necessarily a useful solution.

---

## Q29. RNN limitation and Transformer self-attention

### Primary RNN limitation

A traditional RNN carries the whole previous context through a single evolving hidden state:

\[
\mathbf h_t=\tanh(\mathbf W_h\mathbf x_t+\mathbf U_h\mathbf h_{t-1}+\mathbf b).
\]

As sequences are processed step by step, information from distant positions must travel through many recurrent transformations. This makes parallelisation difficult and makes training prone to vanishing/exploding gradients. In practice, it can be difficult to retain explicit long-range dependencies.

### Transformer solution

A Transformer removes recurrence and allows every position to interact with every other position. In an encoder block, a token \(x_i\) is projected into:

\[
\mathbf q_i=\mathbf W^Q\mathbf x_i,\qquad
\mathbf k_i=\mathbf W^K\mathbf x_i,\qquad
\mathbf v_i=\mathbf W^V\mathbf x_i.
\]

Attention aligns the query for position \(i\) with every key:

\[
s_{i,j}=\frac{\mathbf q_i^\top\mathbf k_j}{\sqrt{d_k}},
\qquad
\alpha_{ij}=\frac{e^{s_{i,j}}}{\sum_m e^{s_{i,m}}}.
\]

The output for the position is
\[
\mathbf o_i=\sum_j\alpha_{ij}\mathbf v_j.
\]

Thus, each position gets a direct weighted context from relevant tokens, regardless of their distance. Multi-head attention learns several dependency types in parallel. Positional encoding is added because attention itself discards token order.

Relevant sources: handout-09 pp. 4-17, 37-43.

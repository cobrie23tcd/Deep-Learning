# Deep Learning and its Applications - 2025 Mid-Term Exam Solutions

These are worked solutions to the [2025 mid-term exam](<./MIDSEMESTER EXAM 2025.pdf>), not an official marking scheme. The provided scan includes the cover and printed pages 5–12; printed pages 2–4 are missing. These solutions therefore cover only the questions visible in the supplied PDF (Q1–Q20).

## MCQ answers

| Q | Answer | Explanation |
|---|--------|-------------|
| 1 | A, C, D | Classification predicts categorical outcomes; classification and regression are both supervised learning. Classification inputs need not be categorical. |
| 2 | A, C | Backpropagation was published in 1986 and AlexNet in 2012. LeNet-5 was published in 1998, and VGG in 2014. |
| 3 | A, D, E | These are linear in their coefficients. In A the error variance depends on the known input $x_2$, but least squares can still fit the conditional mean. B has the parameter product $w_1w_2$; C multiplies the noise by an unknown parameter. |
| 4 | C (intended) | The usual squared $L_2$ loss is $\sum_i(y_i-\hat y_i)^2$. D is the unsquared $L_2$ norm, so the wording is mildly ambiguous. |
| 5 | D, with a qualification | The residual spread changes with $x$, indicating non-constant error variance. The plot alone does not establish that errors are dependent or non-Gaussian. |
| 6 | A | The fitted curve follows sample-specific fluctuations and overshoots at the edges relative to the smoother ground truth: overfitting. |
| 7 | B | A higher log-likelihood indicates a better fit when comparing models on the same data. |
| 8 | B, D | Poor training and validation performance indicates underfitting; added noise layers can regularise a network and help reduce overfitting. |
| 9 | B | Support Vector Machines seek a separating boundary with maximum margin. |
| 10 | A | $F_1=2\,\text{Precision}\,\text{Recall}/(\text{Precision}+\text{Recall})$. |
| 11 | A | An ROC curve plots true-positive rate against false-positive rate as the classification threshold varies. |
| 12 | D | Precision $=TP/(TP+FP)=66/(66+8)=66/74\approx89.19\%$. |
| 13 | B (intended) | The largely axis-aligned, blocky boundary is characteristic of a decision tree. Tree ensembles can also create axis-aligned regions. |
| 14 | D | Activation functions introduce non-linearity, allowing networks to represent non-linear functions. |
| 15 | B | Backpropagation computes gradients of the loss with respect to the model parameters; an optimiser then uses them to update parameters. |
| 16 | C | Since $e=a+b+c$, both $\partial e/\partial a$ and $\partial e/\partial c$ are direct derivatives equal to 1 and can be computed in either order. |
| 17 | C | The learning rate controls the step size in the negative-gradient direction. |
| 18 | C (intended) | Vanishing gradients can make learning very slow or stall. A learning rate that is too high more commonly causes overshooting or unstable updates. |
| 19 | B | The unbatched input has shape $(C,H,W)=(7,18,11)$. The output spatial size is $6\times4$, with one output channel. |
| 20 | D | There are $1\cdot7\cdot5\cdot5=175$ kernel weights and one bias, for 176 parameters. |

## Notes on ambiguous or easily confused questions

### Q3. Linearity in parameters and least squares

For least squares, the model's conditional mean should be expressible as a linear combination of known features and unknown coefficients.

- **A:** $y=w_1x_1+x_2\epsilon$ has conditional mean $w_1x_1$ if the zero-mean noise is independent of the inputs. Its noise variance is $\sigma^2x_2^2$, so the errors are heteroscedastic; ordinary least squares can still fit the mean, though weighted least squares or robust standard errors may be preferable.
- **D:** $\sin(x_1+x_2)$ is a known feature, and its coefficient is $w_1$.
- **E:** Both exponential terms are known features with coefficients $w_1,w_2$.
- **B:** The product $w_1w_2$ makes the model non-linear in the parameters jointly.
- **C:** The noise is multiplied by the unknown $w_2$, rather than appearing as an additive error independent of the parameters.

### Q4. The $L_2$ loss

In many regression and machine-learning contexts, “$L_2$ loss” means the **squared** Euclidean norm of the residual vector, $\lVert y-\hat y\rVert_2^2$, which is option C. Strictly, the $L_2$ norm itself is option D. Option C is the intended answer in the usual squared-loss convention.

### Q5–Q6. Reading the regression plots

In Q5, the vertical scatter around the trend narrows as $x$ changes, which is evidence of heteroscedasticity (non-constant conditional error variance). That supports the intended choice D if the assumed model requires independent, identically distributed Gaussian errors; the image does not by itself prove dependence or non-Gaussian noise.

In Q6, the red prediction bends more sharply than the dashed ground-truth curve and behaves poorly near the extremes. This is characteristic of a model that has fitted noise in the observed sample rather than only the underlying trend.

### Q16. Backpropagation order

The computation graph has two branches, $a$ and $c$, that feed into $e=a+b+c$. When propagating gradients backward from $e$, the local derivatives $\partial e/\partial a=1$ and $\partial e/\partial c=1$ are both immediately available. Neither depends on the other, so either may be computed first.

### Q19–Q20. Convolution shape and parameter count

`torch.rand(7, 18, 11)` is a three-dimensional, unbatched `Conv2d` input: 7 channels, height 18, and width 11. With kernel size 5, padding 2, stride 3, and dilation 1:

$$
H_{\text{out}}=\left\lfloor\frac{18+2(2)-5}{3}\right\rfloor+1=6,\qquad
W_{\text{out}}=\left\lfloor\frac{11+2(2)-5}{3}\right\rfloor+1=4.
$$

One output channel therefore gives shape $1\times6\times4$. Its single filter has $7\cdot5\cdot5=175$ weights plus one bias, totaling 176 trainable parameters.

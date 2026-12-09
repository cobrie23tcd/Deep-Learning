# MCQ 9 - Attention and Transformers: Worked Solutions

**Main source:** [handout-09-transformers.pdf](<../../Lecture%20Slides/handout-09-transformers.pdf>)

## Questions

### Question 1

Compared to Dense layer models, we expect the attention model to the greatest advantage when: (select best answer)

- A. the input sequence is short
- B. the input sequence is long
- C. the number of channels is small
- D. the number of channels is large

### Question 2

Like RNNs, a Transformer network does process a sequence one word at a time but at a lower parameters count.

- A. True
- B. False

### Question 3

The core component of Transformers is ... (choose one)

- A. Attention Mechanism
- B. Convolutions Layers
- C. Dense Layers
- D. Gated Units

### Question 4

What is the role of the scaled dot-product attention mechanism in transformers?

- A. To learn an embedding for each word in the sequence.
- B. To compute a similarity score between different parts of the sequence.
- C. To activate relevant neurons based on the input.
- D. To reduce the dimensionality of the input sequence.

### Question 5

What is the primary purpose of positional encoding in Transformer models?

- A. To provide information about the relative or absolute position of tokens in a sequence.
- B. To learn the semantic meaning of words in a sequence.
- C. To reduce the dimensionality of the input sequence.
- D. To add noise to the input data to improve model generalization.

### Question 6

How does positional encoding help Transformer models handle long-range dependencies?

- A. By limiting the attention span of the model to nearby tokens.
- B. By using a hierarchical attention mechanism.
- C. By providing explicit information about the distance between tokens.
- D. By increasing the number of layers in the Transformer model.

Select up to 4 options.

### Question 7

Compared to RNNs, transformers offer what key advantage?

- A. Require less training data to achieve good performance.
- B. Can efficiently capture long-range dependencies in sequences.
- C. Are simpler to implement and train.
- D. Specifically designed for image processing tasks.

Select up to 4 options.

### Question 8

What is the primary difference between an encoder and a decoder in a transformer-based model like a machine translation system?

- A. The encoder uses self-attention only, while the decoder uses masked self-attention.
- B. The encoder has a higher number of layers compared to the decoder.
- C. The encoder uses convolutional layers, while the decoder uses fully connected layers.
- D. The encoder processes the input sequence, while the decoder generates the output sequence.

### Question 9

What is a model head? (choose one)

- A. A component of the base Transformer network that redirects tensors to their correct layers.
- B. A component of the base Transformer network that encodes the position of an element in the sequence.
- C. Also known as the self-attention mechanism, it adapts the representation of a token according to the other tokens of the sequence
- D. A component, usually made up of one or a few layers, to convert the transformer predictions to a task-specific output.

### Question 10

The concept of Self-Attention, when applied to NLP, is that

- A. Given a word, its neighbours are used to compute its context by selecting the lowest of those word values
- B. Given a word, its neighbours are used to compute its context by summing up the word values w.r.t to the Attention related to that given neighbouring word.
- C. Given a word, its neighbours are used to compute its context by selecting the highest of those word values to map the Attention related to that given word.
- D. Given a word, its neighbours are used to compute its context by selecting the neighbouring word value with maximum Attention related to that given neighbouring word.

### Question 11

In the following call,

$$
\mathrm{Attention}\left(
  \mathbf{W}^{Q}_{i}\mathbf{X},
  \mathbf{W}^{K}_{i}\mathbf{X},
  \mathbf{W}^{V}_{i}\mathbf{X}
\right)
$$

the index $i$ refers to the $i$-th word in a sentence.

- A. True
- B. False

### Question 12

Why is positional encoder important in machine translation? (select all suitable answers)

- A. Position of words are essential in a sentence dependency graph.
- B. It helps locate every word in a sentence.
- C. It is an essential element of ResNet.
- D. It provides additional information to the features.

Select up to 4 options.

### Question 13

Which of the following sentences are good criteria for a positional encoder? (select all suitable answers)

- A. Each position yields a unique vector.
- B. Scalar product between vectors yield a similarity measure.
- C. Distances between vectors yield a similarity measure.

Select up to 3 options.

### Question 14

What year was Attention is All You Need published?

- A. 2008
- B. 2014
- C. 2015
- D. 2017

### Question 15

What year was Transformers: Revenge of the Fallen released?

- A. 2007
- B. 2008
- C. 2009
- D. 2010

## Answer summary

| Q | Answer |
|---|--------|
| 1 | B |
| 2 | B (False) |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | C |
| 7 | B |
| 8 | D |
| 9 | D |
| 10 | B |
| 11 | B (False) |
| 12 | A, B, D |
| 13 | A, B, C |
| 14 | D |
| 15 | A (2007) |

## Question 1

**Final answer: B**

Attention computes relationships directly among sequence elements rather than forcing information through a single recurrent hidden state. Its advantage becomes more substantial as sequence length grows.

Lecture source: pp. 4-8 and 10-17.

## Question 2

**Final answer: B (False)**

Transformers process all sequence positions in parallel. RNNs process one position after another and reuse a context state.

Lecture source: p. 32.

## Question 3

**Final answer: A**

The core component is the attention mechanism; dense and convolutional blocks are supporting components.

Lecture source: p. 2.

## Question 4

**Final answer: B**

Scaled dot-product attention produces similarity scores between queries and keys, normalises them with softmax, and combines value vectors.

For each query $q_j$,

$$
s_{j,i}=\frac{q_j^\top k_i}{\sqrt{d_k}},
\quad
a_j=\mathrm{softmax}(s_j),
\quad
o_j=\sum_i a_{j,i}v_i.
$$

Lecture source: pp. 14-17.

## Question 5

**Final answer: A**

Self-attention is permutation-sensitive only through position information. Positional encoding adds absolute or relative position to token features.

Lecture source: pp. 40-43.

## Question 6

**Final answer: C**

Positional encoding gives explicit position/distance information in addition to token semantics. It does not merely cap attention span or create a hierarchy.

Lecture source: pp. 40-43.

## Question 7

**Final answer: B**

Compared with RNNs, Transformers can operate in parallel and directly connect distant sequence positions through attention, making long-range dependencies easier to capture.

Lecture source: pp. 32-33.

## Question 8

**Final answer: D**

The encoder processes/represents the input. The decoder consumes encoder information and generates the output sequence, often autoregressively.

Lecture source: pp. 37-39.

## Question 9

**Final answer: D**

A model head is a task-specific output layer or small network built on the base Transformer representation.

## Question 10

**Final answer: B**

For a query/token, attention weights sum the value vectors of neighbouring tokens according to similarity scores. It is a weighted context sum, not a minimum or simple maximum.

Lecture source: pp. 14-17.

## Question 11

**Final answer: B (False)**

The subscript $i$ denotes an attention head, not the $i$-th word. The matrix $\mathbf{X}$ contains all sequence representations. Head $i$ applies its own projection matrices:

$$
\left(
  \mathbf{W}^{Q}_{i}\mathbf{X},
  \mathbf{W}^{K}_{i}\mathbf{X},
  \mathbf{W}^{V}_{i}\mathbf{X}
\right)
$$

Lecture source: p. 24.

## Question 12

**Final answer: A, B, D**

Position is important for word order and dependency relationships, and positional encoding adds position as extra input information. It is unrelated to ResNet.

Lecture source: pp. 40-43.

## Question 13

**Final answer: A, B, C**

A good positional encoding gives unique vectors and meaningful vector geometry: scalar product and distance can encode similarity and relative position. The slides describe this in the positional-encoding section.

Lecture source: pp. 41-43.

## Question 14

**Final answer: D (2017)**

“Attention Is All You Need” was published in 2017.

Lecture source: p. 9 and p. 44.

## Question 15

**Final answer: A (2007)**

This is a film-release trivia distractor, not lecture material. *Transformers* was released in 2007.

# MCQ 9 - Attention and Transformers: Worked Solutions

**Main source:** [handout-09-transformers.pdf](<../../Lecture%20Slides/handout-09-transformers.pdf>)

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

For each query \(q_j\),
\[
s_{j,i}=\frac{q_j^\top k_i}{\sqrt{d_k}},\qquad
a_j=\operatorname{softmax}(s_j),\qquad
o_j=\sum_i a_{j,i}v_i.
\]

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

The subscript \(i\) denotes an attention head, not the \(i\)-th word. `X` is projected for every word and then used for all heads.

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

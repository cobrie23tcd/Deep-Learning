# MCQ 8 - Recurrent Neural Networks: Worked Solutions

**Main source:** [handout-08-recurrent-neural-networks.pdf](<../../Lecture%20Slides/handout-08-recurrent-neural-networks.pdf>)

## Answer summary

| Q | Answer |
|---|--------|
| 1 | A |
| 2 | B |
| 3 | B or A; intended C? |
| 4 | C |
| 5 | A, B, C, D, E |
| 6 | C |
| 7 | A |
| 8 | A |
| 9 | C |
| 10 | C and D |
| 11 | A, C |
| 12 | I |
| 13 | A (True) |
| 14 | A, B, C, D |
| 15 | A (True) |

## Question 1

**Final answer: A**

Stock prices are sequential time-series data. RNNs recursively use past context, making them suitable for forecasting historical sequences.

Lecture source: pp. 2-3.

## Question 2

**Final answer: B**

Handwritten digit images are spatial image data, so CNNs are the natural architecture.

Lecture source: handout-06.

## Question 3

**Final answer: B**

For offline audio, the signal can be represented as a spectrogram or 1-D sequence. CNNs are commonly used for spectrogram classification, while RNNs are unnecessary for an offline feedforward pipeline.

## Question 4

**Final answer: C**

Customer data with fixed numerical fields and purchase-history features is tabular. A dense network is the standard baseline. RNN or CNN are only preferable if an architecture-specific structure is preserved.

## Question 5

**Final answer: A, B, C, D, E**

Long sequences make recurrent gradients more vulnerable to vanishing or exploding products, increase computation and memory, and can lead to overfitting or difficulty learning long-term dependencies.

Lecture source: pp. 16-19.

## Question 6

**Final answer: C**

A simple Elman/simple RNN does not have gating or a separate memory pathway and therefore does not specifically address vanishing gradients. LSTM and GRU do.

Lecture source: pp. 21-24.

## Question 7

**Final answer: A**

LSTM replaces the simple recurrent hidden block with cells containing gates and memory. It is designed to control information over time.

Lecture source: pp. 21-22.

## Question 8

**Final answer: A**

LSTMs have more gates and parameters than GRUs. GRUs are a simpler alternative, usually faster to train, with reported similar performance.

Lecture source: pp. 21-24.

## Question 9

**Final answer: C**

LSTM/GRU memory cells and gates regulate retained and discarded information, reducing the repeated multiplicative path that causes vanishing gradients.

Lecture source: pp. 21-24.

## Question 10

**Final answer: C, D**

A simple RNN is appropriate for short, simple sequences with no important long-term dependency. Limited resources can also favour the simpler and fewer-parameter model, although for a given task a GRU/LSTM may still have fewer training iterations.

## Question 11

**Final answer: A, C**

The code is invalid because `rnn1` outputs hidden size 10, but `rnn2` declares `input_size=56`. Stacking requires \(56\) to become \(10\). A loss is not explicitly defined; a \(L_2\) loss could in principle be applied to outputs or logits, so C is technically possible. The network has 3 outputs from `nn.Linear(10,3)`, not 10 classes.

## Question 12

**Final answer: I**

The RNN depth depends on how the recurrent layer is conventionally counted and the sequence length. Unrolling 12 steps creates 12 recurrent transformations in time, followed by the dense layer, potentially giving depth 13, but the question does not give a slide convention that identifies this single count. The safest answer is “impossible to know.”

Lecture source: pp. 16-18.

## Question 13

**Final answer: A (True)**

Exploding gradients also occur in deep feedforward networks and very deep CNNs, especially without normalisation or residual architecture. RNNs are a notable example because unrolling makes a deep sequence of repeated weights.

Lecture source: handout-08 p. 19 and handout-07 pp. 18-29.

## Question 14

**Final answer: A, B, C, D**

Simple RNN/Elman, LSTM and GRU all share recurrent parameters across time steps.

Lecture source: pp. 5-7.

## Question 15

**Final answer: A (True)**

BPTT unrolls a recurrent network over sequence positions into a deep feedforward computation graph, then applies standard backpropagation.

Lecture source: pp. 16-18.

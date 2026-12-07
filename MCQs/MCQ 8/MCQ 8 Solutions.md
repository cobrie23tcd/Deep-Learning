# MCQ 8 - Recurrent Neural Networks: Worked Solutions

**Main source:** [handout-08-recurrent-neural-networks.pdf](<../../Lecture%20Slides/handout-08-recurrent-neural-networks.pdf>)

## Questions

### Question 1

Which architecture is most suitable for predicting the price of a stock based on historical data?

- A. Recurrent Neural Network (RNN)
- B. Convolutional Neural Network (CNN)
- C. Dense Neural Network

### Question 2

Which architecture is most suitable for classifying images of handwritten digits?

- A. Recurrent Neural Network (RNN)
- B. Convolutional Neural Network (CNN)
- C. Dense Neural Network

### Question 3

Which architecture is most suitable for classifying audio signals in an offline process?

- A. Recurrent Neural Network (RNN)
- B. Convolutional Neural Network (CNN)
- C. Dense Neural Network

### Question 4

Which architecture is most suitable for classifying tabular data, such as customer data (e.g., age, income, some statistcs about purchase history)?

Consider the following example of customer data:

| Customer ID | Age | Income | Last 2 Purchase |
|---:|---:|---:|---|
| 1 | 30 | 50,000 | [Product A, Product B] |
| 2 | 45 | 70,000 | [Product C, Product D] |
| 3 | 25 | 35,000 | [Product A, Product C] |

- A. Recurrent Neural Network (RNN)
- B. Convolutional Neural Network (CNN)
- C. Dense Neural Network
- D. All of the above

### Question 5

What are the specific challenges associated with training RNNs on long sequences?

- A. Vanishing gradient problem
- B. Exploding gradient problem
- C. Overfitting
- D. Computational inefficiency
- E. Lack of ability to handle long-term dependencies

Select up to 5 options.

### Question 6

Which of the following do(es) NOT address the vanishing gradient problem?

- A. Long Short-Term Memory (LSTM) network
- B. Gated Recurrent Unit (GRU) network
- C. Elman network

### Question 7

What is the key difference between a simple RNN and a LSTM?

- A. LSTMs have a more complex architecture with multiple gates
- B. LSTMs are faster to train than simple RNNs
- C. LSTMs are less effective at handling long-term dependencies
- D. LSTMs use a different activation function than simple RNNs

### Question 8

What is the primary difference between LSTM and GRU?

- A. LSTMs have more parameters than GRUs
- B. GRUs are more effective at handling long-term dependencies
- C. LSTMs are faster to train than GRUs
- D. GRUs use a different activation function than LSTMs

### Question 9

How do LSTMs and GRUs address the vanishing gradient problem?

- A. By using a different activation function
- B. By introducing skip connections between layers
- C. By using memory cells and gates to control the flow of information through time
- D. By increasing the learning rate

### Question 10

In what scenario would a simple RNN be a suitable choice over LSTM or GRU?

- A. When dealing with very long sequences
- B. When capturing long-term dependencies is crucial
- C. When the task requires a simple sequential model with no long-term dependencies.
- D. When the computational resources are limited

### Question 11

We want to classify 144 characters long tweets using a simple RNN network. Which of the following statements are correct regarding the PyTorch code below. (select all true answers)

```python
import torch
import torch.nn as nn

# Input shape: (seq_len=5, batch_size=1, features=56)
inputs = torch.randn(5, 1, 56)

rnn1 = nn.RNN(input_size=56, hidden_size=10)
rnn2 = nn.RNN(input_size=56, hidden_size=10)
fc = nn.Linear(10, 3)

# Forward pass
output1, _ = rnn1(inputs)
k, _ = rnn2(output1)

# Take the last time step -> shape: (batch_size=1, hidden_size=10)
logits = fc(k[-1])
output = torch.softmax(logits, dim=1)
```

- A. The part of the code which defines the RNN logic is incorrect.
- B. The classification involves 10 classes
- C. The loss function is not defined but, apriori, it could be \(L_2\)

Select up to 3 options.

### Question 12

Taking the conventions from Feed Forward networks, what is the depth of the following network?

```python
import torch
import torch.nn as nn

class Model(nn.Module):
    def __init__(self):
        super().__init__()
        self.rnn = nn.RNN(input_size=5, hidden_size=128)
        self.fc = nn.Linear(128, 1)

    def forward(self, x):
        _, h_n = self.rnn(x)
        # Get last hidden state
        last_hidden = h_n.squeeze(0)
        out = self.fc(last_hidden)
        return torch.sigmoid(out)

model = Model()

input = torch.randn(12, 5) # just for illustration
output = model(input)
```

- A. 3
- B. 4
- C. 5
- D. 6
- E. 12
- F. 13
- G. 128
- H. 129
- I. impossible to know

### Question 13

Is the problem of EXPLODING gradients specific to Recurrent Neural Architectures or does it also apply in practice to Deep CNN architectures like VGG?

- A. True
- B. False

### Question 14

In which of the following architectures, does weight sharing occur? (multiple choices possible)

- A. Simple RNN
- B. Elman Network
- C. LSTM
- D. GRU

Select up to 4 options.

### Question 15

The technical difference between backpropagation and backpropagation through time (BPTT) is that, in BPTT, the recurrent network is first unrolled at runtime into a deep feedforward network.

- A. True
- B. False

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

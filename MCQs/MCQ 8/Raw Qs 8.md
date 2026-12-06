Raw Qs 8

Question 1
1
 Point
Question 1
Which architecture is most suitable for predicting the price of a stock based on historical data?

Option A
Recurrent Neural Network (RNN)

Option B
Convolutional Neural Network (CNN)

Option C
Dense Neural Network

Question 2
Question 2
1
 Point
Question 2
Which architecture is most suitable for classifying images of handwritten digits?

Option A
Recurrent Neural Network (RNN)

Option B
Convolutional Neural Network (CNN)

Option C
Dense Neural Network

Question 3
Question 3
1
 Point
Question 3
Which architecture is most suitable for classifying audio signals in an offline process?

Option A
Recurrent Neural Network (RNN)

Option B
Convolutional Neural Network (CNN)

Option C
Dense Neural Network

Question 4
Question 4
1
 Point
Question 4
Which architecture is most suitable for classifying tabular data, such as customer data (e.g., age, income, some statistcs about purchase history)?

Consider the following example of customer data:



  Customer ID

Age

Income

Last 2 Purchase

1

30

50,000

[Product A, Product B]

2

45

70,000

[Product C, Product D]

3

25

35,000

[Product A, Product C]



Option A
Recurrent Neural Network (RNN)

Option B
Convolutional Neural Network (CNN)

Option C
Dense Neural Network

Option D
All of the above


Question 5
Question 5
1
 Point
Question 5
What are the specific challenges associated with training RNNs on long sequences?

Option A
Vanishing gradient problem

Option B
Exploding gradient problem

Option C
Overfitting

Option D
Computational inefficiency

Option E
Lack of ability to handle long-term dependencies

Select up to 5 options

Question 6
Question 6
1
 Point
Question 6
Which of the following do(es) NOT address the vanishing gradient problem?

Option A
Long Short-Term Memory (LSTM) network

Option B
Gated Recurrent Unit (GRU) network

Option C
Elman network

Question 7
Question 7
1
 Point
Question 7
What is the key difference between a simple RNN and a LSTM?

Option A
LSTMs have a more complex architecture with multiple gates

Option B
LSTMs are faster to train than simple RNNs

Option C
LSTMs are less effective at handling long-term dependencies

Option D
LSTMs use a different activation function than simple RNNs

Question 8
Question 8
1
 Point
Question 8
What is the primary difference between LSTM and GRU?

Option A
LSTMs have more parameters than GRUs

Option B
GRUs are more effective at handling long-term dependencies

Option C
LSTMs are faster to train than GRUs

Option D
GRUs use a different activation function than LSTMs

Question 9
Question 9
1
 Point
Question 9
How do LSTMs and GRUs address the vanishing gradient problem?

Option A
By using a different activation function

Option B
By introducing skip connections between layers

Option C
By using memory cells and gates to control the flow of information through time

Option D
By increasing the learning rate

Question 10
Question 10
1
 Point
Question 10
In what scenario would a simple RNN be a suitable choice over LSTM or GRU?

Option A
When dealing with very long sequences

Option B
When capturing long-term dependencies is crucial

Option C
When the task requires a simple sequential model with no long-term dependencies.

Option D
When the computational resources are limited


Question 11
Question 11
1
 Point
Question 11
We want to classify 144 characters long tweets using a simple RNN network. Which of the following statements are correct regarding the PyTorch code below. (select all true answers)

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
Option A
The part of the code which defines the RNN logic is incorrect.

Option B
The classification involves 10 classes

Option C
The loss function is not defined but, apriori, it could be \(L_2\)

Select up to 3 options
Question 12
Question 12
1
 Point
Question 12
Taking the conventions from Feed Forward networks, what is the depth of the following network?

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
Option A
3

Option B
4

Option C
5

Option D
6

Option E
12

Option F
13

Option G
128

Option H
129

Option I
impossible to know

Question 13
Question 13
1
 Point
Question 13
Is the problem of EXPLODING gradients specific to Recurrent Neural Architectures or does it also apply in practice to Deep CNN architectures like VGG?

Option A
True

Option B
False

Question 14
Question 14
1
 Point
Question 14
In which of the following architectures, does weight sharing occur? (multiple choices possible)

Option A
Simple RNN

Option B
Elman Network

Option C
LSTM

Option D
GRU

Select up to 4 options

Question 15
Question 15
1
 Point
Question 15
The technical difference between backpropagation and backpropagation through time (BPTT) is that, in BPTT, the recurrent network is first unrolled at runtime into a deep feedforward network.

Option A
True

Option B
False


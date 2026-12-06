# MCQ 11 - Large Language Models: Worked Solutions

**Main source:** [handout-11-large-language-models.pdf](<../../Lecture%20Slides/handout-11-large-language-models.pdf>)

## Answer summary

| Q | Answer |
|---|--------|
| 1 | A |
| 2 | B (False) |
| 3 | B |
| 4 | C |
| 5 | A, B, C |
| 6 | A, D |
| 7 | C, D |
| 8 | C |
| 9 | A |
| 10 | A |
| 11 | A |
| 12 | A |
| 13 | A |

## Question 1

**Final answer: A**

GPT models predict continuation tokens from previous tokens, so they are autoregressive Transformers.

Lecture source: pp. 3-4.

## Question 2

**Final answer: B (False)**

Tokenisation splits text and maps pieces to token IDs. It does not assign model attention weights.

Lecture source: p. 8.

## Question 3

**Final answer: B**

Pre-training means initial large-scale training on a large text corpus using a self-supervised/next-token or masked-token objective.

Lecture source: pp. 3-7.

## Question 4

**Final answer: C**

Fine-tuning continues training a pre-trained model on narrower, task-specific or instruction data.

Lecture source: pp. 11-12.

## Question 5

**Final answer: A, B, C**

Bias can come from the pre-training data or from a biased base model inherited during transfer learning/fine-tuning.

Lecture source: pp. 15-17.

## Question 6

**Final answer: A, D**

Byte-Pair Encoding and WordPiece are standard tokenisation methods, and one/few-shot are emerging in-context capabilities of large models. The exam does not imply one-shot is better than few-shot or that RL is required.

Lecture source: p. 8.

## Question 7

**Final answer: C, D**

Modern scaling analysis states that smooth loss improvements depend on both model scale and data scale. Scaling model alone or data alone is less complete. The slide summary describes loss as a smooth function of parameter count and training-set size.

## Question 8

**Final answer: C**

Adding instructions to override prior instructions is a prompt-injection attack. Role-play jailbreak is a related jailbreak technique; here the direct instruction override makes C the more precise answer.

Lecture source: pp. 17-18.

## Question 9

**Final answer: A**

Self-attention creates a contextual representation for each token by weighting the relevance of every token in the sequence.

Lecture source: handout-09 pp. 12-17.

## Question 10

**Final answer: A**

RLHF uses human preference rankings to create a reward model and then fine-tune the language model toward helpful, harmless and honest outputs.

Lecture source: pp. 11-12.

## Question 11

**Final answer: A**

Hallucination is confident generation of information that is incorrect or unsupported.

## Question 12

**Final answer: A**

Higher temperature makes token sampling less concentrated and more random; lower temperature makes outputs more deterministic.

## Question 13

**Final answer: A**

Attention computes pairwise token relationships without an inherent sequential order, so positional information must be added explicitly.

Lecture source: handout-09 pp. 40-43.

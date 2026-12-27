# Amazon Applied Scientist Interview Questions and Rounds

This page covers the Applied Scientist loop at Amazon.

The Amazon applied scientist interview has one or two 60-minute technical phone screens and then a loop of four 55-minute interviews, according to Amazon's own interview guidance. Every interview includes Leadership Principle questions. The practice questions below are written by TensorTonic to match the usual format of each round, and they are not copies of questions Amazon has asked.

## What are the rounds in the Amazon applied scientist interview?

| Round | Length | What it tests |
| --- | --- | --- |
| Phone screen | One or two of 60 minutes | A mix of ML questions, a coding problem and Leadership Principles |
| Coding | 55 minutes | An algorithm problem in working code, with complexity and edge cases |
| ML breadth | 55 minutes | Classic ML, statistics and deep learning, asked quickly |
| Science depth | 55 minutes | One of your projects, down to the math and the business result |
| Science application or tech talk | 55 minutes | A business problem taken from data to launch, or a talk on your own work |
| Leadership Principles | Part of every interview | Two or three behavioral questions from each interviewer |

A Bar Raiser, a specially trained interviewer, takes part in the loop as an objective third party. Amazon says candidates hear back within five business days of the loop.

## What does the Amazon coding round ask?

The Amazon coding round asks a medium-level algorithm problem in working code, and you explain time and space complexity as you go. Common patterns are hash maps, heaps, sliding windows, intervals and graphs.

1. Some pairs of items must never be packed in the same box. Decide whether two boxes are enough for an order, and return the packing. Then return the conflict that makes it impossible.
2. Customers type return codes with one wrong character. Given a list of a million valid codes, find the codes each customer could have meant. Then handle two swapped characters.
3. Given monthly ratings for every product, return the products whose average rating fell three months in a row. Then do it as new ratings arrive one at a time.

Free problems that use the same techniques are [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for graphs, [Moving Median](https://www.tensortonic.com/problems/moving-median?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for windows and [Point-in-Time Feature Join](https://www.tensortonic.com/problems/point-in-time-feature-join?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for lookups by timestamp. The [Python Data Structures Sprint](https://www.tensortonic.com/assessments/ds-python-data-structures-sprint?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) is a timed warm-up.

## What does the Amazon ML breadth round ask?

The Amazon ML breadth round covers classic ML, statistics and deep learning with quick questions that go deeper until you reach the limit of what you know. You can also be asked to write a model you mention.

1. A model that predicts order counts sometimes predicts a negative number. Explain what that says about the model and how you would fix it, and then write one gradient step for Poisson regression.
2. Write a forecast that is a weighted average of past values with weights that shrink over time, and choose how fast they shrink using held-out data.
3. You remove the feature with the lowest importance and accuracy falls sharply. Explain how that can happen.
4. A model predicts house prices well in every city except one. Walk through what you would check, from the data to the model.

| Topic | Read | Practice |
| --- | --- | --- |
| Regression | [Regularization](https://www.tensortonic.com/ml-math/optimization/regularization?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Maximum likelihood](https://www.tensortonic.com/ml-math/statistics/maximum-likelihood-estimation?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Ridge Regression](https://www.tensortonic.com/problems/ridge-regression?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Logistic Regression Training Loop](https://www.tensortonic.com/problems/logistic-regression-training?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Trees and Bayes | [Machine learning from scratch](https://www.tensortonic.com/guides/machine-learning-from-scratch?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Decision Tree Best Split](https://www.tensortonic.com/problems/decision-tree-split?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Gaussian Naive Bayes](https://www.tensortonic.com/problems/gaussian-naive-bayes?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Clustering and PCA | [PCA](https://www.tensortonic.com/ml-math/linear-algebra/pca?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [K-Means Assignment Step](https://www.tensortonic.com/problems/k-means-assignment?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Silhouette Score](https://www.tensortonic.com/problems/silhouette-score?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Metrics | [Classification metrics](https://www.tensortonic.com/ml-design/classification-metrics?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [ROC Curve from Scores](https://www.tensortonic.com/problems/roc-curve?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Statistics | [t-test](https://www.tensortonic.com/ml-math/statistics/t-test?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [A/B Test on Conversion Rates](https://www.tensortonic.com/problems/ab-test-conversion-rates?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Bootstrap Mean and Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |

## What do Amazon teams that train large models ask?

Amazon teams that train large models can also ask about fine-tuning, attention and inference in PyTorch. Ask your recruiter which team you are meeting, because ads, retail and forecasting teams lean more on classic ML and statistics.

1. A team wants to swap a small fine-tuned model for a much larger general one that scores two points higher. Explain what you would ask before you agreed.
2. A model was fine-tuned on support chats and has become worse at everything else. Explain why that happens, and how you would have caught it before release.

Free problems are [Decode Attention with a KV Cache](https://www.tensortonic.com/problems/cs336-l10-kv-cache-decode-step?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Causal Grouped-Query Attention](https://www.tensortonic.com/problems/cs336-l03-causal-grouped-query-attention?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep). The lessons on [LoRA](https://www.tensortonic.com/llm-internals/lora?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [RLHF](https://www.tensortonic.com/llm-internals/rlhf?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) cover the ideas behind fine-tuning.

## What does the Amazon science application round ask?

The Amazon science application round gives you a business problem and questions every choice from the data to the launch. Start with the customer and the metric, and describe the simple rule you would beat first.

1. Recommend a shoe size to a customer, when sizes differ between brands and one account is often shared by a family.
2. Decide how many units of a brand-new product to buy when it has no sales history. Explain the cost of ordering too many and too few.

Free reading is the [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and the lessons on [when to use ML](https://www.tensortonic.com/ml-design/when-to-use-ml?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [baselines](https://www.tensortonic.com/ml-design/baselines?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [cold start](https://www.tensortonic.com/ml-design/cold-start?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## What does the Amazon science depth round ask?

The Amazon science depth round takes one of your projects and follows it down to the math. Pick a project where you can separate your own decisions from the team's.

1. Write the loss you trained with on the board, and explain each term and what happens without it.
2. What was the simplest approach that could have worked, and how close did it get?
3. Which claim in the project would a reviewer attack first, and how would you answer?

The guide on [how to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) covers the structure.

## How do Leadership Principles work in the Amazon interview?

Leadership Principle questions come up in every Amazon interview, and any of the 16 principles can be asked about. Amazon recommends the STAR method with metrics where they apply.

1. Tell me about a time you dropped an approach you had spent weeks on.
2. Tell me about a promise to a customer or colleague that became expensive to keep. What did you do?
3. Tell me about a cost that nobody was watching until you looked at it.
4. Tell me about a question you asked that changed the direction of a project.

Prepare a real story for each principle, since interviewers keep asking until they reach the part you did yourself.

## How long should you prepare for an Amazon applied scientist interview?

Four weeks at 10 to 15 hours a week is a workable plan for someone who already builds models.

| Week | Focus | What to do |
| --- | --- | --- |
| 1 | Coding and breadth | One timed algorithm problem a day, and the regression and metrics rows of the table above |
| 2 | Models by hand | The remaining rows, written from memory |
| 3 | Science application | Two practice cases, plus the attention problems if your team trains large models |
| 4 | Depth and principles | Your main project rehearsed with follow-ups, and one story for each principle with its numbers |

## Where can you read more?

The full guide is [Amazon applied scientist interview](https://www.tensortonic.com/guides/amazon-applied-scientist-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

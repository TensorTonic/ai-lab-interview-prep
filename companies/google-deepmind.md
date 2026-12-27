# Google DeepMind Interview Questions and Rounds

This page covers the Research Engineer and Research Scientist loops.

The Google DeepMind interview process usually starts with a 30-minute recruiter call, moves to technical interviews on coding, machine learning and math, and ends with final interviews with team leads and leadership. The practice questions below are written by TensorTonic to match the usual format of each round, and they are not copies of questions Google DeepMind has asked.

## What are the rounds in the Google DeepMind interview?

| Round | Role | What it tests |
| --- | --- | --- |
| Recruiter call | Both | Your background and why you applied, in about 30 minutes |
| Hiring manager screen | Both, in some loops | The role, your CV and sometimes a short research case answered aloud |
| Coding interviews | Research Engineer, usually two of 45 minutes. Research Scientist, often one session with a coding question | Algorithm problems with follow-up questions on tradeoffs |
| ML fundamentals and math | Both | Metrics, losses, optimizers, linear algebra and probability |
| ML system design | Research Engineer, in some loops | A design problem set by the team you would join |
| Take-home | Research Scientist, in some loops | An experiment run and written up in about three hours |
| Project deep dive or research talk | Both | Your own work and the reasoning behind each decision |
| Final interviews | Both | Team goals, culture, mission and values |

Loops differ between teams and offices, so ask your recruiter which rounds yours includes and who sets the design problem.

## What does the Google DeepMind coding interview ask?

The Google DeepMind coding interview asks one or two algorithm problems in 45 minutes, and much of the time goes to follow-up questions on tradeoffs. In some loops the code has to run in the editor, so practice writing complete programs.

1. Given a vocabulary of tokens and a piece of text, split the text into the fewest tokens from the vocabulary. Then count how many different splits exist. Then explain what you would change when the vocabulary has 100,000 entries.
2. Several machines each log the order in which they saw a set of events, and no machine saw all of them. Return one order that agrees with every log, or report that none exists. Then say whether that order is the only one possible.
3. Every row and every column of a large matrix is sorted. Find whether a value is present without reading the whole matrix. Then count how many values fall below a given number.

Free problems that use the same techniques are [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for dynamic programming and [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for graphs. The [Python Data Structures Sprint](https://www.tensortonic.com/assessments/ds-python-data-structures-sprint?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) is a timed 60-minute set of array, set, list and two-pointer problems that keeps your Python fast under a clock.

## What does the Google DeepMind ML fundamentals round ask?

The Google DeepMind ML fundamentals round asks short questions on machine learning and the math under it, such as precision and recall, optimizers, loss functions, eigenvalues and probability. Give the definition, the formula and one sentence on when it matters.

1. Two input features are on scales that differ by a factor of a thousand. Explain what this does to plain gradient descent and to Adam, and what you would do about it before training.
2. Two annotators label the same yes or no question independently, and each is right 80% of the time. They agree on an answer. Assuming both answers are equally common, work out how likely it is that they are right.
3. Show that a symmetric two by two matrix always has real eigenvalues, and explain what a negative eigenvalue of the Hessian tells you about a point on the loss surface.
4. A regression model predicts a mean and a variance for each input. Write down a loss that trains both, and explain how the model can lower that loss without predicting any better.

| Topic | Read | Practice |
| --- | --- | --- |
| Metrics and losses | [Classification metrics](https://www.tensortonic.com/ml-design/classification-metrics?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Cross-entropy](https://www.tensortonic.com/ml-math/information-theory/cross-entropy?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Compute Accuracy, Precision, Recall, F1](https://www.tensortonic.com/problems/classification-metrics?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Implement Cross-Entropy Loss](https://www.tensortonic.com/problems/cross-entropy-loss?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Optimizers | [Adaptive learning rates](https://www.tensortonic.com/ml-math/optimization/adaptive-rates?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Implement Adam Optimizer Step](https://www.tensortonic.com/problems/adam-optimizer?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Linear algebra | [Eigenvalues and eigenvectors](https://www.tensortonic.com/ml-math/linear-algebra/eigenvalue-eigenvector?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Calculate Eigenvalues of a Matrix](https://www.tensortonic.com/problems/eigenvalues?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Probability | [Bayes theorem](https://www.tensortonic.com/ml-math/probability/bayes-theorem?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [KL divergence](https://www.tensortonic.com/ml-math/information-theory/kl-divergence?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Implement KL Divergence](https://www.tensortonic.com/problems/kl-divergence?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |

## What does the Google DeepMind ML system design round ask?

The Google DeepMind ML system design round asks about a problem from the research area of the team you would join, and not every loop includes one. Define the goal and the metric first, then the data, a baseline, the model and the evaluation.

1. Design a system that forecasts rainfall for the next two hours from radar images, for use by an emergency service. Explain how you would compare it with the forecast the service uses today.
2. Design the data collection and the evaluation for a model that counts animals in camera photos taken in the wild, where most photos are empty and the cameras are moved every season.

Free reading is the [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and the lessons on [labels](https://www.tensortonic.com/ml-design/labels?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [baselines](https://www.tensortonic.com/ml-design/baselines?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## What do the Google DeepMind take-home and research case ask?

The Google DeepMind take-home, where a Research Scientist loop includes one, asks you to run an experiment and report the result in about three hours. The research case is a shorter version answered aloud in a few minutes, sometimes at the end of the hiring manager screen.

1. Take a small image dataset and swap 20% of the training labels for wrong ones. In three hours, find out whether label smoothing still helps, and write down before you start which result would change your mind.
2. Two published papers reach opposite conclusions about the same data augmentation. List the differences in setup you would check first, and describe the one experiment that would settle it.
3. A larger model beats a smaller one in every language except one. Describe in five minutes what you would check and the first experiment you would run.

Free reading is the lesson on [error analysis](https://www.tensortonic.com/ml-design/error-analysis?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep). [Bootstrap Mean and Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) practices putting an interval around a result.

## What do the Google DeepMind project and final rounds ask?

The project rounds go through your own work in detail, and the final rounds look at team goals, culture, mission and values. The question of why you want to work at Google DeepMind can come up in several rounds, so keep your answer specific and consistent.

1. Explain your main project to a researcher from another field in two minutes, and then to an expert in five.
2. Which decision in that project would you reverse today, and what evidence changed your mind?
3. What would have happened to the project if you had not been on it?
4. Which piece of Google DeepMind's work do you disagree with or have open questions about?
5. Which scientific problem do you think AI researchers pay too little attention to, and what would you want to build for it?

The company's candidate guide recommends the STAR method, numbers that show your impact, and saying plainly when you are not sure. The guide on [how to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) covers the structure.

If you are asked about training at scale, be ready to estimate where GPU memory goes. [Mixed-Precision Training Memory Accountant](https://www.tensortonic.com/problems/cs336-l02-training-memory-accountant?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) practices the arithmetic.

## Do you need JAX for a Google DeepMind interview?

The usual rounds do not appear to require JAX. If the team you are applying to works in it, [AdamW from Scratch](https://www.tensortonic.com/problems/jax-l05-adamw-from-scratch?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Batched Attention with vmap](https://www.tensortonic.com/problems/jax-l04-batched-attention-vmap?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) are free problems to start with.

## How long should you prepare for a Google DeepMind interview?

Six weeks is a workable plan if you already train models. Keep one timed algorithm problem going on most days throughout.

| Week | Focus | What to do |
| --- | --- | --- |
| 1 | Fundamentals | Work through the table of topics above and answer each question aloud |
| 2 | Algorithm coding | One or two timed problems a day in plain Python, written so that they run |
| 3 | Core ML code | Write cross-entropy, KL divergence and one Adam step from a blank file |
| 4 | Your role's round | Research Engineers practice system design, and Research Scientists do one three-hour experiment with a write-up |
| 5 | Your own work | Rehearse the project deep dive or the research talk with someone who asks hard questions |
| 6 | Final interviews | Practice your stories aloud and settle your answer to why Google DeepMind |

## Where can you read more?

The full guide is [How to prepare for a Google DeepMind interview](https://www.tensortonic.com/guides/google-deepmind-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep). Role guides cover the [Research Engineer](https://www.tensortonic.com/guides/google-deepmind-research-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Research Scientist](https://www.tensortonic.com/guides/google-deepmind-research-scientist-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) loops round by round.

# Google Machine Learning Engineer Interview Questions and Rounds

This page covers the Machine Learning Engineer loop at Google. Research roles at Google DeepMind have [their own page](google-deepmind.md).

The Google machine learning engineer interview starts with a recruiter call, moves to a 45-minute phone screen, and then to onsite interviews on coding, machine learning, ML system design and Googleyness and Leadership. The practice questions below are written by TensorTonic to match the usual format of each round, and they are not copies of questions Google has asked.

## What are the rounds in the Google machine learning engineer interview?

| Round | Length | What it tests |
| --- | --- | --- |
| Recruiter call | One or two short calls | Your background, the role and the teams that fit you |
| Google Hiring Assessment | Online, in some loops | Workstyle questions with no coding |
| Phone screen | 45 minutes | One algorithm problem and its follow-ups |
| Onsite coding | Two or three rounds of 45 minutes | Algorithm problems at the same bar as software engineering interviews |
| ML domain | 45 minutes | Quick questions on ML fundamentals, sometimes with a short piece of ML code |
| ML system design | 45 minutes | An ML system for a product with a very large number of users |
| Googleyness and Leadership | 45 minutes | How you work with others and handle unclear situations |

A hiring committee reviews all the interviews, and team matching follows. Google's hiring page says the process typically takes six to eight weeks, that there are no brain teasers, and that AI tools are not permitted during interviews.

## What do the Google coding rounds ask?

The Google coding rounds ask one algorithm problem in 45 minutes, followed by changes to the input or an added constraint. You often write in a shared editor that does not run your code, so practice checking it by hand.

1. Given a map of one-way streets and a starting point, find every junction you can drive to but cannot drive back from. Then find the smallest number of new streets that would fix all of them.
2. Given a page of text and a list of banned phrases, mask every match, including matches that overlap. Then make it fast enough for 10,000 phrases.
3. Build a collection that adds a number, removes a number and returns a random member, all in constant time. Then allow the same number to be stored more than once, with each copy equally likely.
4. Given the times at which one user loaded pages, group them into visits, where a gap of more than 30 minutes starts a new visit. Then do the same for a live stream that arrives slightly out of order.

Free problems that use the same techniques are [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [ETL Dependency Orchestration](https://www.tensortonic.com/problems/etl-dependency-orchestration?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for graphs, [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for dynamic programming and [Find Reusable Prefixes in a KV Trie](https://www.tensortonic.com/problems/cs336-l18-kv-prefix-trie?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for tries. The [Python Data Structures Sprint](https://www.tensortonic.com/assessments/ds-python-data-structures-sprint?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) is a timed warm-up.

## What does the Google ML domain round ask?

The Google ML domain round asks quick questions on ML fundamentals, and it sometimes goes deep on a topic you choose. Give a short correct answer first and expand when the interviewer asks why.

1. Two spam classifiers have exactly the same AUC, and one of them is much better to use in a product. Explain how that can happen.
2. Two features in a dataset are almost copies of each other. Explain what this does to the weights of a linear model, to the feature importance of a random forest, and to the predictions of both.
3. The word bank appears in sentences about rivers and about money. Explain how a transformer ends up with a different vector for each use, and how you would check that it does.
4. Your training data was collected in one country and the product launches in five. Explain what you would measure before launch and what you would do about a gap.

| Topic | Read | Practice |
| --- | --- | --- |
| Metrics | [Classification metrics](https://www.tensortonic.com/ml-design/classification-metrics?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Compute AUC](https://www.tensortonic.com/problems/auc?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Compute Accuracy, Precision, Recall, F1](https://www.tensortonic.com/problems/classification-metrics?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Generalization | [Regularization](https://www.tensortonic.com/ml-math/optimization/regularization?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Implement Dropout (Training Mode)](https://www.tensortonic.com/problems/dropout-training?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Text models | [Perplexity](https://www.tensortonic.com/ml-math/information-theory/perplexity?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Bigram Probabilities (Add-1 Smoothing)](https://www.tensortonic.com/problems/bigram-probabilities?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Naive Bayes Log-Likelihood (Bernoulli)](https://www.tensortonic.com/problems/naive-bayes-bernoulli?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Classic models in code | [Machine learning from scratch](https://www.tensortonic.com/guides/machine-learning-from-scratch?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Logistic Regression Training Loop](https://www.tensortonic.com/problems/logistic-regression-training?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |

## What does the Google ML system design round ask?

The Google ML system design round asks you to design an ML system for a large product in 45 minutes, from the goal and the labels through to serving and monitoring. Give rough numbers for traffic and latency before you choose a model.

1. Design a system that shows how busy a shop will be in each hour of the coming week. Explain what you would show for a shop with very little data.
2. Design a feature that suggests three short replies to an email, and explain when it should suggest nothing.
3. Design a system that finds businesses on a map that have closed for good, using signals from users and from the web.

Free reading is the [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and the lessons on [labels](https://www.tensortonic.com/ml-design/labels?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [retrieval and ranking](https://www.tensortonic.com/ml-design/retrieval-ranking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [monitoring](https://www.tensortonic.com/ml-design/monitoring?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep). [Data Drift Detection](https://www.tensortonic.com/problems/data-drift-detection?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) practices one monitoring check.

## What does the Googleyness and Leadership round ask?

The Googleyness and Leadership round asks for real stories about how you work with other people. Say what you did yourself, give the result and explain what you changed afterward.

1. Tell me about a time a quiet teammate had the best idea in the room. What did you do about it?
2. Tell me about a time you said no to a senior person. How did you say it, and what happened next?
3. Tell me about a decision where a team target and the interests of users pointed in different directions.

The guide on [how to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) helps with the level of technical detail.

## How long should you prepare for a Google machine learning engineer interview?

Four weeks at 10 to 15 hours a week is a workable plan for someone who already builds ML models. Coding rounds make up most of the loop, so keep solving one timed problem a day until the end.

| Week | Focus | What to do |
| --- | --- | --- |
| 1 | Algorithms | Two timed problems a day on graphs, dynamic programming and strings, each with a follow-up you invent |
| 2 | Onsite coding and fundamentals | Keep the timed problems and add the metrics and generalization rows of the table above |
| 3 | ML domain | Do the text models and classic models rows, and answer the ML domain questions aloud |
| 4 | Design and stories | Two timed designs, and six stories practiced aloud |

## Where can you read more?

The full guide is [Google machine learning engineer interview](https://www.tensortonic.com/guides/google-machine-learning-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

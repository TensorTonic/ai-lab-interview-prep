# Microsoft Data and Applied Scientist Interview Questions and Rounds

This page covers the Data and Applied Scientist loop at Microsoft.

The Microsoft Data and Applied Scientist interview usually starts with a recruiter or hiring manager screen, moves to a technical screen or an online assessment, and ends with a loop of three to five interviews of 45 to 60 minutes each. The practice questions below are written by TensorTonic to match the usual format of each round, and they are not copies of questions Microsoft has asked.

## What are the rounds in the Microsoft Data and Applied Scientist interview?

| Round | Length | What it tests |
| --- | --- | --- |
| Recruiter or hiring manager screen | 30 to 60 minutes | Your background, sometimes with quick ML questions |
| Technical screen or online assessment | 45 minutes to about three hours | Live coding, or a notebook task on some data science teams |
| Coding and ML coding | 45 to 60 minutes a round | Algorithm problems, and classic models written from scratch |
| Statistics and experiments | 45 to 60 minutes | Hypothesis tests, regression and A/B tests |
| ML design | 45 to 60 minutes | An ML system for a product close to what Microsoft builds |
| Project deep dive and behavioral | 45 to 60 minutes | Your own work, growth mindset and customer focus |
| Final round with a senior manager | In some loops | A mix of design, experiments and your strengths |

One interview often mixes several of these topics, and most of them include some coding. Teams differ a lot, so ask your recruiter whether to expect a notebook task or live coding.

## What does the Microsoft coding round ask?

The Microsoft coding round asks one or two algorithm problems in about an hour, usually in plain Python and often phrased around everyday products. Write the simple version first and test it on an edge case.

1. Spreadsheet columns are named A to Z, then AA, AB and so on. Turn a column name into its number, and then turn a number back into its name.
2. A document has thousands of saved versions. Find the first version that contains a given sentence while opening as few versions as possible. Then explain what goes wrong if the sentence was removed and added back.
3. Emails arrive as a list of message IDs, each with the ID it replies to. Rebuild every thread in order, and decide what to do with a reply whose parent is missing.

Free problems that use the same techniques are [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for dynamic programming, [Moving Median](https://www.tensortonic.com/problems/moving-median?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for sliding windows and [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for graphs.

## What does the Microsoft ML coding round ask?

The Microsoft ML coding round asks you to write a classic model or layer without library model classes, and then extends it. Check your shapes on a tiny input before you run a full example.

1. Write a regression that fits a separate line for every prediction, giving nearby training points more weight. Then explain how the width of the neighborhood changes the result.
2. Write a text classifier that averages word vectors and applies one linear layer. Then handle documents of different lengths in the same batch.
3. Write a classifier that assigns each example to the class with the nearest average. Then update the averages as labeled examples arrive one at a time.

Free problems for this round are [Linear Regression Closed Form](https://www.tensortonic.com/problems/linear-regression-closed-form?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Logistic Regression Training Loop](https://www.tensortonic.com/problems/logistic-regression-training?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [K-Means Assignment Step](https://www.tensortonic.com/problems/k-means-assignment?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Numerically Stable Softmax](https://www.tensortonic.com/problems/softmax-function?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Implement Causal Masking for Attention](https://www.tensortonic.com/problems/causal-masking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## What statistics and experiment questions does Microsoft ask?

Microsoft asks about hypothesis tests, the central limit theorem, regression and how to read an A/B test. Explain the assumption behind a method as well as the formula.

1. The average session gets longer after a change while the median session gets shorter. Explain how both can be true and which one you would report.
2. A survey of 400 users finds that 62% are happy with a feature. Work out a rough range for the true share, and give one reason why the truth could still be outside it.
3. A feature is tested for one week in December and wins. Explain what you would want to know before launching it to everyone in March.
4. A test shows no effect overall, and one country out of 20 shows a clear win. Explain what you would tell the team in that country.

| Topic | Read | Practice |
| --- | --- | --- |
| Tests and intervals | [Hypothesis testing](https://www.tensortonic.com/ml-math/statistics/hypothesis-testing?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Central limit theorem](https://www.tensortonic.com/ml-math/statistics/central-limit-theorem?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [One-Sample t-Test](https://www.tensortonic.com/problems/t-test-one-sample?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Bootstrap Mean and Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Experiments | [A/B testing](https://www.tensortonic.com/ml-math/statistics/ab-testing?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Type I and type II errors](https://www.tensortonic.com/ml-math/statistics/type-one-vs-two?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [A/B Test on Conversion Rates](https://www.tensortonic.com/problems/ab-test-conversion-rates?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Data cleaning | [Leakage](https://www.tensortonic.com/ml-design/leakage?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Impute Missing Values](https://www.tensortonic.com/problems/impute-missing?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [ETL Deduplication](https://www.tensortonic.com/problems/etl-deduplication?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Winsorize Data by Percentile](https://www.tensortonic.com/problems/winsorization?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |

## What does the Microsoft data analysis task ask?

The Microsoft data analysis task, used mainly by data science teams, gives you a raw dataset to clean, explore and model in a notebook. Write a short note at each step saying what you found and what you decided.

1. Take a public dataset of support tickets where people typed the category by hand. Clean the categories, find the three problems that are growing fastest, and write a half-page summary for the head of support.

## What does the Microsoft ML design round ask?

The Microsoft ML design round asks for an ML system for a product close to what Microsoft builds. Begin with the goal and the metric, propose a simple baseline, and finish with a test plan and what you would monitor.

1. Design a spreadsheet feature that suggests a formula after a person fills in two or three example cells. Explain how you would measure a suggestion that looks right and is wrong.
2. Design a system that predicts which cloud servers will fail in the next day so that work can be moved off them first.
3. Design a system that flags a sign-in that is probably not the account owner, and decide what the person sees when it is wrong.

Free reading is the [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and the lessons on [evaluating generated answers](https://www.tensortonic.com/ml-design/generative-evaluation?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [monitoring](https://www.tensortonic.com/ml-design/monitoring?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [adversaries](https://www.tensortonic.com/ml-design/adversaries?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## What do the Microsoft project and behavioral rounds ask?

The Microsoft project round follows one project or paper into the details, and the behavioral questions draw on growth mindset, working as One Microsoft, and the values of respect, integrity and accountability.

1. Which part of your project would you remove to show that the rest still works, and what do you expect to happen?
2. Tell me about a skill you were bad at two years ago and are good at now.
3. Tell me about a time another team's work made yours better, and how you made sure they got credit.
4. Tell me about a time a customer used what you built in a way you did not expect.

Microsoft's interview tips recommend ending each story with a reflection on what you learned. The guide on [how to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) helps with the project part.

## How long should you prepare for a Microsoft Data and Applied Scientist interview?

Four weeks at 10 to 15 hours a week is a workable plan for someone who writes Python daily and knows classic ML.

| Week | Focus | What to do |
| --- | --- | --- |
| 1 | Coding | Two timed algorithm problems every other day, and the first two ML coding questions above |
| 2 | Statistics and data | The table of topics above and one notebook analysis of a public dataset |
| 3 | Models by hand | The free ML coding problems, each written without notes |
| 4 | Design and stories | Two timed designs, your project explained aloud and four stories |

## Where can you read more?

The full guide is [Microsoft Data and Applied Scientist interview](https://www.tensortonic.com/guides/microsoft-data-and-applied-scientist-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

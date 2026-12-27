# Meta Machine Learning Engineer Interview Questions and Rounds

This page covers the Machine Learning Engineer loop at Meta.

The Meta machine learning engineer interview usually has a recruiter call, a 45-minute coding screen and a final loop of two coding interviews, one or two ML system design interviews and one behavioral interview. The practice questions below are written by TensorTonic to match the usual format of each round, and they are not copies of questions Meta has asked.

## What are the rounds in the Meta machine learning engineer interview?

| Round | Length | What it tests |
| --- | --- | --- |
| Recruiter call | A short call | Your background, the role and the format of your loop |
| Coding screen | 45 minutes | Two algorithm problems, explained aloud |
| Onsite coding | Two rounds of about 45 minutes or more | More algorithm problems, and in many loops one AI-assisted round on an existing codebase |
| ML system design | One or two rounds of 45 minutes | Ranking, recommendations, ads or integrity systems from the goal to serving |
| Behavioral | 45 minutes | Conflict, feedback, ambiguity, results and communication |

Senior loops are more likely to have a second design round. Ask your recruiter which coding round is the AI-assisted one and what the assistant is allowed to do.

## What do the Meta coding rounds ask?

The Meta coding rounds usually ask two algorithm problems in 45 minutes, so you have about 20 minutes for each. The shared editor is usually not set up to run your code, so explain your approach, state the complexity and trace a small example by hand.

1. Two friends each have a sorted list of the places they have saved. Return the places both saved, in order. Then handle the case where one list is a thousand times longer than the other.
2. Two numbers are too large for any integer type and arrive as strings of digits. Return their product as a string.
3. A set of folders is stored as a tree. Print the folders in the order a file browser shows them, indented by depth. Then replace every folder that has more than five children with one line that shows a count.
4. Given one number for each day, return for every day the product of all the other days without using division. Then handle days whose number is zero.

Free problems that use the same techniques are [Trace a Reachable Expression Graph](https://www.tensortonic.com/problems/autograd-l02-trace-reachable-graph?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for graph traversal, [Find Reusable Prefixes in a KV Trie](https://www.tensortonic.com/problems/cs336-l18-kv-prefix-trie?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for tries, [Top-K Recommendations](https://www.tensortonic.com/problems/top-k-recommendations?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for ordering by a score and [Point-in-Time Feature Join](https://www.tensortonic.com/problems/point-in-time-feature-join?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for lookups by timestamp. The [Python Data Structures Sprint](https://www.tensortonic.com/assessments/ds-python-data-structures-sprint?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) is a timed warm-up.

## What does the Meta AI-assisted coding round ask?

The Meta AI-assisted coding round gives you an existing codebase and an assistant, and it looks at how you read the code, plan the change, check what the assistant writes and test the result.

1. Take an open-source project you have never read, with a few hundred lines of code. In 45 minutes, add one small feature and a test for it with an assistant, and write down each suggestion you rejected and why.
2. The assistant returns a solution that passes every test you were given and is far too slow on large input. Explain how you would notice, and what you would ask for next.

The guide on [AI-assisted coding interviews](https://www.tensortonic.com/guides/ai-assisted-coding-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) covers how to structure the session.

## What does the Meta ML system design round ask?

The Meta ML system design round asks for a full ML system in 45 minutes, and most prompts are about ranking, recommendations, ads or integrity. Turn the product goal into a prediction target first, then cover the data, the features, the model, the evaluation and the launch.

1. Design the ordering of comments under a post that has 50,000 of them. Explain what you are optimizing for and how you would stop early comments from winning by default.
2. Design the ranking for a marketplace where every item can be sold only once. Explain how you keep items that are already sold, or about to be sold, from filling the page.
3. Design a system that warns people about scam messages from someone they have never talked to, when you cannot read the text of the messages.
4. A new ranking model raises the time people spend in the app and lowers the number of people who post. Decide whether to launch it, and say what else you would need to know.

| Topic | Read | Practice |
| --- | --- | --- |
| Framing the problem | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Labels](https://www.tensortonic.com/ml-design/labels?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Retrieval and ranking | [Retrieval and ranking pipelines](https://www.tensortonic.com/ml-design/retrieval-ranking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Embeddings](https://www.tensortonic.com/ml-design/embeddings?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Implement Cosine Similarity](https://www.tensortonic.com/problems/cosine-similarity?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Hit Rate at K](https://www.tensortonic.com/problems/hit-rate-at-k?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Ranking metrics | [Ranking metrics](https://www.tensortonic.com/ml-design/ranking-metrics?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [NDCG](https://www.tensortonic.com/problems/ndcg?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Compute AUC](https://www.tensortonic.com/problems/auc?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Ads and integrity | [Sampling](https://www.tensortonic.com/ml-design/sampling?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Adversaries](https://www.tensortonic.com/ml-design/adversaries?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Recalibrate Probabilities After Negative Downsampling](https://www.tensortonic.com/problems/recalibrate-after-downsampling?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Choose a Threshold Under a Precision Constraint](https://www.tensortonic.com/problems/threshold-under-precision-constraint?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Launch decisions | [Feedback loops](https://www.tensortonic.com/ml-design/feedback-loops?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Experiments](https://www.tensortonic.com/ml-design/experiments?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [A/B Test on Conversion Rates](https://www.tensortonic.com/problems/ab-test-conversion-rates?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |

## What does the Meta behavioral interview ask?

The Meta behavioral interview asks for specific stories about resolving conflict, growing from feedback, working with unclear goals, driving results and communicating clearly. Prepare one story from your ML work for each area.

1. Tell me about a technical argument in which you turned out to be wrong. How did the conversation end?
2. Which habit did you have to unlearn after you joined a new team, and who helped you see it?
3. Tell me about a project you started before anyone could say what success looked like.
4. Tell me about a time you stopped work on something other people still wanted.

Keep each story to about two minutes before follow-ups. The guide on [how to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) helps with structure.

## How long should you prepare for a Meta machine learning engineer interview?

Four weeks at 10 to 15 hours a week is a workable plan for someone who writes Python every day. The coding screen comes first, so give it the first week and keep two timed problems going every week after that.

| Week | Focus | What to do |
| --- | --- | --- |
| 1 | Coding speed | Pairs of problems against a 45-minute timer, explained aloud |
| 2 | Ranking ideas | The retrieval, ranking metrics and ads rows of the table above |
| 3 | ML system design | One timed design aloud every other day |
| 4 | Remaining rounds | The AI-assisted exercise above, five stories aloud and one full practice loop |

## Where can you read more?

The full guide is [Meta machine learning engineer interview](https://www.tensortonic.com/guides/meta-machine-learning-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

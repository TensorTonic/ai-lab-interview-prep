# OpenAI Interview Questions and Rounds

This page covers the Research Engineer and Forward Deployed Engineer loops.

The OpenAI interview process usually starts with an intro call, moves to one or more technical screens or a take-home, and ends with final interviews of four to six hours with four to six people. The practice questions below are written by TensorTonic to match the usual format of each round, and they are not copies of questions OpenAI has asked.

## What are the rounds in the OpenAI interview?

| Round | Role | What it tests |
| --- | --- | --- |
| Intro call | Both | Your experience, motivations and goals, and why OpenAI |
| Practical coding screen | Research Engineer | A build that grows in levels with tests that must pass |
| ML coding screen and notebook round | Research Engineer | Implementing or fixing model code in NumPy or PyTorch |
| PyTorch debugging | Research Engineer | Finding why a training run or a model gives wrong results |
| Applied statistics | Research Engineer | Whether an eval score or a model comparison can be trusted |
| Take-home build and review | Forward Deployed Engineer | An app on the OpenAI API, then a review of retrieval, scale, retries and evals |
| Customer solution design | Forward Deployed Engineer | Scoping a customer problem with discovery questions before designing |
| Presentation or deep dive | Research Engineer | A project you choose, explained in depth |
| Behavioral and values | Both | Mission fit and how you update on evidence |

OpenAI says its rules on AI tools change from round to round. Ask your recruiter which rounds allow them, and practice the coding rounds without assistance so you are ready either way.

## What does the OpenAI practical coding screen ask?

The OpenAI practical coding screen asks you to build something that grows in levels over 60 minutes, with tests that must pass at each level. It is closer to everyday engineering than a classic puzzle, and common shapes are an iterator or a time-based store.

1. Build a text buffer with a cursor that supports inserting text, deleting backward and moving the cursor. Then add undo and redo for every edit. Then add a selection that can be copied and pasted at the cursor.
2. Build an autocomplete index that stores words with counts and returns the most frequent words for a prefix. Then let a count change or a word be removed while the results stay correct. Then return words that are one typo away from the prefix.
3. Build a package installer that installs a package after everything it depends on, in a valid order. Then refuse an install that would create a circular dependency. Then add an uninstall that removes a dependency only when nothing else needs it.

The [Python Data Structures Sprint](https://www.tensortonic.com/assessments/ds-python-data-structures-sprint?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) is a different kind of test, a timed 60-minute set of array, set, list and two-pointer problems. It does not have the growing-levels format, but it keeps your Python fast under a clock.

## What does the OpenAI ML coding round ask?

The OpenAI ML coding round asks you to implement or fix model code in NumPy or PyTorch, often in a notebook that is already set up.

1. Write causal self-attention for a batch of sequences, and show with a test that changing a later token does not change an earlier output.
2. Show that accumulating gradients over four small batches gives the same update as one batch four times the size, and explain what breaks that equality.
3. Write a learning rate schedule with a linear warmup and a linear decay, and plot the rate over the full run.
4. Write grouped-query attention, where several query heads share one key and value head, and explain what it saves at inference time.

Free problems on the same ideas are [Implement Causal Masking for Attention](https://www.tensortonic.com/problems/causal-masking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Gradient Accumulation Equivalence](https://www.tensortonic.com/problems/cs336-l02-gradient-accumulation-step?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Warmup + Linear Decay LR Schedule](https://www.tensortonic.com/problems/warmup-decay-lr?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Causal Grouped-Query Attention](https://www.tensortonic.com/problems/cs336-l03-causal-grouped-query-attention?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## What does the OpenAI PyTorch debugging round ask?

The OpenAI PyTorch debugging round gives you a training run or a model that produces wrong results and asks you to find out why.

1. A fine-tuned model scores worse than the base model it started from after one epoch. List the checks you would run in order, starting with the cheapest.
2. A training run on a GPU is five times slower than you expected. Explain how you would find out whether the data loading, the model or the logging is the slow part.
3. Validation accuracy is much higher than test accuracy on data from the same source. Explain how you would look for leakage.
4. A model gives different outputs for the same input in evaluation. Name the usual causes and how you would confirm each one.

The best free reading for this round is the guide on [why a training loss is not decreasing](https://www.tensortonic.com/guides/training-loss-not-decreasing?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), which starts from the shape of the loss curve and gives the likely causes and a first check for each.

## What does the OpenAI applied statistics round ask?

The OpenAI applied statistics round asks whether an eval score or a comparison between two models can be trusted.

1. A new model wins 216 of 400 side-by-side comparisons judged by people. Explain whether that is more than chance and how you would check.
2. Compute a bootstrap confidence interval for a mean eval score, and explain what the interval does and does not tell you.
3. An eval is graded by a model judge that agrees with human graders on 85% of answers. Explain how that changes the score you report and how you would correct for it.
4. Two models both score 97% on an eval. Explain what that tells you about the eval and what you would do next.
5. Half of the questions in an eval were written from the same 20 source documents. Explain why a standard confidence interval is too narrow here.

Free practice is [Bootstrap Mean and Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), the [One-Sample t-Test](https://www.tensortonic.com/problems/t-test-one-sample?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), and the lessons on [confidence intervals](https://www.tensortonic.com/ml-math/statistics/confidence-interval?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [hypothesis testing](https://www.tensortonic.com/ml-math/statistics/hypothesis-testing?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## What does the OpenAI Forward Deployed Engineer take-home ask?

The OpenAI Forward Deployed Engineer take-home asks you to build an application on the OpenAI API in about five hours and record a walkthrough. A 60-minute review afterward probes your choices.

1. Build an assistant that answers questions about a spreadsheet of sales data by writing and running queries. Be ready to show how you checked its answers against ones you worked out by hand.
2. Explain what one request costs in your build and how you would cut that cost in half.
3. Explain what your build does when a user uploads a scanned file or a file in another language.
4. Explain which data you would log from each request and which data you must never log.

The review can also probe chunking and retrieval choices, and free practice for those is the [Build RAG From Scratch project](https://www.tensortonic.com/projects/rag-from-scratch?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Text Chunking for RAG](https://www.tensortonic.com/problems/text-chunking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Implement BM25 Ranking](https://www.tensortonic.com/problems/bm25?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Implement Cosine Similarity](https://www.tensortonic.com/problems/cosine-similarity?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Precision and Recall at K](https://www.tensortonic.com/problems/precision-recall-at-k?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep). The [RAG lesson](https://www.tensortonic.com/llm-internals/rag?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) covers the ideas behind them.

## What does the OpenAI customer solution design round ask?

The OpenAI customer solution design round gives you a customer problem and expects discovery questions before any design.

1. A hospital wants first drafts of discharge summaries written from clinicians' notes. List the questions you would ask before designing anything, and then sketch the system.
2. A travel company wants a voice assistant that rebooks customers after a cancelled flight. Compare a fully automated flow with one that hands off to a person on cost, risk and customer wait time.
3. Three months after launch, a customer says usage of the assistant has dropped by half. Explain what you would look at first and who you would talk to.

Free reading is the [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), the [LLM serving lesson](https://www.tensortonic.com/ml-design/llm-serving?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and the lesson on [evaluating generated answers](https://www.tensortonic.com/ml-design/generative-evaluation?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## What behavioral and values questions does OpenAI ask?

OpenAI's behavioral questions center on why you want to work there, how you relate to the Charter, and how you change your mind when the evidence changes. OpenAI's interview guide recommends reading the Charter and recent blog posts tied to your team.

1. Why do you want to work at OpenAI, and why on this team?
2. Which part of the Charter matters most to you, and why?
3. Tell me about a time you changed your mind quickly because new evidence came in.
4. How should a lab weigh shipping quickly against safety, and which concrete mechanisms would you use?
5. For Forward Deployed Engineer candidates, tell me about a time a customer wanted something you thought was the wrong solution.

Know the mission, the four principles and the assist clause well enough to explain them in your own words. Prepare four or five stories and say them aloud before the round.

## How long should you prepare for an OpenAI interview?

Four weeks is enough for most candidates who already do the work the role describes.

| Week | Focus | What to do |
| --- | --- | --- |
| 1 | The loop and the mission | Ask your recruiter for the round list and the AI tool rules, read the Charter, and draft your answer to why OpenAI |
| 2 | The technical core of your role | Research Engineers do the ML coding and debugging questions above, and Forward Deployed Engineers do the RAG project and the retrieval problems |
| 3 | The second technical round | Research Engineers do the practical builds and the statistics questions, and Forward Deployed Engineers practice two customer designs aloud |
| 4 | Spoken rounds and timed retakes | Give your project talk twice to a friend, say your stories aloud, and repeat week two under a timer without notes |

## Where can you read more?

The full guide is [How to prepare for an OpenAI interview](https://www.tensortonic.com/guides/openai-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep). Role guides cover the [Research Engineer](https://www.tensortonic.com/guides/openai-research-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Forward Deployed Engineer](https://www.tensortonic.com/guides/openai-forward-deployed-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) loops round by round.

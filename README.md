![AI Lab Interview Prep](images/banner.svg)

<div align="center">

# AI Lab Interview Prep

![Questions](https://img.shields.io/badge/questions-165-1fc16b) ![Companies](https://img.shields.io/badge/companies-9-1fc16b) ![License](https://img.shields.io/badge/license-MIT-lightgrey)

</div>

This repository explains how machine learning interviews work at Anthropic, OpenAI, Google DeepMind, DeepSeek, Google, Meta, Apple, Amazon and Microsoft, round by round. It has 165 practice questions across the nine companies, and each round links to free reading and, where a matching one exists, free practice problems.

Each company has its own page that lists the rounds in order, says what each round tests and gives practice questions you can attempt under a timer. The practice questions are written by TensorTonic to match the usual format of each round, and they are not copies of questions that any company has asked.

![The rounds](images/roadmap.svg)

## Table of Contents

- [Who this is for](#who-this-is-for)
- [How to use this repository](#how-to-use-this-repository)
- [Anthropic](#anthropic)
- [OpenAI](#openai)
- [Google DeepMind](#google-deepmind)
- [DeepSeek](#deepseek)
- [Google](#google)
- [Meta](#meta)
- [Apple](#apple)
- [Amazon](#amazon)
- [Microsoft](#microsoft)
- [What the rounds have in common](#what-the-rounds-have-in-common)
- [What's next](#whats-next)

## Who this is for

This repository is for anyone with an interview coming up at an AI lab or on a machine learning team at a large tech company, or anyone deciding whether to apply to one.

- If you are **interviewing for a Research Engineer role**, start with the Anthropic, OpenAI and Google DeepMind pages, since the three labs test similar skills in different formats.
- If you are **interviewing for an Applied AI or Forward Deployed role**, focus on the prompt, take-home and customer design rounds, where you are judged on tradeoffs more than on algorithms.
- If you are **interviewing for a Machine Learning Engineer role**, read the Google, Meta and Apple pages, where algorithm problems and ML system design carry much of the loop.
- If you are **interviewing for an Applied Scientist or Data Scientist role**, read the Amazon and Microsoft pages, which add statistics, classic ML and behavioral questions.
- If you are **a software engineer moving toward AI labs**, start with the practical coding rounds on the Anthropic and OpenAI pages, which are closer to everyday engineering than to puzzle solving.

You need working Python for the coding rounds, and PyTorch helps in the rounds that ask for model code.

## How to use this repository

Ask your recruiter which rounds your loop includes before you plan anything, because loops change between teams, levels and months. Then open the company page, find those rounds and work through the practice questions for each one under a timer.

Each round has a Read column and a Practice column. A problem is listed under Practice only when it asks for the same kind of work as the round, so some rounds have reading and no practice problem. Spend the rest of your time on what no question list can prepare for you, which is your own project story and your own view of the company's mission.

## Anthropic

The Anthropic interview usually starts with a written application and a recruiter call, moves through a 90-minute coding assessment and a live coding or role-specific round, and ends with an onsite and a values round. The [Anthropic page](companies/anthropic.md) has 20 practice questions and a six-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding assessment | A small system built from a written spec in four levels, in 90 minutes | [Anthropic interview guide](https://www.tensortonic.com/guides/anthropic-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Live coding | About 60 minutes of Python while the interviewer adds scale, expiry rules and thread safety | [Anthropic interview guide](https://www.tensortonic.com/guides/anthropic-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Research Engineer rounds | Short notebook rounds built around language models, such as attention written by hand | [Attention in LLMs](https://www.tensortonic.com/llm-internals/attention-mechanism?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Implement Causal Masking for Attention](https://www.tensortonic.com/problems/causal-masking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Decode Attention with a KV Cache](https://www.tensortonic.com/problems/cs336-l10-kv-cache-decode-step?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Performance Engineer take-home | Optimizing a kernel on a simulated machine, scored in cycles | [FlashAttention Explained](https://www.tensortonic.com/llm-internals/flash-attention?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Measure Kernel Timeline Utilization](https://www.tensortonic.com/problems/cs336-l18-kernel-timeline-utilization?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [GPU Occupancy Calculator](https://www.tensortonic.com/problems/cs336-l05-gpu-occupancy-calculator?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Applied AI Engineer rounds | A timed prompt engineering assessment, then interviews on an LLM system you shipped | [Retrieval-Augmented Generation Explained](https://www.tensortonic.com/llm-internals/rag?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Build RAG From Scratch](https://www.tensortonic.com/projects/rag-from-scratch?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Build an MCP Server From Scratch](https://www.tensortonic.com/projects/mcp-server-from-scratch?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Onsite system design | A design round where the numbers drive the design | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [LLM serving and RAG](https://www.tensortonic.com/ml-design/llm-serving?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Scale and latency estimates](https://www.tensortonic.com/ml-design/scale-and-latency?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Plan KV-Cache Capacity](https://www.tensortonic.com/problems/cs336-l10-kv-cache-capacity-planner?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Onsite project presentation | About 15 minutes on one project, with deep follow-ups | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Values round | Your view of AI risk, disagreements and decisions that tested your values | | |

## OpenAI

The OpenAI interview usually starts with an intro call, moves to one or more technical screens or a take-home, and ends with final interviews of four to six hours. The [OpenAI page](companies/openai.md) has 28 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Practical coding screen | A build that grows in levels over 60 minutes, with tests that must pass | [OpenAI interview guide](https://www.tensortonic.com/guides/openai-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| ML coding | Implementing or fixing model code in NumPy or PyTorch | [Attention in LLMs](https://www.tensortonic.com/llm-internals/attention-mechanism?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Implement Causal Masking for Attention](https://www.tensortonic.com/problems/causal-masking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Gradient Accumulation Equivalence](https://www.tensortonic.com/problems/cs336-l02-gradient-accumulation-step?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Causal Grouped-Query Attention](https://www.tensortonic.com/problems/cs336-l03-causal-grouped-query-attention?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| PyTorch debugging | Finding why a training run or a model gives wrong results | [Training Loss Not Decreasing](https://www.tensortonic.com/guides/training-loss-not-decreasing?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Applied statistics | Whether an eval score or a model comparison can be trusted | [Confidence intervals](https://www.tensortonic.com/ml-math/statistics/confidence-interval?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Hypothesis testing](https://www.tensortonic.com/ml-math/statistics/hypothesis-testing?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Bootstrap Mean and Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [One-Sample t-Test](https://www.tensortonic.com/problems/t-test-one-sample?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Forward Deployed take-home | An app built on the OpenAI API, then a review of your retrieval, scale and eval choices | [Retrieval-Augmented Generation Explained](https://www.tensortonic.com/llm-internals/rag?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Build RAG From Scratch](https://www.tensortonic.com/projects/rag-from-scratch?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Text Chunking for RAG](https://www.tensortonic.com/problems/text-chunking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Precision and Recall at K](https://www.tensortonic.com/problems/precision-recall-at-k?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Customer solution design | A customer problem that needs discovery questions before any design | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Evaluating generated answers](https://www.tensortonic.com/ml-design/generative-evaluation?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Behavioral and values | Why OpenAI, the Charter and how you change your mind on new evidence | | |

## Google DeepMind

The Google DeepMind interview usually starts with a 30-minute recruiter call, moves to technical interviews on coding, machine learning and math, and ends with team leads and leadership. The [Google DeepMind page](companies/google-deepmind.md) covers the Research Engineer and Research Scientist loops, with 17 practice questions and a six-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | Algorithm problems in 45 minutes, with follow-ups on tradeoffs | [Google DeepMind interview guide](https://www.tensortonic.com/guides/google-deepmind-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| ML fundamentals and math | Short questions on metrics, losses, optimizers, linear algebra and probability | [Adaptive learning rates](https://www.tensortonic.com/ml-math/optimization/adaptive-rates?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Eigenvalues and eigenvectors](https://www.tensortonic.com/ml-math/linear-algebra/eigenvalue-eigenvector?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Implement Adam Optimizer Step](https://www.tensortonic.com/problems/adam-optimizer?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Implement KL Divergence](https://www.tensortonic.com/problems/kl-divergence?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| ML system design | A design problem set by the team, in some loops | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Take-home or research case | An experiment to run or reason through, in some Research Scientist loops | [Error analysis](https://www.tensortonic.com/ml-design/error-analysis?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Bootstrap Mean and Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Project and final rounds | Your own work, team goals and mission | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |

## DeepSeek

The DeepSeek interview usually starts with a two-hour written test for LLM Researchers or a technical round on GPUs and training systems for AI Infra Engineers, and then adds coding rounds and a long project discussion. The [DeepSeek page](companies/deepseek.md) has 18 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Written test | Model code and derivations from scratch, for LLM Researchers | [RoPE](https://www.tensortonic.com/llm-internals/rope?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [GRPO](https://www.tensortonic.com/llm-internals/grpo?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [RMSNorm Forward Pass](https://www.tensortonic.com/problems/cs336-l03-rmsnorm-forward?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Implement the DPO Loss](https://www.tensortonic.com/problems/cs336-l15-direct-preference-optimization-loss?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Technical interview | Language model fundamentals and your projects | [Mixture of experts](https://www.tensortonic.com/llm-internals/mixture-of-experts?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Top-k MoE Router with Load Statistics](https://www.tensortonic.com/problems/cs336-l04-topk-moe-router?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Coding | Algorithm problems in code that must run | [DeepSeek interview guide](https://www.tensortonic.com/guides/deepseek-llm-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Find Reusable Prefixes in a KV Trie](https://www.tensortonic.com/problems/cs336-l18-kv-prefix-trie?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| GPU and systems | Attention kernels, memory and multi-GPU training, for AI Infra Engineers | [FlashAttention Explained](https://www.tensortonic.com/llm-internals/flash-attention?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Account for ZeRO Memory by Stage](https://www.tensortonic.com/problems/cs336-l08-zero-memory-accounting?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Measure Pipeline Bubble Utilization](https://www.tensortonic.com/problems/cs336-l08-pipeline-bubble-utilization?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Project discussion | The reasoning behind your past work | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |

## Google

The Google machine learning engineer interview starts with a recruiter call, moves to a 45-minute phone screen, and then to an onsite on coding, machine learning, ML system design and Googleyness and Leadership. The [Google page](companies/google.md) has 14 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | One algorithm problem in 45 minutes, then changes to it | [Google interview guide](https://www.tensortonic.com/guides/google-machine-learning-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Find Reusable Prefixes in a KV Trie](https://www.tensortonic.com/problems/cs336-l18-kv-prefix-trie?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| ML domain | Quick questions on ML fundamentals, sometimes with a short piece of code | [Classification metrics](https://www.tensortonic.com/ml-design/classification-metrics?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Compute AUC](https://www.tensortonic.com/problems/auc?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Logistic Regression Training Loop](https://www.tensortonic.com/problems/logistic-regression-training?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| ML system design | An ML system for a very large product | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Retrieval and ranking pipelines](https://www.tensortonic.com/ml-design/retrieval-ranking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Data Drift Detection](https://www.tensortonic.com/problems/data-drift-detection?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Googleyness and Leadership | How you work with others and handle unclear situations | | |

## Meta

The Meta machine learning engineer interview usually has a recruiter call, a 45-minute coding screen and a final loop on coding, ML system design and behavioral questions. The [Meta page](companies/meta.md) has 14 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | Two algorithm problems in 45 minutes | [Meta interview guide](https://www.tensortonic.com/guides/meta-machine-learning-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Trace a Reachable Expression Graph](https://www.tensortonic.com/problems/autograd-l02-trace-reachable-graph?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Top-K Recommendations](https://www.tensortonic.com/problems/top-k-recommendations?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| AI-assisted coding | Changing an existing codebase with an assistant, in many loops | [AI-assisted coding interviews](https://www.tensortonic.com/guides/ai-assisted-coding-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| ML system design | Ranking, recommendations, ads or integrity systems | [Retrieval and ranking pipelines](https://www.tensortonic.com/ml-design/retrieval-ranking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Ranking metrics](https://www.tensortonic.com/ml-design/ranking-metrics?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [NDCG](https://www.tensortonic.com/problems/ndcg?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Recalibrate Probabilities After Negative Downsampling](https://www.tensortonic.com/problems/recalibrate-after-downsampling?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Behavioral | Conflict, feedback, ambiguity, results and communication | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |

## Apple

The Apple machine learning engineer interview usually starts with a recruiter call and a hiring manager screen, moves to a technical screen, and ends with a virtual onsite of four to seven interviews. Teams tend to run their own loops. The [Apple page](companies/apple.md) has 18 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | Algorithm problems, often set in a product story | [Apple interview guide](https://www.tensortonic.com/guides/apple-machine-learning-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Moving Median](https://www.tensortonic.com/problems/moving-median?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| ML fundamentals and ML coding | Core ML questions and classic algorithms written by hand | [BatchNorm, LayerNorm and RMSNorm](https://www.tensortonic.com/guides/batchnorm-vs-layernorm-vs-rmsnorm?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [2D Convolution (Image Filtering)](https://www.tensortonic.com/problems/conv2d-image-filtering?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Intersection over Union](https://www.tensortonic.com/problems/iou-bounding-box?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| On-device ML or LLMs | Phone limits, or language models inside a product, depending on the team | [Quantization](https://www.tensortonic.com/llm-internals/quantization?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Decode Attention with a KV Cache](https://www.tensortonic.com/problems/cs336-l10-kv-cache-decode-step?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| ML system design | A complete ML feature, often with a device constraint | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Latency](https://www.tensortonic.com/ml-design/latency?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Project and behavioral | One project in detail and how you work across teams | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |

## Amazon

The Amazon applied scientist interview has one or two 60-minute phone screens and then a loop of four 55-minute interviews, with Leadership Principle questions in every one. The [Amazon page](companies/amazon.md) has 18 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | A medium-level algorithm problem in working code | [Amazon interview guide](https://www.tensortonic.com/guides/amazon-applied-scientist-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Moving Median](https://www.tensortonic.com/problems/moving-median?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| ML breadth | Classic ML, statistics and deep learning, asked quickly | [Regularization](https://www.tensortonic.com/ml-math/optimization/regularization?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [PCA](https://www.tensortonic.com/ml-math/linear-algebra/pca?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Ridge Regression](https://www.tensortonic.com/problems/ridge-regression?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Decision Tree Best Split](https://www.tensortonic.com/problems/decision-tree-split?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Science application | A business problem from data to launch | [When to use ML](https://www.tensortonic.com/ml-design/when-to-use-ml?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Cold start](https://www.tensortonic.com/ml-design/cold-start?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Science depth | One project down to the math and the business result | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Leadership Principles | Two or three behavioral questions from each interviewer | | |

## Microsoft

The Microsoft Data and Applied Scientist interview usually starts with a recruiter or hiring manager screen, moves to a technical screen or an online assessment, and ends with a loop of three to five interviews. The [Microsoft page](companies/microsoft.md) has 18 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | One or two algorithm problems in plain Python | [Microsoft interview guide](https://www.tensortonic.com/guides/microsoft-data-and-applied-scientist-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Moving Median](https://www.tensortonic.com/problems/moving-median?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| ML coding | A classic model written without library model classes | [Machine learning from scratch](https://www.tensortonic.com/guides/machine-learning-from-scratch?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Linear Regression Closed Form](https://www.tensortonic.com/problems/linear-regression-closed-form?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [K-Means Assignment Step](https://www.tensortonic.com/problems/k-means-assignment?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Statistics and experiments | Hypothesis tests, regression and A/B tests | [Hypothesis testing](https://www.tensortonic.com/ml-math/statistics/hypothesis-testing?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [A/B testing](https://www.tensortonic.com/ml-math/statistics/ab-testing?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [One-Sample t-Test](https://www.tensortonic.com/problems/t-test-one-sample?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [A/B Test on Conversion Rates](https://www.tensortonic.com/problems/ab-test-conversion-rates?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| ML design | An ML system for a product close to what Microsoft builds | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Monitoring](https://www.tensortonic.com/ml-design/monitoring?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Project and behavioral | Your own work, growth mindset and customer focus | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |

## What the rounds have in common

These interviews share most of their round types, even though the details differ by company and role.

| Round type | What it tests | Read | Practice |
| --- | --- | --- | --- |
| Practical coding | Building a small system from a written spec while the requirements grow | [Anthropic interview guide](https://www.tensortonic.com/guides/anthropic-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [OpenAI interview guide](https://www.tensortonic.com/guides/openai-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |
| Algorithm coding | Solving one or two problems in about 45 minutes and handling follow-ups | [Google interview guide](https://www.tensortonic.com/guides/google-machine-learning-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Meta interview guide](https://www.tensortonic.com/guides/meta-machine-learning-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| ML coding | Writing or fixing model code such as attention, optimizers and training loops | [Attention in LLMs](https://www.tensortonic.com/llm-internals/attention-mechanism?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Implement Causal Masking for Attention](https://www.tensortonic.com/problems/causal-masking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Gradient Accumulation Equivalence](https://www.tensortonic.com/problems/cs336-l02-gradient-accumulation-step?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| System design | Sizing a system from rough numbers before choosing a design | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [LLM serving and RAG](https://www.tensortonic.com/ml-design/llm-serving?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Plan KV-Cache Capacity](https://www.tensortonic.com/problems/cs336-l10-kv-cache-capacity-planner?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Project and behavioral | Explaining your own work in depth, how you work with others and why you want to join | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | |

## What's next

For a full written walkthrough of each loop, the [Anthropic interview guide](https://www.tensortonic.com/guides/anthropic-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and the [OpenAI interview guide](https://www.tensortonic.com/guides/openai-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) explain every stage in order.

If you already know your role, the role guides go round by round for the Anthropic [Research Engineer](https://www.tensortonic.com/guides/anthropic-research-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Performance Engineer](https://www.tensortonic.com/guides/anthropic-performance-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Applied AI Engineer](https://www.tensortonic.com/guides/anthropic-applied-ai-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) loops, and for the OpenAI [Research Engineer](https://www.tensortonic.com/guides/openai-research-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Forward Deployed Engineer](https://www.tensortonic.com/guides/openai-forward-deployed-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) loops.

The other companies each have a guide as well. They cover [Google DeepMind](https://www.tensortonic.com/guides/google-deepmind-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), with separate guides for the [Research Engineer](https://www.tensortonic.com/guides/google-deepmind-research-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Research Scientist](https://www.tensortonic.com/guides/google-deepmind-research-scientist-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) loops, [DeepSeek](https://www.tensortonic.com/guides/deepseek-llm-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Google](https://www.tensortonic.com/guides/google-machine-learning-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Meta](https://www.tensortonic.com/guides/meta-machine-learning-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Apple](https://www.tensortonic.com/guides/apple-machine-learning-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Amazon](https://www.tensortonic.com/guides/amazon-applied-scientist-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Microsoft](https://www.tensortonic.com/guides/microsoft-data-and-applied-scientist-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## License

MIT

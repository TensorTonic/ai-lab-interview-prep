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
| Coding assessment | A small system built from a written spec in four levels, in 90 minutes | [Anthropic interview guide](https://www.tensortonic.com/guides/anthropic-interview-process) | |
| Live coding | About 60 minutes of Python while the interviewer adds scale, expiry rules and thread safety | [Anthropic interview guide](https://www.tensortonic.com/guides/anthropic-interview-process) | |
| Research Engineer rounds | Short notebook rounds built around language models, such as attention written by hand | [Attention in LLMs](https://www.tensortonic.com/llm-internals/attention-mechanism) | [Implement Causal Masking for Attention](https://www.tensortonic.com/problems/causal-masking), [Decode Attention with a KV Cache](https://www.tensortonic.com/problems/cs336-l10-kv-cache-decode-step) |
| Performance Engineer take-home | Optimizing a kernel on a simulated machine, scored in cycles | [FlashAttention Explained](https://www.tensortonic.com/llm-internals/flash-attention) | [Measure Kernel Timeline Utilization](https://www.tensortonic.com/problems/cs336-l18-kernel-timeline-utilization), [GPU Occupancy Calculator](https://www.tensortonic.com/problems/cs336-l05-gpu-occupancy-calculator) |
| Applied AI Engineer rounds | A timed prompt engineering assessment, then interviews on an LLM system you shipped | [Retrieval-Augmented Generation Explained](https://www.tensortonic.com/llm-internals/rag) | [Build RAG From Scratch](https://www.tensortonic.com/projects/rag-from-scratch), [Build an MCP Server From Scratch](https://www.tensortonic.com/projects/mcp-server-from-scratch) |
| Onsite system design | A design round where the numbers drive the design | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework), [LLM serving and RAG](https://www.tensortonic.com/ml-design/llm-serving), [Scale and latency estimates](https://www.tensortonic.com/ml-design/scale-and-latency) | [Plan KV-Cache Capacity](https://www.tensortonic.com/problems/cs336-l10-kv-cache-capacity-planner) |
| Onsite project presentation | About 15 minutes on one project, with deep follow-ups | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview) | |
| Values round | Your view of AI risk, disagreements and decisions that tested your values | | |

## OpenAI

The OpenAI interview usually starts with an intro call, moves to one or more technical screens or a take-home, and ends with final interviews of four to six hours. The [OpenAI page](companies/openai.md) has 28 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Practical coding screen | A build that grows in levels over 60 minutes, with tests that must pass | [OpenAI interview guide](https://www.tensortonic.com/guides/openai-interview-process) | |
| ML coding | Implementing or fixing model code in NumPy or PyTorch | [Attention in LLMs](https://www.tensortonic.com/llm-internals/attention-mechanism) | [Implement Causal Masking for Attention](https://www.tensortonic.com/problems/causal-masking), [Gradient Accumulation Equivalence](https://www.tensortonic.com/problems/cs336-l02-gradient-accumulation-step), [Causal Grouped-Query Attention](https://www.tensortonic.com/problems/cs336-l03-causal-grouped-query-attention) |
| PyTorch debugging | Finding why a training run or a model gives wrong results | [Training Loss Not Decreasing](https://www.tensortonic.com/guides/training-loss-not-decreasing) | |
| Applied statistics | Whether an eval score or a model comparison can be trusted | [Confidence intervals](https://www.tensortonic.com/ml-math/statistics/confidence-interval), [Hypothesis testing](https://www.tensortonic.com/ml-math/statistics/hypothesis-testing) | [Bootstrap Mean and Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean), [One-Sample t-Test](https://www.tensortonic.com/problems/t-test-one-sample) |
| Forward Deployed take-home | An app built on the OpenAI API, then a review of your retrieval, scale and eval choices | [Retrieval-Augmented Generation Explained](https://www.tensortonic.com/llm-internals/rag) | [Build RAG From Scratch](https://www.tensortonic.com/projects/rag-from-scratch), [Text Chunking for RAG](https://www.tensortonic.com/problems/text-chunking), [Precision and Recall at K](https://www.tensortonic.com/problems/precision-recall-at-k) |
| Customer solution design | A customer problem that needs discovery questions before any design | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework), [Evaluating generated answers](https://www.tensortonic.com/ml-design/generative-evaluation) | |
| Behavioral and values | Why OpenAI, the Charter and how you change your mind on new evidence | | |

## Google DeepMind

The Google DeepMind interview usually starts with a 30-minute recruiter call, moves to technical interviews on coding, machine learning and math, and ends with team leads and leadership. The [Google DeepMind page](companies/google-deepmind.md) covers the Research Engineer and Research Scientist loops, with 17 practice questions and a six-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | Algorithm problems in 45 minutes, with follow-ups on tradeoffs | [Google DeepMind interview guide](https://www.tensortonic.com/guides/google-deepmind-interview-process) | [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance), [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort) |
| ML fundamentals and math | Short questions on metrics, losses, optimizers, linear algebra and probability | [Adaptive learning rates](https://www.tensortonic.com/ml-math/optimization/adaptive-rates), [Eigenvalues and eigenvectors](https://www.tensortonic.com/ml-math/linear-algebra/eigenvalue-eigenvector) | [Implement Adam Optimizer Step](https://www.tensortonic.com/problems/adam-optimizer), [Implement KL Divergence](https://www.tensortonic.com/problems/kl-divergence) |
| ML system design | A design problem set by the team, in some loops | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework) | |
| Take-home or research case | An experiment to run or reason through, in some Research Scientist loops | [Error analysis](https://www.tensortonic.com/ml-design/error-analysis) | [Bootstrap Mean and Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean) |
| Project and final rounds | Your own work, team goals and mission | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview) | |

## DeepSeek

The DeepSeek interview usually starts with a two-hour written test for LLM Researchers or a technical round on GPUs and training systems for AI Infra Engineers, and then adds coding rounds and a long project discussion. The [DeepSeek page](companies/deepseek.md) has 18 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Written test | Model code and derivations from scratch, for LLM Researchers | [RoPE](https://www.tensortonic.com/llm-internals/rope), [GRPO](https://www.tensortonic.com/llm-internals/grpo) | [RMSNorm Forward Pass](https://www.tensortonic.com/problems/cs336-l03-rmsnorm-forward), [Implement the DPO Loss](https://www.tensortonic.com/problems/cs336-l15-direct-preference-optimization-loss) |
| Technical interview | Language model fundamentals and your projects | [Mixture of experts](https://www.tensortonic.com/llm-internals/mixture-of-experts) | [Top-k MoE Router with Load Statistics](https://www.tensortonic.com/problems/cs336-l04-topk-moe-router) |
| Coding | Algorithm problems in code that must run | [DeepSeek interview guide](https://www.tensortonic.com/guides/deepseek-llm-interview) | [Find Reusable Prefixes in a KV Trie](https://www.tensortonic.com/problems/cs336-l18-kv-prefix-trie), [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort) |
| GPU and systems | Attention kernels, memory and multi-GPU training, for AI Infra Engineers | [FlashAttention Explained](https://www.tensortonic.com/llm-internals/flash-attention) | [Account for ZeRO Memory by Stage](https://www.tensortonic.com/problems/cs336-l08-zero-memory-accounting), [Measure Pipeline Bubble Utilization](https://www.tensortonic.com/problems/cs336-l08-pipeline-bubble-utilization) |
| Project discussion | The reasoning behind your past work | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview) | |

## Google

The Google machine learning engineer interview starts with a recruiter call, moves to a 45-minute phone screen, and then to an onsite on coding, machine learning, ML system design and Googleyness and Leadership. The [Google page](companies/google.md) has 14 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | One algorithm problem in 45 minutes, then changes to it | [Google interview guide](https://www.tensortonic.com/guides/google-machine-learning-engineer-interview) | [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort), [Find Reusable Prefixes in a KV Trie](https://www.tensortonic.com/problems/cs336-l18-kv-prefix-trie) |
| ML domain | Quick questions on ML fundamentals, sometimes with a short piece of code | [Classification metrics](https://www.tensortonic.com/ml-design/classification-metrics) | [Compute AUC](https://www.tensortonic.com/problems/auc), [Logistic Regression Training Loop](https://www.tensortonic.com/problems/logistic-regression-training) |
| ML system design | An ML system for a very large product | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework), [Retrieval and ranking pipelines](https://www.tensortonic.com/ml-design/retrieval-ranking) | [Data Drift Detection](https://www.tensortonic.com/problems/data-drift-detection) |
| Googleyness and Leadership | How you work with others and handle unclear situations | | |

## Meta

The Meta machine learning engineer interview usually has a recruiter call, a 45-minute coding screen and a final loop on coding, ML system design and behavioral questions. The [Meta page](companies/meta.md) has 14 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | Two algorithm problems in 45 minutes | [Meta interview guide](https://www.tensortonic.com/guides/meta-machine-learning-engineer-interview) | [Trace a Reachable Expression Graph](https://www.tensortonic.com/problems/autograd-l02-trace-reachable-graph), [Top-K Recommendations](https://www.tensortonic.com/problems/top-k-recommendations) |
| AI-assisted coding | Changing an existing codebase with an assistant, in many loops | [AI-assisted coding interviews](https://www.tensortonic.com/guides/ai-assisted-coding-interview) | |
| ML system design | Ranking, recommendations, ads or integrity systems | [Retrieval and ranking pipelines](https://www.tensortonic.com/ml-design/retrieval-ranking), [Ranking metrics](https://www.tensortonic.com/ml-design/ranking-metrics) | [NDCG](https://www.tensortonic.com/problems/ndcg), [Recalibrate Probabilities After Negative Downsampling](https://www.tensortonic.com/problems/recalibrate-after-downsampling) |
| Behavioral | Conflict, feedback, ambiguity, results and communication | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview) | |

## Apple

The Apple machine learning engineer interview usually starts with a recruiter call and a hiring manager screen, moves to a technical screen, and ends with a virtual onsite of four to seven interviews. Teams tend to run their own loops. The [Apple page](companies/apple.md) has 18 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | Algorithm problems, often set in a product story | [Apple interview guide](https://www.tensortonic.com/guides/apple-machine-learning-engineer-interview) | [Moving Median](https://www.tensortonic.com/problems/moving-median), [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance) |
| ML fundamentals and ML coding | Core ML questions and classic algorithms written by hand | [BatchNorm, LayerNorm and RMSNorm](https://www.tensortonic.com/guides/batchnorm-vs-layernorm-vs-rmsnorm) | [2D Convolution (Image Filtering)](https://www.tensortonic.com/problems/conv2d-image-filtering), [Intersection over Union](https://www.tensortonic.com/problems/iou-bounding-box) |
| On-device ML or LLMs | Phone limits, or language models inside a product, depending on the team | [Quantization](https://www.tensortonic.com/llm-internals/quantization) | [Decode Attention with a KV Cache](https://www.tensortonic.com/problems/cs336-l10-kv-cache-decode-step) |
| ML system design | A complete ML feature, often with a device constraint | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework), [Latency](https://www.tensortonic.com/ml-design/latency) | |
| Project and behavioral | One project in detail and how you work across teams | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview) | |

## Amazon

The Amazon applied scientist interview has one or two 60-minute phone screens and then a loop of four 55-minute interviews, with Leadership Principle questions in every one. The [Amazon page](companies/amazon.md) has 18 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | A medium-level algorithm problem in working code | [Amazon interview guide](https://www.tensortonic.com/guides/amazon-applied-scientist-interview) | [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort), [Moving Median](https://www.tensortonic.com/problems/moving-median) |
| ML breadth | Classic ML, statistics and deep learning, asked quickly | [Regularization](https://www.tensortonic.com/ml-math/optimization/regularization), [PCA](https://www.tensortonic.com/ml-math/linear-algebra/pca) | [Ridge Regression](https://www.tensortonic.com/problems/ridge-regression), [Decision Tree Best Split](https://www.tensortonic.com/problems/decision-tree-split) |
| Science application | A business problem from data to launch | [When to use ML](https://www.tensortonic.com/ml-design/when-to-use-ml), [Cold start](https://www.tensortonic.com/ml-design/cold-start) | |
| Science depth | One project down to the math and the business result | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview) | |
| Leadership Principles | Two or three behavioral questions from each interviewer | | |

## Microsoft

The Microsoft Data and Applied Scientist interview usually starts with a recruiter or hiring manager screen, moves to a technical screen or an online assessment, and ends with a loop of three to five interviews. The [Microsoft page](companies/microsoft.md) has 18 practice questions and a four-week plan.

| Round | What it asks | Read | Practice |
| --- | --- | --- | --- |
| Coding | One or two algorithm problems in plain Python | [Microsoft interview guide](https://www.tensortonic.com/guides/microsoft-data-and-applied-scientist-interview) | [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance), [Moving Median](https://www.tensortonic.com/problems/moving-median) |
| ML coding | A classic model written without library model classes | [Machine learning from scratch](https://www.tensortonic.com/guides/machine-learning-from-scratch) | [Linear Regression Closed Form](https://www.tensortonic.com/problems/linear-regression-closed-form), [K-Means Assignment Step](https://www.tensortonic.com/problems/k-means-assignment) |
| Statistics and experiments | Hypothesis tests, regression and A/B tests | [Hypothesis testing](https://www.tensortonic.com/ml-math/statistics/hypothesis-testing), [A/B testing](https://www.tensortonic.com/ml-math/statistics/ab-testing) | [One-Sample t-Test](https://www.tensortonic.com/problems/t-test-one-sample), [A/B Test on Conversion Rates](https://www.tensortonic.com/problems/ab-test-conversion-rates) |
| ML design | An ML system for a product close to what Microsoft builds | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework), [Monitoring](https://www.tensortonic.com/ml-design/monitoring) | |
| Project and behavioral | Your own work, growth mindset and customer focus | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview) | |

## What the rounds have in common

These interviews share most of their round types, even though the details differ by company and role.

| Round type | What it tests | Read | Practice |
| --- | --- | --- | --- |
| Practical coding | Building a small system from a written spec while the requirements grow | [Anthropic interview guide](https://www.tensortonic.com/guides/anthropic-interview-process), [OpenAI interview guide](https://www.tensortonic.com/guides/openai-interview-process) | |
| Algorithm coding | Solving one or two problems in about 45 minutes and handling follow-ups | [Google interview guide](https://www.tensortonic.com/guides/google-machine-learning-engineer-interview), [Meta interview guide](https://www.tensortonic.com/guides/meta-machine-learning-engineer-interview) | [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance), [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort) |
| ML coding | Writing or fixing model code such as attention, optimizers and training loops | [Attention in LLMs](https://www.tensortonic.com/llm-internals/attention-mechanism) | [Implement Causal Masking for Attention](https://www.tensortonic.com/problems/causal-masking), [Gradient Accumulation Equivalence](https://www.tensortonic.com/problems/cs336-l02-gradient-accumulation-step) |
| System design | Sizing a system from rough numbers before choosing a design | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework), [LLM serving and RAG](https://www.tensortonic.com/ml-design/llm-serving) | [Plan KV-Cache Capacity](https://www.tensortonic.com/problems/cs336-l10-kv-cache-capacity-planner) |
| Project and behavioral | Explaining your own work in depth, how you work with others and why you want to join | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview) | |

## What's next

For a full written walkthrough of each loop, the [Anthropic interview guide](https://www.tensortonic.com/guides/anthropic-interview-process) and the [OpenAI interview guide](https://www.tensortonic.com/guides/openai-interview-process) explain every stage in order.

If you already know your role, the role guides go round by round for the Anthropic [Research Engineer](https://www.tensortonic.com/guides/anthropic-research-engineer-interview), [Performance Engineer](https://www.tensortonic.com/guides/anthropic-performance-engineer-interview) and [Applied AI Engineer](https://www.tensortonic.com/guides/anthropic-applied-ai-engineer-interview) loops, and for the OpenAI [Research Engineer](https://www.tensortonic.com/guides/openai-research-engineer-interview) and [Forward Deployed Engineer](https://www.tensortonic.com/guides/openai-forward-deployed-engineer-interview) loops.

The other companies each have a guide as well. They cover [Google DeepMind](https://www.tensortonic.com/guides/google-deepmind-interview-process), with separate guides for the [Research Engineer](https://www.tensortonic.com/guides/google-deepmind-research-engineer-interview) and [Research Scientist](https://www.tensortonic.com/guides/google-deepmind-research-scientist-interview) loops, [DeepSeek](https://www.tensortonic.com/guides/deepseek-llm-interview), [Google](https://www.tensortonic.com/guides/google-machine-learning-engineer-interview), [Meta](https://www.tensortonic.com/guides/meta-machine-learning-engineer-interview), [Apple](https://www.tensortonic.com/guides/apple-machine-learning-engineer-interview), [Amazon](https://www.tensortonic.com/guides/amazon-applied-scientist-interview) and [Microsoft](https://www.tensortonic.com/guides/microsoft-data-and-applied-scientist-interview).

## License

MIT

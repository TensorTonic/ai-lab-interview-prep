![AI Lab Interview Prep](images/banner.svg)

<div align="center">

# AI Lab Interview Prep

![Questions](https://img.shields.io/badge/questions-48-1fc16b) ![Companies](https://img.shields.io/badge/companies-2-1fc16b) ![License](https://img.shields.io/badge/license-MIT-lightgrey)

</div>

This repository explains how interviews at Anthropic and OpenAI work, round by round. It has 48 practice questions across the two companies, and each round links to free reading and, where a matching one exists, free practice problems.

Each company has its own page that lists the rounds in order, says what each round tests and gives practice questions you can attempt under a timer. The practice questions are written by TensorTonic to match the usual format of each round, and they are not copies of questions that any company has asked.

![The rounds](images/roadmap.svg)

## Table of Contents

- [Who this is for](#who-this-is-for)
- [How to use this repository](#how-to-use-this-repository)
- [Anthropic](#anthropic)
- [OpenAI](#openai)
- [What the rounds have in common](#what-the-rounds-have-in-common)
- [What's next](#whats-next)

## Who this is for

This repository is for anyone with an interview coming up at an AI lab, or anyone deciding whether to apply to one.

- If you are **interviewing for a Research Engineer role**, read the coding and ML coding rounds on both pages, since the two companies test similar skills in different formats.
- If you are **interviewing for an Applied AI or Forward Deployed role**, focus on the prompt, take-home and customer design rounds, where you are judged on tradeoffs more than on algorithms.
- If you are **a software engineer moving toward AI labs**, start with the practical coding rounds, which are closer to everyday engineering than to puzzle solving.

You need working Python for every round here, and PyTorch for the ML coding rounds.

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

## What the rounds have in common

AI lab interviews share four kinds of rounds, even though the details differ by company and role.

| Round type | What it tests | Read | Practice |
| --- | --- | --- | --- |
| Practical coding | Building a small system from a written spec while the requirements grow | [Anthropic interview guide](https://www.tensortonic.com/guides/anthropic-interview-process), [OpenAI interview guide](https://www.tensortonic.com/guides/openai-interview-process) | |
| ML coding | Writing or fixing model code such as attention, optimizers and training loops | [Attention in LLMs](https://www.tensortonic.com/llm-internals/attention-mechanism) | [Implement Causal Masking for Attention](https://www.tensortonic.com/problems/causal-masking), [Gradient Accumulation Equivalence](https://www.tensortonic.com/problems/cs336-l02-gradient-accumulation-step) |
| System design | Sizing a system from rough numbers before choosing a design | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework), [LLM serving and RAG](https://www.tensortonic.com/ml-design/llm-serving) | [Plan KV-Cache Capacity](https://www.tensortonic.com/problems/cs336-l10-kv-cache-capacity-planner) |
| Project and values | Explaining your own work in depth and your view of the company's mission | [How to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview) | |

## What's next

For a full written walkthrough of each loop, the [Anthropic interview guide](https://www.tensortonic.com/guides/anthropic-interview-process) and the [OpenAI interview guide](https://www.tensortonic.com/guides/openai-interview-process) explain every stage in order.

If you already know your role, the role guides go round by round for the Anthropic [Research Engineer](https://www.tensortonic.com/guides/anthropic-research-engineer-interview), [Performance Engineer](https://www.tensortonic.com/guides/anthropic-performance-engineer-interview) and [Applied AI Engineer](https://www.tensortonic.com/guides/anthropic-applied-ai-engineer-interview) loops, and for the OpenAI [Research Engineer](https://www.tensortonic.com/guides/openai-research-engineer-interview) and [Forward Deployed Engineer](https://www.tensortonic.com/guides/openai-forward-deployed-engineer-interview) loops.

## License

MIT

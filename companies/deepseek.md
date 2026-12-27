# DeepSeek Interview Questions and Rounds

This page covers the LLM Researcher and AI Infra Engineer loops.

The DeepSeek interview process usually starts with a two-hour written test for LLM Researchers or a technical round on GPUs and training systems for AI Infra Engineers, and then adds one or two coding rounds and a long discussion of your projects. The practice questions below are written by TensorTonic to match the usual format of each round, and they are not copies of questions DeepSeek has asked.

## What are the rounds in the DeepSeek interview?

| Round | Role | What it tests |
| --- | --- | --- |
| Written test | LLM Researcher | Two hours of open questions on model code and derivations, with no multiple choice |
| Technical interview | LLM Researcher | Language model fundamentals and your projects, in a session that can run about three hours |
| GPU and systems round | AI Infra Engineer | Your multi-GPU experience, attention kernels and how you debugged a real problem, in 60 to 90 minutes |
| Coding rounds | Both | One or two sessions of 60 to 70 minutes where the code must run and handle edge cases |
| System design | AI Infra Engineer, mainly senior roles | Training and serving systems for very large models |
| Project discussion | Both | The reasoning behind your past work and why you want to join |

Two or three rounds in total are common. The order varies between teams, so confirm the format with your recruiter.

## What does the DeepSeek written test ask?

The DeepSeek written test asks you to write model code and derive training objectives from scratch in two hours. Practice on paper or in a plain editor without running anything.

1. Write RMSNorm and a gated feed-forward layer from a blank page. Then choose the hidden width that gives the gated layer as many parameters as a plain feed-forward layer four times as wide as the model.
2. The logits of a trained model are divided by one number, the temperature, before the softmax. Derive the gradient of the loss with respect to that number, and explain what it means when the gradient is zero on held-out data.
3. Weight tying uses one matrix for the input embedding and the output layer. Write down both gradients that reach the matrix, and say which rows each of them touches.
4. Write the function that turns raw text into input and target batches for a language model, and list every place where a mistake would run without an error.

| Topic | Read | Practice |
| --- | --- | --- |
| Attention and position | [Attention in LLMs](https://www.tensortonic.com/llm-internals/attention-mechanism?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [RoPE](https://www.tensortonic.com/llm-internals/rope?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [RoPE: Rotary Query and Key Embeddings](https://www.tensortonic.com/problems/cs336-l03-rotary-query-key-embeddings?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [RMSNorm Forward Pass](https://www.tensortonic.com/problems/cs336-l03-rmsnorm-forward?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Decoding | [KV cache](https://www.tensortonic.com/llm-internals/kv-cache?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Decode Attention with a KV Cache](https://www.tensortonic.com/problems/cs336-l10-kv-cache-decode-step?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Mixture of experts | [Mixture of experts](https://www.tensortonic.com/llm-internals/mixture-of-experts?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Top-k MoE Router with Load Statistics](https://www.tensortonic.com/problems/cs336-l04-topk-moe-router?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Post-training | [DPO](https://www.tensortonic.com/llm-internals/dpo?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [GRPO](https://www.tensortonic.com/llm-internals/grpo?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Implement the DPO Loss](https://www.tensortonic.com/problems/cs336-l15-direct-preference-optimization-loss?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Normalize GRPO Group Advantages](https://www.tensortonic.com/problems/cs336-l16-grpo-group-advantages?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |

## What does the DeepSeek technical interview ask LLM Researchers?

The DeepSeek technical interview starts with language model fundamentals and then spends a long stretch on your projects. Be ready to derive a result and say where it stops holding.

1. Many recent language models drop the bias terms from their linear layers. Explain what is gained, what could be lost, and what you would need to see to put them back.
2. You can afford one pretraining run of a 7-billion-parameter model. Explain how you would choose the learning rate without testing it at full size.
3. Your project started from a public checkpoint. Explain how you would show that your method produced the result and the checkpoint did not.

## What do the DeepSeek coding rounds ask?

The DeepSeek coding rounds ask algorithm problems that often have a language model theme, and the code must run and handle edge cases in 60 to 70 minutes.

1. Compare two model outputs line by line and print the shortest list of insertions and deletions that turns the first into the second. Then make it work on files with 50,000 lines where only a few lines differ.
2. Read a nested list of numbers written as text, such as the printed value of a tensor, and return its shape. If the rows have different lengths, report the position of the first one that does not fit.
3. Given the text of a prompt template with named slots, fill it from a dictionary and report every slot that is missing. Then support templates that include other templates, and detect a template that includes itself.

Free problems that use related techniques are [Find Reusable Prefixes in a KV Trie](https://www.tensortonic.com/problems/cs336-l18-kv-prefix-trie?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## What does the DeepSeek AI infra round ask?

The DeepSeek AI infra round asks where time and memory go on a GPU and across a cluster, and it can start with the hardware you have really trained on.

1. A training step with a fixed total batch takes 900 milliseconds on 8 GPUs and 700 on 16. Work out how efficient the larger setup is, and list what you would measure to explain the gap.
2. Every few minutes one training step takes three times longer than the rest. Explain how you would tell a slow GPU from a slow network link and from a slow data loader.
3. A kernel gives the right answer on one GPU model and a wrong answer on a newer one. Describe how you would narrow down the cause.

| Topic | Read | Practice |
| --- | --- | --- |
| Attention kernels | [FlashAttention Explained](https://www.tensortonic.com/llm-internals/flash-attention?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Global-Memory Coalescing Counter](https://www.tensortonic.com/problems/cs336-l05-global-memory-coalescing?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Memory estimates | [Mixed precision](https://www.tensortonic.com/llm-internals/mixed-precision?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Account for ZeRO Memory by Stage](https://www.tensortonic.com/problems/cs336-l08-zero-memory-accounting?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Mixed-Precision Training Memory Accountant](https://www.tensortonic.com/problems/cs336-l02-training-memory-accountant?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Parallel training | [Data, tensor and pipeline parallelism](https://www.tensortonic.com/guides/data-vs-tensor-vs-pipeline-parallelism?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Measure Pipeline Bubble Utilization](https://www.tensortonic.com/problems/cs336-l08-pipeline-bubble-utilization?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Synchronize Data-Parallel Gradients](https://www.tensortonic.com/problems/cs336-l07-data-parallel-gradient-sync?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |

## What does the DeepSeek system design round ask?

The DeepSeek system design round carries more weight for senior infra roles than contest-style coding. State the hardware, the traffic and the failure you are most worried about before you draw anything.

1. Design the way a new version of an attention kernel reaches a training cluster, so that a version that is faster and slightly wrong gets caught before a long run uses it.
2. Design the collection of metrics and logs from 5,000 GPUs, so that an engineer can find out in the morning why a run slowed down during the night.

Free reading is the lessons on [LLM serving](https://www.tensortonic.com/ml-design/llm-serving?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [scale and latency estimates](https://www.tensortonic.com/ml-design/scale-and-latency?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## What does the DeepSeek project discussion ask?

The DeepSeek project discussion asks how you thought while doing the work, and it can take up a large part of the interview. DeepSeek has said it hires for passion and curiosity, so be specific about what you want to work on.

1. Which result in your project surprised you, and what did you do in the hour after you saw it?
2. Which part of your project did you understand least when you started, and how did you learn it?
3. Which DeepSeek paper or open-source release would you extend, and what would the first experiment be?

Read the technical reports closest to your role, and the code of FlashMLA, DeepEP or DeepGEMM if you are on the infra side. The guide on [how to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) helps with structure.

## How long should you prepare for a DeepSeek interview?

Four weeks at 10 to 15 hours a week is a workable plan for someone who already trains models in PyTorch.

| Week | Focus | What to do |
| --- | --- | --- |
| 1 | Transformer code | Write RMSNorm, rotary embeddings and one cached decoding step by hand |
| 2 | Your track | LLM Researchers do the mixture of experts and post-training problems, and AI Infra Engineers do the memory and parallel training problems |
| 3 | Timed coding | Two 60-minute coding sets, plus one technical report read closely |
| 4 | Full practice | A two-hour written test you set yourself, and your project explained aloud twice |

## Where can you read more?

The full guide is [DeepSeek LLM researcher and AI infra interview](https://www.tensortonic.com/guides/deepseek-llm-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

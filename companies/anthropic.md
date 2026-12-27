# Anthropic Interview Questions and Rounds

This page covers the Research Engineer, Performance Engineer, Applied AI Engineer and Software Engineer loops.

The Anthropic interview process usually starts with a written application and a recruiter call, moves through a 90-minute coding assessment and a live coding or role-specific technical round, and ends with an onsite and a values round. The practice questions below are written by TensorTonic to match the usual format of each round, and they are not copies of questions Anthropic has asked.

## What are the rounds in the Anthropic interview?

| Round | Length | What it tests |
| --- | --- | --- |
| Written application | 200 to 400 words for the main essay | Why you want to work at Anthropic and your most relevant work |
| Recruiter call | About 30 minutes | Motivation, background and how you use AI tools today |
| Coding assessment | 90 minutes, four levels | Building a small system from a written spec, with each level unlocking the next |
| Live coding | About 60 minutes | Python that grows in scale, expiry rules and thread safety |
| Role technical rounds | Varies by role | Language model internals, performance work or LLM applications |
| Onsite | Several rounds | More coding, a system design round and a project presentation |
| Values round | 30 to 60 minutes | Your view of AI risk, disagreements and decisions that tested your values |

Anthropic's candidate AI guidance says live interviews allow no AI assistance unless the interviewer tells you otherwise. Loops vary by team and level, so ask your recruiter which rounds yours includes.

## What does the Anthropic coding assessment ask?

The Anthropic coding assessment asks you to build a small system from a written spec in four levels, and each level unlocks only after every test at the previous level passes. It has little classic algorithm work. The most common tasks are an in-memory database and a banking system.

Practice questions for this round are listed below. Give yourself 90 minutes for all four levels of one question.

1. Build an inventory system that adds products, receives stock and ships stock, and rejects a shipment larger than the stock on hand. At level two, return the products with the lowest stock, with ties broken by name. At level three, add reservations that hold stock for an order until a given timestamp and release it when they expire. At level four, add a second warehouse with transfers between the two, and return the full movement history of one product.
2. Build a meeting room booking system that books and cancels rooms for a time range and rejects a booking that overlaps another one. At level two, return every room that is free for a given range. At level three, add weekly repeating bookings that can be cancelled one occurrence at a time. At level four, add a waitlist that gives a cancelled slot to the first waiting request that fits.
3. Build a file storage service that adds, copies and reads files with sizes. At level two, find the largest files under a prefix. At level three, add per-user capacity limits. At level four, add a backup and restore for one user.

A strong attempt picks data structures at level one that leave room for change, because a design that does not extend makes the later levels slow. Speed matters more than code quality on this test.

The [Python Data Structures Sprint](https://www.tensortonic.com/assessments/ds-python-data-structures-sprint?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) is a different kind of test, a timed 60-minute set of array, set, list and two-pointer problems. It does not have the four-level format, but it keeps your Python fast under a clock.

## What does the Anthropic live coding round ask?

The Anthropic live coding round asks you to write Python for about 60 minutes while the interviewer keeps adding requirements. Documentation is allowed and AI is not. The most common problem is a web crawler that starts on one domain and then becomes concurrent.

1. Write a downloader that fetches a list of URLs one at a time and retries each failed fetch up to three times. Then make it fetch several URLs at once with a cap on how many run together, and then add a per-host limit so that no single site gets more than two requests at a time.
2. Write an in-memory message broker where publishers send messages to a topic and each subscriber receives them in order. Then add acknowledgments, so that a message is delivered again when a subscriber does not confirm it in time. Then make it safe for several threads to publish and read at once.
3. Write a connection pool that hands out a fixed number of connections and takes them back. Then make a caller wait with a timeout when every connection is in use, and then retire a connection that has been idle for too long.

Be ready to explain why threads still help for network-bound work despite the GIL, and when separate processes are the better choice. Interviewers expect you to write, run and debug the code while you talk through tradeoffs.

## What do the role-specific Anthropic rounds ask?

The role-specific rounds differ by track, and the table below lists what each one centers on.

| Role | Technical rounds | Free reading and practice |
| --- | --- | --- |
| Research Engineer | Short notebook rounds built around language models, such as attention written by hand | [Implement Causal Masking for Attention](https://www.tensortonic.com/problems/causal-masking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Decode Attention with a KV Cache](https://www.tensortonic.com/problems/cs336-l10-kv-cache-decode-step?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Attention in LLMs](https://www.tensortonic.com/llm-internals/attention-mechanism?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Performance Engineer | A two-hour take-home that has you optimize a kernel on a simulated machine, scored in cycles | [Measure Kernel Timeline Utilization](https://www.tensortonic.com/problems/cs336-l18-kernel-timeline-utilization?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [GPU Occupancy Calculator](https://www.tensortonic.com/problems/cs336-l05-gpu-occupancy-calculator?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for intuition about where GPU time goes, and [FlashAttention Explained](https://www.tensortonic.com/llm-internals/flash-attention?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Applied AI Engineer | A 55-minute prompt engineering assessment with four problems, then interviews on an LLM system you shipped | [Build RAG From Scratch](https://www.tensortonic.com/projects/rag-from-scratch?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Build an MCP Server From Scratch](https://www.tensortonic.com/projects/mcp-server-from-scratch?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Software Engineer | The same coding assessment and live coding round, with an infrastructure-heavy design round | [Scale and latency estimates](https://www.tensortonic.com/ml-design/scale-and-latency?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |

Practice questions for the Research Engineer notebook rounds are listed below.

1. Write scaled dot-product attention for a batch of sequences, and add a causal mask so that no position can read a later position.
2. Write one decoding step that reuses cached keys and values from earlier steps, and show that its output matches a full forward pass.
3. Given a model's layer count, head count, hidden size and context length, work out how much memory the KV cache needs for a batch of requests.

Practice questions for the Applied AI Engineer rounds are listed below.

1. Write a prompt that grades a short written answer against a four-point rubric and returns a score with one reason. Then explain how you would test it on 200 answers that people have already graded.
2. Describe an LLM system you shipped, the evals you ran before launch, and one failure you found only in production.
3. A customer wants its 3,000-page product manual translated into six languages at every release, with product terms kept consistent. Explain the architecture to an engineer, and then explain it again to an executive in two minutes.

## What does the Anthropic onsite ask?

The Anthropic onsite usually includes more coding, a system design round and a project presentation of about 15 minutes with hard follow-ups. The design round is infrastructure-heavy, and the numbers drive the design.

1. Design a service that stores and serves conversation history for a chat product with 50 million users, where a reply must load the last 100 messages in under 50 milliseconds. Start with the traffic, storage and latency numbers before you draw anything.
2. Design a logging pipeline that records one billion model requests and responses a day for audit, where some fields must be redacted before anyone can read them.
3. Present one project where you made the key decisions. Expect follow-ups three or four levels deep on scale, latency, cost and how you got other teams to agree.

Start every design answer with rough numbers and pick the simplest design that meets them, because over-engineering can lead to a rejection. The [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and the [LLM serving lesson](https://www.tensortonic.com/ml-design/llm-serving?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) cover the structure, and the guide on [how to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) covers the presentation.

## What does the Anthropic values round ask?

The Anthropic values round asks why you want to work at Anthropic, what you think about AI safety and risk, and how you have handled disagreements and decisions that tested your values. It is heavily weighted and appears in every loop on this page.

1. Why do you want to work at Anthropic, and which specific piece of its work made you apply?
2. What is your own view of the risks of advanced AI, and where do you disagree with Anthropic's approach?
3. Tell me about a time you were asked to build something that went against your values. Who did you talk to, and what did you do?
4. Tell me about a time you disagreed with someone and later realized they were right.
5. How would you feel if Anthropic held back its work for safety reasons and that hurt the company commercially?

Prepare six to eight true stories that you can tell in about two minutes each, and expect follow-ups on how you felt then and how you feel now. Write down your own view of AI risk before the round, because restating the mission page without a view of your own reads as weak. You do not need to agree with everything Anthropic does.

## How long should you prepare for an Anthropic interview?

Six weeks is enough for most candidates, and the plan below puts the shared rounds first and the values round last.

| Week | Focus | What to do |
| --- | --- | --- |
| 1 | Application and motivation | Read Anthropic's candidate AI guidance and its published views on safety, then write your own first draft of the essay |
| 2 | Coding assessment speed | Do two of the four-level builds above under a 90-minute timer |
| 3 | Live coding that grows | Do the downloader and the message broker above, adding concurrency, timeouts and thread safety in turn while talking aloud |
| 4 | Role technical rounds | Work through the free problems in your role's row of the table above |
| 5 | Design and project deep dive | Work one design problem from the numbers and rehearse a 15-minute project talk |
| 6 | Values round | Tell your stories aloud and write a critique of one Anthropic decision |

## Where can you read more?

The full guide is [How to prepare for an Anthropic interview](https://www.tensortonic.com/guides/anthropic-interview-process?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep). Role guides cover the [Research Engineer](https://www.tensortonic.com/guides/anthropic-research-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Performance Engineer](https://www.tensortonic.com/guides/anthropic-performance-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Applied AI Engineer](https://www.tensortonic.com/guides/anthropic-applied-ai-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) loops round by round.

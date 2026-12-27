# Apple Machine Learning Engineer Interview Questions and Rounds

This page covers the Machine Learning Engineer loop at Apple.

The Apple machine learning engineer interview usually starts with a recruiter call and a hiring manager screen, moves to a technical screen, and ends with a virtual onsite of four to seven interviews of about 45 minutes each. The practice questions below are written by TensorTonic to match the usual format of each round, and they are not copies of questions Apple has asked.

## What are the rounds in the Apple machine learning engineer interview?

| Round | Length | What it tests |
| --- | --- | --- |
| Recruiter call | 30 to 60 minutes | Your background, the team and why Apple |
| Hiring manager screen | 30 to 60 minutes | Your past projects, often in technical detail |
| Technical screen | 45 to 60 minutes | Algorithm problems, often set in a product story |
| Onsite coding | About 45 minutes a round | More algorithms, or a small component that you build and then extend |
| ML fundamentals and ML coding | About 45 minutes a round | Core ML questions and classic algorithms written by hand |
| On-device ML or LLM questions | Depends on the team | Fitting models into phone limits, or how language models work in a product |
| ML system design | About 45 minutes | A complete ML feature, often with a device constraint |
| Behavioral | About 45 minutes | How you work across teams and why this team |

Apple teams tend to run their own loops, so two people interviewing for the same title can see different rounds. Ask your recruiter which topics yours covers.

## What do the Apple coding rounds ask?

The Apple coding rounds ask algorithm problems of medium to hard difficulty, usually with a product story around them. Some loops also ask you to build a small component and extend it as requirements are added.

1. Given heart rate samples from a watch, find the longest stretch in which the highest and lowest readings are no more than 10 beats apart. Then do it for a stream, using as little memory as you can.
2. Reorder a photo slideshow so that no two photos from the same place appear in a row, or report that it cannot be done. Then keep the result as close as possible to the original order.
3. A calendar event repeats every two weeks on Monday and Thursday, with a few dates canceled. Return the next five dates after a given day. Then find the first date on which two repeating events fall on the same day.
4. Build a settings store that sets and reads values by name. Then let a value fall back from the device to the account to the system default. Then notify every part of the app that is watching a setting when the value it sees changes.

Free problems that use the same techniques are [Moving Median](https://www.tensortonic.com/problems/moving-median?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for sliding windows, [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for graphs and [Levenshtein Edit Distance](https://www.tensortonic.com/problems/edit-distance?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) for dynamic programming.

## What do the Apple ML fundamentals and ML coding rounds ask?

The Apple ML fundamentals round asks quick questions on core ML, and the ML coding round asks you to write a classic algorithm with array code and no high-level library. Expect follow-ups on edge cases.

1. Write a bilinear resize that enlarges a grayscale image, and explain what goes wrong at the edges if the pixel centers are not lined up.
2. Write the average over the real items in each sequence of a padded batch, and decide what to return for a sequence that is empty.
3. Write max pooling with a stride, and then the step that sends gradients back to the right input positions.
4. A photo model trained on daytime pictures fails in the evening. Explain what you would collect first and how you would know it was enough.

| Topic | Read | Practice |
| --- | --- | --- |
| Metrics | [Classification metrics](https://www.tensortonic.com/ml-design/classification-metrics?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [Compute Accuracy, Precision, Recall, F1](https://www.tensortonic.com/problems/classification-metrics?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Intersection over Union](https://www.tensortonic.com/problems/iou-bounding-box?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Clustering and neighbors | [Machine learning from scratch](https://www.tensortonic.com/guides/machine-learning-from-scratch?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [K-Means Centroid Update](https://www.tensortonic.com/problems/k-means-centroid-update?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [KNN Distance and Neighbor Lookup](https://www.tensortonic.com/problems/knn-distance?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Vision layers | [BatchNorm, LayerNorm and RMSNorm](https://www.tensortonic.com/guides/batchnorm-vs-layernorm-vs-rmsnorm?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [2D Convolution (Image Filtering)](https://www.tensortonic.com/problems/conv2d-image-filtering?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), [Batch Normalization (Forward)](https://www.tensortonic.com/problems/batch-normalization?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |
| Text | [Embeddings](https://www.tensortonic.com/ml-design/embeddings?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) | [TF-IDF Vectorizer](https://www.tensortonic.com/problems/tfidf-vectorizer?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) |

## What does Apple ask about on-device ML and LLMs?

Apple teams that ship models on phones and watches ask how you would meet limits on time, memory and battery, and teams that work on assistants and text ask how language models behave in a product.

1. Your model has to run while the person is on a video call. Explain what you would measure on the phone, and which part of your feature would give way first.
2. The same photo gives slightly different predictions on two generations of phone. Explain what could cause it, and when it would matter to a person using the feature.
3. A writing assistant sounds just as sure when it is wrong. Explain how you would decide when it should say that it does not know.

Free reading is the lessons on [quantization](https://www.tensortonic.com/llm-internals/quantization?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep), the [KV cache](https://www.tensortonic.com/llm-internals/kv-cache?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [RAG](https://www.tensortonic.com/llm-internals/rag?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep). Free problems are [Decode Attention with a KV Cache](https://www.tensortonic.com/problems/cs336-l10-kv-cache-decode-step?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [Text Chunking for RAG](https://www.tensortonic.com/problems/text-chunking?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## What does the Apple ML system design round ask?

The Apple ML system design round asks for a complete ML feature, and many prompts add a device constraint. Say early which parts run on the phone and which run on a server, and how privacy limits the data you can collect.

1. Design fall detection for a watch, where a missed fall and a false alarm have very different costs.
2. Design a feature that lets people select and copy the text inside a photo, in any language the phone supports.
3. Design a feature that learns when a person usually unplugs their phone and slows charging overnight to protect the battery.

Free reading is the [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and the lessons on [latency](https://www.tensortonic.com/ml-design/latency?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) and [labels](https://www.tensortonic.com/ml-design/labels?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

## What do the Apple project and behavioral rounds ask?

The hiring manager screen usually goes deep on one project, and the behavioral round asks how you have worked with other people. Decide before the interview what you can say about past employers, and describe results in relative numbers when the exact ones are private.

1. Pick one tool on your resume and explain a problem it caused you and how you got around it.
2. What did you measure in your last project that turned out not to matter?
3. Tell me about a time a designer or product manager wanted something the model could not do.
4. Which Apple feature that uses machine learning would you change first, and how?

The guide on [how to explain an ML project in an interview](https://www.tensortonic.com/guides/explain-ml-project-in-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep) gives a structure.

## How long should you prepare for an Apple machine learning engineer interview?

Four weeks at 10 to 15 hours a week is a workable plan for someone who already builds models in PyTorch. Write your project story in week one, because the hiring manager screen often comes first.

| Week | Focus | What to do |
| --- | --- | --- |
| 1 | Project story and coding | Your project explained in five minutes, and one timed algorithm problem a day |
| 2 | ML coding and fundamentals | The problems in the table above, written without notes |
| 3 | The team's area | On-device questions or language model questions, depending on the team |
| 4 | Design and behavioral | Two timed designs and three stories practiced aloud |

## Where can you read more?

The full guide is [Apple machine learning engineer interview](https://www.tensortonic.com/guides/apple-machine-learning-engineer-interview?utm_source=github&utm_medium=official&utm_campaign=ai-lab-interview-prep).

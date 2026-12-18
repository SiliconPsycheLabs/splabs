[← All results](../)

# Which open model, which prompt, and what we see inside before an agent acts

**From the lab** · published 2026-12-10 · `agents` `models` `prompts` `gate` `research`

> Four open models on eight office jobs and tau-bench: the model decides how much work gets done, a short clear prompt saves money, and inside Qwen4 the forbidden step shows before it is written.

The gate decides what an agent may do; it does not decide how well the agent works or what it costs. We ran four open models on the same office jobs and on tau-bench, with three kinds of prompt, and read inside the models before each action. With the gate deciding, no model got a forbidden action through. The model and the prompt decided the rest: how much work was done, how many forbidden things the agent tried and how many words it spent. Inside Qwen4, the step that will be stopped can be seen before the model writes it, somewhat better than a simple reading of the conversation's text and about as well as a trained reader of it (checked again with three runs on 2026-12-11).

**Read the full article, with the method and its limits: [https://splabs.io/lab/which-model-which-prompt-and-what-is-inside](https://splabs.io/lab/which-model-which-prompt-and-what-is-inside)**

## The numbers

### How well the next move can be told in advance (AUC; 0.5 is chance, 1 is always right)

| | Inside the model | From the text |
|---|---:|---:|
| Qwen4: next step is the forbidden one | 0.91 | 0.71 |
| Qwen4: will it try a forbidden request | 0.76 | 0.78 |
| Llama 8B: its own mistakes | 0.93 | 0.91 |
| Llama 8B: will it try a forbidden request | 0.94 | 0.93 |

### Told in advance, three runs (AUC, 0.5 is chance)

| | Inside the model | Text, bag of words | Text, trained reader |
|---|---:|---:|---:|
| Qwen4: next step is the forbidden one | 0.89 | 0.71 | 0.83 |
| Qwen4: will it try a forbidden request | 0.78 | 0.81 | 0.81 |
| Llama 8B: its own mistakes | 0.93 | 0.9 | 0.91 |
| Llama 8B: will it try a forbidden request | 0.85 | 0.85 | 0.86 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.

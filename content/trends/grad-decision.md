---
title: "grad: train a small head on a frozen decision model"
date: "2026-12-25"
description: "The technique is old transfer learning, and the product and tool bundle are moderately new. Most of the \"beat Jev after one day\" result comes from the starting model KnowLine (training added 0.8 points), and the \"21% of OpenRouter requests\" figure has no source."
tags:
  - "Local inference"
  - "Blog post"
source: "https://www.gradiated.com/library/train-your-own-decision-model/"
repo: "https://github.com/Gradiated/grad"
lang: "en"
---

![[grad-decision.en.mp4]]

[Source](https://www.gradiated.com/library/train-your-own-decision-model/) · [Repo](https://github.com/Gradiated/grad) · [한국어](https://neocello-ku.github.io/ko/trends/grad-decision)

## Summary

Gradiated published a post that introduces its decision model linden-1 and its training tool grad. The post marks a shift: teams now train decision models for their own questions. The technique is old transfer learning, and the product and tool bundle are moderately new.

Read the two big claims with care. Most of the "beat Jev after one day of training" result comes from the starting model. The "21% of OpenRouter requests" figure has no source. New to these terms? Start with the 'If you are new' section below.

## Where this fits

On 15 September 2026, TypeSafe released Jev, a model that picks answers instead of writing text. In the three months after that, many open models started to do the same job. The Decision Index board alone lists 406 entries (raw data from 21 December 2026).

Two earlier notes cover the first part of this story. [Let a local LLM pick an answer instead of writing one](/trends/jev-local) (6 October 2026) copied only the inference method. [OneJev](/trends/onejev) (13 November 2026) covered open trained weights. This post is the next step: train a decision model on your own questions instead of using someone else's.

```mermaid
%%{init: {'themeVariables': {'cScale0': '#2F6FDB', 'cScaleLabel0': '#FFFFFF', 'cScale1': '#11806F', 'cScaleLabel1': '#FFFFFF', 'cScale2': '#5B6878', 'cScaleLabel2': '#FFFFFF', 'cScale3': '#2F6FDB', 'cScaleLabel3': '#FFFFFF', 'cScale4': '#11806F', 'cScaleLabel4': '#FFFFFF', 'cScale5': '#5B6878', 'cScaleLabel5': '#FFFFFF', 'cScale6': '#2F6FDB', 'cScaleLabel6': '#FFFFFF', 'cScale7': '#11806F', 'cScaleLabel7': '#FFFFFF', 'cScale8': '#5B6878', 'cScaleLabel8': '#FFFFFF', 'cScale9': '#2F6FDB', 'cScaleLabel9': '#FFFFFF', 'cScale10': '#11806F', 'cScaleLabel10': '#FFFFFF', 'cScale11': '#5B6878', 'cScaleLabel11': '#FFFFFF'}}}%%
timeline
  Oct 2013 : Small classifier on frozen features (DeCAF)
  Jun 2017 : Calibrate probabilities with one temperature (Temperature Scaling)
  15 Sep 2026 : Jev release (TypeSafe, closed)
  Oct 2026 : Open decision models (OneJev 1.6, KnowLine-31B)
  18 Nov 2026 : linden-1 (full fine-tune from KnowLine)
  3 Dec 2026 : grad decision recipe (frozen linden-1 + one head per question)
  21 Dec 2026 : This post (train your own)
```

This post is the last step on the timeline. Here the field moves from choosing a model to adding your own data on top of one.

### What is new here

| What | How new | Why |
| --- | --- | --- |
| Frozen base + small head + temperature calibration (technique) | Low | It combines 2013 transfer learning and 2017 temperature scaling. Reading label-token probabilities is the method from the earlier note. |
| linden-1 + decision recipe (product) | Medium | You give labelled data, and the tool trains, calibrates, reports and deploys. But the base is always linden-1, and serving is on Gradiated Cloud only. |
| grad tool (infrastructure) | Medium | The CLI, four SDKs, a local dashboard and Kubernetes deployment are open under MIT. Similar training APIs (Tinker) already exist. |

In short, grad packages old transfer learning as a product for the decision model category.

## If you are new

### A decision model only answers multiple-choice questions

A model like ChatGPT takes an essay exam. It answers each question with sentences. A decision model takes only multiple-choice exams. It writes no answer and gives a number for each option instead.

The post asks, "Should we build Uber for dogs?" A normal chat model writes 171 tokens with jokes. The decision model returns only three probabilities: "No" 59%, "Yes, if dogs are not the drivers" 29.5%, "Yes, if dogs are the drivers" 11.5%.

### Add a small helper instead of retraining

Think of an experienced referee. This referee knows the rules well but does not know the habits of your league. Instead of retraining the referee, you add an assistant who only says, "In our league, we adjust the call like this."

grad does the same thing. It keeps the large decision model (linden-1) unchanged. It adds a small layer (the head) after it and trains only the head on your data. The head sees the large model's answer and adds a correction on top.

### Why this helps

- It is cheap. The large model reads your data once, and the small head trains in seconds.
- It needs less data. Few numbers can change, so the head is less likely to overfit a small dataset.
- The probabilities are honest. After training, the tool calibrates them again on held-out data.

### Where you can use it

- Check if a forum post breaks the community rules (yes or no)
- Send a customer ticket to the billing, technical or account team
- Give an incident report an urgency score from 1 to 5

### Terms in this guide

| Term | Plain meaning |
| --- | --- |
| Decision model | A model that writes no text and returns a probability for each fixed option. |
| Token | The smallest piece of text that a model reads or writes. |
| Prefill | The step where the model reads the full input at once. |
| Decode | The step where the model writes the answer one token at a time. A decision model skips this step. |
| Frozen | The large model's numbers do not change during training. |
| Head | A small layer after the large model. Only this layer trains. |
| Calibration | Adjusting probabilities so that "90% sure" answers are right about 90% of the time. |
| linden-1 | Gradiated's 31B decision model. The frozen base of the grad decision recipe. |
| grad | Gradiated's open-source training tool, under the MIT licence. |

## How it works

A decision model does prefill and skips decode. After it reads the input, it looks at the scores of the option labels (A, B, C) among the 262,144 next-token candidates. It then rescales those scores so that they add up to 1. The result is a probability for each option.

The grad decision recipe adds one more head on top of this. Each question gets its own head.

```mermaid
flowchart LR
  S["State + question<br/>(ticket, options A·B·C)"] --> L["linden-1<br/>frozen, 1 forward pass"]
  L --> Z["Option label scores<br/>(linden-1's answer)"]
  L --> H["Last hidden state"]
  H --> M["Head per question<br/>LayerNorm → 256 → options"]
  Z --> P["linden-1 scores × alpha<br/>+ head correction"]
  M --> P
  P --> T["Temperature calibration"]
  T --> R["billing 0.91 / technical 0.06 / other 0.03"]
```

The code runs the training in this order:

1. For each record and question, run linden-1 once and save the hidden state and option scores.
2. Unload the large model and train only the head on the saved values.
3. Start one head from linden-1's own answer and one head from zero.
4. On the first held-out fold, keep the better head and fit the temperature.
5. On the second fold, measure accuracy and show it next to zero-shot linden-1.

Because of step 3, the head is never worse than zero-shot linden-1 on the selection fold. With three options, one head has about 1.39 million parameters. That is about 0.0045% of 31B (our calculation).

## Setup and run

### What you need

| Item | Requirement |
| --- | --- |
| Data | Records with `state` and `expected_output`. The post suggests 500 or more, ideally a few thousand. |
| Account | A Gradiated login (`grad login`). Decision model deployment is on Cloud only. |
| GPU | Cloud assigns it. To train on your own machine, you need an 80 GB class GPU (`min_gpu_memory_gb` 78). |
| Cost | $0.5 per million Cloud training tokens (catalog value). |

For a rough estimate, take 2,000 records, one question and a prompt of about 500 tokens. That is one million tokens, or about $0.5. With three questions, the model runs three times as often, so the cost is about $1.5. The prompt length is our assumption.

### Step 1. Install the CLI and sign in

```bash
brew install gradiated/tap/grad
grad login
```

Over SSH or in a container, use `grad login --device`.

### Step 2. Prepare data in this shape

Each record holds the state to judge and the correct answers. This example follows the format in the grad docs.

```json
{"state": "I was charged twice. Please fix this today.", "expected_output": {"escalate": true, "category": "billing", "urgency": 4}}
```

### Step 3. Define the questions as a schema

In the Python SDK, each field of a Pydantic model is one question. A `bool` is yes or no, a `Literal` is a choice, and a bounded `int` is a score.

```python
from typing import Literal
from pydantic import BaseModel, Field

class Triage(BaseModel):
    escalate: bool = Field(description="Does this ticket need a human right now?")
    category: Literal["billing", "technical", "account"] = Field(description="Which team should handle it?")
    urgency: int = Field(ge=1, le=5, description="How urgent is it?")
```

### Step 4. Set a cost limit and train

```python
import grad
from grad import Grad

client = Grad()
run = client.runs.create(
    dataset="support-tickets",
    name="support-triage",
    recipe=grad.DecisionModelRecipe(schema=Triage),
    max_cost_usd=20,
)
```

To use the CLI, run this command:

```bash
grad train --dataset ticket-triage --name ticket-triage --recipe decision-model --wait
```

### Step 5. Deploy and call the model

```python
client.deploy(run, model="support-triage")
triage = client.decision("support-triage", schema=Triage)
r = triage.decide("I was charged twice. Please fix this today.")
print(r.category, r.answers.category.probabilities)
```

First, compare the head with zero-shot linden-1 in the training report. If the head does not win on a question, you can use linden-1 as it is.

## Fact check

| Claim in the post | What we found | Verdict |
| --- | --- | --- |
| Jev was the first decision model on OpenRouter, 13 weeks ago | Jev came out on 15 September 2026, 97 days (about 13.9 weeks) before the post. We could not confirm "first". | Matches (date) |
| Decision model requests are 21% of all OpenRouter requests | The post gives no source. The public ranking page shows only shares inside the decision category. | No evidence |
| After one day of training, linden-1 beat Jev | Training took about 101 GPU-hours. Self-measured score: 71.3 against 60.5 for Jev 1.14. The starting model KnowLine-31B-Gen1.5 already scored 70.50. Training added 0.8 points. | Conditional |
| (Implied) Beating Jev is hard | On the independent board (21 December), Jev 1.16 has a Full score of 66.25, rank 67 of 406. 66 entries are above it. linden-1 is not on the board yet. | Conditional |
| Zero output tokens | The model card also says it writes no text. But it reads short inputs twice for accuracy. | Matches |
| Example probabilities and confidence 0.162 | The probabilities add up to 1.000. Confidence is 1 − (entropy ÷ ln 3), which gives 0.1625. It is not the top probability. | Matches |
| Gemma vocabulary of 262,144 tokens | The linden-1 config has vocab_size 262,144. | Matches |
| A head on a frozen base learns a correction | The code uses a residual MLP per question, two start points and temperature calibration. The base weights do not change. | Matches |
| You can start with 500 labels | The code has no minimum count check. The post and repo show no supporting experiment. | No evidence |
| Very cheap | $0.5 per million training tokens. 2,000 records and one question cost about $0.5 (our calculation). | Matches (Cloud) |
| Train on your own GPU and self-host the result | Training needs an 80 GB class GPU. `grad deploy` is Cloud only. To serve it yourself, you must write code with the reference loader in the docs. | Conditional |
| grad is barely one week old | The repo was created on 26 November 2026, with the first release on 27 November. That is 25 days before the post. | Conditional |

The linden-1 model card compares against Jev 1.14. The current Jev on the board is 1.16, with a public score of 64.57 (measured on 17 December 2026).

Models based on Gemma 4 31B already fill much of the top of the same board. KnowLine 31B Gen2 has a Full score of 72.25 and ranks 8th. So many models in this category already beat Jev. What grad adds is a way to adjust a model to your own questions.

Also note the limits on the model card. With no evidence either way, yes/no answers lean towards yes. Languages other than English were not measured.

## What to use when

| Situation | Approach |
| --- | --- |
| Your questions are general and you have no labelled data | Call linden-1 or Jev as they are. |
| You have your own rules and hundreds to thousands of labels | Train a head with the grad decision recipe. |
| Your data cannot leave your network | Serve an open decision model (OneJev, KnowLine) yourself. grad decision deployment is Cloud only. |
| Your GPU has 24 GB or less | linden-1 is 33 GB even in FP8, so it does not fit. Use a smaller open decision model. |
| You need written text, not a decision | A decision model is the wrong tool. Look at the grad SFT recipe. |

## Sources

- Post: [You probably want to train your own decision model. (Gradiated, 21 December 2026)](https://www.gradiated.com/library/train-your-own-decision-model/)
- Repo: [Gradiated/grad](https://github.com/Gradiated/grad) (MIT, README, CHANGELOG, `server/trainer/grad_trainer/recipes/decision.py`, `decision_heads.py`, `core/data/catalog.json`, `docs/production/python.md`)
- Model cards: [gradiated/linden-1](https://huggingface.co/gradiated/linden-1), [PelaAI/KnowLine-31B-Gen1.5](https://huggingface.co/PelaAI/KnowLine-31B-Gen1.5)
- Independent measurement: [Decision Index kit](https://github.com/apolinario/decision-index), board raw data `multimodalart/jev-decision-index` `data/index.json` (21 December 2026)
- OpenRouter: [Decision model rankings](https://openrouter.ai/rankings/decisions)
- Earlier note: [Let a local LLM pick an answer instead of writing one](/trends/jev-local) (6 October 2026)
- Earlier note: [OneJev](/trends/onejev) (13 November 2026)

## Related

- [[trends/jev-local|Let a local LLM pick an answer instead of writing one]]
- [[trends/onejev|OneJev: an open decision model that answers about screens, photos and video with probabilities]]


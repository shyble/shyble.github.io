---
layout: post
title: "Five Years, One Architecture: How AI Reorganised Work"
author: Kürşat Kutlu Aydemir
date: 2026-11-29 18:00:00 +0300
tags: ["AI", "History of AI", "Economy", "Organizations"]
---

*A short history of the model architectures behind the last five or six years of AI, and of what they did to automation, to the economy and to the way teams are organised.*

![Milestones from 2017 to 2026: the Transformer, scaling laws and GPT-3, code assistants, ChatGPT, open weights and retrieval, long context and reasoning, agents, the harness](/images/blog/2026-11-29-five-years/timeline.svg)

## The surprising part: the architecture barely changed

The Transformer architecture, introduced in 2017, is still the core of almost every large model in production. It has been refined many times but not replaced. Positions are encoded differently, the feed-forward layers are gated, attention heads share their keys and values to save memory, and the largest models route each token through a few experts out of many. But the shape is the same; layers of attention and feed-forward blocks, stacked deep, trained to predict the next token.

Everything around it has been changing; how much data and compute went in, how models were trained after pretraining, how they were run, and what they were connected to. That is the real history of the last five years, and each step moved something in the economy.

![The Transformer at the centre, refined but not replaced, with the layers that changed around it: scale, post-training, inference and connections](/images/blog/2026-11-29-five-years/core.svg)

## 2020: scale becomes a strategy

In 2020 two things happened close together. Scaling-law papers showed that a model's loss falls predictably as you add parameters, data and compute. And GPT-3 showed that a single model that could translate, summarise, write code and answer questions, steered only by a few examples in its prompt as what that predictability buys.

That last part, in-context learning, was the economic surprise. Until then, automating a task with machine learning meant collecting labelled data for that task and training a model for it. We have been telling ML engineers not to use neural networks for every task. Now you could *describe* the task. The unit of automation moved from "tasks you have data for" to "tasks you can explain".

The business model followed. A model too big for most companies to train became a service behind an API, and the prompt became the new interface.

## 2021–2022: from completion to assistance

The next two years turned a raw text predictor into something people could work with. Code models arrived, and with them the first AI tool most engineers used every day: autocomplete that wrote whole functions. One controlled study found developers finished a programming task about 55% faster with it. It was the first time many of us felt a model change the pace of our own work.

Then came instruction tuning and reinforcement learning from human feedback, which taught models to follow requests rather than merely continue text. Compute-optimal training (the "Chinchilla" result) showed that many models were too big for their data, and that smaller models trained on more tokens did better for the same budget. That quietly reset the industry's cost assumptions. At the same time, open image models showed that state-of-the-art generative models could also be released and run by anyone.

In November 2022, ChatGPT put all of this in front of everyone. The model underneath was a conversational version of one developers already had; the breakthrough was the interface, a free chat window anyone could use. Within weeks it had changed the public conversation about AI.

## 2023: every company starts building

2023 was the year organisations moved from "should we try this?" to "who owns this?"

Three patterns spread at once:

- **Retrieval**: Models did not know a company's own documents, so teams connected them to search over their own data. Vector databases and "chat with your documents" became the default enterprise project.
- **Open weights**: Capable open models meant companies could run models themselves, fine-tune them, and keep data in-house. The question "which API?" became "API or our own?".
- **Efficiency work**: Better attention kernels, quantisation and mixture-of-experts models made the same capability far cheaper to serve.

The first serious productivity evidence appeared too. A study of customer support agents found AI assistance raised productivity by about 14% on average, and by over 30% for the least experienced staff. That finding mattered more than the headline number: the technology compressed the gap between novices and experts. It changed how people thought about training, seniority and hiring.

The same year, research alternatives to attention drew wide attention of their own. None displaced the Transformer in production, but they reminded the field that its design is a choice, not a law.

## 2024: longer, multimodal, and thinking before answering

In 2024 the frontier moved in three directions.

Context windows grew from thousands of tokens to hundreds of thousands, and in some cases to a million. Whole codebases, contracts or books could be put in front of a model at once. The cost was real, though: attention compares every token with every other one, so long contexts are expensive to run, and memory became one of the main constraints on serving.

Models became natively multimodal, reading and producing images and audio alongside text, which opened voice assistants and document understanding to the same models.

Most important for automation, reasoning models arrived. Trained with reinforcement learning to work through a problem step by step before answering, they traded more computation at answer time for better results on mathematics, code and planning. "Thinking longer" became a dial you could pay for.

Meanwhile prices fell fast. By several estimates, the cost of a response at a fixed level of quality fell by roughly an order of magnitude a year. Tasks that were too expensive to automate in January were cheap by December.

## 2025: open reasoning, agents and the capex shock

Early 2025 delivered a market lesson. An open-weights reasoning model trained at a reported fraction of the usual cost matched leading closed models on many benchmarks, and chip stocks lost hundreds of billions of dollars of value in a day. The lesson was not that compute stopped mattering. Spending on data centres kept rising. The lesson was that efficiency gains spread quickly, and a lead built only on spending is fragile.

The bigger change of 2025 was agents: models that do not just answer but act. They call tools, run code, browse, edit files, and keep going until a task is done. Coding agents were the first to work reliably enough to change daily practice. Open protocols for connecting models to tools and data spread, so one model could work with a company's systems without custom integration for each.

Automation changed shape again. The unit was no longer a reply but a *task*: fix this bug, reconcile these accounts, draft and send these updates. The human role moved from doing the work to specifying, reviewing and owning it.

## 2026: agents go to work

This year agents moved from demos and coding tools into ordinary work, running long tasks across a company's own systems with people checking in rather than driving each step. The question changed again, from "can it do this?" to "can we trust it unattended, and what does it cost to run?"

It was also the year of the *harness*: the loop, tools, memory and permissions wrapped around a model. The same model could do a mediocre or an excellent job depending on its harness, which fits this whole story. Once again, much of the progress happened around the architecture, not inside it.

![How the unit of automation changed: labelled data, a description, a reply, a whole task, unattended work](/images/blog/2026-11-29-five-years/automation.svg)

## What it did to organisations

From inside engineering organisations, the effects have been clearer than any macroeconomic statistic.

**Review became the bottleneck**: When generating a draft, a patch or an analysis costs almost nothing, the scarce resource is someone who can judge it. Senior people spend more time reviewing and less time producing.

**The entry level got harder**: The tasks juniors used to learn on (first drafts, small fixes, routine tickets) are the easiest to automate. Teams now have to design apprenticeship deliberately instead of getting it for free.

**Small teams do more**: Startups now reach real products and revenue with a handful of people. Inside larger companies the same thing shows up as fewer handoffs: one person with agents can cover work that used to cross three teams.

**Process moved to specification**: The clearer the description of a task, the better a model performs it. Writing precise requirements, tests and acceptance criteria went from good practice to the main lever on output.

**Platform and governance teams grew**: Someone has to own model access, cost, data boundaries, evaluation and risk. AI became infrastructure, and infrastructure gets a team.

## What it did to the economy

At the level of the economy, three effects stand out.

First, **capital moved to compute**. The largest technology companies are spending hundreds of billions of dollars a year on data centres, chips and power. Electricity and cooling have become strategic questions, and the AI build-out is now visible in energy planning.

Second, **intelligence got cheaper per unit, but total spending rose**. Falling prices did not shrink the market. They expanded it, as every price drop made new uses viable. This is the familiar pattern of a general-purpose technology.

Third, **the gains have been real but uneven**. They are strongest in language-heavy work: support, software, writing, analysis. They are much weaker where work is physical, regulated, or depends on trust built over time. The productivity statistics have moved more slowly than the anecdotes, as they did for electricity and computers before.

## The lesson I take from it

Looking back, the architecture was the quiet constant and everything else moved. But the constant shaped the economics. Its costs decide which tasks are cheap enough to automate: how compute grows with context, how much memory serving needs, what training at scale requires. Each efficiency gain unlocked a new wave of automation, and each wave reorganised the people around it.

That is why I don't think the story of AI over the next five years will be only about bigger models. It will also be about cost, reliability and efficiency, and about which designs make useful intelligence cheap and dependable enough to trust with real work. The last five years showed how much a single architecture could carry. The next five will show how far efficiency can take it, and where it runs out.

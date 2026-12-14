<h1><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/hello-anthony-still.svg?v=bacaae37"><img src="./assets/hello-anthony.svg?v=0931dc04" alt="Hi there! Anthony Zhang, data science student at SUSTech." width="100%"></picture></h1>

<p align="center"><strong>Hangyuan (Anthony) Zhang</strong> · Data Science at SUSTech · Class of 2027</p>

I build models that [screen rock photos for possible meteorites](https://github.com/LAnthonyJ/meteorite-classification-model) and [turn business questions into SQL](https://github.com/LAnthonyJ/datalens-text-to-sql). I like digging into the cases where two models disagree.

<p align="center"><a href="https://lanthonyj.github.io/Hangyuan-Zhang-CV.pdf">CV</a> · <a href="https://lanthonyj.github.io/">Portfolio</a> · <a href="#open-source-contributions">Open source</a> · <a href="mailto:zhanghangyuan19@163.com">Email me</a></p>

## ⭐ Selected projects

### [Meteorite Classification Model](https://github.com/LAnthonyJ/meteorite-classification-model)

<a href="https://github.com/LAnthonyJ/meteorite-classification-model"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/litholens-still.svg?v=296b15c2"><img src="./assets/litholens.svg?v=9154f34d" alt="Meteorite Classification Model. The team submitted test photo 000120 as a meteorite and 000070 as a non-meteorite." width="100%"></picture></a>

I proposed 21 texture measurements for our five-person team's screening model. The final ensemble reached **0.86046 F1** on the private competition test. When I tuned for validation F1, texture reduced false alarms but increased misses. I also tested how many photos would need human review at a high recall target.

[Screening results](https://github.com/LAnthonyJ/meteorite-classification-model/tree/master/study/screening) · [Reproduce](https://github.com/LAnthonyJ/meteorite-classification-model/blob/master/MODEL_CARD.md#reproduce-the-published-results) · [Compare all four models](https://github.com/LAnthonyJ/meteorite-classification-model/blob/master/study/README.md) · [Inspect the mistakes](https://github.com/LAnthonyJ/meteorite-classification-model#error-analysis) · [Competition results](https://github.com/LAnthonyJ/meteorite-classification-model#competition-results)

### [DataLens Text-to-SQL](https://github.com/LAnthonyJ/datalens-text-to-sql)

<a href="https://github.com/LAnthonyJ/datalens-text-to-sql"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/datalens-still.svg?v=77d512d0"><img src="./assets/datalens.svg?v=86cfe1a4" width="100%" alt="How many mills were built in 2024? The model writes a SQLite query that counts two mills in the first test database."></picture></a>

I built a bilingual data analysis assistant and fine-tuned Qwen3.5-0.8B to translate English questions into SQL. At a 512-token limit, the model solved **208 of 1,034 Spider questions**, up from 66 for raw Qwen. I also [investigated a drop in JOIN accuracy](https://github.com/LAnthonyJ/datalens-text-to-sql/blob/main/evaluation/extension/JOIN.md) on a separate business test.

[Try four examples](https://lanthonyj.github.io/datalens.html) · [Reproduce](https://github.com/LAnthonyJ/datalens-text-to-sql/blob/main/MODEL_CARD.md#reproduce) · [Better JOINs, lower overall accuracy](https://github.com/LAnthonyJ/datalens-text-to-sql/blob/main/evaluation/extension/MIXED.md)

### [Intelligent Scissors](https://github.com/LAnthonyJ/intelligent-scissors-java)

<a href="https://github.com/LAnthonyJ/intelligent-scissors-java"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/intelligent-scissors-still.svg?v=5e52d7cc"><img src="./assets/intelligent-scissors.svg?v=1bd05b6d" alt="Intelligent Scissors — I connected clicks along image edges using shortest paths." width="100%"></picture></a>

I used Sobel gradients and Dijkstra’s algorithm to trace an object as the cursor moves. Eight anchors are enough to cut out this leaf in my Java editor. [Try the leaf sample](https://github.com/LAnthonyJ/intelligent-scissors-java#try-the-leaf-sample) · [Read the pathfinder](https://github.com/LAnthonyJ/intelligent-scissors-java/blob/main/dsbb_project/src/PathFinder.java)

## Open source contributions

<a href="https://github.com/linshenkx/prompt-optimizer"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/prompt-optimizer-still.svg?v=d7e146a5"><img src="./assets/prompt-optimizer.svg?v=af424858" alt="Prompt Optimizer: rewrite a draft, test both prompts on the same input, and compare the answers." width="100%"></picture></a>

**[Prompt Optimizer · Merged PR #379](https://github.com/linshenkx/prompt-optimizer/pull/379)** · I added token usage reporting for non-streaming chat completions and tested missing counts, zeros and cached input tokens. [Upstream project](https://github.com/linshenkx/prompt-optimizer)

## 🔬 More projects

- **[Intent-Aware Prompt Optimization Agent](https://github.com/LAnthonyJ/prompt-optimizer/tree/intent-evaluation/intent-evaluation)** · My experimental fork checks whether rewrites preserve user requirements. A frozen prompt pair corrected 17 answers and lost 5 across 1,319 GSM8K questions.
- **[Language Model for Education](https://github.com/LAnthonyJ/language-model-for-education)** · I tested whether gains on a small holdout transferred to 13,680 public questions. [Why identical replies received different scores](https://github.com/LAnthonyJ/language-model-for-education/tree/main/docs/classroom)
- **[High-Frequency Stock Factors](https://github.com/LAnthonyJ/hadoop-high-frequency-stock-factors)** · I computed 20 market factors in one Hadoop job. Runtime fell from over 100 seconds to 24 seconds in the [course benchmark](https://github.com/LAnthonyJ/hadoop-high-frequency-stock-factors#course-results).
- **[Soccer Match Forecasting](https://github.com/LAnthonyJ/soccer-match-forecasting)** · I evaluated 4,257 forecasts and found a trade-off between correct picks and log loss in a [separate 193-match comparison](https://github.com/LAnthonyJ/soccer-match-forecasting/tree/master/docs/evaluation).
- **[CartPole Reinforcement Learning](https://github.com/LAnthonyJ/AI_Intellgence_B_Project)** · I added [training loss alongside evaluation scores](https://github.com/TOGAWA-NAGASAKI/AI_Intellgence_B_Project/commit/959b80585514db05e79ac854873c558b4647e882) to our team's behavioral cloning experiment.

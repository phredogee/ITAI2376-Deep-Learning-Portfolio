# Final Project — GridironGPT Intelligent DFS Agent

**Course:** ITAI 2376 — Deep Learning  
**Student:** Alfredo C. Garza

## Project focus

Create a **process-automation intelligent agent** that combines language-based planning, controlled tools, memory and learning from user feedback.

## Architecture and implementation

The project uses a planning-then-execution architecture. A local Qwen 3.5 4B model through Ollama interprets requests; Python components generate synthetic slates and use a SciPy mixed-integer optimizer to construct DraftKings-style lineups. A Streamlit interface displays decisions, audit events and user feedback.

SQLite persists strategy statistics. An epsilon-greedy policy explores among balanced, max-projection and best-value strategies, then favors those with higher average reward. It does not retrain a language model.

## Verified results

- **10 of 10** automated tests passed.
- Three strategy examples generated valid nine-player synthetic lineups.
- Demonstration feedback recorded one acceptance for balanced (+3 total reward) and rejections for two other strategies (-1 each).
- Model failures and prohibited requests were included in the automated tests.

The player pool, projected points and feedback sample are synthetic/demonstrative. They are **not** evidence of real-world DFS profitability or predictive superiority.

## Authoritative code

- [Agent source, tests, README and six technical documentation files](https://github.com/phredogee/GridironGPT/tree/deep-learning-final/gridiron_gpt/gridiron_streamlit_demo/intelligent_agent)
- [Pinned final implementation commit](https://github.com/phredogee/GridironGPT/commit/f64c7398)

**Artifact status:** Linked to complete public source-code repository; code deliberately not duplicated here.

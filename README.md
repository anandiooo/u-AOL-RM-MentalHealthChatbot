# Temporal Causal Mental Health Chatbot

A research prototype that reads a conversation over time, builds a graph of how symptoms and triggers connect for that person, and estimates an early-warning risk level.

Final project (AOL) for RM at BINUS University.

> **This is not a medical tool.** It matches keywords and applies hand-set weights. Don't use it to diagnose anyone or to make decisions about their care.

## How it works

1. **Emotion detection:** matches Indonesian and English keywords to emotions such as stressed, anxious, sad, or hopeless.
2. **Extraction:** finds the symptoms, triggers, and mechanisms mentioned in each message.
3. **Graph:** links them over time in a Temporal Personal Causal Graph (TPCG).
4. **Risk estimate:** combines the weights into a low, medium, or high level.
5. **Explanation:** exports the graph as an interactive HTML page, so you can see why the score came out that way.

You can change the keywords in `configs/model_config.yaml`, and the weights and thresholds in `configs/risk_rules.yaml`.

## Getting started

You need Python 3.10 or newer.

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

To run the pipeline on the sample conversations without the UI:

```bash
python src/scripts/run_pipeline.py
```

To run the tests:

```bash
pip install pytest
pytest
```

## Project structure

```text
configs/            Keywords, weights, and thresholds
src/tcmh_chatbot/   Emotion, extraction, graph, and risk modules
src/scripts/        Command-line scripts
src/data/sample/    Sample conversations
streamlit_app.py    Demo UI
tests/              Tests for the predictor and the graph
```

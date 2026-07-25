# Overcooked-AI — Hierarchical Human-AI Coordination (PyTorch)

<p align="center">
  <img src="./images/layouts.gif" width="100%">
  <br><i>Example layouts from the Overcooked-AI environment</i>
</p>

A PyTorch fork of the cooperative **[Overcooked-AI](https://github.com/HumanCompatibleAI/overcooked_ai)** benchmark, extended with **hierarchical, skill-based reinforcement-learning agents** and a real-time pipeline for **adaptive human-AI coordination driven by physiological feedback**.

---

## About this fork — my contributions

- **Hierarchical policy agents (PyTorch)** — reimplemented cooperative agents with hierarchical skill discovery/selection rather than flat policies, improving coordination on complex layouts.
- **Physiology-aware coordination** — connected the agents to models that infer a human collaborator's mental state from **EEG / ECG / eye-tracking**, so agents adapt their skills to the human in real time.
- **Interpretable actions** — agents expose human-readable explanations for the skills they choose.
- **Real-time human-in-the-loop demo** — streaming infrastructure (Lab Streaming Layer), containerized services (Docker), and FastAPI APIs for live human-AI play.

> **Related research:** "Partner-aware hierarchical skill discovery for robust human-AI collaboration" (*Expert Systems with Applications*, under review) and "Adaptive human-AI coordination via hierarchical action disentanglement" (*TMLR*, under review).

---

## Key features

- 🧠 Hierarchical policy learning in PyTorch
- 🤝 Fully cooperative multi-agent setting
- 🔁 Compatible with standard RL pipelines
- 🧪 Benchmark-ready Overcooked-AI environment
- ⚙️ Extensible with new layouts, agents, and skills

## Installation

```bash
conda create -n overcooked python=3.10
conda activate overcooked
pip install -r requirements.txt
pip install -e .
```

## Demo

The web demo for playing with trained agents (or collecting human-AI data) lives in
[`src/overcooked_demo`](src/overcooked_demo).

## Credits & citation

Built on **Overcooked-AI** by the Center for Human-Compatible AI. If you use this
environment, please cite the original work:

```bibtex
@article{carroll2019utility,
  title   = {On the Utility of Learning about Humans for Human-AI Coordination},
  author  = {Carroll, Micah and Shah, Rohin and Ho, Mark K and Griffiths, Thomas L
             and Seshia, Sanjit A and Abbeel, Pieter and Dragan, Anca},
  journal = {NeurIPS},
  year    = {2019}
}
```

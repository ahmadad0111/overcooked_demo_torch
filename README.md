# Overcooked-AI 🧑‍🍳🤖 (PyTorch Hierarchical Policy Agents)

<p align="center">
  <img src="./images/layouts.gif" width="100%"> 
  <i>Example layouts from the Overcooked-AI environment</i>
</p>

## 🚀 Overview

This repository provides a **PyTorch implementation of hierarchical policy agents** for the Overcooked-AI environment—a widely used benchmark for cooperative multi-agent reinforcement learning.

The goal is to learn structured policies that decompose high-level coordination (e.g., task allocation) into low-level actions, enabling more efficient and scalable teamwork between agents.

---

## 🥘 Environment: Overcooked-AI

Overcooked-AI is a cooperative multi-agent environment inspired by the game *Overcooked*.

### Objective
Agents must collaborate to:
- Gather ingredients  
- Cook soups  
- Deliver orders efficiently  

Each soup requires:
1. Adding ingredients (up to 3)  
2. Waiting for cooking  
3. Delivering the final dish  

Success depends heavily on **coordination, task division, and timing**.

---

## ✨ Key Features

- 🧠 **Hierarchical policy learning (PyTorch)**
- 🤝 Cooperative multi-agent setting  
- 🔁 Compatible with standard RL pipelines  
- 🧪 Benchmark-ready environment  
- ⚙️ Easy to extend with new layouts or agents  

---

## ⚙️ Installation

### 1. Create environment
```bash
conda create -n overcooked python=3.10
conda activate overcooked
pip install -r requirements.txt
pip install -e .

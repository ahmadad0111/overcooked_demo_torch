# Overcooked-AI 🧑‍🍳🤖 (PyTorch Hierarchical Policy Agents)

<p align="center">
  <img src="./images/layouts.gif" width="100%"> 
  <i>Example layouts from the Overcooked-AI environment</i>
</p>

## Introduction 🥘

Overcooked-AI is a benchmark environment for fully cooperative human-AI task performance, based on the wildly popular video game [Overcooked](http://www.ghosttowngames.com/overcooked/).

The goal of the game is to deliver soups as fast as possible. Each soup requires placing up to 3 ingredients in a pot, waiting for the soup to cook, and then having an agent pick up the soup and delivering it. The agents should split up tasks on the fly and coordinate effectively in order to achieve high reward.

You can **try out the game [here](https://humancompatibleai.github.io/overcooked-demo/)** (playing with some previously trained DRL agents). To play with your own trained agents using this interface, or to collect more human-AI or human-human data, you can use the code [here]([https://github.com/HumanCompatibleAI/overcooked_ai/tree/master/src/overcooked_demo](https://github.com/ahmadad0111/overcooked_demo_torch/tree/main/src/overcooked_demo). 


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

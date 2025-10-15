# Code for GenAI course

This repository contains a bunch of code samples from the GenAI course.

## Installation

You will need Python to run the examples.

### Virtual environment

Start with creating a virtual environment.

```shell
python -m venv .venv
```
Activate it:

- On Windows:
```shell
.venv\Scripts\activate
```
- On macOS/Linux:
```shell
source .venv/bin/activate
```
### Install dependencies

First make sure you have `pip` installed and updated:

```shell
python -m pip install --upgrade pip
```

Then install the dependencies:

```shell
pip install jupyter matplotlib torch torchvision
```

### Start Jupyter Notebook

You can start Jupyter Notebook with:

```shell
jupyter notebook
```
or you can use Jupyter in VS Code with the [Jupyter extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) installed.

Now you can open the notebooks in this repository and run the code.

## Notebooks

- [supervised/SL_MNIST.ipynb](<supervised/SL_MNIST.ipynb>): Supervised Learning example with MNIST dataset and a simple CNN.
- [reinforcement/RL_Gridworld_Qlearning.ipynb](<reinforcement/RL_Gridworld_Qlearning.ipynb>): Reinforcement Learning example with a Gridworld environment and Q-learning.
- [self-supervised/SSL_MaskedAutoencoder_MNIST.ipynb](<self-supervised/SSL_MaskedAutoencoder_MNIST.ipynb>): Self-Supervised Learning example with a Masked Autoencoder on MNIST dataset.
# Attention is All You Need - Transformer Implementation

This project is a from-scratch implementation of the Transformer architecture based on the original "[Attention Is All You Need](https://arxiv.org/abs/1706.03762)" paper. It has been built using PyTorch and trained and tested on a simple language translation dataset (a tiny English to German translation dataset).

## Description
This repository was developed for educational purposes to understand the working principles of the core components of the Transformer architecture (Self-Attention, Multi-Head Attention, Positional Encoding, Encoder, and Decoder layers), which revolutionized the field of Natural Language Processing (NLP). Instead of using a massive dataset, the project tests the model's learning capabilities on a tiny English-German translation dataset to serve as a proof-of-concept. It is a suitable starting point for anyone who wants to code a Transformer from scratch or analyze how this model works step by step.

## Project Contents

- **`transformer_implementation.ipynb`**: The main Jupyter Notebook file where the model architecture (Encoder, Decoder, Multi-Head Attention, Positional Encoding, etc.) is defined, the dataset is processed, and the model training is performed.
- **`1706.03762v7 (1).pdf`**: A copy of the referenced "[Attention Is All You Need](https://arxiv.org/abs/1706.03762)" paper.

## Installation and Execution

You can follow the steps below to run the project on your local machine.

1. **Installing Required Libraries**
   Run the following command in your terminal to install the Python packages required for the project to run:
   ```bash
   pip install -r requirements.txt
   ```

2. **Starting Jupyter Notebook**
   After the installations are complete, open the Notebook by running:
   ```bash
   jupyter notebook
   ```
   Then, in the newly opened browser window, you can select the `transformer_implementation.ipynb` file and execute the cells sequentially.

## Training Summary
- **Language Used:** Python (PyTorch)
- **Task:** Simple sentence translation from English to German.
- **Architecture:** "Attention is all you need" (Example: d_model=128, N=2 layers, 4 heads).
- **Evaluation:** BLEU score is used to measure translation success.

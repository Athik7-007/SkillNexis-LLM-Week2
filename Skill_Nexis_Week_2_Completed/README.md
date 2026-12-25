# Skill Nexis – Week 2
## Assignment 2: Language Model Training
## Mini Project 2: Character-Level Text Generator

This project implements a character-level bigram language model using NumPy.
The original synthetic name dataset (names.txt) is released under CC0 1.0.

### Files
- Week_2_Character_Generator.ipynb: training notebook with executed outputs
- names.txt: synthetic name dataset
- bigram_model.npz: trained model weights and vocabulary
- loss_results.csv: training and validation losses per epoch
- loss_curve.png: loss plot
- generated_samples.csv: ten before/after samples
- requirements.txt: Python dependencies

### Run locally
Install Python 3, open a terminal in this folder, then run:
```
pip install -r requirements.txt
jupyter notebook
```
Open the notebook and run all cells. Keep names.txt in the same folder.

### Results
Training loss: 1.5851; validation loss: 1.9289 (cross-entropy, 500 updates).
The notebook compares ten samples using the same starting characters before and after training.
A bigram model uses only the previous character; it does not implement self-attention.

# ML Assignment 3: MLPs, CNNs, Autoencoders on CIFAR10
Name:K GAYATRI SUPRAJA | Roll number: M26ECM505

## Reproduce
1. Open notebook.ipynb in Google Colab (GPU runtime).
2. pip install -r requirements.txt
3. Run all cells in order. The split is loaded from data/saved_split.npz.
Seed = digits of roll number, as in the notebook (variable SEED).

## Contents
- logs/: training histories (Q1, Q2) and Q3 results
- results/: tables
- figures/: figures used in the report
- Q1: CNN, MLP_A, MLP_B, memorisation experiments (q1b_*)
- Q2: pixel shuffle, grayscale, patch shuffle
- Q3: autoencoders d=16/128/1024, DAE (sigma=0.1), linear probes

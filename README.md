# RNN Fixed-Point Analysis — AI Research

Research contribution at NYU's Center for Data Science under Dr. David Hocker.

## The paper
**Compositional pretraining improves computational efficiency and matches animal 
behaviour on complex tasks**  
Hocker, Constantinople & Savin · *Nature Machine Intelligence*, Vol. 7, pp. 689–702 (May 2025)  
[Read the paper](https://www.nature.com/articles/s42256-025-01029-3)

## What the research does
Proposes "kindergarten curriculum learning" (kCL) — a principled pretraining approach 
for RNNs that teaches simpler cognitive subtasks before complex ones. Key results:

- kCL-trained RNNs match rat behavior on temporal wagering tasks that conventional 
  training fails to capture
- Develops slow dynamical systems features critical for long-timescale latent state inference
- Substantially improves learning efficacy over standard pretraining methods

## My contribution
Developed the fixed-point characterization pipeline for shaping-trained RNNs:
- Wrote the analysis scripts to locate and classify fixed points in the RNN's 
  learned dynamics
- Classified fixed points via eigenvalue analysis of the Jacobian (stable nodes, 
  saddle points, etc.)
- Implemented fixed-point propagation to trace how network attractors evolve 
  across training curricula

## Stack
Python 3.9 · PyTorch 1.8 · MATLAB

## Code & data
- Lab code: [Savin-Lab-Code/kind_cl](https://github.com/Savin-Lab-Code/kind_cl)
- Data (Zenodo): [10.5281/zenodo.14907819](https://doi.org/10.5281/zenodo.14907819)

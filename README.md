# DMANet: Lightweight Image Super-Resolution Network

## Introduction

DMANet is a lightweight image super-resolution network designed to reduce model complexity while maintaining high reconstruction performance.

The model combines the advantages of CNN and Transformer architectures to enhance feature representation capability while keeping computational cost low.

This repository contains the PyTorch implementation of DMANet.

---

## Network Architecture

The overall architecture of DMANet is shown below:

![network](figures/network_architecture.png)

Key components:

- CNN-based local feature extraction
- Transformer-based global context modeling
- Dual-Dimension Modulation Aggregation module

---

## Environment

- Python 3.9
- PyTorch 2.0
- CUDA 11.7

Install dependencies:

```bash
pip install -r requirements.txt
```
Training
Run:
```bash
python scripts/train.py
```
Example:
```bash
python scripts/train.py \
--dataset DIV2K \
--scale 4 \
--batch_size 16 \
--epochs 200
```
Testing
Run:
```bash
python scripts/test.py
```
Example:
```bash
python scripts/test.py \
--model weights/dmanet.pth \
--dataset Set5
```
Results
Example super-resolution result:

Paper
Dual-Dimension Modulation Aggregation Network for Lightweight Image Super-Resolution

Author
Liu Fan
Xi'an University of Posts and Telecommunications
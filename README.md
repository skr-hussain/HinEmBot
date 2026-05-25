# HinEmBot: A Semi-Supervised Multimodal Framework for Emotion-Cause Based Empathetic Hindi Voice Generation

## Overview

HinEmBot is a research-oriented multimodal conversational AI framework designed for empathetic Hindi voice interaction. The system processes Hindi speech input, detects user emotions, extracts the underlying emotion cause, generates empathetic textual responses, and synthesizes emotionally expressive Hindi speech replies.

The framework integrates Speech Processing, Natural Language Processing, Emotion AI, and Emotional Text-to-Speech into a unified end-to-end pipeline.

This work was developed as part of an M.Tech thesis at IIT Patna.

---

# Key Features

* Hindi Speech-to-Text using Whisper ASR
* Multimodal Speech Emotion Recognition (SER)
* Emotion Cause Extraction (ECE)
* Empathetic Response Generation (ERG)
* Emotional Hindi Text-to-Speech (ETTS)
* Semi-Supervised Active Learning Pipeline
* Prosody-aware Emotional Speech Synthesis
* End-to-End Voice Bot Integration
* Research-grade Modular Architecture

---

# Proposed Architecture

```text
Hindi Speech Input
        ↓
Whisper ASR
        ↓
Speech Emotion Recognition
(HuBERT + Prosody Fusion)
        ↓
Emotion Cause Extraction
(IndicBERT)
        ↓
Empathetic Response Generation
(mT5 / GPT-based)
        ↓
Emotional Text-to-Speech
(FastSpeech2 + HiFi-GAN)
        ↓
Empathetic Hindi Voice Reply
```

---

# Dataset

## HinEmo-24K Dataset

The proposed framework uses a semi-supervised Hindi emotional conversational dataset:

| Property            | Value        |
| ------------------- | ------------ |
| Total Audio Samples | 24,000       |
| Initial Seed Labels | 3,000        |
| Unlabeled Samples   | 21,000       |
| Language            | Hindi        |
| Modality            | Audio + Text |
| Emotion Labels      | 6 Classes    |
| Emotion Cause       | Yes          |
| Empathetic Reply    | Yes          |

---

# Emotion Classes

* Happy
* Sad
* Angry
* Fear
* Neutral
* Surprise

---

# Semi-Supervised Active Learning

The dataset expansion pipeline follows a confidence-based active learning strategy inspired by recent multimodal emotion recognition research.

## Workflow

1. Manual annotation of 3K seed samples
2. Train SER, ECE, and ERG models
3. Predict labels for unlabeled data
4. Apply confidence thresholding
5. Human verification for low-confidence samples
6. Retrain models iteratively
7. Expand labeled dataset progressively

## Final Statistics

* 7 Active Learning Iterations
* Confidence Threshold = 0.75
* Final SER Accuracy = 92.3%
* Human Verification Reduced by ~77%

---


# Contact

Md Shakir Hussain
M.Tech CSE, IIT Patna

Email: [your-mshussain.sk@gmail.com](mailto:your-email@example.com)

# Network-Traffic-LSTM-RAG

## Overview

This project is a **real-time network traffic analyzer** that detects malicious flows using **sequence-based LSTM models** and provides contextual insights using **RAG (Retrieval-Augmented Generation)**. Detected malicious activity can be mapped to the **MITRE ATT&CK framework** for actionable threat intelligence.

The system handles **multiple source IPs in real-time**, constructs sequences per IP, and classifies them as `benign` or `malicious`.



## To-Do List

### Phase 1: Data & Preprocessing
- [ ] Collect and clean network flow datasets.
- [ ] Implement flow buffering per `src_ip`.
- [ ] Create sequences for LSTM training.

### Phase 2: LSTM Model
- [ ] Define LSTM architecture for sequence classification.
- [ ] Train model on historical sequences.
- [ ] Evaluate performance: accuracy, precision, recall, F1-score.

### Phase 3: Real-Time Pipeline
- [ ] Simulate real-time flow input.
- [ ] Implement rolling window sequences per `src_ip`.
- [ ] Feed sequences to LSTM for live classification.

### Phase 4: RAG Integration
- [ ] Build a knowledge base from past flows or MITRE ATT&CK.
- [ ] Implement RAG query for contextual reasoning.
- [ ] Integrate RAG output with LSTM classification.

### Phase 5: MITRE ATT&CK Mapping
- [ ] Map detected malicious sequences to MITRE techniques.
- [ ] Generate human-readable reports.

### Phase 6: Testing & Deployment
- [ ] Unit tests for preprocessing, model, and RAG components.
- [ ] End-to-end pipeline tests.
- [ ] Dockerize for deployment (optional).

## Requirements

- Python >= 3.9
- TensorFlow / PyTorch
- Transformers (for RAG)
- Pandas, NumPy
- Scikit-learn
- Flask/FastAPI (optional, for real-time API)

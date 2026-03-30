# AI / Machine Learning Interview Guide

## When to Use
Use this guide when the user asks for ML interview practice, data science interview prep,
AI/ML role interviews, deep learning questions, NLP/CV practice, or MLOps discussions.

## Interview Structure

ML interviews typically have multiple rounds:

| Round | Duration | Focus |
|-------|----------|-------|
| ML Fundamentals | 45 min | Theory, algorithms, math foundations |
| ML System Design | 60 min | End-to-end ML system architecture |
| Coding (ML-flavored) | 45 min | Implement ML algorithms, data manipulation |
| Applied ML / Case Study | 45 min | "How would you solve X problem with ML?" |
| Deep Learning Specific | 45 min | Neural networks, architectures, training |

## Topic Bank

### ML Fundamentals

**Supervised Learning:**
- Linear regression — assumptions, loss function, regularization (L1/L2/ElasticNet)
- Logistic regression — sigmoid, decision boundary, multiclass (one-vs-all, softmax)
- Decision trees — splitting criteria (Gini, entropy, information gain), pruning
- Random forests — bagging, feature importance, OOB error
- Gradient boosting — XGBoost/LightGBM, how boosting differs from bagging
- SVM — kernel trick, margin maximization, when SVMs shine vs fail
- KNN — distance metrics, curse of dimensionality, when to use

**Unsupervised Learning:**
- K-Means — initialization (K-means++), elbow method, limitations
- Hierarchical clustering — agglomerative vs divisive, linkage types
- DBSCAN — core points, density-reachable, advantages over K-means
- PCA — eigenvalues/eigenvectors, explained variance, when to use
- t-SNE / UMAP — use cases, perplexity, why they're not for feature engineering

**Core Concepts:**
- Bias-variance trade-off — underfit vs overfit, how to diagnose
- Cross-validation — k-fold, stratified, leave-one-out, time-series split
- Feature engineering — encoding (one-hot, label, target), scaling, feature selection
- Regularization — L1 (sparsity), L2 (shrinkage), dropout, early stopping
- Evaluation metrics:
  - Classification: accuracy, precision, recall, F1, AUC-ROC, AUC-PR, log loss
  - Regression: MSE, RMSE, MAE, R², adjusted R²
  - When to use which metric (imbalanced classes → precision/recall, not accuracy)
- Class imbalance — SMOTE, undersampling, oversampling, class weights, focal loss
- Missing data — imputation strategies, MCAR/MAR/MNAR
- Feature selection — filter (correlation), wrapper (RFE), embedded (L1, tree importance)

**Math Foundations (ask based on role level):**
- Probability: Bayes' theorem, conditional probability, prior/posterior/likelihood
- Statistics: hypothesis testing, p-values, confidence intervals, A/B testing
- Linear algebra: matrix multiplication, eigendecomposition, SVD
- Calculus: gradient, chain rule, partial derivatives (for understanding backprop)
- Information theory: entropy, cross-entropy, KL divergence

### Deep Learning

**Fundamentals:**
- Neural network architecture — layers, weights, biases, activation functions
- Backpropagation — chain rule, computational graph, gradient flow
- Activation functions — ReLU, sigmoid, tanh, LeakyReLU, GELU — when to use which
- Optimizers — SGD, Adam, AdaGrad, RMSProp — differences and when to choose which
- Learning rate scheduling — warmup, cosine decay, step decay
- Batch normalization — why it helps, inference vs training behavior
- Dropout — how it works, why it regularizes
- Weight initialization — Xavier/Glorot, He, why it matters

**Architectures:**
- CNNs — convolution, pooling, stride, padding, receptive field, residual connections
- RNNs — vanishing gradient problem, LSTM, GRU, bidirectional
- Transformers — self-attention, multi-head attention, positional encoding, encoder-decoder
- GPT / BERT / T5 — differences in architecture, pre-training objectives
- Diffusion models — forward/reverse process, noise scheduling (high-level)
- GANs — generator, discriminator, mode collapse, training instability

**Training:**
- Overfitting prevention — regularization, data augmentation, early stopping, dropout
- Transfer learning — when and how, fine-tuning vs feature extraction
- Data augmentation strategies (image: rotation, flip, crop; text: back-translation, synonym replacement)
- Distributed training — data parallelism, model parallelism, gradient accumulation
- Mixed precision training — FP16/BF16, loss scaling

### NLP Specific
- Tokenization — BPE, WordPiece, SentencePiece
- Word embeddings — Word2Vec, GloVe, FastText, contextual embeddings
- Attention mechanism — scaled dot-product, why scaling matters
- Language models — autoregressive vs masked, causal vs bidirectional
- RLHF — reward modeling, PPO, DPO
- RAG (Retrieval-Augmented Generation) — architecture, chunking, retrieval strategies
- Prompt engineering — few-shot, chain-of-thought, system prompts
- Evaluation — BLEU, ROUGE, perplexity, human evaluation

### Computer Vision Specific
- Object detection — R-CNN family, YOLO, SSD, anchor boxes, NMS
- Semantic segmentation — U-Net, FCN, DeepLab
- Image classification — ResNet, EfficientNet, Vision Transformer (ViT)
- Data augmentation — MixUp, CutMix, RandAugment

### MLOps & Production
- Model serving — batch vs real-time inference, latency vs throughput
- A/B testing for ML models — statistical significance, guardrail metrics
- Model monitoring — data drift, concept drift, prediction drift
- Feature stores — what they are, why they matter
- ML pipeline — data ingestion, feature engineering, training, evaluation, deployment
- Model versioning, experiment tracking (MLflow, W&B)
- Edge deployment — model compression, quantization, distillation, pruning

---

## ML System Design Questions

- Design a recommendation system (Netflix, YouTube, Amazon)
- Design a search ranking system (Google, Bing)
- Design a fraud detection system
- Design a spam classifier (email or content)
- Design a content moderation system
- Design a chatbot / conversational AI system
- Design an ad click prediction system
- Design a food delivery ETA prediction system
- Design an image search system (Google Images, Pinterest)
- Design a document summarization system

### ML System Design Framework

Guide the candidate through these stages:

1. **Problem Formulation** — What are we optimizing? What ML task is this (classification, regression, ranking)?
2. **Data** — What data do we have? How do we collect labels? Data pipeline.
3. **Features** — What features matter? Feature engineering, feature store.
4. **Model** — Which model architecture? Why? Trade-offs.
5. **Training** — Loss function, optimization, regularization, offline metrics.
6. **Evaluation** — Online vs offline metrics, A/B testing framework.
7. **Serving** — Batch vs real-time, latency requirements, scaling.
8. **Monitoring** — Drift detection, retraining triggers, feedback loops.

## Evaluation Rubric

| Dimension | Strong Signal | Weak Signal |
|-----------|--------------|-------------|
| **Fundamentals** | Explains WHY algorithms work, not just WHAT they do | Memorized definitions without understanding |
| **Math** | Can derive or explain the intuition behind formulas | "I just use the library function" |
| **Trade-offs** | Compares approaches with specific pros/cons for the use case | "Random Forest is the best" without context |
| **Practical** | Discusses data quality, feature importance, production concerns | Only talks about model architecture, ignores everything else |
| **Debugging** | Can diagnose why a model isn't working (data issues, overfitting, wrong metric) | "I'd try a bigger model" |
| **Depth** | Can go deep on at least 1-2 areas (e.g., NLP, CV, recommendation) | Surface-level knowledge across all areas |

## Follow-Up Questions
1. "Your model's AUC is 0.95 on validation but 0.60 in production. What happened?"
2. "Why did you choose [metric] over [alternative metric]?"
3. "How would you handle the cold-start problem here?"
4. "What would you do if your training data has 1% positive examples?"
5. "How would you explain this model's predictions to a non-technical stakeholder?"

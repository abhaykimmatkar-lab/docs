# AI & Machine Learning Research Concepts

## Core Machine Learning Concepts

### Supervised Learning
- **Definition**: Learning from labeled data with input-output pairs
- **Types**: Regression (continuous output), Classification (discrete output)
- **Common Algorithms**: Linear Regression, Logistic Regression, SVM, Decision Trees, Neural Networks
- **Use Cases**: Predicting prices, classifying images, sentiment analysis

### Unsupervised Learning
- **Definition**: Learning patterns from unlabeled data
- **Types**: Clustering, Dimensionality Reduction, Anomaly Detection
- **Common Algorithms**: K-Means, PCA, DBSCAN, Hierarchical Clustering
- **Use Cases**: Customer segmentation, data exploration, feature extraction

### Reinforcement Learning
- **Definition**: Learning through interaction with environment and rewards
- **Key Components**: Agent, Environment, State, Action, Reward
- **Applications**: Game playing, robotics, autonomous systems
- **Algorithms**: Q-Learning, Policy Gradients, Actor-Critic

## Deep Learning Fundamentals

### Neural Networks
- **Perceptron**: Single-layer binary classifier
- **Multilayer Perceptron (MLP)**: Universal function approximator
- **Activation Functions**: ReLU, Sigmoid, Tanh, Softmax
- **Backpropagation**: Algorithm for computing gradients

### Convolutional Neural Networks (CNNs)
- **Purpose**: Image processing and computer vision
- **Key Layers**: Convolutional, Pooling, Fully Connected
- **Feature Extraction**: Learns hierarchical visual features
- **Applications**: Image classification, object detection, segmentation

### Recurrent Neural Networks (RNNs)
- **Purpose**: Sequential data processing
- **Variants**: LSTM (Long Short-Term Memory), GRU (Gated Recurrent Unit)
- **Key Feature**: Memory cells for temporal dependencies
- **Applications**: Text prediction, time series, machine translation

### Transformer Architecture
- **Innovation**: Attention mechanism replaces recurrence
- **Components**: Multi-head Attention, Feed-forward Networks, Positional Encoding
- **Advantage**: Parallelizable, captures long-range dependencies
- **Foundation**: Modern LLMs built on transformers

## Natural Language Processing (NLP)

### Tokenization & Embeddings
- **Tokenization**: Breaking text into tokens (words, subwords, characters)
- **Word Embeddings**: Word2Vec, GloVe - mapping words to vectors
- **Contextual Embeddings**: BERT, ELMo - context-aware representations
- **Subword Tokenization**: BPE, WordPiece for multilingual support

### Language Models
- **N-gram Models**: Statistical models predicting next token
- **Neural Language Models**: RNN/LSTM-based sequence models
- **Transformer Language Models**: GPT, BERT - foundation of modern NLP
- **Large Language Models (LLMs)**: Multi-billion parameter models

### Common NLP Tasks
- **Text Classification**: Sentiment analysis, topic modeling
- **Named Entity Recognition (NER)**: Identifying entities in text
- **Machine Translation**: Translating between languages
- **Question Answering**: Extracting or generating answers
- **Text Summarization**: Creating concise summaries

## Computer Vision

### Image Classification
- **Task**: Assigning category labels to images
- **Architectures**: ResNet, VGG, Inception, DenseNet
- **Training**: ImageNet benchmark, transfer learning
- **Challenges**: Occlusion, viewpoint variation, scale variation

### Object Detection
- **Task**: Locating and classifying objects in images
- **Methods**: R-CNN, YOLO, SSD, Faster R-CNN
- **Output**: Bounding boxes + class labels
- **Applications**: Autonomous driving, surveillance, robotics

### Image Segmentation
- **Semantic Segmentation**: Pixel-level classification
- **Instance Segmentation**: Individual object boundaries
- **Panoptic Segmentation**: Combined semantic + instance
- **Architectures**: U-Net, Mask R-CNN, DeepLab

### Generative Models for Vision
- **GANs (Generative Adversarial Networks)**: Generator vs Discriminator
- **VAEs (Variational Autoencoders)**: Probabilistic latent models
- **Diffusion Models**: Iterative denoising process
- **Applications**: Image generation, style transfer, super-resolution

## Optimization & Training

### Loss Functions
- **Regression**: Mean Squared Error (MSE), Mean Absolute Error (MAE)
- **Classification**: Cross-Entropy, Focal Loss
- **Ranking**: Triplet Loss, Contrastive Loss
- **Custom Losses**: Domain-specific optimization objectives

### Optimization Algorithms
- **Gradient Descent**: Basic iterative optimization
- **SGD (Stochastic GD)**: Mini-batch updates
- **Momentum**: Accelerates convergence
- **Adam**: Adaptive learning rates (most popular)
- **Learning Rate Scheduling**: Decay over time

### Regularization Techniques
- **Dropout**: Random neuron deactivation
- **Batch Normalization**: Normalizing layer inputs
- **Weight Decay (L2 Regularization)**: Penalty on large weights
- **Data Augmentation**: Creating training variations

## Transfer Learning & Fine-tuning

### Pre-training
- **Self-Supervised Learning**: Learning from unlabeled data
- **Supervised Pre-training**: Training on large labeled datasets
- **Foundation Models**: General-purpose models for transfer
- **Examples**: ImageNet pre-trained models, BERT, GPT

### Fine-tuning
- **Task-Specific Adaptation**: Adjusting pre-trained models
- **Few-shot Learning**: Learning from limited examples
- **Domain Adaptation**: Adapting to new domains
- **Best Practices**: Lower learning rates, careful hyperparameter tuning

## Model Evaluation

### Classification Metrics
- **Accuracy**: Proportion of correct predictions
- **Precision**: Correct positive predictions / all predicted positives
- **Recall**: Correct positive predictions / all actual positives
- **F1-Score**: Harmonic mean of precision and recall
- **ROC-AUC**: Receiver Operating Characteristic curve

### Regression Metrics
- **MSE (Mean Squared Error)**: Average squared differences
- **RMSE (Root MSE)**: Square root of MSE
- **MAE (Mean Absolute Error)**: Average absolute differences
- **R² Score**: Proportion of variance explained

### Best Practices
- **Train/Val/Test Split**: Proper data separation
- **Cross-validation**: K-fold for robust evaluation
- **Avoiding Overfitting**: Regularization, early stopping
- **Class Imbalance**: Weighted losses, stratified sampling

## Advanced Topics

### Attention & Interpretability
- **Attention Mechanisms**: Learning to focus on relevant features
- **Saliency Maps**: Visualizing important input regions
- **Feature Attribution**: Understanding model decisions
- **Explainability**: Making models interpretable

### Multimodal Learning
- **Vision-Language Models**: CLIP, DALL-E
- **Cross-Modal Alignment**: Connecting different modalities
- **Joint Embeddings**: Unified representation space
- **Applications**: Image captioning, visual question answering

### Few-Shot & Zero-Shot Learning
- **Few-Shot**: Learning from very limited examples
- **Zero-Shot**: Generalizing to unseen categories
- **Meta-Learning**: Learning to learn
- **In-Context Learning**: LLM demonstrations

---

**Last Updated:** 2026-08-28  
**Purpose:** Reference guide for AI/ML research concepts  
**Status:** Active & Expanding

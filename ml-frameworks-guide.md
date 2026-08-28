# Machine Learning Frameworks & Tools Guide

## Python Deep Learning Frameworks

### PyTorch
**Overview**: Dynamic computation graphs, research-friendly, production-ready

**Installation**:
```bash
pip install torch torchvision torchaudio
```

**Key Components**:
- **Tensors**: Core data structure (like NumPy arrays but GPU-compatible)
- **Autograd**: Automatic differentiation for backpropagation
- **nn Module**: Building blocks for neural networks
- **Optim**: Optimization algorithms (SGD, Adam, etc.)

**Common Code Pattern**:
```python
import torch
import torch.nn as nn
import torch.optim as optim

# Define model
model = nn.Sequential(
    nn.Linear(784, 128),
    nn.ReLU(),
    nn.Linear(128, 10)
)

# Define loss and optimizer
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)

# Training loop
for epoch in range(num_epochs):
    outputs = model(inputs)
    loss = criterion(outputs, targets)
    loss.backward()
    optimizer.step()
    optimizer.zero_grad()
```

**Popular Extensions**:
- **PyTorch Lightning**: High-level training loop abstraction
- **Hugging Face Transformers**: Pre-built transformer models
- **TorchVision**: Computer vision utilities
- **PyTorch Geometric**: Graph neural networks

### TensorFlow / Keras
**Overview**: Production-focused, industry standard, high-level API

**Installation**:
```bash
pip install tensorflow
```

**Key Components**:
- **Keras API**: High-level neural network API
- **Layers**: Building blocks (Dense, Conv2D, LSTM, etc.)
- **Models**: Sequential or Functional API
- **tf.data**: Efficient input pipelines

**Common Code Pattern**:
```python
import tensorflow as tf
from tensorflow import keras

# Define model
model = keras.Sequential([
    keras.layers.Dense(128, activation='relu', input_shape=(784,)),
    keras.layers.Dense(10, activation='softmax')
])

# Compile model
model.compile(
    optimizer='adam',
    loss='categorical_crossentropy',
    metrics=['accuracy']
)

# Train model
model.fit(x_train, y_train, epochs=10, batch_size=32)
```

**Popular Extensions**:
- **TensorFlow Hub**: Pre-trained models
- **TensorFlow Lite**: Mobile deployment
- **TensorFlow.js**: Browser-based inference
- **Keras Tuner**: Hyperparameter optimization

### JAX
**Overview**: Functional programming, composable transforms, high performance

**Key Features**:
- **Pure Functions**: Functional programming paradigm
- **Automatic Differentiation**: grad(), value_and_grad()
- **JIT Compilation**: @jax.jit for speed
- **Vectorization**: @jax.vmap for batching
- **Device Agnostic**: Seamless CPU/GPU/TPU

**Installation**:
```bash
pip install jax jaxlib
```

**When to Use**:
- Research and experimentation
- Complex mathematical operations
- Performance-critical code
- Steep learning curve

## Supporting Libraries

### NumPy
**Purpose**: Numerical computing, array operations
```bash
pip install numpy
```
- N-dimensional arrays
- Mathematical functions
- Linear algebra operations
- Random number generation

### Pandas
**Purpose**: Data manipulation and analysis
```bash
pip install pandas
```
- DataFrames and Series
- Data cleaning and preprocessing
- Reading/writing various formats (CSV, Excel, SQL)
- Grouping and aggregation

### Scikit-learn
**Purpose**: Classical machine learning algorithms
```bash
pip install scikit-learn
```
- Linear/Logistic Regression
- SVM, Decision Trees, Random Forests
- K-Means, PCA clustering
- Cross-validation and metrics
- Data preprocessing

### Matplotlib & Seaborn
**Purpose**: Data visualization
```bash
pip install matplotlib seaborn
```
- **Matplotlib**: Low-level plotting
- **Seaborn**: High-level statistical visualization

### Plotly
**Purpose**: Interactive visualizations
```bash
pip install plotly
```
- Interactive dashboards
- 3D plots
- Hover information

## Computer Vision Libraries

### OpenCV
**Purpose**: Image processing and computer vision
```bash
pip install opencv-python
```
- Image reading/writing
- Image transformations
- Object detection (Haar Cascades)
- Feature detection (SIFT, ORB)
- Video processing

### PIL/Pillow
**Purpose**: Image manipulation
```bash
pip install pillow
```
- Image loading and saving
- Resizing and cropping
- Format conversion
- Simple image operations

### Albumentations
**Purpose**: Fast image augmentation
```bash
pip install albumentations
```
- 50+ augmentation techniques
- GPU-accelerated
- Bbox and segmentation support

## NLP & Text Processing

### Hugging Face Transformers
**Purpose**: Pre-trained transformer models
```bash
pip install transformers
```
- 70,000+ pre-trained models
- BERT, GPT, T5, ELECTRA, etc.
- Easy fine-tuning
- Multi-language support

### NLTK
**Purpose**: Natural language toolkit
```bash
pip install nltk
```
- Tokenization
- POS tagging
- Parsing
- WordNet lexical database

### spaCy
**Purpose**: Production NLP
```bash
pip install spacy
```
- Named Entity Recognition
- Dependency parsing
- POS tagging
- Efficient text processing

### Gensim
**Purpose**: Topic modeling and word embeddings
```bash
pip install gensim
```
- Word2Vec, Doc2Vec
- Latent Semantic Analysis (LSA)
- Latent Dirichlet Allocation (LDA)

## Model Deployment & Serving

### ONNX (Open Neural Network Exchange)
**Purpose**: Model interoperability
```bash
pip install onnx onnxruntime
```
- Convert models between frameworks
- Deploy to various platforms
- Optimize for inference

### TorchServe
**Purpose**: Deploy PyTorch models at scale
```bash
pip install torchserve torch-model-archiver
```
- REST API serving
- Multi-GPU support
- Model versioning

### FastAPI
**Purpose**: Build ML service APIs
```bash
pip install fastapi uvicorn
```
- REST API framework
- Async support
- Automatic documentation

### Docker
**Purpose**: Containerization
```bash
pip install docker
```
- Package models with dependencies
- Reproducible environments
- Easy deployment

## Experiment Tracking & Logging

### Weights & Biases (W&B)
**Purpose**: Experiment tracking and visualization
```bash
pip install wandb
```
- Log metrics and artifacts
- Compare experiments
- Hyperparameter sweeps
- Model versioning

### MLflow
**Purpose**: ML lifecycle management
```bash
pip install mlflow
```
- Experiment tracking
- Model registry
- Model deployment
- Parameter management

### TensorBoard
**Purpose**: Training visualization
```bash
pip install tensorboard
```
- Real-time metrics
- Histograms and distributions
- Embeddings visualization
- Graph visualization

## Hyperparameter Optimization

### Optuna
**Purpose**: Hyperparameter optimization
```bash
pip install optuna
```
- Bayesian optimization
- Tree-structured Parzen estimator
- Parallel optimization
- Integration with frameworks

### Ray Tune
**Purpose**: Distributed hyperparameter tuning
```bash
pip install ray
```
- Parallel trials
- Early stopping
- Population-based training
- Scalable optimization

## GPU & Distributed Training

### CUDA & cuDNN
**Purpose**: GPU acceleration
- NVIDIA CUDA Toolkit
- cuDNN for neural networks
- Enables GPU computing with frameworks

### Distributed Training Strategies
- **Data Parallelism**: Same model, different data splits
- **Model Parallelism**: Different model parts on different devices
- **Mixed Precision**: FP32 + FP16 for speed
- **Gradient Accumulation**: Simulate larger batches

### PyTorch Distributed
```python
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel

# Initialize process group
dist.init_process_group("nccl")

# Wrap model
model = DistributedDataParallel(model)
```

## Productivity & Development Tools

### Jupyter Notebooks
```bash
pip install jupyter jupyterlab
```
- Interactive development
- Visualization
- Documentation
- Exploration

### IPython
```bash
pip install ipython
```
- Enhanced interactive shell
- Magic commands
- Rich display system

### Git & GitHub
- Version control
- Collaboration
- Repository hosting
- CI/CD integration

### VS Code Extensions
- Python
- Jupyter
- GitLens
- Pylance (type checking)

## Environment Management

### Conda
**Purpose**: Package and environment management
```bash
conda create -n myenv python=3.10
conda activate myenv
conda install pytorch::pytorch torchvision
```

### venv
**Purpose**: Python virtual environments
```bash
python -m venv myenv
source myenv/bin/activate  # On Windows: myenv\Scripts\activate
pip install -r requirements.txt
```

### Poetry
**Purpose**: Dependency management and packaging
```bash
poetry init
poetry add pytorch
poetry install
```

## Useful Resources

### Official Documentation
- PyTorch: https://pytorch.org/docs/stable/index.html
- TensorFlow: https://www.tensorflow.org/api_docs
- Scikit-learn: https://scikit-learn.org/stable/

### Learning Resources
- Fast.ai: https://course.fast.ai/
- DeepLearning.AI: https://www.deeplearning.ai/
- Kaggle Datasets: https://www.kaggle.com/datasets

---

**Last Updated:** 2026-08-28  
**Purpose:** Quick reference guide for ML frameworks and tools  
**Status:** Active & Expanding

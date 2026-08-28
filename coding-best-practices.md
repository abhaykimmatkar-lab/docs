# Coding Best Practices & Standards

## Python Code Style

### PEP 8 Guidelines
**Overview**: Python Enhancement Proposal 8 - Style Guide for Python Code

**Naming Conventions**:
```python
# Modules and packages: lowercase with underscores
import my_module

# Classes: CapWords (PascalCase)
class MyClass:
    pass

# Functions and variables: lowercase_with_underscores
def my_function():
    my_variable = 42

# Constants: UPPERCASE_WITH_UNDERSCORES
MAX_ITERATIONS = 1000
DEFAULT_LEARNING_RATE = 0.001

# Private/protected: leading underscore
def _internal_function():
    pass

class MyClass:
    _private_attribute = None
```

**Line Length**: Maximum 79 characters (docstrings) or 99 characters (code)

**Whitespace**:
- Use 4 spaces per indentation level
- 2 blank lines around top-level function/class definitions
- 1 blank line between methods

### Type Hints
**Modern Python best practice**:
```python
from typing import List, Dict, Optional, Tuple

def process_data(data: List[Dict[str, int]]) -> Optional[Tuple[int, float]]:
    """Process data and return results or None."""
    if not data:
        return None
    return (len(data), sum(d.values()) / len(d))

# For AI/ML code:
import numpy as np
from torch import Tensor

def forward(self, x: Tensor) -> Tensor:
    """Forward pass of neural network."""
    return self.linear(x)
```

**Tools for type checking**:
```bash
pip install mypy
mypy your_script.py  # Check types
```

## Code Organization

### Project Structure
```
my_project/
├── src/
│   ├── __init__.py
│   ├── data/
│   │   ├── __init__.py
│   │   ├── loader.py
│   │   └── preprocessing.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   └── resnet.py
│   └── utils/
│       ├── __init__.py
│       └── helpers.py
├── tests/
│   ├── test_loader.py
│   ├── test_models.py
│   └── test_utils.py
├── notebooks/
│   └── exploration.ipynb
├── configs/
│   ├── default.yaml
│   └── training.yaml
├── README.md
├── requirements.txt
├── setup.py
└── .gitignore
```

### Modular Code
```python
# ❌ Bad: Everything in one file
def load_data():
    pass

def preprocess():
    pass

def train_model():
    pass

# ✅ Good: Organized into modules
# data/loader.py
def load_data():
    pass

# data/preprocessing.py
def preprocess():
    pass

# training/trainer.py
def train_model():
    pass
```

## Documentation

### Docstrings
**Google Style Docstrings**:
```python
def calculate_metrics(predictions, targets):
    """Calculate evaluation metrics for model predictions.
    
    Args:
        predictions (np.ndarray): Model predictions of shape (N, C)
        targets (np.ndarray): Ground truth labels of shape (N,)
    
    Returns:
        dict: Dictionary containing 'accuracy', 'precision', 'recall', 'f1'
    
    Raises:
        ValueError: If predictions and targets have different lengths
    
    Example:
        >>> pred = np.array([[0.9, 0.1], [0.2, 0.8]])
        >>> target = np.array([0, 1])
        >>> metrics = calculate_metrics(pred, target)
        >>> print(metrics['accuracy'])
        1.0
    """
    if len(predictions) != len(targets):
        raise ValueError("Mismatched lengths")
    # Implementation...
```

### README Quality
```markdown
# Project Name

Brief description of what the project does.

## Installation
pip install -r requirements.txt

## Usage
Example code showing how to use the project

## Results
Key metrics and findings

## References
Citations and links

## License
License information
```

### Inline Comments
```python
# ❌ Obvious comments (avoid)
x = 5  # Set x to 5

# ✅ Meaningful comments (good)
x = 5  # Learning rate multiplier for warmup phase

# Explain WHY, not WHAT
learning_rate = base_lr * 0.1  # Reduce LR at epoch 50 due to plateau in validation
```

## Error Handling

### Exception Handling
```python
# ❌ Bad: Bare except
try:
    result = risky_operation()
except:
    pass

# ✅ Good: Specific exceptions
try:
    result = risky_operation()
except FileNotFoundError:
    logger.error("Config file not found")
except ValueError as e:
    logger.error(f"Invalid configuration: {e}")
except Exception as e:
    logger.error(f"Unexpected error: {e}", exc_info=True)
```

### Custom Exceptions
```python
class DataLoadError(Exception):
    """Raised when data fails to load."""
    pass

class ModelNotFoundError(Exception):
    """Raised when specified model checkpoint doesn't exist."""
    pass

# Usage
try:
    model = load_checkpoint(path)
except FileNotFoundError:
    raise ModelNotFoundError(f"Checkpoint not found: {path}")
```

## Testing

### Unit Tests
```python
# test_utils.py
import unittest
from src.utils import calculate_metrics

class TestUtils(unittest.TestCase):
    def test_calculate_metrics_perfect(self):
        """Test metrics with perfect predictions."""
        pred = [1, 2, 3]
        target = [1, 2, 3]
        metrics = calculate_metrics(pred, target)
        self.assertEqual(metrics['accuracy'], 1.0)
    
    def test_calculate_metrics_invalid_input(self):
        """Test that ValueError is raised for mismatched lengths."""
        pred = [1, 2]
        target = [1, 2, 3]
        with self.assertRaises(ValueError):
            calculate_metrics(pred, target)

if __name__ == '__main__':
    unittest.main()
```

### Pytest (Recommended)
```bash
pip install pytest
pytest tests/  # Run all tests
pytest tests/test_utils.py::test_function  # Run specific test
pytest -v  # Verbose output
pytest --cov=src  # With coverage report
```

### Fixtures & Parametrization
```python
# conftest.py - shared fixtures
import pytest
import torch

@pytest.fixture
def sample_tensor():
    return torch.randn(10, 256)

# test_models.py
@pytest.mark.parametrize("batch_size", [8, 16, 32])
def test_model_inference(sample_tensor, batch_size):
    """Test model with different batch sizes."""
    model = MyModel()
    output = model(sample_tensor[:batch_size])
    assert output.shape == (batch_size, 10)
```

## Logging

### Structured Logging
```python
import logging

# Setup logger
logger = logging.getLogger(__name__)
handler = logging.StreamHandler()
formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
handler.setFormatter(formatter)
logger.addHandler(handler)
logger.setLevel(logging.DEBUG)

# Usage
logger.debug("Starting training loop")
logger.info(f"Epoch {epoch}: loss={loss:.4f}")
logger.warning("Learning rate schedule not found, using default")
logger.error("GPU out of memory")
```

### Configuration-Based Logging
```python
import logging.config
import yaml

with open('logging_config.yaml') as f:
    config = yaml.safe_load(f)
    logging.config.dictConfig(config)

logger = logging.getLogger(__name__)
```

## ML-Specific Best Practices

### Configuration Management
```python
# config.yaml
model:
  architecture: "resnet50"
  pretrained: true
  
training:
  learning_rate: 0.001
  batch_size: 32
  epochs: 100
  
data:
  train_split: 0.8
  val_split: 0.1

# Load configuration
import yaml
import argparse

def load_config(config_path):
    with open(config_path) as f:
        return yaml.safe_load(f)

# Usage
parser = argparse.ArgumentParser()
parser.add_argument('--config', default='config.yaml')
args = parser.parse_args()
config = load_config(args.config)
```

### Experiment Tracking
```python
import wandb

# Initialize W&B
wandb.init(project="my_project", config=config)

# Log during training
for epoch in range(num_epochs):
    loss = train_one_epoch()
    val_acc = validate()
    
    wandb.log({
        "epoch": epoch,
        "train_loss": loss,
        "val_accuracy": val_acc
    })

# Save model
wandb.save("model_checkpoint.pt")
```

### Reproducibility
```python
import torch
import numpy as np
import random

def set_seed(seed=42):
    """Set seed for reproducibility."""
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    # For deterministic behavior (may be slower)
    torch.backends.cudnn.deterministic = True
    torch.backends.cudnn.benchmark = False

set_seed(42)
```

### Memory Efficiency
```python
# Use generators for large datasets
def load_large_dataset(path):
    """Generator for memory-efficient data loading."""
    for batch in chunks(read_file(path), batch_size=32):
        yield preprocess(batch)

# Use mixed precision
from torch.cuda.amp import autocast, GradScaler

scaler = GradScaler()

with autocast():
    outputs = model(inputs)
    loss = criterion(outputs, targets)

scaler.scale(loss).backward()
scaler.step(optimizer)
scaler.update()
```

## Git Best Practices

### Commit Messages
```
# Good commit message format:
# <type>(<scope>): <subject>
#
# <body>
#
# <footer>

Examples:
feat(data): add support for CIFAR-100 dataset
fix(training): resolve gradient overflow in mixed precision
docs(readme): update installation instructions
refactor(models): simplify ResNet architecture
test(utils): add comprehensive unit tests for preprocessing
```

### .gitignore for ML Projects
```
# Python
__pycache__/
*.py[cod]
*$py.class
*.egg-info/
dist/
build/

# Jupyter
.ipynb_checkpoints/
*.ipynb

# IDE
.vscode/
.idea/
*.swp

# Data and Models
data/
*.pt
*.pth
*.ckpt
runs/
wandb/

# Logs
*.log
logs/

# OS
.DS_Store
```

## Code Review Checklist

- [ ] Code follows PEP 8 style guide
- [ ] Type hints provided for functions
- [ ] Docstrings written for all public functions
- [ ] Error handling implemented appropriately
- [ ] No hardcoded values (use config/constants)
- [ ] Tests written and passing
- [ ] No memory leaks or efficiency issues
- [ ] Logging used appropriately
- [ ] Comments explain WHY, not WHAT
- [ ] No unnecessary dependencies

---

**Last Updated:** 2026-08-28  
**Purpose:** Comprehensive guide to coding best practices  
**Status:** Active & Maintained

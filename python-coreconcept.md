# 🌟 Python & Developer Tools: Core Competencies Masterclass

Welcome! This comprehensive learning guide is designed to help you master the foundational pillars of modern software engineering and data science in Python. Whether you are transitioning to building LLM applications, deep learning systems, or general-purpose software, these core skills are the baseline tools of the trade.

---

## 🗺️ Learning Roadmap

```mermaid
graph TD
    A[Module 1: Python Core] --> B[Variables & Data Structures]
    B --> C[List & Dict Comprehensions]
    A --> D[Module 2: Environments]
    D --> E[venv isolation]
    D --> F[Conda environment management]
    A --> G[Module 3: Packages]
    G --> H[pip installs: numpy, torch, transformers]
    A --> I[Module 4: Git Version Control]
    I --> J[Cloning & basic repository management]
```

---

## 🧩 Module 1: Python Core Syntax & Data Structures

In Python, we organize data using variables and container structures. Choosing the right container ensures your code is efficient, legible, and easy to maintain.

### 1. Standard Variables & Basic Types
Variables are references to data values in memory. Python is dynamically typed, meaning you don't need to declare types explicitly, though you can use type hints for clarity.

```python
# --- Dynamic Typing & Standard Types ---
user_name = "Alex"            # String (str)
user_age = 28                 # Integer (int)
skill_level = 9.8             # Floating-point number (float)
is_active_learner = True      # Boolean (bool)

# Using f-strings (formatted strings) for clean output
print(f"User: {user_name} (Age: {user_age}) | Level: {skill_level} | Active: {is_active_learner}")
```

---

### 2. Lists: Ordered, Mutable Sequences
Lists are used to store an ordered collection of items. They can hold duplicate values and elements of different types (though typically they are homogeneous).

```mermaid
gantt
    title List Indexing (['PyTorch', 'NumPy', 'JAX'])
    dateFormat  X
    axisFormat %s
    section Positive Indices
    Index 0 - 'PyTorch'  :0, 1
    Index 1 - 'NumPy'    :1, 2
    Index 2 - 'JAX'      :2, 3
    section Negative Indices
    Index -3 - 'PyTorch' :0, 1
    Index -2 - 'NumPy'   :1, 2
    Index -1 - 'JAX'     :2, 3
```

```python
# --- List Basics & Manipulation ---
frameworks = ["PyTorch", "TensorFlow", "Keras"]

# 1. Accessing elements (0-indexed)
print("First framework:", frameworks[0])  # Output: PyTorch
print("Last framework:", frameworks[-1])   # Output: Keras (negative index starts from end)

# 2. Modifying lists (Lists are mutable!)
frameworks.append("Hugging Face")          # Add to the end
frameworks.insert(1, "NumPy")              # Insert "NumPy" at index 1
print("After additions:", frameworks)

# 3. Slicing lists [start:stop:step]
# Gets elements from index 1 up to (but not including) index 4
subset = frameworks[1:4]
print("Slice [1:4]:", subset)

# 4. Removing elements
removed_item = frameworks.pop()            # Removes and returns the last item
print(f"Removed '{removed_item}'. Remaining: {frameworks}")
```

---

### 3. Dictionaries: Key-Value Mappings
Dictionaries (`dict`) store data in **key-value pairs**. Keys must be unique and immutable (like strings, numbers, or tuples), while values can be any object. Dictionaries are highly optimized for fast lookups.

```python
# --- Dictionary Basics & Safe Lookups ---
model_metadata = {
    "name": "Llama-3-8B",
    "parameters": 8_000_000_000,
    "quantized": True,
    "supported_tasks": ["generation", "chat"]
}

# 1. Accessing values
print("Model Name:", model_metadata["name"])

# ⚠️ WARNING: Accessing a non-existent key directly raises a KeyError:
# print(model_metadata["author"]) # Raises KeyError

# 💡 BEST PRACTICE: Use .get() to provide a fallback default instead of crashing
author = model_metadata.get("author", "Unknown Author")
print("Author:", author)

# 2. Modifying & Adding keys
model_metadata["context_window"] = 8192    # Add new key
model_metadata["quantized"] = False        # Update existing key

# 3. Iterating through a dictionary
print("\n--- Iterating Key-Value Pairs ---")
for key, value in model_metadata.items():
    print(f"🔹 {key}: {value}")
```

---

### 4. Comprehensions: The Pythonic Superpower
Comprehensions provide a concise way to create lists or dictionaries from existing iterables. They are faster than standard for-loops because they are optimized in C under the hood.

#### List Comprehensions
* **Goal**: Square all even numbers from `0` to `9`.

```python
# 🚫 The Traditional Approach (For-Loop)
squares_traditional = []
for x in range(10):
    if x % 2 == 0:
        squares_traditional.append(x ** 2)
print("Traditional:", squares_traditional)

# ✨ The Modern Approach (List Comprehension)
# Syntax: [expression for item in iterable if condition]
squares_modern = [x ** 2 for x in range(10) if x % 2 == 0]
print("Comprehension:", squares_modern)
```

#### Dictionary Comprehensions
* **Goal**: Create a map of a word to its character count, but only for words with more than 3 letters.

```python
words = ["tensor", "gpu", "matrix", "vector", "ai", "transformer"]

# ✨ Dictionary Comprehension
# Syntax: {key_expression: value_expression for item in iterable if condition}
word_lengths = {word.upper(): len(word) for word in words if len(word) > 3}
print("Word Length Map:", word_lengths)
# Output: {'TENSOR': 6, 'MATRIX': 6, 'VECTOR': 6, 'TRANSFORMER': 11}
```

---

## 🛡️ Module 2: Setting Up Isolated Environments

When building Python applications, different libraries will eventually require different, conflicting versions of dependencies. **Never install packages globally.** Always isolate them!

```mermaid
graph TD
    System[Global Windows System Environment]
    System --> EnvA[Virtual Env A: Project NLP]
    System --> EnvB[Virtual Env B: Project Computer Vision]
    
    EnvA --> NLP_Dep[transformers v4.40 & torch v2.3]
    EnvB --> CV_Dep[opencv-python & torch v1.12]
```

### Option A: Standard Virtual Environments (`venv`)
`venv` is built directly into Python 3, making it extremely lightweight and universally available.

#### 1. Creation
Open your terminal (PowerShell or Command Prompt on Windows) and run:
```powershell
# Navigate to your project folder
cd C:\path\to\your\project

# Create a virtual environment directory named '.venv'
python -m venv .venv
```

#### 2. Activation
Activation modifies your shell path to prioritize this directory's Python executable.

* **Windows PowerShell**:
  ```powershell
  .venv\Scripts\Activate.ps1
  ```
  > [!TIP]
  > If PowerShell raises an error about execution policies, run:
  > `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process`
  > and try again.

* **Windows Command Prompt (CMD)**:
  ```cmd
  .venv\Scripts\activate.bat
  ```

* **macOS / Linux**:
  ```bash
  source .venv/bin/activate
  ```

*Once active, your terminal prompt will change to show `(.venv)` at the beginning.*

#### 3. Deactivation
To exit the virtual environment and return to global Python, simply type:
```bash
deactivate
```

---

### Option B: Conda Environments
`conda` (via Anaconda or Miniconda) is preferred for scientific computing, machine learning, and data science. It manages both Python and non-Python binary dependencies (such as C++ packages or CUDA drivers).

#### 1. Creation
```bash
# Create an environment named 'nlp_env' with a specific Python version
conda create -n nlp_env python=3.10 -y
```

#### 2. Activation & Deactivation
```bash
# Enter the environment
conda activate nlp_env

# Exit the environment
conda deactivate
```

#### 3. Useful Commands
```bash
# List all your conda environments
conda env list

# Remove an environment entirely when done
conda env remove -n nlp_env
```

---

## 📦 Module 3: Package Management with `pip`

`pip` is Python's package installer. Once your virtual environment is active, you use `pip` to install packages from PyPI (Python Package Index).

Let's look at the three industry-standard machine learning/data science libraries requested:

1. **NumPy (`numpy`)**: The fundamental framework for numerical arrays and matrix mathematics.
2. **PyTorch (`torch`)**: An open-source, highly dynamic machine learning framework primarily used for deep learning and neural network research.
3. **Transformers (`transformers`)**: Hugging Face's library containing pre-trained state-of-the-art models for Text, Vision, and Audio tasks.

### 1. Installation

```bash
# ⚠️ Ensure your virtual environment is active first!
# Upgrade pip to the latest version
python -m pip install --upgrade pip

# Install standard numeric libraries
pip install numpy

# Install deep learning libraries
# Note: For CUDA/GPU acceleration, check pytorch.org for specific platform strings
pip install torch

# Install Hugging Face Transformers
pip install transformers
```

### 2. Verification Scripts
Let's see these packages in action together!

```python
# save as verify_libraries.py
import numpy as np
import torch
from transformers import pipeline

print("=== NumPy Verification ===")
# Create a 2D matrix of shape 2x3 containing numbers 0 to 5
matrix = np.arange(6).reshape(2, 3)
print(f"NumPy Matrix:\n{matrix}")
print(f"Data type: {matrix.dtype} | Shape: {matrix.shape}\n")


print("=== PyTorch Verification ===")
# Create a random tensor on the available device
device = "cuda" if torch.cuda.is_available() else "cpu"
print(f"Available Device for Deep Learning: {device.upper()}")

tensor = torch.rand(3, 3, device=device)
print(f"PyTorch Random 3x3 Tensor:\n{tensor}\n")


print("=== Hugging Face Transformers Verification ===")
# Load a sentiment analysis pipeline
# This automatically downloads a small default model and runs inference
classifier = pipeline("sentiment-analysis", device=0 if device == "cuda" else -1)
result = classifier("Learning developer tools makes me feel extremely powerful!")[0]

print(f"Text Input: 'Learning developer tools makes me feel extremely powerful!'")
print(f"Sentiment: {result['label']} (Confidence Score: {result['score']:.4f})")
```

### 3. Sharing Environments: `requirements.txt`
To make sure someone else (or you, on another computer) can recreate your exact environment:

```bash
# Save your exact package list & versions to requirements.txt
pip freeze > requirements.txt

# In a clean environment, install all listed packages at once
pip install -r requirements.txt
```

---

## 🐙 Module 4: Version Control with Git (Cloning Repositories)

Git is a system that tracks changes to your files and lets you collaborate with other developers. Websites like GitHub, GitLab, and Bitbucket host Git repositories online.

```mermaid
sequenceDiagram
    participant GitHub as GitHub (Remote Repo)
    participant Local as Your Local PC (Working Copy)
    
    Note over Local: You run: git clone [URL]
    GitHub->>Local: Downloads complete history, branches, and code files
    Note over Local: Repo is fully usable offline!
```

### 1. What is Cloning?
`git clone` copies a remote repository (including its full commit history and branches) onto your local computer. It sets up a link to the remote repository so you can pull updates or push changes.

### 2. Walkthrough: Cloning a Repository
Let's clone a public repository, such as a lightweight utility repository or a popular open-source project.

```bash
# 1. Open your shell (Terminal / command prompt)
# 2. Navigate to your workspace folder
cd C:\Users\sameep\Colab Notebooks

# 3. Clone the repo using its HTTPS URL
git clone https://github.com/huggingface/transformers.git

# 4. Navigate inside the newly downloaded repository folder
cd transformers
```

### 3. Essential Git Cheat Sheet
Once inside a cloned repository, here are the most important command flows you will run:

| Command | Action | When to use it |
| :--- | :--- | :--- |
| **`git status`** | Check working directory status | See which files are modified or untracked. Run this frequently! |
| **`git pull`** | Fetch and merge latest remote changes | Run this at the start of a session to sync with team updates. |
| **`git add <file>`** | Stage file changes | Prepare your local edits to be committed. Use `git add .` to stage all. |
| **`git commit -m "msg"`** | Commit staged changes with message | Save your changes locally with a descriptive note. |
| **`git push`** | Upload local commits to remote | Send your completed, committed work up to GitHub. |

---

## 🚀 Sandbox Practice Tasks

To solidify these core competencies, try executing these three challenges:

1. **The Comprehension Challenge**: Write a list comprehension that takes a list of names and filters out any name that starts with the letter `"A"`, converting the remaining names to uppercase.
2. **The Environment Sandbox**:
   - Create a brand new virtual environment named `.sandbox`.
   - Activate it.
   - Install `numpy` version `1.24.3` explicitly (`pip install numpy==1.24.3`).
   - Run `pip freeze` to verify the exact version.
   - Deactivate the environment.
3. **The Git Explorer**:
   - Create a personal account on GitHub (if you don't have one).
   - Find any small public Python repository you like.
   - Clone it to your local machine, open it, and inspect its `README.md`.

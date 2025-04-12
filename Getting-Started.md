# Getting Started with OpenQStack

Welcome to OpenQStack—a platform for exploring, teaching, and building with quantum error correction.

This guide will walk you through installing OpenQStack, running your first simulation, and understanding the core components of the system.

---

## 1. Prerequisites

OpenQStack requires:

- Python 3.8 or newer
- pip (Python package manager)
- Git (recommended for cloning the repository)

Optional (for visualization):
- Jupyter Notebook or JupyterLab
- matplotlib

You can install everything using pip and the provided `requirements.txt`.

---

## 2. Installation

```bash
git clone https://github.com/yourusername/openqstack.git
cd openqstack
pip install -e

---


## 3. First QEC Simulation

This guide will walk you through your first quantum error correction (QEC) experiment using OpenQStack.

You’ll run a full encode → error → syndrome → recovery → decode cycle using the 3-qubit bit-flip code.

---

## Step 1: Run the Demo

Navigate to the `examples/` directory:

```bash
cd examples
python openq_blink.py


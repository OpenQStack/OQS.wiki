# Code Structure Overview

This page outlines the architecture of OpenQStack and where to find key components for extension or inspection.

---

## Core Layout

```
openqstack/
├── qec.py           # Quantum error correction codes + noise classes
├── visualize.py     # Visualization functions for states, probabilities, Bloch vectors
├── __init__.py      # Public API and metadata
```

---

## Subdirectories (Planned / In Progress)

```
openqstack/
├── surface_code/        # Surface code logic (stabilizers, decoders, syndromes)
├── decoder/             # Modular decoders (MWPM, lookup, ML)
├── noise/               # Extended channels, correlated noise models
```

---

## Examples

```
examples/
├── openq_blink.py       # Basic bit-flip QEC demo
├── noise_vs_decoder.py  # (Coming soon) Compare decoders under different noise
```

---

## Tests

```
tests/
├── test_bitflip.py      # Unit tests for BitFlipCode
```

Run all tests via:

```bash
pytest tests/
```

---

## Installable Package

OpenQStack is pip-installable in development mode:

```bash
pip install -e .
```

After that, modules can be imported directly:

```python
from openqstack import BitFlipCode, plot_bloch
```

---

## Contributing

Each module is designed to be:

- Self-contained
- Unit-testable
- Swappable (you can inject your own channel or decoder)
# Adding a New ErrorChannel

Error channels in OpenQStack are built on a common interface that allows Kraus-based noise simulation.

---

## Step 1: Inherit from ErrorChannel

Each new channel should subclass `ErrorChannel` and define its Kraus operators:

```python
from openqstack.qec import ErrorChannel, tensor
import numpy as np

class CustomXFlip(ErrorChannel):
    def __init__(self, p, n_qubits=1, target_qubit=0):
        super().__init__(n_qubits)
        self.p = p
        self.target = target_qubit

    def kraus_operators(self):
        I = np.eye(2)
        X = np.array([[0, 1], [1, 0]])
        K0 = np.sqrt(1 - self.p) * I
        K1 = np.sqrt(self.p) * X
        return [
            (self._expand(K0), 1 - self.p),
            (self._expand(K1), self.p)
        ]

    def _expand(self, op):
        ops = [np.eye(2)] * self.n_qubits
        ops[self.target] = op
        return tensor(*ops)
```

---

## Step 2: Use the Channel

You can now apply it to any quantum state:

```python
channel = CustomXFlip(p=0.2, n_qubits=3, target_qubit=1)
noisy_state = channel(state)
```

---

## Step 3: Optional Enhancements

- Add `"average"` mode support for density matrices
- Add unit tests to `test_channels.py`
- Add visualization (e.g. `plot_error_map()`)

---

## Contribute Your Channel

If your channel is general-purpose, submit it via pull request under `qec.py` or a new `noise/` module.

# Extending with Surface Codes

Surface codes are the flagship model for scalable fault-tolerant quantum computing. OpenQStack is built to support their simulation, decoding, and visualization.

---

## Step 1: Create the SurfaceCode Class

Inside `openqstack/surface_code/`, create a new file `surface_code.py`:

```python
class SurfaceCode:
    def __init__(self, distance=3):
        self.distance = distance
        self.lattice = self._initialize_lattice()

    def _initialize_lattice(self):
        # Create qubit/stabilizer map here
        pass

    def apply_noise(self, channel):
        # Inject noise to data qubits
        pass

    def extract_syndrome(self):
        # Simulate parity checks
        return syndrome

    def decode(self, syndrome):
        # Placeholder for MWPM or table-based decoder
        pass

    def recover(self, correction_ops):
        # Apply recovery to lattice
        pass
```

---

## Step 2: Create Visualization Hooks

Add plotting tools under `visualize_surface.py`, such as:

- `plot_syndrome_grid()`
- `highlight_logical_path()`
- `animate_surface_cycle()`

---

## Step 3: Build a Demo

Create `examples/surface_blink.py`:

```python
from openqstack.surface_code.surface_code import SurfaceCode

code = SurfaceCode(distance=3)
code.apply_noise(channel)
syndrome = code.extract_syndrome()
correction = code.decode(syndrome)
code.recover(correction)
```

---

## Step 4: Add Decoders

Create `decoder/` module with:

- `mwpm.py`
- `lookup.py`
- `ml_decoder.py`

Each decoder should expose a function:

```python
def decode(syndrome, code_distance):
    return list_of_pauli_corrections
```

---

## Contributing Surface Code Modules

We are actively developing the surface code framework.  
If you're interested in helping with:

- Syndrome logic
- Visualizations
- Benchmarking tools
- Advanced decoding

Open an issue or join our discussions.

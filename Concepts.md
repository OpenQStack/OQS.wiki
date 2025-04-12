# What is Quantum Error Correction?

Quantum systems are fragile. Even the smallest interaction with the environment can introduce noise, flip a qubit, or erase quantum coherence entirely.

**Quantum Error Correction (QEC)** is the framework we use to detect and correct such errors—without ever measuring the quantum information directly.

---

## Why Classical Error Correction Isn’t Enough

In classical computing:
- You can copy a bit multiple times: `0 → 000`
- If one copy flips (e.g. `001`), a majority vote recovers the original

In quantum computing:
- **You can't clone a qubit** (due to the no-cloning theorem)
- Measurement collapses the state—so directly reading qubits destroys the information

We need smarter strategies.

---

## Core Idea of Quantum Error Correction

Quantum error correction works by:

1. **Encoding** a logical qubit across multiple physical qubits  
2. **Detecting errors** via *syndrome measurements* (indirect probes)  
3. **Correcting** errors by applying a recovery operation  
4. **Decoding** the corrected state back into the original logical space

Throughout this process, the actual quantum information is never directly measured.

---

## The 3-Qubit Bit-Flip Code

The simplest example is the **3-qubit bit-flip code**.

We encode the logical states as:

```
|0⟩ → |000⟩  
|1⟩ → |111⟩
```

If a single qubit flips (e.g., `|010⟩`), we can use **parity checks** between pairs of qubits to detect which one changed—and flip it back.

This scheme protects against **single X errors**, but not Z errors or full decoherence. More advanced codes handle those cases.

---

## Types of Quantum Errors

The most common quantum errors are:

- **Bit-flip (X)**: `|0⟩ ↔ |1⟩`
- **Phase-flip (Z)**: `|+⟩ ↔ |−⟩`
- **Depolarizing**: Randomly applies X, Y, or Z
- **Amplitude damping**: Models energy loss (e.g. spontaneous emission)

QEC works by detecting **error syndromes**—observable patterns that signal the presence and type of an error.

---

## Syndrome and Recovery

A **syndrome** is the result of a stabilizer or parity measurement. It doesn’t reveal the quantum state itself, but gives information about *what has changed*.

The **decoder** interprets the syndrome and decides on the best recovery operation. This step is crucial—and is a major area of research.

---

## Modern Codes

Advanced quantum error correction schemes include:

- **Shor Code (9 qubits)**: Protects against both X and Z errors
- **Steane Code (7 qubits)**: Uses the structure of classical Hamming code
- **Surface Codes**: Scalable 2D lattice of physical qubits, used in leading hardware platforms
- **Color Codes**, **Bosonic Codes**, **Subsystem Codes**: Specialized approaches for different error models and platforms

OpenQStack will support multiple of these over time.

---

## Try It Yourself

You can explore QEC concepts interactively using:

```bash
python examples/openq_blink.py
```

Or change the logical input, error model, or decoder inside the script.

Want to go deeper? Check out:

- [Syndrome and Recovery Explained](./Syndrome-Recovery-Feedback)
- [Noise Models in OpenQStack](./Noise-Models)

---

## Summary

Quantum error correction is the foundation of scalable quantum computing.  
It transforms noisy, error-prone hardware into reliable logical qubits—without violating the laws of quantum mechanics.

OpenQStack gives you the tools to **see**, **build**, and **experiment** with QEC from day one.

# Syndrome, Recovery, Feedback

Quantum error correction is not just about encoding qubits—it’s about responding to noise *intelligently and reversibly*. That’s where **syndrome extraction**, **decoding**, and **feedback-based recovery** come in.

---

## What is a Syndrome?

A **syndrome** is a classical measurement result that tells you *where or what kind of error* has occurred—without collapsing the quantum information itself.

You get it by measuring stabilizers or parity checks.  
For example, in the 3-qubit bit-flip code, we can check:
- Qubit 1 ⊕ Qubit 2
- Qubit 2 ⊕ Qubit 3

These checks yield two classical bits: the **syndrome**.

---

## How Recovery Works

Once a syndrome is measured, a **decoder** interprets the result and determines the appropriate **recovery operation**.

In OpenQStack:
- The syndrome is returned as a bitstring (e.g. `"010"`)
- A **majority-vote decoder** decides which qubit likely flipped
- A corrective `X` gate is applied to restore the logical state

This is **quantum feedback control**: classical data from quantum measurements is used to inform a conditional operation—without destroying the underlying state.

---

## Feedback Loop Summary

1. Start with a logical qubit (e.g., `|ψ⟩ = α|0⟩ + β|1⟩`)
2. Encode into multiple physical qubits
3. Noise perturbs one or more qubits
4. Parity checks extract a **syndrome**
5. A decoder maps that syndrome to a **correction**
6. The system is restored, and decoding returns the logical state

---

## OpenQStack Implementation

The following functions implement this loop:

- `measure_syndrome(state)`  
  Returns a bitstring from inferred parity

- `recover(state, syndrome)`  
  Applies a correction based on majority logic

- `decode(state)`  
  Projects the recovered state back to logical space

Try editing `examples/openq_blink.py` to print the syndrome and verify the decoded state manually.

---

## Advanced Recovery Topics

OpenQStack is structured to support more sophisticated recovery mechanisms:

- **Minimum-Weight Perfect Matching (MWPM)**
- **Lookup tables for small codes**
- **Machine learning–based decoders**
- **Fault-tolerant recovery with ancilla measurement feedback**

---

## Learn More

- [What is Quantum Error Correction?](./What-is-Quantum-Error-Correction)
- [Noise Models in OpenQStack](./Noise-Models-in-OpenQStack)

# Noise Models in OpenQStack

Quantum information is fragile—errors arise from interaction with the environment, imperfect gates, measurement collapse, and more.

OpenQStack provides a modular framework to simulate these effects with realistic, customizable **quantum noise channels**.

---

## Built-In Error Channels

### Bit-Flip Channel

Simulates a random Pauli-X error on a single qubit.

```python
from openqstack.qec import BitFlipChannel

channel = BitFlipChannel(p=0.1, n_qubits=3, target_qubit=1)
noisy_state = channel(state)
```

### Phase-Flip Channel

Simulates a Z error with probability `p`.

```python
from openqstack.qec import PhaseFlipChannel
```

### Depolarizing Channel

Applies X, Y, or Z randomly with equal probability (total probability `p`):

```python
from openqstack.qec import DepolarizingChannel
```

---

## Channel API

All noise channels are subclasses of `ErrorChannel` and support:

- `apply(state, mode="stochastic")` — default: single-shot Kraus sampling
- `apply(state, mode="average")` — applies the full density matrix evolution

You can also pass channels as callable functions:

```python
state = channel(state, mode="average")
```

---

## Custom Channels

You can define your own noise model by subclassing `ErrorChannel`:

```python
class MyCustomNoise(ErrorChannel):
    def kraus_operators(self):
        # Return list of (K_i, p_i) pairs
        return [...]
```

Examples include:
- Amplitude damping
- Correlated noise
- Crosstalk
- Leakage or dephasing

---

## Testing Noise Effects

Try modifying `openq_blink.py` to inject different noise models and compare logical error rates after recovery.

You can also visualize impact with:

```python
from openqstack.visualize import plot_bloch
plot_bloch(decoded)
```

---

## Coming Soon

- Multi-qubit entangled noise
- Circuit-level error insertion
- Benchmarking with QECBench
- Visualization of noise map evolution

---

## Related Pages

- [Syndrome and Recovery](./Syndrome-Recovery-Feedback)
- [First QEC Simulation](../First-QEC-Simulation)

# Surface Codes

Surface codes are the leading architecture for scalable, fault-tolerant quantum computing. They combine local stabilizer measurements, high error thresholds, and 2D qubit layouts that match modern quantum hardware.

This page introduces the key ideas behind surface codes and outlines how OpenQStack will support surface code simulation and visualization.

---

## What Is a Surface Code?

A surface code encodes a logical qubit into a 2D grid of physical qubits. The code space is stabilized by a set of **commuting parity-check operators** (called *stabilizers*) that detect errors without collapsing the encoded information.

Each stabilizer acts on 4 adjacent qubits (plaquettes), using:

- **Z-type stabilizers** (detect X errors)
- **X-type stabilizers** (detect Z errors)

These checks are local and repeatable, allowing for error detection over time without disturbing the encoded quantum state.

---

## Why Surface Codes Matter

- **Locality**: Only nearest-neighbor gates are needed
- **Scalability**: Logical error rate decreases exponentially with code distance
- **Hardware compatibility**: Maps directly onto 2D superconducting qubit arrays (e.g., IBM, Google)
- **High threshold**: Error rates up to ~1% per gate can still be tolerated

This is why nearly all fault-tolerant quantum computing blueprints (including Google's Sycamore and IBM's roadmap) rely on surface codes.

---

## Code Parameters

A surface code is often described by its **code distance** `d`, which defines:

- The number of physical qubits: roughly `d^2`
- The number of correctable errors: `(d - 1) // 2`
- The logical qubit's robustness against noise

A `d=3` surface code can correct any single-qubit error and is the smallest nontrivial version used in experiments.

---

## Surface Code Layout

A typical layout alternates:

- **Data qubits**: hold the logical information
- **Ancilla qubits**: used to measure stabilizers

Example (simplified 5x5 grid):

```
 A   D   A   D   A
 D   A   D   A   D
 A   D   A   D   A
 D   A   D   A   D
 A   D   A   D   A
```

Where:
- `D` = Data qubit
- `A` = Ancilla for stabilizer measurements

---

## Surface Code Cycle

A surface code operates in **rounds**:

1. **Apply stabilizer circuits** to extract syndrome bits from ancillas
2. **Record syndrome history**
3. **Run a decoder** to interpret syndrome patterns
4. **Apply corrections** if needed

This cycle repeats continuously during computation to suppress accumulating errors.

---

## Surface Codes in OpenQStack (Preview)

OpenQStack is designed to support a full surface code simulator.

### Planned Components:

- `SurfaceCode` class with lattice size, boundary types
- Visualizer for live syndrome maps and stabilizer evolution
- Support for custom decoders (e.g. Minimum Weight Perfect Matching)
- Noise injection: circuit-level or phenomenological models
- Benchmark mode: logical error rates vs. distance, rounds, and noise

### Development Status:

- Code scaffolding complete
- Syndrome logic and visualization in progress
- Decoders and time-series feedback integration

You can follow development or contribute in the [`surface_code/`](../tree/main/openqstack/surface_code) module (coming soon).

---

## Learn More

- [What is Quantum Error Correction?](./What-is-Quantum-Error-Correction)
- [Syndrome and Recovery](./Syndrome-Recovery-Feedback)
- [Noise Models in OpenQStack](./Noise-Models-in-OpenQStack)

---

## External References

- Google AI, *"Quantum supremacy using a programmable superconducting processor"*, Nature (2019)
- Daniel Gottesman, *"An Introduction to Quantum Error Correction and Fault-Tolerant Quantum Computation"*
- Terhal, Barbara. *"Quantum Error Correction for Quantum Memories"*, Rev. Mod. Phys. 87 (2015)

---

## Contribute

If you're interested in helping build the surface code module—or want to use it for teaching or research—please open an issue or contact the maintainers.

We are building toward full stabilizer-based simulation, real-time syndrome animation, and visual decoders. Your input is welcome.

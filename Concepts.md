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

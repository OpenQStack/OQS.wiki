# In-Class Notebook Labs

OpenQStack is designed to work directly in Jupyter notebooks, making it an ideal tool for live teaching, interactive assignments, and guided lab sessions.

This page outlines recommended use cases, starter activities, and best practices for deploying OpenQStack in the classroom.

---

## Why Use Notebooks for Quantum?

- **Immediate feedback**: Students see the effects of each error, measurement, and recovery step
- **Visual learning**: Use `plot_bloch()` and `plot_probabilities()` to build intuition
- **Safe sandbox**: Learners can run experiments without real quantum hardware
- **Flexible pacing**: Students explore concepts at their own depth and speed

---

## Suggested Lab Structure

Each lab should follow the QEC cycle:

1. **Concept review**  
   Introduce the physical model (bit-flip, surface code, etc.)

2. **Hands-on simulation**  
   Run a code from `examples/` or a scaffolded notebook cell

3. **Tweak the experiment**  
   Change input states, error probabilities, or decoders

4. **Analyze results**  
   Plot state vector, syndrome, final logical qubit

5. **Reflection**  
   What happened? Why? What would break it?

---

## Example: Lab 1 – Bit-Flip Code

**Goal:** Protect a logical |+⟩ state from X noise

```python
from openqstack.qec import BitFlipCode
from openqstack.visualize import show_state, plot_bloch

psi = [1/np.sqrt(2), 1/np.sqrt(2)]
code = BitFlipCode()

encoded = code.encode(psi)
corrupted = code.apply_random_X_error(encoded)
syndrome = code.measure_syndrome(corrupted)
recovered = code.recover(corrupted, syndrome)
decoded = code.decode(recovered)

plot_bloch(decoded)
```

Ask students:
- What qubit flipped?
- How did the syndrome help?
- Did we recover the state perfectly?

---

## Running Notebooks in Class

- Recommend using **JupyterLab** or **Google Colab**
- Distribute `.ipynb` files or launch Binder links
- Use `%%capture` to hide raw matrix output if needed

---

## Advanced Lab Ideas

- Surface code rounds with syndrome history
- Decoders under different noise models
- Custom Kraus operator channels
- Visualizing decoherence as Bloch vector drift

---

## Pro Tip

Use `assert np.allclose(...)` tests in cells to give students immediate feedback when they complete a task correctly.

---

## Coming Soon

- Curriculum-ready notebooks in `notebooks/`
- Binder launch link
- Lab packs by difficulty level (intro, core, advanced)

---

## Related

- [Assessment Ideas](./Assessment-Ideas)
- [First QEC Simulation](../First-QEC-Simulation)

# Assessment Ideas

This page outlines how to design assessments with OpenQStack, ranging from small concept checks to full coding-based exams.

---

## Levels of Assessment

### Conceptual

Ask for explanation of:
- The role of a stabilizer
- The difference between X and Z errors
- What a syndrome tells us

Example:
> What does the syndrome "010" mean in the bit-flip code?

---

### Code Understanding

Ask students to read, modify, or explain code:
- What does `measure_syndrome()` do?
- Which line applies a recovery operation?

---

### Code Writing

Ask students to implement:
- A simplified decoder
- A new noise model (e.g. phase-damping)
- A visualization of measurement probabilities

---

## Suggested Assignments

### 1. Modify a Demo

Start from `openq_blink.py`, and ask:
- Change the initial state
- Inject a custom error
- Show that the recovery still works

### 2. Add a New Channel

Students subclass `ErrorChannel` and define a valid Kraus operator set. Evaluate based on:

- Correctness
- Code clarity
- Physical plausibility

### 3. Build a Custom Lab

Let students:
- Pose a hypothesis (e.g. "More noise increases logical error rate")
- Design and run a QEC experiment
- Report results in notebook + markdown cells

---

## Grading Tips

- Use `pytest`-style test cells for auto-grading
- Award points for correct reasoning even if output isn't perfect
- Encourage visualization and explanations in markdown

---

## Bonus Challenges

- Implement amplitude damping channel
- Visualize a Bloch sphere collapse under decoherence
- Animate syndrome evolution for 3 rounds of surface code

---

## Academic Integrity

Encourage students to document *how* they approached the problem. OpenQStack is a learning tool—insight matters more than syntax.

---

## Related

- [In-Class Notebook Labs](./In-Class-Notebook-Labs)
- [Noise Models in OpenQStack](../Concepts/Noise-Models-in-OpenQStack)

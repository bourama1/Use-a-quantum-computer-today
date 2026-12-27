# Use a quantum computer today: my notebooks

My worked notebooks for IBM's free course **[Use a quantum computer today](https://quantum.cloud.ibm.com/learning/en/courses/use-a-qc-today)** on IBM Quantum Learning.
Each notebook follows one lesson. I added my own theory notes next to the code, plus exercises with hints, auto-checkers and hidden solutions.

No background in quantum physics is needed. If you can run a Python notebook, you can follow along.

> This is a personal learning repo. It isn't affiliated with or endorsed by IBM. All course content belongs to IBM.

## Notebooks

| #   | Notebook                     | Lesson                                   | What you do                                                                                    |
| --- | ---------------------------- | ---------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 1   | [first.ipynb](first.ipynb)   | Build and run your first quantum program | Build an entangled Bell state and run it on a **real IBM quantum computer** and on a simulator |
| 2   | [second.ipynb](second.ipynb) | Quantum mechanics basics                 | Do the same circuit by hand with vectors and matrices, and check it against Qiskit             |
| 3   | [third.ipynb](third.ipynb)   | Your first quantum experiment            | Measure the energy of two interacting spins with Sampler & Estimator, then beat it             |
| …   | *more coming*                |                                          |                                                                                                |

## Theory in a nutshell

### Lesson 1: your first quantum program

- **Qubit**: like a bit, but its state can be a *superposition* of 0 and 1, each with a weight called an amplitude.
- **Superposition** doesn't mean you see both. Every measurement gives just 0 *or* 1, at random.
- **Hadamard (H) gate**: turns a definite 0 into a 50/50 superposition.
- **CNOT gate**: flips the second qubit only if the first one is 1. After an H, this **entangles** the two qubits.
- **Bell state** $\lvert\Phi^+\rangle$: you measure either `00` or `11`, never `01` or `10`. Each qubit alone is a coin flip, but the two always agree.
- **Shots**: one run tells you almost nothing, so you repeat the circuit (say 1000×) and look at the histogram.
- **Real hardware is noisy**: qubits lose their state over time (T₁/T₂), and gates and readout make small errors. So a real chip shows a few % of the "impossible" `01`/`10` results, and a perfect simulator shows none.
- **Shot noise**: even a perfect simulator won't give exactly 500/500, just as 1000 coin flips rarely do. It shrinks like 1/√shots, so 4× more shots halves the relative error.
- **Transpiling**: your circuit gets rewritten into the gates the chip actually supports, on the qubits it actually has.
- **NISQ**: today's chips are *Noisy Intermediate-Scale Quantum* machines: hundreds of qubits, no full error correction yet.
- **Simulators are perfect but limited**: they store 2ⁿ numbers for n qubits, so they top out around 30–50 qubits.
- **Four Bell states**: with Φ⁺ and Φ⁻ the qubits agree (`00`/`11`); with Ψ⁺ and Ψ⁻ they disagree (`01`/`10`). Recipe: X gates before H + CNOT. An X on the control gives the minus sign, and an X on the target makes them disagree.
- **Exercise**: build $\lvert\Psi^-\rangle$. It has the same histogram as $\lvert\Psi^+\rangle$, so the histogram can't prove you got it right!

### Lesson 2: quantum mechanics basics

- **Every circuit starts in |00…0⟩** = (1, 0, 0, …): definitely all zeros, no randomness.
- **States are vectors.** Two qubits mean 4 amplitudes, one each for `00`, `01`, `10`, `11`. The vector always has length 1.
- **Qiskit reads bits right to left**: qubit 0 is the rightmost bit.
- **Gates are matrices.** Applying a gate means multiplying the matrix by the vector.
- **Gates are unitary**: they rotate the state, never stretch it, and can always be undone.
- **The basic gates**: X flips 0 ↔ 1, Z puts a minus sign on |1⟩, H makes a 50/50 mix (with a minus sign when it acts on |1⟩), and CNOT flips the target when the control is 1.
- **Measurement**: probability = amplitude². It's random, can't be undone, and destroys the superposition.
- **The sign (phase) is invisible** to a normal measurement, because $(+0.7)^2 = (-0.7)^2$. It still matters for interference.
- **Global vs relative phase**: an overall factor like −1 on the whole state changes nothing physically, but the sign *between* terms (like Ψ⁺ vs Ψ⁻) does.
- **Measurement bases**: the hardware only measures "up/down" (Z). To ask "left/right" (X), first rotate with an H gate.
- **Pauli X, Y, Z** do double duty: they are gates (X is a NOT) *and* the three directions you can measure along.
- **Multi-qubit gates** are built with the tensor product (`np.kron`). In a matrix product, the first gate in the circuit is written **rightmost**.
- **Entanglement isn't like glued coins.** Glued coins each have a definite side before you look. Entangled qubits don't; only the pair has a definite state.

### Lesson 3: your first quantum experiment

- **Simulating nature** was the first idea for quantum computers: qubits stand in for real quantum objects, here two **spins** (tiny magnets).
- **Hamiltonian** = the energy formula. $H = J Z_1 Z_0 + h_x (X_1 + X_0)$: the first term wants the spins anti-aligned, the second (a sideways magnetic field) wants to flip them.
- **Ground state** = the lowest-energy state. When the two terms compete, it's a *compromise* superposition, not one neat pattern.
- **Expectation value** = the average result over many shots. The energy of a state is the sum of the averages of each term.
- **Measuring X terms**: rotate with H first, then measure as usual (the basis trick from lesson 2).
- **Bell states are stuck at −1**: they satisfy the interaction perfectly, but each qubit alone is a random coin, so the field terms average to 0.
- **Single-qubit gates can't change entanglement.** Only the CNOT can, and the state going into it decides how much. The ground state here is only *partly* entangled.
- **Ry(θ)** is a "dial" gate: it rotates a qubit into any mix of |0⟩ and |1⟩ you choose (θ = π/2 gives 50/50, θ = π flips it).
- **Sampler** answers *"which outcomes, how often?"* (a histogram). **Estimator** answers *"what's the average value?"* (one number, like the energy).
- **Qiskit patterns**: Map → Optimize (transpile) → Execute → Post-process, the same 4 steps for every experiment.
- **Qiskit tools**: `SparsePauliOp` writes a Hamiltonian as Pauli strings like `"XI"` (rightmost letter = qubit 0), `apply_layout` moves it onto the physical qubits the transpiler chose, and `Statevector` gives the exact state for checking answers (simulation only).
- **Exercise**: the lesson's Bell state has energy −1. With a tunable `ry(θ)` rotation you can reach the true minimum, −√2. Turning a dial to lower the energy is the idea behind **variational algorithms**.

## Getting started

```bash
pip install "qiskit[visualization]" qiskit-ibm-runtime qiskit-aer matplotlib
```

> On **Windows**, use double quotes as shown. Single quotes `'qiskit[visualization]'` fail there.

Then open the notebooks in Jupyter or VS Code and run the cells from top to bottom.
If a "library is required" error appears right after installing, **restart the kernel**.

### Running on a real quantum computer (optional)

1. Create a free account on [IBM Quantum Platform](https://quantum.cloud.ibm.com/). The Open Plan gives you about 10 minutes of QPU time every 28 days, which is plenty here.
2. Save your API token **once**, in a Python shell rather than in a notebook:

   ```python
   from qiskit_ibm_runtime import QiskitRuntimeService
   QiskitRuntimeService.save_account(channel="ibm_quantum_platform", token="YOUR_TOKEN", set_as_default=True)
   ```

   It's stored in `~/.qiskit/qiskit-ibm.json`, outside this repo, and the notebooks load it with `QiskitRuntimeService()`.
3. **Never paste your token into a notebook you commit.**

No account? Skip the hardware cells. Everything else runs on the simulator.

## Tested with

Python 3.12 · qiskit 2.6 · qiskit-aer 0.18 · qiskit-ibm-runtime 0.53

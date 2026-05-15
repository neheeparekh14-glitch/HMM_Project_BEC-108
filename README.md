# Hidden Markov Model (HMM) and Viterbi Algorithm for Gene Prediction

This project implements the **Viterbi Algorithm** using a **Hidden Markov Model (HMM)** to identify gene regions in a DNA sequence.

The model predicts the most probable hidden state path corresponding to:

* Exon regions
* Splice sites
* Intron regions

from an observed nucleotide sequence.

---

# Project Objective

The main objective of this project is to:

* Understand Hidden Markov Models (HMMs)
* Implement the Viterbi dynamic programming algorithm
* Predict biological sequence regions
* Trace the most probable hidden state sequence

This project demonstrates how probabilistic models are used in computational biology for gene prediction.

---

# Biological Background

Genes in eukaryotes contain:

* **Exons** → coding regions
* **Introns** → non-coding regions
* **Splice Sites** → boundaries between exons and introns

The Hidden Markov Model is used to probabilistically model transitions between these biological regions.

---

# Hidden States

The model uses the following hidden states:

| State | Meaning        |
| ----- | -------------- |
| s     | Start state    |
| E     | Exon           |
| 5     | 5' Splice Site |
| I     | Intron         |
| e     | End state      |

---

# Observed Sequence

```text
CTTCATGTGAAAGCAGACGTAAGTCA
```

The observed DNA sequence is used as input to the HMM.

---

# Transition Probability Matrix

The transition matrix defines probabilities of moving between states.

Example:

```text
E → E = 0.9
E → 5 = 0.1
5 → I = 1.0
I → I = 0.9
I → e = 0.1
```

---

# Emission Probabilities

Each hidden state emits nucleotides with specific probabilities.

Example:

| State | A    | C    | G    | T    |
| ----- | ---- | ---- | ---- | ---- |
| E     | 0.25 | 0.25 | 0.25 | 0.25 |
| 5     | 0.05 | 0.00 | 0.95 | 0.00 |
| I     | 0.40 | 0.10 | 0.10 | 0.40 |

---

# Viterbi Algorithm

The Viterbi algorithm is a dynamic programming approach used to determine the most probable hidden state sequence.

The recurrence relation is:

```text
Vj(t) = max_i [ Vi(t−1) + log(aij) + log(bj(ot)) ]
```

where:

* `Vi(t−1)` = previous maximum probability
* `aij` = transition probability
* `bj(ot)` = emission probability

Log probabilities are used to avoid numerical underflow.

---

# Project Workflow

1. Initialize Viterbi matrices
2. Fill matrices using dynamic programming
3. Store traceback information
4. Recover the optimal state path
5. Predict exon/intron structure

---

# Files

```text
hmm_viterbi.py        → Main implementation
README.md             → Project documentation
```

---

# Libraries Used

```python
numpy
math
```

---


# Output

The algorithm predicts the most probable hidden state path.

Example:

```text
EEEEEE5IIIIIIIIIIIIIIIIIII
```

Interpretation:

* `E` → exon
* `5` → splice site
* `I` → intron

---

# Viterbi Matrices

The implementation uses:

## 1. Viterbi Value Matrix

Stores maximum log probabilities for each state at every sequence position.

---

## 2. Viterbi Trace Matrix

Stores traceback pointers used to reconstruct the optimal path.

---



# Results

The model successfully identifies:

* probable exon regions
* splice junctions
* intron regions

using probabilistic sequence modeling.

---

# Project Structure

```text
HMM_Viterbi_Project/
│
├── hmm_viterbi.py
├── README.md
```

---

Bioinformatics project implementing Hidden Markov Models and the Viterbi Algorithm for gene prediction.


# Combinatorics in R

**An independent R programming project exploring the mathematical foundations and computational implementation of combinatorics.**

## Overview

This repository develops original implementations of fundamental combinatorial concepts using the R programming language.

The project focuses on translating mathematical definitions, identities, and counting principles into computational algorithms. It aims to connect theoretical mathematics with practical programming through systematic implementations, mathematical explanations, and computational experiments.

The initial scope includes factorials, permutations, combinations, arrangements, and counting problems involving repetition.

## Objectives

1. Develop computational implementations of fundamental combinatorial functions.
2. Understand the mathematical reasoning underlying each algorithm.
3. Explore relationships between different counting principles.
4. Validate computational results using independent methods.
5. Study computational efficiency and numerical limitations.
6. Develop reproducible examples using R.

## Mathematical Scope

| Topic | Description |
|---|---|
| Factorials | Factorial functions and product representations |
| Permutations | Arrangements without repetition |
| Combinations | Selections without repetition |
| Repeated permutations | Ordered selections with repetition |
| Repeated combinations | Unordered selections with repetition |
| Distributions | Counting distributions of objects into groups |
| Advanced counting | Extensions to more complex combinatorial problems |

## Repository Structure

```text
combinatorics-in-R/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── R/
│   ├── factorials.R
│   ├── permutations.R
│   ├── combinations.R
│   ├── repetition.R
│   ├── arrangements.R
│   └── distributions.R
│
├── tests/
│   └── test_basic.R
│
├── examples/
│   └── worked_examples.R
│
└── docs/
    └── mathematical_foundations.md
```

## Requirements

- R (version 4.0.0 or later)
- RStudio (optional, recommended for development)

The initial implementations aim to use base R without requiring additional packages.

## Getting Started

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Open the project in RStudio or set the working directory in R.

Load the functions:

```r
source("R/factorials.R")
source("R/permutations.R")
source("R/combinations.R")
```

Example calculations:

```r
factorial_custom(5)

permutation(6, 3)

combination(6, 3)
```

## Mathematical Foundations

The project uses standard combinatorial identities as its mathematical foundation.

**Factorial**

\[
n! = \prod_{k=1}^{n} k
\]

**Permutations**

\[
P(n,r)=\frac{n!}{(n-r)!}
\]

**Combinations**

\[
C(n,r)=\frac{n!}{r!(n-r)!}
\]

**Permutations with repetition**

\[
n^r
\]

**Combinations with repetition**

\[
\binom{n+r-1}{r}
\]

Each implementation will be accompanied by explanations of its mathematical derivation, assumptions, input restrictions, and computational behaviour.

## Development Philosophy

This project follows a mathematics-first programming approach:

- Mathematical formulation before implementation.
- Independent implementation rather than relying exclusively on built-in functions.
- Verification against established computational methods.
- Attention to numerical accuracy and computational complexity.
- Reproducible examples and transparent documentation.

## Project Status

**Status: Initial development**

The repository is being developed incrementally. The initial phase focuses on fundamental counting principles, followed by more advanced combinatorial problems and computational investigations.

## Author's Note

This repository is an independent mathematical programming project intended to explore the relationship between discrete mathematics, combinatorial reasoning, and statistical computing through R.

The emphasis is on understanding the mathematics behind the code rather than simply producing numerical answers.


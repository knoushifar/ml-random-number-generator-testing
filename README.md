#  Machine Learning for Random Number Generator Testing

This project explores how **Machine Learning (ML)** techniques can be used to analyze and evaluate the quality of **Random Number Generators (RNGs)**.
It focuses on detecting hidden patterns in pseudo-random sequences that traditional statistical tests may fail to uncover.

---

##  Project Overview

Random Number Generators are critical in:

* Cryptography
* Simulations
* Scientific computing
* Gaming systems

However, many generators are **pseudo-random (PRNGs)** and may contain subtle patterns.

This project investigates:

* Whether ML models can **detect non-randomness**
* Whether they can **predict future values**
* How different RNGs compare in quality

---

##  Implemented Experiments

### 1. Linear Congruential Generator (LCG)

* Implemented a classical PRNG
* Generated sequences and analyzed their statistical properties
* Applied ML models to detect predictability

### 2. XorShift128 Generator

* Implemented XorShift128 algorithm
* Explored its internal bitwise structure
* Used ML models to learn and predict output patterns

---

##  Machine Learning Approach

The project uses ML to:

* Perform **next-bit prediction**
* Detect **hidden correlations in sequences**
* Distinguish between strong and weak RNGs

Key techniques:

* Supervised learning
* Feature extraction from binary sequences
* Neural network-based modeling

---

##  Key Insights

* Even strong-looking PRNGs can have **learnable patterns**
* Small prediction improvements (e.g., ~51%) can be **statistically significant**
* ML can reveal weaknesses not detected by standard statistical tests

---

##  Project Structure

```
ml-random-number-generator-testing/
│── README.md
│── requirements.txt
│── .gitignore
│── .dockerignore
│── Dockerfile
│── docker-compose.yml
│── LICENSE
│
├── notebooks/
│   ├── lcg_prediction.ipynb
│   └── xorshift128_prediction.ipynb
│
└── presentation/
    └── rng_ml_testing_presentation.pdf
```

---

##  Installation

Clone the repository:

```bash
git clone https://github.com/knoushifar/ml-random-number-generator-testing.git
cd ml-random-number-generator-testing
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

##  Usage

Run the notebooks:

```bash
jupyter notebook
```

Then open:

* `lcg_prediction.ipynb`
* `xorshift128_prediction.ipynb`


---

##  Docker Usage

This project can also be run inside Docker, which makes the environment easier to reproduce without installing TensorFlow, PyTorch, or Jupyter directly on your laptop.

### Build the Docker image

```bash
docker build -t ml-rng-testing .
```

### Run JupyterLab with Docker

```bash
docker run --rm -p 8888:8888 -v "$(pwd):/app" ml-rng-testing
```

Then open this address in your browser:

```text
http://localhost:8888
```

Open one of the notebooks:

* `notebooks/lcg_prediction.ipynb`
* `notebooks/xorshift128_prediction.ipynb`

### Run with Docker Compose

```bash
docker compose up --build
```

Then open:

```text
http://localhost:8888
```

To stop the container, press `Control + C` in the Terminal.

---

##  Background

Traditional RNG testing methods:

* NIST Test Suite
* Diehard / Dieharder
* TestU01

Limitation:
These tests only check statistical properties and may miss deeper structural patterns.

ML addresses this by:

* Learning hidden dependencies
* Detecting subtle non-random behavior

---

##  Included Presentation

The repository includes a presentation explaining:

* RNG theory (PRNG vs TRNG)
* ML-based testing approaches
* Experimental results and interpretations

---

##  Future Improvements

* Add LSTM / Transformer models for sequence prediction
* Implement GAN-based adversarial testing
* Expand to cryptographically secure RNGs
* Build a unified evaluation framework

---

##  License

This project is intended for **educational and portfolio purposes**.
You may use or modify it with proper attribution.

---

##  Why This Project Matters

This project demonstrates:

* Understanding of **probability & randomness**
* Ability to apply **machine learning to theoretical problems**
* Strong **research + implementation skills**

---

# Stylistic and Lexical Differences Between Classic Literature and Online Creative Writing

A statistical comparison of Project Gutenberg and r/WritingPrompts texts using classical inference, bootstrap methods, and Bayesian modeling.

---

## 1. Overview

This project quantitatively examines stylistic and lexical differences between classic literary prose and contemporary online creative writing. 

Using 400 human-written English stories (200 from Project Gutenberg and 200 from r/WritingPrompts), we treat linguistic features as random variables and apply formal statistical inference to compare the two writing domains.

The analysis combines:

- Exploratory data analysis
- Welch two-sample t-tests
- Nonparametric bootstrap confidence intervals
- Bayesian Beta–Binomial modeling

---

## 2. Dataset

### Sources

- **WritingPrompts Dataset** (HuggingFace)
- **Project Gutenberg Short Stories** (Kaggle collection)

A balanced sample of:

- 200 Gutenberg stories
- 200 WritingPrompts stories

Each text is treated as an independent observational unit.

---

## 3. Preprocessing

- Lowercasing
- Whitespace normalization
- Sentence segmentation using rule-based punctuation splitting
- Word tokenization via regex extraction of alphabetic sequences
- No stemming or stopword removal

All feature extraction was performed directly on cleaned raw text.

---

## 4. Feature Construction

For each story, the following linguistically motivated features were computed:

- **Average sentence length**  
  (Total words / Total sentences)

- **Exclamation rate per 1000 words**  
  Measures stylistic intensity

- **Type–Token Ratio (TTR)**  
  Unique words / Total words

- **Shannon entropy**  
  H = − Σ p(w) log₂ p(w)

- **Long-word proportion**  
  Fraction of words with ≥ 7 characters

These features allow direct application of classical and Bayesian statistical techniques.

---

## 5. Statistical Methods

### 5.1 Exploratory Data Analysis

Density plots and boxplots were used to visualize:

- Sentence length distributions
- Entropy differences
- TTR spread
- Exclamation frequency

Clear separation between corpora was visible across multiple features.

---

### 5.2 Classical Inference — Welch Two-Sample t-Tests

Welch’s t-test (unequal variances) was used to compare means.

Key results:

- **Sentence Length**
  - Gutenberg: 28.93 words
  - WritingPrompts: 17.79 words
  - t = 7.40, p < 10⁻¹²
  - 95% CI: [8.18, 14.11]

- **Shannon Entropy**
  - Gutenberg higher (mean difference ≈ 0.12)
  - t = 5.56, p < 10⁻⁷
  - 95% CI: [0.0766, 0.1605]

- **Type–Token Ratio**
  - WritingPrompts higher
  - t = −2.93, p = 0.0036
  - 95% CI: [−0.0246, −0.0048]

- **Exclamation Rate**
  - WritingPrompts higher
  - t = −3.57, p = 0.00043

These results strongly reject equality of means across writing domains.

---

### 5.3 Bootstrap Confidence Intervals

Using 2000 resamples:

- Bootstrap percentile intervals closely matched classical intervals.
- Confirms robustness of entropy and TTR results.
- Suggests normal approximations are adequate for these features.

---

### 5.4 Bayesian Analysis — Long-Word Proportion

Modeled long-word usage using a Beta(1,1) prior and Binomial likelihood.

Posterior results:

- Gutenberg: 0.1921
- WritingPrompts: 0.1410
- Posterior mean difference: 0.0511
- 95% credible interval: [0.0463, 0.0560]
- Posterior probability that Gutenberg > WritingPrompts ≈ 1.0

This provides direct probabilistic evidence of higher lexical complexity in classic prose.

---

## 6. Results Summary

| Feature | Gutenberg | WritingPrompts |
|----------|------------|----------------|
| Mean sentence length | 28.93 | 17.79 |
| Mean TTR | 0.5911 | 0.6058 |
| Mean entropy | 6.6226 | 6.5040 |
| Exclamation rate (/1000 words) | 1.31 | 3.61 |

The analysis demonstrates consistent stylistic separation across structural, lexical, and expressive features.

---

## 7. Repository Structure

│
├── notebooks/ # Colab notebooks (EDA, inference, bootstrap, Bayesian modeling)
├── reports/ # Final project report (PDF)
├── README.md

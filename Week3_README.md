# 26CS738 – Deep Learning | Week 3 Laboratory

## Beyond the Perceptron: Learning, Decision Boundaries and Framework Comparison

This laboratory investigates the classical Perceptron using **Scikit-learn, TensorFlow/Keras, and PyTorch**. Students will study decision boundaries, linear separability, convergence, robustness, and the limitations of a single-layer Perceptron.

## Learning objectives

- Implement and investigate a Perceptron using three frameworks.
- Explain the Perceptron decision function and learning rule.
- Visualise and interpret linear decision boundaries.
- Investigate linear separability and convergence.
- Demonstrate why a single Perceptron cannot solve XOR.
- Study learning rate, epochs, feature scaling, noise, and class imbalance.
- Compare implementations while accounting for framework-specific differences.

## Repository contents

```text
26CS738_DL_Week3/
├── README.md
├── LAB_INSTRUCTIONS.tex
├── LAB_INSTRUCTIONS.pdf
├── .gitignore
├── .github/
│   └── pull_request_template.md
└── submissions/
    └── <YOUR_ROLL_NUMBER>/
        ├── Lab_03.ipynb
        └── README.md
```

Refer to `LAB_INSTRUCTIONS.pdf` for the complete tasks and submission requirements. The LaTeX source is also provided.

## Exercise structure

1. **Three-framework implementation:** train on the same linearly separable binary dataset using Scikit-learn, TensorFlow/Keras, and PyTorch.
2. **Decision-boundary investigation:** study initial weights, learning rate, epochs, sample order, and feature scaling.
3. **XOR challenge:** investigate why one linear decision boundary cannot correctly classify XOR.
4. **Robustness and convergence:** study separability, margin, noise, feature scales, and class imbalance.
5. **Multiclass extension (advanced):** investigate a three-class problem.
6. **Reproducibility comparison (advanced):** compare controlled experiments and explain framework-specific differences.

Tasks 1–4 are the core investigations. Tasks 5–6 are advanced extensions, subject to instructor directions and available time.

## Important implementation note

The TensorFlow/Keras and PyTorch implementations must use a **custom training loop implementing the classical Perceptron update rule**. Do not substitute sigmoid, binary cross-entropy, and Adam and describe that as the classical Perceptron.

Use consistent data, train/test splits, preprocessing, label conventions, and metrics wherever possible. Document differences in initialisation, sample order, update order, and stopping conditions. Exact learned weights need not match across frameworks.

## Submission workflow

Use the **Fork-and-Pull-Request** workflow:

1. Open the instructor repository: https://github.com/mailanbazhagan/26CS738_DL_Week3
2. Fork it into your GitHub account.
3. Clone your fork.
4. Create a folder under `submissions/` using your university roll number.
5. Add `Lab_03.ipynb` and a student-level `README.md` inside that folder.
6. Commit and push your changes to your fork.
7. Create a pull request to the instructor's original repository.
8. Complete the pull request template and respond to review comments.
9. Your submission is complete only after the pull request is reviewed and accepted.

Pull request title: `ROLL_NUMBER – Lab 03 – Beyond the Perceptron`

## Notebook requirements

Include clearly labelled sections for the three framework implementations, decision-boundary visualisations, XOR experiment, robustness/convergence experiments, and comparative analysis. Execute all relevant cells and include plots, metrics, observations, and explanations.

## Responsible use of AI coding assistants

AI assistants may be used for implementation support, debugging, and experimentation. You are responsible for understanding and validating all submitted code. Verify that the required implementations follow the classical Perceptron update rule. Disclose significant AI assistance in your student README and pull request description. Be prepared to explain your mathematical reasoning, implementation choices, and findings.

## Important rules

- Do not commit directly to the instructor's original repository.
- Do not modify or delete another student's files.
- Submit only through a pull request from your personal fork.
- Ensure that the pull request contains only your own submission files.
- Do not upload passwords, access tokens, credentials, or restricted datasets.
- Retain your fork and local work until your submission is reviewed and accepted.

## Pre-submission checklist

- [ ] Correct Week 3 repository forked.
- [ ] Files are under `submissions/<YOUR_ROLL_NUMBER>/`.
- [ ] Notebook is named `Lab_03.ipynb`.
- [ ] All relevant notebook cells have been executed.
- [ ] All three framework implementations are included.
- [ ] Decision boundaries and required plots are included.
- [ ] XOR experiment and interpretation are documented.
- [ ] Robustness/convergence investigations are included.
- [ ] Student-level `README.md` is included.
- [ ] Pull request contains only your own files and uses the prescribed title.

---
**Course:** 26CS738 – Deep Learning  
**Programme:** M.Tech. Computer Science and Engineering  
**Laboratory:** Week 3 – Beyond the Perceptron

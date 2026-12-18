# Lab 03 -- Beyond the Perceptron: Learning, Decision Boundaries and Framework Comparison

**Course:** 26CS738 -- Deep Learning\
**Programme:** M.Tech. Computer Science and Engineering\
**Student Name:** Anand Ganta\
**University Roll Number:** CB.SC.P2CSE26005

## 1. Objective

The objective of this laboratory exercise is to study the classical
Perceptron learning algorithm and understand how a single-layer linear
classifier learns decision boundaries. The experiments compare
implementations across Scikit-learn, TensorFlow/Keras, and PyTorch, and
investigate linear separability, convergence, robustness, and the
limitations of a single-layer Perceptron.

## 2. Implementation

The experiments are implemented in Python using the Jupyter Notebook
`Lab_03.ipynb`.

The following libraries and frameworks are used:

-   **NumPy** -- Numerical computations and dataset preparation.
-   **Pandas** -- Organising experimental results and comparison tables.
-   **Matplotlib** -- Visualising datasets, decision boundaries, and
    experimental results.
-   **Scikit-learn** -- Perceptron implementation, dataset utilities,
    preprocessing, and evaluation metrics.
-   **TensorFlow/Keras** -- Implementing the classical Perceptron update
    rule with a linear layer and custom training loop.
-   **PyTorch** -- Implementing the same classical update rule with
    `torch.nn.Linear` and a custom training loop.

The classical Perceptron update rule is used for the TensorFlow/Keras
and PyTorch implementations. For a misclassified training example
((x,y)), where (y `\in `{=tex}{-1,+1}), the parameters are updated as:

\[ w `\leftarrow `{=tex}w + `\eta `{=tex}yx \]

\[ b `\leftarrow `{=tex}b + `\eta `{=tex}y \]

where (w) is the weight vector, (b) is the bias, and (`\eta`{=tex}) is
the learning rate.

## 3. Tasks Implemented

The notebook follows the task and subtask order in the Week 3 laboratory
instructions.

1.  **Task 1 -- Perceptron Across Three Frameworks**
    -   Generate or select a two-dimensional linearly separable binary
        dataset.
    -   Train a Perceptron using Scikit-learn.
    -   Implement the classical Perceptron update rule using
        TensorFlow/Keras.
    -   Implement the same update rule using PyTorch.
    -   Use consistent data, labels, and evaluation measures.
    -   Compare accuracy, precision, recall, F1-score, learned weights,
        bias, and stopping conditions.
2.  **Task 2 -- Decision-Boundary Investigation**
    -   Plot the dataset and the learned decision boundary for each
        framework.
    -   Investigate the effects of initial weights, learning rates,
        epoch limits, sample order, and feature scaling.
    -   Compare the learned boundaries and evaluation metrics.
    -   Discuss how different parameter values can represent the same
        decision boundary or equivalent classifications.
3.  **Task 3 -- XOR Challenge**
    -   Train the three Perceptron implementations on the XOR dataset.
    -   Analyse predictions, decision boundaries, and training accuracy.
    -   Investigate whether changing the learning rate or increasing the
        number of epochs overcomes the limitation.
    -   Explain why XOR is not linearly separable.
    -   Explore the advanced feature mapping
        (`\phi`{=tex}(x_1,x_2)=\[x_1,x_2,x_1x_2\]\^T).
4.  **Task 4 -- Robustness and Convergence**
    -   Examine clearly linearly separable data.
    -   Examine linearly separable data with a small margin.
    -   Examine noisy or overlapping classes.
    -   Investigate features with substantially different scales.
    -   Study imbalanced class distributions.
    -   Analyse the effects of learning rate, epoch limit,
        standardisation, noise, and class imbalance.
5.  **Task 5 -- Multiclass Perceptron (Advanced)**
    -   Prepare a three-class, two-dimensional dataset.
    -   Apply a One-vs-Rest strategy using Scikit-learn.
    -   Extend the TensorFlow/Keras and PyTorch implementations to
        multiple output units.
    -   Use and document a winner-takes-all prediction rule.
    -   Visualise decision regions and report multiclass evaluation
        metrics.
6.  **Task 6 -- Reproducibility and Framework Comparison (Advanced)**
    -   Document dataset generation, train/test split, preprocessing,
        label convention, initialisation, learning rate, sample order,
        epoch limit, and stopping criterion.
    -   Compare learned parameters, convergence behaviour, predictions,
        and evaluation metrics.
    -   Explain why exact parameter values may differ between
        frameworks.

## 4. Key Concepts and Observations

The experiments are designed to demonstrate the following concepts:

-   A Perceptron classifies an observation using the sign of the linear
    expression (w `\cdot `{=tex}x + b).
-   The decision boundary is defined by (w `\cdot `{=tex}x + b = 0).
-   The weight vector determines the orientation of the decision
    boundary, while the bias affects its position.
-   The classical Perceptron convergence guarantee applies to linearly
    separable training data under the standard update procedure.
-   Different initialisations, sample orders, and learning rates can
    lead to different learned parameter values and training behaviour.
-   A single linear decision boundary cannot correctly classify the XOR
    pattern.
-   Increasing the epoch limit does not make non-linearly separable data
    linearly separable.
-   Feature scaling, noise, class overlap, and class imbalance can
    affect training behaviour and evaluation.
-   Accuracy alone may not adequately describe performance on an
    imbalanced dataset; precision, recall, and F1-score provide
    additional information.
-   Multilayer networks can overcome limitations of a single linear
    decision boundary by learning more complex representations.

The actual numerical results, plots, and framework-specific observations
are presented in the executed notebook outputs.

## 5. Experimental Analysis and Discussion

The notebook addresses the nine questions in the laboratory
instructions:

1.  The condition for a correctly classified observation.
2.  The geometric meaning of the weight vector.
3.  Why different parameter vectors can represent the same decision
    boundary.
4.  Why a single Perceptron fails on XOR.
5.  Whether increasing the number of epochs guarantees convergence on
    non-linearly separable data.
6.  How feature scaling and sample order influence training.
7.  Why accuracy alone is insufficient for imbalanced datasets.
8.  Reasons for differences between framework implementations.
9.  How the XOR limitation motivates multilayer neural networks.

## 6. Reproducibility

A fixed random seed is used where applicable so that dataset generation
and experiments can be reproduced. The notebook documents the relevant
dataset, preprocessing, label convention, model configuration, and
stopping criteria.

To reproduce the experiments:

1.  Open `Lab_03.ipynb` in Jupyter or Visual Studio Code.
2.  Select the Python interpreter from the project's `.venv`
    environment.
3.  Execute the notebook cells in order.
4.  Check that all code cells run successfully and that the generated
    plots, metrics, and tables are visible.

## 7. Use of AI Coding Assistants

AI assistance was used to support the understanding of Perceptron
concepts, structure parts of the notebook, develop and debug code, and
interpret experimental results.

The implementations and explanations must be reviewed and validated by
the student. I am responsible for understanding the classical Perceptron
update rule, the code, the experimental design, and the results included
in this submission.

## 8. Declaration

I confirm that this is my individual laboratory submission. I have
reviewed the implementation and am responsible for the submitted code,
explanations, experimental results, and observations. I can explain the
mathematical concepts, algorithms, framework implementations, and
conclusions presented in the notebook.

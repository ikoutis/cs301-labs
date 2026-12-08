# Unit III · Learning algorithms

| Meeting | HTML Notes | Demos | HTML Slides |
| --- | --- | --- | --- |
| 1. Models, data, and validation | [Notes](https://ikoutis.github.io/cs301-labs/unit-3/notes/meeting-21.html) | [Colab Demo](notebooks/meeting-21-data-validation.ipynb) | [Slides](https://ikoutis.github.io/cs301-labs/unit-3/slides/m21-data-validation.html) |
| 2. Neural machines | [Notes](https://ikoutis.github.io/cs301-labs/unit-3/notes/meeting-22.html) | [Colab Demo](notebooks/meeting-22-neural-machines.ipynb) | [Slides](https://ikoutis.github.io/cs301-labs/unit-3/slides/m22-neural-machines.html) |
| 3. Memory, similarity, and search | [Notes](https://ikoutis.github.io/cs301-labs/unit-3/notes/meeting-23.html) | [Colab Demo](notebooks/meeting-23-memory-and-retrieval.ipynb) · [Word retrieval and random projection (Colab)](notebooks/meeting-23-word-retrieval-and-projection.ipynb) | [Slides](https://ikoutis.github.io/cs301-labs/unit-3/slides/m23-memory-and-retrieval.html) |
| 4. Attention, Fixed and Learned | [Notes](https://ikoutis.github.io/cs301-labs/unit-3/notes/meeting-24.html) | [Colab Demo](notebooks/meeting-24-attention.ipynb) · [One attention temperature in PyTorch (Colab)](notebooks/meeting-24-pytorch-temperature.ipynb) | [Slides](https://ikoutis.github.io/cs301-labs/unit-3/slides/m24-learning-to-use-memory.html) |
| 5. Learning together | [Notes](https://ikoutis.github.io/cs301-labs/unit-3/notes/meeting-25.html) | [Colab Demo](notebooks/meeting-25-learning-together.ipynb) | [Slides](https://ikoutis.github.io/cs301-labs/unit-3/slides/m25-learning-from-others.html) |
| 6. Decision trees and attribute importance | [Notes](https://ikoutis.github.io/cs301-labs/unit-3/notes/meeting-26.html) | [Colab Demo](notebooks/meeting-26-regression-trees.ipynb) · [Regression trees (saved HTML run)](https://ikoutis.github.io/cs301-labs/unit-3/notebooks/meeting-26-regression-trees.html) | [Slides](https://ikoutis.github.io/cs301-labs/unit-3/slides/m26-decision-trees.html) |
| 7. Learning without teachers | [Notes](https://ikoutis.github.io/cs301-labs/unit-3/notes/meeting-27.html) | [Colab Demo](notebooks/meeting-27-learning-without-teachers.ipynb) · [Three-bit autoencoder (Colab)](slides/meeting-27-demo/autoencoder-colab.ipynb) | [Slides](https://ikoutis.github.io/cs301-labs/unit-3/slides/m27-learning-without-teachers.html) |

Open a notebook and select **Open in Colab** to run it. Each review quiz is in its meeting module on Canvas.

## Meeting 1 (course meeting 21) · Models, data, and validation

- [Interactive lecture](slides/m21-data-validation.html)
- [Course notes · November 4, 2026](notes/meeting-21.html) · [PDF](notes/meeting-21.pdf)
- [Optional notebook](notebooks/meeting-21-data-validation.ipynb)
- [Data and attribution](data/SOURCES.md)

Download the lecture to use it offline. The notebook contains its data and runs in Python with NumPy, pandas, matplotlib, and scikit-learn. The notebook is an optional resource for exploring the examples further. The closing classroom activity is a paper review supplied by the instructor.

## Meeting 2 (course meeting 22) · Neural machines

- [Interactive lecture](slides/m22-neural-machines.html) · [Slides PDF](slides/m22-neural-machines.pdf)
- [Instructor talking points](slides/m22-instructor-guide.html) · [PDF](slides/m22-instructor-guide.pdf)
- [Course notes](notes/meeting-22.html) · [PDF](notes/meeting-22.pdf)
- [Open the companion notebook in Colab](https://colab.research.google.com/github/ikoutis/cs301-labs/blob/main/unit-3/notebooks/meeting-22-neural-machines.ipynb)
- [Notebook source and saved outputs](notebooks/meeting-22-neural-machines.ipynb)

The notebook follows the lecture: fit/predict, a tiny forward/backward/update example, downhill search and local minima, batches, sigmoid/ReLU comparisons, random-label memorization, noisy regression and validation checkpoints, and a short PyTorch training/inference loop. All datasets are generated in the notebook. The measured scikit-learn experiments use seed 22; the notebook runs on CPU without external data downloads. The moons test set remains reserved.

## Meeting 3 (course meeting 23) · Memory, similarity, and search

- [Interactive lecture](slides/m23-memory-and-retrieval.html) · [Slide PDF](slides/m23-memory-and-retrieval.pdf)
- [Instructor talking points](slides/m23-instructor-guide.html) · [PDF](slides/m23-instructor-guide.pdf)
- [Course notes](notes/meeting-23.html) · [PDF](notes/meeting-23.pdf)
- [Open the companion notebook in Colab](https://colab.research.google.com/github/ikoutis/cs301-labs/blob/main/unit-3/notebooks/meeting-23-memory-and-retrieval.ipynb)
- [Notebook source and saved outputs](notebooks/meeting-23-memory-and-retrieval.ipynb)

Explore retrieval through audio fingerprints and word embeddings, then use
k-nearest neighbors for classification and regression. Build a kd-tree one
partition at a time, step through exact search and pruning, and compare the
cost of search across dimensions. The notebook includes synthetic audio,
executed experiments, exercises, and an embedded word-vector subset; its main
route runs on CPU without external data downloads.

The lecture also lets you compare construction costs, count search work, explore
when an index repays its build cost, inspect projected word neighbors, and move
a distant neighbor to see how its prediction weight changes.
[Original November 16 lecture](slides/m23-memory-and-retrieval-2026-11-16.html)
remains available for annotations saved on that version.

## Meeting 4 (course meeting 24) · Attention, Fixed and Learned

- [Interactive lecture](slides/m24-learning-to-use-memory.html)
- [Course notes](notes/meeting-24.html) · [PDF](notes/meeting-24.pdf)
- [One attention temperature in PyTorch](notebooks/meeting-24-pytorch-temperature.ipynb) · [Open in Colab](https://colab.research.google.com/github/ikoutis/cs301-labs/blob/main/unit-3/notebooks/meeting-24-pytorch-temperature.ipynb)

The lecture develops attention from queries, keys, and
values, learns a positive temperature by minimizing prediction error, and
combines stored examples with learned feature relevance. Three PyTorch slides
show the scalar parameter, forward calculation, and automatic differentiation.

## Assignment 1 · Train, validate, test

- [Open the assignment in Colab](https://colab.research.google.com/github/ikoutis/cs301-labs/blob/main/unit-3/assignments/train-validate-test.ipynb)
- [Read the assignment](assignments/train-validate-test.html)
- [Download the notebook](assignments/train-validate-test.ipynb)

Choose digits, wine, or breast cancer data; train scikit-learn MLP classifiers;
compare hyperparameters on validation data; repeat the strongest candidates
across initialization seeds; then freeze a choice and evaluate the test set.
See Canvas for the submission deadline and grading instructions.

## Meeting 5 (course meeting 25) · Learning together

- [Interactive lecture](slides/m25-learning-from-others.html)
- [Course notes · November 23, 2026](notes/meeting-25.html) · [PDF](notes/meeting-25.pdf)
- [Instructor guide](slides/m25-instructor-guide.html)
- [Offline lecture and guide](slides/meeting-25-offline.zip)

The 40-slide, 80-minute lecture develops regression ensembles, bootstrap
sampling, classifier disagreement and probability averaging, then distillation
with cross-entropy and KL. A final experiment shows one student replacing a
two-model teacher, with half the parameters and a measured accuracy tradeoff.

## Meeting 6 (course meeting 26) · Decision trees and attribute importance

- [Interactive lecture](slides/m26-decision-trees.html)
- [Course notes · November 30, 2026](notes/meeting-26.html) · [PDF](notes/meeting-26.pdf)
- [Student classroom sheet (PDF)](slides/meeting-26-classwork.pdf)
- [Canvas classwork quiz](https://njit.instructure.com/courses/67357/quizzes/171675)
- [Review Quiz 26](https://njit.instructure.com/courses/67357/quizzes/171663)
- [Scikit-learn demonstration: saved run](notebooks/meeting-26-regression-trees.html)
- [Run the notebook in Colab](https://colab.research.google.com/github/ikoutis/cs301-labs/blob/main/unit-3/notebooks/meeting-26-regression-trees.ipynb)

Build a regression tree, trace its predictions, and combine trees in an
ensemble. Compare attribute-importance scores across trees, check reliance by
shuffling validation inputs, and examine correlated measurements.
The four-page handout follows work groups A–E in class order, including the
two-input attribute choice and prediction trace. Print on two US Letter sheets,
double-sided with long-edge binding.
The Canvas activity preserves the responses from class. Its description marks
the dropped attribute-elimination prompt as omitted; the revised paper follows
the current scope. The activity has no timer or deadline.

The review quiz covers the recorded regression-tree and ensemble discussion,
including error before and after a split, credited reduction, why averaged
normalized importances sum to one, and the interpretation of permutation
scores. It is due December 6, 2026, at 11:59 p.m. Eastern.

## Meeting 7 (course meeting 27) · Learning without teachers

The [k-means notebook](notebooks/meeting-27-learning-without-teachers.ipynb) follows the worked example and compares two initializations. The [three-bit autoencoder](slides/meeting-27-demo/autoencoder-colab.ipynb) trains the encoder and decoder from the second half of the lecture.

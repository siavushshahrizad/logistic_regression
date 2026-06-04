# Introduction
The point of this project was to revisit some fundamentals. I built a vectorised logistic regression from scratch with L1 regularisation. Then, I compared different optimisers - Adam and gradient descent, each with or without early stopping. I used the 1992 [Breast Cancer Wisconsin](https://archive.ics.uci.edu/dataset/15/breast+cancer+wisconsin+original) dataset for binary classification.

# Maths
My mathematical notes are [here](logistic_regression.pdf). I drew on Grosse's lecture [notes](https://www.cs.toronto.edu/~mren/teach/csc411_19s/lec/lec08_notes.pdf), the original [Kingma and Ba (2017)](https://arxiv.org/abs/1412.6980) paper for Adam, and the [Prechelt](https://link.springer.com/chapter/10.1007/978-3-642-35289-8_5) paper for early stopping.

# Findings 
Gradient descent with early stopping takes roughly 15,000 epochs to converge across five seeds. Adam with early stopping converges on average within thirty epochs. 

My best logistic regression models achieves accuracies of roughly 0.98 across seeds. This slightly exceeds published [benchmarks](https://archive.ics.uci.edu/dataset/15/breast+cancer+wisconsin+original), where various models such as logistic regression, random forests, or neural networks achieve accuracies between 0.960 and 0.965 for accuracy.

![accuracy](charts/fig3meanaccuracy.png)



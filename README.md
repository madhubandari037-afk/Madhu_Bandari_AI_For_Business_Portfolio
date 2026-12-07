# Applied AI Solutions for Business and Technology<br>
**Madhu Bandari**<br>
**CIS 5523 | Applied AI for Business Learning Portfolio**<br>

This portfolio brings together seven course projects covering the machine learning lifecycle, classification, support vector machines, decision trees, dimensionality reduction, artificial neural networks, and natural language processing. The work demonstrates how I prepare data, compare models, interpret errors, and connect technical results to business applications.<br>

## Reflection<br>

### What I learned across the modules<br>
The Machine Learning Review introduced the workflow from exploring housing data to comparing regression models and tuning hyperparameters. Classification taught me to look beyond accuracy: a dummy classifier could score about 91% on the digit 5 task without detecting any positive cases. The digit 3 classifier's 95.35% test accuracy and 55.15% recall further showed why a model needs several evaluation measures.<br>

The Wine SVM project showed how preprocessing affects optimization and predictions. Standardizing the features improved LinearSVC's average cross-validation accuracy from about 91% to 97.75%. Tuning the kernelized SVM produced about 99.26% average cross-validation accuracy and 97.78% accuracy on the separate test set. The decision tree project extended this learning through model complexity controls and an ensemble of trees trained on small subsets.<br>

Dimensionality reduction taught me to measure tradeoffs. PCA compressed MNIST from 784 features to 154 components while retaining about 95% of the variance. It improved SGDClassifier's training time and test accuracy, but increased Random Forest training time and reduced accuracy. The ANN project introduced neural network training, learning curves, checkpoints, TensorBoard, and hyperparameter search. Its saved baseline checkpoint achieved 97.61% test accuracy; the tuned model achieved 97.11%, showing that tuning does not guarantee improvement. The NLP project brought preprocessing, numerical text representation, neural networks, and error analysis together in an SMS classifier.<br>

### Skills I developed<br>
I developed practical skills in Python, NumPy, pandas, Matplotlib, Scikit-Learn, TensorFlow, Keras, and NLTK. My work includes feature scaling in pipelines, train/test splitting, cross-validation, grid and randomized search, PCA, t-SNE visualization, model comparison, and confusion matrix analysis. I also practiced tokenization, stopword removal, stemming, Bag-of-Words, and a separate TF-IDF representation demonstration. Explaining results in notebook text and charts helped me communicate what each model achieved and where it still made mistakes.<br>

### Preparation for real world machine learning<br>
These projects prepare me to approach applications such as support ticket routing, message filtering, and structured-data classification. I would begin by defining the target and the consequences of different errors, establish a baseline, learn preprocessing transformations from training data, compare validation results, and reserve a separate test set for final evaluation. The portfolio contains educational experiments; deployment would require further checks using representative data, operational requirements, and monitoring.<br>

### Strongest projects<br>
**Project 3** demonstrates a complete comparison of unscaled, scaled, and tuned SVM models with a separate test evaluation. **Project 5** demonstrates evidence-based model selection by measuring accuracy and training time before and after PCA. **Project 7** demonstrates an end-to-end text classification workflow, including preprocessing, a neural network, a confusion matrix, and an interactive SMS classification interface.<br>

## AI Statement<br>
I used generative AI for explanations and debugging throughout my coursework. The disclosures in my submitted notebooks document Gemini assistance with classification concepts, SVM feature scaling, code errors, dimensionality reduction results, and Keras callback and TensorBoard issues. My classification and NLP submissions also disclose assistance with code generation and organizing explanations. I reviewed suggestions and checked notebook outputs as part of the learning process.

## Projects completed in this course<br>

### Project 1 Chapter 1 Machine Learning Review<br>
**Focus:** Housing data exploration, regression model comparison, cross-validation RMSE, and hyperparameter search. The submission documents scatterplots, cluster centers, Linear Regression, Decision Tree and Random Forest evaluation, and GridSearchCV and RandomizedSearchCV results.<br>
[View Project 1 Word document](https://docs.google.com/document/d/19rez4ZDZMNVVa0KcooF9pP7vgGdM1Tt2/edit) | [View Project 1 PDF](https://drive.google.com/file/d/1b3J4D28bpYsRUqdKtD4JJJAXOItxYgrt/view)<br>

### Project 2 Chapter 3 Classification<br>
**Focus:** MNIST binary classification using SGDClassifier and Random Forest, baseline comparison, cross-validation, precision and recall, F1, decision thresholds, and ROC-AUC.<br>
**Saved result:** The digit 3 test classifier achieved 95.35% accuracy, 97.89% precision, 55.15% recall, F1 of 0.7055, and ROC-AUC of 0.9679. The low recall illustrates why accuracy alone is insufficient.<br>
[View Project 2 notebook](https://colab.research.google.com/drive/1B-YH7fQTUJwHIyEplR0awvKditJcqf2E)<br>

### Project 3 Chapter 5 Support Vector Machines<br>
**Focus:** Wine cultivar classification, feature scaling, LinearSVC and RBF SVC comparison, RandomizedSearchCV over C and gamma, and actual-versus-predicted visualizations.<br>
**Saved result:** The tuned SVM achieved 99.26% average cross-validation accuracy and 97.78% test accuracy, correctly classifying 44 of 45 test samples.<br>
[View Project 3 notebook](https://colab.research.google.com/drive/1D6YEr3W9a_fK8RlLJYSS5MeY4Lrncejl)<br>

### Project 4 Chapter 6 Decision Trees<br>
**Focus:** Classification of noisy two-moons data, GridSearchCV for tree complexity, tree visualization, and a custom majority-vote ensemble of 1,000 trees trained on small subsets.<br>
**Saved result:** The tuned decision tree achieved 85.95% test accuracy; the majority-vote ensemble achieved 87.30%. This ensemble was built manually rather than fitted with RandomForestClassifier.<br>
[View Project 4 notebook](https://colab.research.google.com/drive/1Y1cnwHa8_nLyR5xjl7HvLuUXp4Drd3aA)<br>

### Project 5 Chapter 8 Dimensionality Reduction<br>
**Focus:** PCA on MNIST, classifier timing and accuracy comparisons, and visualization using t-SNE, PCA, LLE, MDS, and LDA.<br>
**Saved result:** PCA retained about 95% variance using 154 components. SGDClassifier fitting decreased from approximately 186 to 47 seconds, with test accuracy increasing from 87.40% to 89.59%. Random Forest accuracy decreased from 97.05% to 94.88%, while fitting time increased from approximately 56 to 183 seconds. These are classifier fitting times; PCA fitting adds preprocessing time.<br>
[View Project 5 notebook](https://colab.research.google.com/drive/1lg1CWYCjl574-oZZLR_hf0w2Dzsagfwf)<br>

### Project 6 Chapter 10 Artificial Neural Networks<br>
**Focus:** MNIST classification using TensorFlow and Keras, multilayer networks, learning-rate experimentation, validation curves, model checkpoints, TensorBoard, and Keras Tuner.<br>
**Saved result:** The baseline checkpoint achieved 97.61% test accuracy and 0.0842 test loss. The tuned model achieved 97.11% test accuracy. Comparing both results supports choosing models from evidence rather than assuming that a search will improve performance.<br>
[View Project 6 notebook file](https://drive.google.com/file/d/1jHQQF5IahWRII5NcJkFnvtmPf0bnOVKW/view)<br>

### Project 7 Chapter 16 Natural Language Processing<br>
**Focus:** SMS ham/spam classification, text cleaning, tokenization, stemming, a 3,000-feature Bag-of-Words representation, a separate TF-IDF demonstration, a Keras neural network with dropout, evaluation, and an interactive classification interface. The neural network uses Bag-of-Words inputs.<br>
**Saved result:** The evaluation output records 98.74% test accuracy on 1,115 messages. It correctly classified 965 ham and 136 spam messages, with 1 false spam alert and 13 missed spam messages. Spam precision was 99.27%, recall was 91.28%, and F1 was 0.9510.<br>
[View Project 7 notebook](https://colab.research.google.com/drive/1hydv8wvVsRBhG25iILsRDbMonqp73-Pu)<br>

## Link to the Project Notebooks<br>
[Link to Project on Google](https://drive.google.com/drive/folders/1tXDR1Cqfu7wOofH8GjXg0zK7JO609GvZ?usp=sharing)<br>

## Viewing and running the projects<br>
The Drive folder contains all seven projects, including both Word and PDF versions of Project 1. Open the linked notebooks in Google Colab to inspect the saved work and run the cells in order. Dataset downloads and package installation cells require internet access. Results above come from saved submission outputs, not a fresh execution during portfolio preparation; training times and neural network results may vary between runs.<br>

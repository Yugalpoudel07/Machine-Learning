# Machine Learning

My machine learning study notes and hands-on notebooks, organized concept by concept, from classic supervised and unsupervised algorithms through deep learning and NLP.

Each folder covers one concept and holds a Jupyter notebook that walks through it step by step, usually with scikit-learn, TensorFlow or LangChain.

## Contents

### 01 · Supervised Learning
| # | Concept | Notebook | What it covers |
|---|---------|----------|----------------|
| 01 | Linear Regression | [linear_regression.ipynb](01-Supervised-Learning/01-Linear-Regression/linear_regression.ipynb) | Predicting salary from years of experience |
| 02 | Multiple Linear Regression | [multiple_linear_regression.ipynb](01-Supervised-Learning/02-Multiple-Linear-Regression/multiple_linear_regression.ipynb) | Full regression workflow on California Housing |
| 03 | Logistic Regression | [logistic_regression_simple.ipynb](01-Supervised-Learning/03-Logistic-Regression/logistic_regression_simple.ipynb) · [logistic_regression_gradient_descent.ipynb](01-Supervised-Learning/03-Logistic-Regression/logistic_regression_gradient_descent.ipynb) | Pass/fail prediction with scikit-learn and with gradient descent from scratch |
| 04 | K-Nearest Neighbors | [knn.ipynb](01-Supervised-Learning/04-KNN/knn.ipynb) | How KNN works, choosing K, distance-based classification |
| 05 | Decision Tree | [decision_tree.ipynb](01-Supervised-Learning/05-Decision-Tree/decision_tree.ipynb) | Decision tree classifier on the Iris dataset |
| 06 | Random Forest | [random_forest.ipynb](01-Supervised-Learning/06-Random-Forest/random_forest.ipynb) | Random forest classification on a heart disease dataset (`dataset.csv` included) |
| 07 | Model Evaluation | [mae_derivative_problem.png](01-Supervised-Learning/07-Model-Evaluation/mae_derivative_problem.png) | Why MAE is not differentiable at zero (subgradients) |

### 02 · Unsupervised Learning
| # | Concept | Notebook | What it covers |
|---|---------|----------|----------------|
| 01 | K-Means Clustering | [kmeans.ipynb](02-Unsupervised-Learning/01-KMeans/kmeans.ipynb) | Customer segmentation with K-Means |
| 02 | Agglomerative Clustering | [agglomerative_clustering.ipynb](02-Unsupervised-Learning/02-Agglomerative-Clustering/agglomerative_clustering.ipynb) | Hierarchical clustering and dendrograms |
| 03 | DBSCAN | [dbscan.ipynb](02-Unsupervised-Learning/03-DBSCAN/dbscan.ipynb) | Density-based clustering on the Old Faithful geyser data |
| 04 | PCA | [pca.ipynb](02-Unsupervised-Learning/04-PCA/pca.ipynb) | Dimensionality reduction on the Wine dataset |
| 05 | Apriori | [apriori.ipynb](02-Unsupervised-Learning/05-Apriori/apriori.ipynb) | Association rule mining on market-basket transactions |

### 03 · Deep Learning
| # | Concept | Notebook | What it covers |
|---|---------|----------|----------------|
| 01 | Convolutional Neural Networks | [brain_tumor_cnn.ipynb](03-Deep-Learning/01-CNN/brain_tumor_cnn.ipynb) | A minimal CNN for brain tumor MRI classification (Kaggle) |

### 04 · Natural Language Processing
| # | Concept | Notebook | What it covers |
|---|---------|----------|----------------|
| 01 | Word2Vec | [word2vec_demo.ipynb](04-NLP/01-Word2Vec/word2vec_demo.ipynb) | Word embeddings with Gensim and pretrained Google News vectors |
| 02 | Retrieval-Augmented Generation | [rag.ipynb](04-NLP/02-RAG/rag.ipynb) | A PDF question-answering pipeline with LangChain and Gemini |

## Getting started

```bash
git clone https://github.com/Yugalpoudel07/Machine-Learning.git
cd Machine-Learning
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Deep learning and NLP notebooks need extra packages (`tensorflow`, `gensim`, `langchain`, …); each notebook installs or imports what it uses at the top. Many notebooks were written in Google Colab or Kaggle, so dataset paths such as `/content/...` may need updating when run locally.

### Datasets
- Iris, Wine and California Housing load directly from scikit-learn.
- `Mall_Customers.csv` (K-Means, agglomerative clustering) and the Old Faithful dataset (DBSCAN) are public datasets available on Kaggle.
- The brain tumor MRI dataset is added as a Kaggle notebook input (see the notebook).

### API keys
The RAG notebook needs a Gemini API key. Set it as an environment variable rather than pasting it into the notebook:

```bash
export GEMINI_API_KEY="your-key"
```

## Roadmap
- [ ] Polynomial regression, bagging & boosting, hyperparameter tuning notebooks
- [ ] Feature engineering
- [ ] Neural network fundamentals, transfer learning
- [ ] Projects: Constitution chatbot, AI doctor, plant disease classification

## License
This project is licensed under the [MIT License](LICENSE).

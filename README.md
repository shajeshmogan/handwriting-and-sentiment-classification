# Handwriting and Sentiment Classification

Two deep learning experiments from my Applied AI & Analytics coursework at Singapore Polytechnic. Built with **Python, TensorFlow/Keras, pandas and scikit-learn**.

> **Read the notebooks:** if GitHub's preview is slow, use the Colab links below instead.

| Notebook | What it covers | Open |
| --- | --- | --- |
| EMNIST letter classification | Baseline CNN vs deeper CNN vs image augmentation | [Open in Colab](https://colab.research.google.com/github/shajeshmogan/handwriting-and-sentiment-classification/blob/main/emnist-cnn.ipynb) · [GitHub](emnist-cnn.ipynb) |
| Pizza review sentiment | SimpleRNN, LSTM and GRU, plus translation and class weighting, on English and Malay reviews | [Open in Colab](https://colab.research.google.com/github/shajeshmogan/handwriting-and-sentiment-classification/blob/main/pizza-review-sentiment.ipynb) · [GitHub](pizza-review-sentiment.ipynb) |

## Key results

| Experiment | Selected model | Test accuracy |
| --- | --- | --- |
| EMNIST letters (26 classes) | Deeper CNN with image augmentation | **93.81%** |
| Pizza review sentiment (3 classes) | Regularised GRU | **83.76%** |

## EMNIST letter classification

I cleaned the data, corrected EMNIST's image orientation, then compared four setups on the validation set. The deeper CNN with augmentation was selected and evaluated once on the test set.

| Model | Best validation accuracy |
| --- | --- |
| Baseline CNN | 92.12% |
| Baseline CNN + augmentation | 87.93% |
| Deeper CNN with regularisation | 93.55% |
| **Deeper CNN + augmentation (selected)** | **94.02%** |

Augmentation hurt the simple baseline but helped the deeper model. Similar letters such as **I/L** and **G/Q** remained the main confusions.

**Corrected samples**

![EMNIST samples after preprocessing](assets/emnist-samples.png)

**Learning curves – selected CNN**

![Training and validation curves of the selected CNN](assets/emnist-learning-curves.png)

**Test confusion matrix – selected CNN**

![Test confusion matrix of the selected CNN](assets/emnist-confusion-matrix.png)

## Pizza review sentiment

I classified English and Malay reviews as negative, neutral or positive. LSTM had the highest validation accuracy (90.60%), but I selected the GRU (89.74%) for its lowest validation loss and simpler structure. Translating Malay reviews to English and weighting the classes did not improve the overall result. The test set is small (117 reviews), and neutral reviews were the hardest to recognise (71% recall).

![Test confusion matrix of the selected GRU](assets/pizza-gru-confusion-matrix.png)

Outputs that print raw review rows are omitted from this notebook.

## Notes

Rerunning the notebooks requires `emnist-letters.csv` and `Pizza reviews.csv`. The datasets and trained weights are omitted. The [presentation draft](presentation-draft.pptx) summarises the same results and includes figure placeholders.

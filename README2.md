# Support Ticket Classification & Prioritization

Future Interns, Machine Learning Task 2 (2026)

## Objective
Automatically sort IT support tickets into categories and assign a priority (High / Medium / Low), so support teams spend less time sorting and more time solving.

## Dataset
IT Service Ticket Classification Dataset (Kaggle):
https://www.kaggle.com/datasets/adisongoh/it-service-ticket-classification-dataset

## How tickets are categorized
1. Text is lowercased; punctuation, numbers and stopwords are removed ("not", "no" and "cannot" are kept).
2. Text is converted to numbers with TF-IDF (single words and word pairs, up to 20,000 features).
3. A Logistic Regression model predicts one of 8 categories.
4. The data is split 80% for training and 20% for testing.

## How priority is decided
The dataset has no priority labels, so priority comes from keyword rules:
- **High:** words such as urgent, crashed, locked, cannot, outage, security
- **Medium:** words such as error, issue, failed, slow, access, password
- **Low:** everything else

## Results
Tested on 9,568 tickets. Accuracy: **86%**, macro F1: **0.85**

| Category | Precision | Recall | F1 |
|---|---|---|---|
| Access | 0.92 | 0.88 | 0.90 |
| Administrative rights | 0.90 | 0.63 | 0.74 |
| HR Support | 0.87 | 0.87 | 0.87 |
| Hardware | 0.79 | 0.90 | 0.84 |
| Internal Project | 0.92 | 0.79 | 0.85 |
| Miscellaneous | 0.84 | 0.83 | 0.83 |
| Purchase | 0.98 | 0.87 | 0.92 |
| Storage | 0.95 | 0.83 | 0.88 |

![Confusion matrix](confusion_matrix.png)

## Insights
- Purchase (F1 0.92) and Access (F1 0.90) are classified best.
- Administrative rights is the weakest: 102 of its 352 test tickets were predicted as Hardware.
- Hardware is the largest category and attracts many wrong predictions from other categories.

## Business value
- Tickets can reach the right team without manual sorting.
- Urgent tickets can be handled first.
- Less backlog and faster response times.

## Limitations and future work
- Keyword priority cannot understand context; real priority labels would allow a trained model.
- Short tickets can be misclassified.
- Class weighting could improve the smaller categories.

## How to run
Open `Ticket_Classification.ipynb` in Google Colab, upload the dataset CSV and run all cells.

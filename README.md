# Credit Card Fraud Detection Project

## Project Goals

- **Exploratory Data Analysis (EDA):** Understand the distribution and relationships within the transactional data.
- **Data Preprocessing:** Clean and engineer new features to improve model performance.
- **Anomaly Detection:** Apply three different unsupervised learning models—Isolation Forest, One-Class SVM, and an Autoencoder—to identify fraudulent transactions.
- **Model Evaluation:** Compare the performance of the three models to determine the most effective approach.
- **Conclusion:** Provide key insights and a final recommendation based on the evaluation.

## Key Findings from EDA

- **Transaction Amount Distribution:** The majority of transactions are small, but there is a long tail of rare, high-value transactions. This suggests that monitoring high-value outliers could be an effective strategy for fraud detection.
- **Transaction Type Distribution:** The dataset shows a nearly equal distribution across six transaction types (`Buy Airtime`, `Deposit Cash`, `Send Money`, `Lipa na M-Pesa`, `Withdraw Cash`, and `Pay Bill`), with no single type dominating.
- **Time of Day:** A clear pattern shows peak transaction activity during the night, with a gradual decline from morning to evening. This suggests that users prefer to conduct mobile money transactions during off-peak hours or early mornings.
- **Feature Correlation:** A heatmap of the numerical features (`amount`, `is_foreign_number`, `is_sim_recently_swapped`, and `has_multiple_accounts`) revealed very weak correlations. This indicates that the features are relatively independent of each other.

## Anomaly Detection Models

Since the dataset is unlabeled (i.e., it doesn't have a `fraud` column), three unsupervised anomaly detection algorithms were used:

1.  **Isolation Forest:** This model isolates anomalies by randomly selecting a feature and a split value between the maximum and minimum values of the selected feature.
2.  **One-Class SVM:** A support vector machine that learns a decision boundary to separate the normal data points from the outliers.
3.  **Autoencoder (ANN with Keras Tuner):** A neural network that learns to compress and reconstruct normal transaction data. Anomalies are detected by their high reconstruction error.

## Results and Conclusion

All three models consistently flagged approximately 1% of the transactions as anomalous.

- **Isolation Forest and One-Class SVM Overlap:** 51 transactions were flagged by both models.
- **Isolation Forest and Autoencoder Overlap:** 66 transactions were flagged by both models.
- **One-Class SVM and Autoencoder Overlap:** 57 transactions were flagged by both models.
- **Full Overlap:** 42 transactions were flagged by all three models.

The **Isolation Forest model** was identified as the best-performing model due to its ability to accurately detect a balanced number of anomalies and its efficiency for large datasets. Its performance was confirmed by the fact that it consistently identified a similar proportion of suspicious transactions as the other, more complex models.

---

Feel free to explore the Jupyter notebook `Oni_Samuel_fraud_detection.ipynb` for the full code, including data preprocessing, model training, and visualization of results.
# 📘 RNN-Based Text Classification Assignment — AG News Dataset

## Task 1: Problem Statement & Data Description
- **Problem:** Classify AG News articles into 4 categories (World, Sports, Business, Sci/Tech).
- **Dataset:** AG News corpus, preprocessed with tokenization, padding, vocab size = 20,000, max length = 150.

---

## Task 2: Data Preprocessing
- Tokenization
- Padding sequences
- Train/validation/test split

---

## Task 3: Model Building
Implemented:
- Simple RNN
- LSTM
- GRU
- Bidirectional LSTM

---

## Task 4: Training Without Gradient Clipping
- Trained baseline RNN model
- Observed unstable loss curve (exploding gradients)

---

## Task 5: Training With Gradient Clipping
- Applied `clipnorm=1.0` in Adam optimizer
- Training stabilized, smoother convergence

---

## Task 6: Confusion Matrices & Classification Reports
- Generated confusion matrices for each model
- Converted classification reports into Markdown tables for readability

---

## Task 7: Gradient Clipping Comparison
- **Without Clipping:** Loss fluctuated, unstable training
- **With Clipping:** Stable training, smoother curves

---

## Task 8: Model Comparison
See `RESULTS.md` for detailed table.

---

## Final Conclusion
- **Best Model:** Bi-LSTM (highest accuracy, 88%)
- **Efficiency:** GRU offers balance between speed and accuracy
- **Recommendation:** Bi-LSTM for accuracy, GRU for efficiency

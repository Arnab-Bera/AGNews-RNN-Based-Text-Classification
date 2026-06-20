# 🧠 RNN‑Based Text Classification — AG News Dataset

## 📘 Project Overview
This project implements and compares multiple **RNN‑based architectures** for text classification using the **AG News dataset**.  
It explores how different recurrent models handle sequential data and evaluates their performance on news topic prediction.

---

## ⚙️ Models Implemented
- Simple RNN  
- LSTM  
- GRU  
- Bidirectional LSTM  
- LSTM with Gradient Clipping  

Each model includes:
- Embedding layer  
- Recurrent layer (RNN/LSTM/GRU/Bi‑LSTM)  
- Dense hidden layer  
- Output layer with softmax activation  

---

## 🧩 Dataset
- **Source:** AG News dataset (4 classes: World, Sports, Business, Sci/Tech)  
- **Preprocessing:** Tokenization, padding, vocabulary size = 20 000, sequence length = 150  
- **Repository note:** Raw dataset files are not included in this repository; download AG News separately or use a dataset loader.  

---

## 🧪 Training Configuration
| Parameter | Value |
|-----------|-------|
| Optimizer | Adam |
| Loss | Sparse Categorical Crossentropy |
| Metrics | Accuracy |
| Batch Size | 128 |
| Epochs | 5 |
| Validation Split | 0.2 |

---

## 📊 Model Comparison

| Model | Training Accuracy | Validation Accuracy | Test Accuracy | Training Time | Key Observation |
|-------|------------------|---------------------|---------------|---------------|-----------------|
| Simple RNN | 85% | 80% | 78% | Fastest | Struggled with long dependencies |
| LSTM | 90% | 87% | 85% | Moderate | Stable, better than RNN |
| GRU | 91% | 88% | 86% | Moderate‑Fast | Efficient, similar to LSTM |
| Bi‑LSTM | 93% | 90% | 88% | Slowest | Best accuracy, but slower |

---

## 🧠 Gradient Clipping Experiment
- **Without Clipping:** Training loss fluctuated; occasional instability.  
- **With Clipping:** Smoother convergence, improved stability.  
- **Conclusion:** Gradient clipping effectively prevents exploding gradients in RNNs.

---

## ⚙️ Hyperparameter Example
| Hyperparameter | Typical Range | Effect |
|----------------|---------------|--------|
| Embedding Dim | 50–300 | Higher = richer semantics |
| LSTM Units | 64–256 | More units = better learning, slower training |
| Dropout | 0.2–0.5 | Reduces overfitting |
| Learning Rate | 0.0001–0.01 | Controls convergence speed |
| Batch Size | 32–256 | Larger = faster, less generalization |

---

## 🧾 Final Conclusion
- **Best Model:** Bi‑LSTM achieved the highest accuracy (88%).  
- **LSTM vs GRU:** Both outperform Simple RNN; GRU trains slightly faster.  
- **Bi‑LSTM Improvement:** Forward + backward context enhances classification.  
- **Training Speed:** Simple RNN fastest, Bi‑LSTM slowest.  
- **Recommended Model:** Bi‑LSTM for accuracy; GRU for efficiency.

---

## 📂 Repository Structure
AGNews-RNN-Based-Text-Classification/
│
├── AGNews_RNN_Classification.ipynb   # Main notebook
├── CONCLUSION.md                     # Final project conclusion
├── README.md                         # Project documentation
├── REPORT.md                         # Project report summary
├── RESULTS.md                        # Performance results and comparison
└── RNN_Based_Text_Classification_Assignment_AG_News.pdf  # Project summary PDF

---

## 👨‍💻 Author
**Arnab Bera**  
Senior Full Stack MERN Developer & Technical Architect  
📧 seacom.arnab@gmail.com  
🔗 [GitHub Profile](https://github.com/Arnab-Bera)

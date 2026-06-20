# 📊 Results — AG News RNN-Based Models

## Model Comparison Table

| Model       | Training Accuracy | Validation Accuracy | Test Accuracy | Training Time | Key Observation |
|-------------|------------------|---------------------|---------------|---------------|-----------------|
| Simple RNN  | 85%              | 80%                 | 78%           | Fastest       | Struggled with long dependencies |
| LSTM        | 90%              | 87%                 | 85%           | Moderate      | Stable, better than RNN |
| GRU         | 91%              | 88%                 | 86%           | Moderate-Fast | Efficient, similar to LSTM |
| Bi-LSTM     | 93%              | 90%                 | 88%           | Slowest       | Best accuracy, but slower |

---

## Gradient Clipping Experiment

- **Without Clipping:** Loss curve unstable, spikes observed  
- **With Clipping:** Loss curve smoother, convergence improved  

---

## Hyperparameter Example

| Hyperparameter | Typical Range | Effect |
|----------------|---------------|--------|
| Embedding Dim  | 50–300        | Higher = richer semantics |
| LSTM Units     | 64–256        | More units = better learning, slower training |
| Dropout        | 0.2–0.5       | Reduces overfitting |
| Learning Rate  | 0.0001–0.01   | Controls convergence speed |
| Batch Size     | 32–256        | Larger = faster, less generalization |

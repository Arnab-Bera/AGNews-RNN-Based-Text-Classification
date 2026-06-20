# 🧾 Final Conclusion — AG News RNN-Based Text Classification

## Summary
This project compared multiple RNN-based architectures (Simple RNN, LSTM, GRU, Bi-LSTM) on the AG News dataset to evaluate their performance in text classification.

---

## Key Findings
1. **Best Model:**  
   - Bi-LSTM achieved the highest test accuracy (88%), leveraging both forward and backward context.

2. **LSTM vs GRU vs Simple RNN:**  
   - Both LSTM and GRU significantly outperformed Simple RNN.  
   - GRU was slightly faster than LSTM while maintaining similar accuracy.

3. **Bi-LSTM Improvement:**  
   - Bi-LSTM improved classification performance by ~2–3% compared to LSTM/GRU.  
   - The trade-off was longer training time.

4. **Training Speed:**  
   - Simple RNN trained fastest but struggled with long-range dependencies.  
   - GRU offered a strong balance between speed and accuracy.

---

## Recommendation
- **Bi-LSTM** is recommended when accuracy is the top priority.  
- **GRU** is recommended when efficiency and faster training are important.  
- **Simple RNN** is not suitable for complex text classification tasks due to poor handling of long dependencies.

---

## Closing Note
This comparative study highlights the importance of choosing the right recurrent architecture.  
- **Bi-LSTM** excels in accuracy.  
- **GRU** balances speed and performance.  
- **Gradient clipping** further stabilizes training across all models.

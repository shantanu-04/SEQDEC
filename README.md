# 8-PSK Sequence Detection with Deep Learning

This project demonstrates how **deep learning** can be applied to **wireless communication systems**, specifically for detecting sequences transmitted with **8-PSK modulation**.  
Instead of relying only on traditional signal processing methods, we use **neural networks** to learn how to clean noisy signals and correctly detect the transmitted symbols and bits.  

---

## Application in Wireless Communications  

In real-world wireless systems, signals often face problems like:  
- **Noise** (e.g., AWGN – Additive White Gaussian Noise)  
- **Phase noise** (instability in oscillators)  
- **Carrier frequency offset (CFO)** (mismatch between transmitter and receiver frequencies)  

Traditional receivers handle these distortions with carefully engineered algorithms.  
Here, we explore how **deep learning can automatically learn** to:  
1. **Denoise signals** using an Autoencoder.  
2. **Detect transmitted symbols** using a sequence model (SBRNN).  

This approach shows how machine learning can make wireless systems more **robust**, **adaptive**, and potentially simpler to design.  

---

## Overall Architecture  

The pipeline consists of two main parts:  

1. **Denoising Autoencoder (AE)**  
   - Learns to remove noise and distortions from received 8-PSK sequences.  
   - Input: noisy sequence (I/Q samples).  
   - Output: cleaned sequence close to the original transmitted symbols.  
   - Special loss functions ensure both **signal shape** and **phase angle** are reconstructed accurately.  

2. **Sliding Bidirectional RNN (SBRNN)**  
   - Learns to classify each denoised symbol into one of the 8 possible 8-PSK classes.  
   - Uses a sliding window so each symbol prediction benefits from **context** (past and future symbols).  
   - Bidirectional LSTMs capture dependencies in both directions.  
   - Outputs symbol probabilities, which are averaged across windows for stable final predictions.  

---

## 🔍 Why These Components?  

- **Autoencoder**  
  - Wireless channels distort signals in complex ways.  
  - An autoencoder acts as a **learned filter**, automatically denoising and correcting distortions.  
  - The **angular loss** ensures the model respects the circular nature of PSK modulation.  

- **Convolution layers in AE**  
  - Extract local signal patterns and compress them efficiently.  

- **Bidirectional LSTMs in SBRNN**  
  - Communication signals are sequential by nature.  
  - LSTMs handle temporal dependencies, and bidirectionality allows looking at both **previous** and **future** context.  

- **Sliding-window inference**  
  - Ensures every symbol benefits from context, while keeping the model lightweight.  
  - Averaging predictions across windows reduces random misclassifications.  

- **Curriculum training**  
  - Start with easy (clean) signals, then gradually increase difficulty (noisier signals with larger offsets).  
  - Helps models learn more stably, just like human learning.  

---

## Evaluation  

The final system is tested on **challenging signals** (low SNR, significant CFO).  
Performance is measured by:  
- **SER (Symbol Error Rate Accuracy)** → How many symbols are detected correctly.  
- **BER (Bit Error Rate Accuracy)** → How many bits are detected correctly.  

The trained models are saved for reuse:  
- `ae_curriculum_final.keras
` (Autoencoder)  
- `sbrnn_curriculum_final.keras` (SBRNN)  

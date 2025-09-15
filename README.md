# Speech-Emotion-Recognition
Deep Learning-based Speech Emotion Recognition using the TESS dataset. Extracted MFCC features and trained an LSTM model achieving ~98.7% accuracy across 7 emotions.
# 🎙️ Speech Emotion Recognition using LSTM

## 📌 Project Overview
This project focuses on **Speech Emotion Recognition (SER)** using the **Toronto Emotional Speech Set (TESS)** dataset.  
It classifies audio files into **7 emotions** using **MFCC feature extraction** and a **Deep Learning LSTM model**.  

Emotions classified:
- Angry  
- Disgust  
- Fear  
- Happy  
- Neutral  
- Pleasant Surprise (ps)  
- Sad  

---

## 📂 Dataset
- Dataset: **TESS Toronto Emotional Speech Set**  
- Total Samples: **2800 audio files**  
- Each emotion has **400 samples**  

---

## ⚙️ Workflow
1. **Load Dataset & Preprocess**  
   - Extract audio file paths & labels  
   - Store in a DataFrame  

   ![Dataset Distribution](images/dataset_distribution.png)

2. **Visualize Audio Signals**  
   - Waveform plots & Spectrograms  

   Example:  
   ![Waveform - Fear](images/waveplot_fear.png)  
   ![Spectrogram - Fear](images/spectrogram_fear.png)

3. **Feature Extraction (MFCC)**  
   - Extract 40 MFCC features per audio file  
   - Convert into numpy arrays for model training  

4. **Model Building (LSTM)**  
   - LSTM layer with 256 units  
   - Dense layers with ReLU activations  
   - Dropout layers for regularization  
   - Output: Softmax (7 classes)  

   ![Model Summary](images/model_summary.png)

5. **Training**  
   - Train for 30 epochs  
   - Achieved **~98.7% validation accuracy**  

   ![Accuracy Plot](images/accuracy_plot.png)  
   ![Loss Plot](images/loss_plot.png)

6. **Evaluation**  
   - Confusion Matrix & Classification Report  

   ![Confusion Matrix](images/confusion_matrix.png)

---

## 🛠️ Technologies Used
- Python  
- Pandas, NumPy  
- Librosa  
- Matplotlib, Seaborn  
- Keras / TensorFlow  
- Scikit-learn  

---

## 📊 Results
- **Validation Accuracy**: ~98.7%  
- **Best performing classes**: Fear, Neutral, Sad (100% precision & recall)  
- **Challenges**: Slight confusion between "Disgust" and "Angry".  

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/ayushtiwari/speech-emotion-recognition.git
   cd speech-emotion-recognition

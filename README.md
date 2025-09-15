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

2. **Visualize Audio Signals**  
   - Waveform plots & Spectrograms  

3. **Feature Extraction (MFCC)**  
   - Extract 40 MFCC features per audio file  
   - Convert into numpy arrays for model training  

4. **Model Building (LSTM)**  
   - LSTM layer with 256 units  
   - Dense layers with ReLU activations  
   - Dropout layers for regularization  
   - Output: Softmax (7 classes)  


5. **Training**  
   - Train for 30 epochs  
   - Achieved **~98.7% validation accuracy**  


6. **Evaluation**  
   - Confusion Matrix & Classification Report  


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

2. Install dependencies:
   ```bash
   pip install -r requirements.txt

3. Run Jupyter Notebook:
   ```bash
   jupyter notebook

4. Or train model directly:
   ```bash
   python train.py

## 🔮 Future Work:

    Test on real-world noisy datasets

    Deploy as a web application with Flask/Streamlit

    Try advanced architectures (CNN-LSTM, Transformers)


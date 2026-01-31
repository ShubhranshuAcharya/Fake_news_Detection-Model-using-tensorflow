# Fake_news_Detection-Model-using-tensorflow
Fake news is a type of misinformation that can mislead readers, influence public opinion, and even damage reputations. Detecting fake news prevents its spread and protects individuals and organizations. Media outlets often use these models to help filter and verify content, ensuring that the news shared with the public is accurate. 

🚀 Features

Text preprocessing & tokenization

Pretrained GloVe embeddings for semantic understanding

Hybrid CNN + LSTM architecture for feature extraction and sequence learning

Binary classification (Fake vs Real)

Performance evaluation using accuracy, precision, recall, and F1-score

🧠 Model Architecture
Input Text
   ↓
Embedding Layer (GloVe – pretrained, frozen)
   ↓
Dropout
   ↓
Conv1D (Feature extraction)
   ↓
MaxPooling
   ↓
LSTM (Sequence learning)
   ↓
Dense (Sigmoid output)

📂 Project Structure
├── Fake_news_detection.ipynb
├── news.csv
├── glove/                  # downloaded automatically
│   ├── glove.6B.50d.txt
│   ├── glove.6B.100d.txt
│   └── ...
├── README.md

📊 Dataset

The dataset contains news text with corresponding labels

Labels:

1 → Fake News

0 → Real News

⚙️ Installation
pip install numpy pandas scikit-learn tensorflow requests

▶️ How to Run

Open Jupyter Notebook:

jupyter notebook


Run:

Fake_news_detection.ipynb


The notebook automatically:

✅ Downloads GloVe embeddings
✅ Preprocesses text
✅ Trains deep learning model
✅ Evaluates performance

📈 Evaluation Metrics

The model reports:

Accuracy

Precision

Recall

F1 Score

Using sklearn.metrics.classification_report.

🔥 Why This Approach?
Method	Benefit
GloVe	Captures word meaning & relationships
CNN	Extracts important text patterns
LSTM	Understands long-term dependencies
Hybrid	Higher accuracy than traditional ML
🛠 Technologies Used

Python

TensorFlow / Keras

NumPy & Pandas

Scikit-learn

GloVe Word Embeddings

📌 Future Improvements

Use BERT or Transformer models

Hyperparameter tuning

Multi-class fake news detection

Real-time web app deployment

👨‍💻 Author

Shubhranshu Acharya
B.Tech CSE | Full Stack Developer | Machine Learning Enthusiast

⭐ If you like this project

Give it a ⭐ on GitHub — it helps a lot!

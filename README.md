# Fake_news_Detection-Model-using-tensorflow
Fake news is a type of misinformation that can mislead readers, influence public opinion, and even damage reputations. Detecting fake news prevents its spread and protects individuals and organizations. Media outlets often use these models to help filter and verify content, ensuring that the news shared with the public is accurate. 

🚀 Features :

1. Text preprocessing & tokenization
2. Pretrained GloVe embeddings for semantic understanding
3. Hybrid CNN + LSTM architecture
4. Binary classification (Fake vs Real)
5. Performance evaluation using accuracy, precision, recall, and F1-score

🧠 Model Architecture :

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

📂 Project Structure :

Fake_news_detection-Model-using-tensorflow/
│
├── Fake_news_detection.ipynb
├── news.csv
├── glove/        # downloaded automatically
│   ├── glove.6B.50d.txt
│   ├── glove.6B.100d.txt
│   └── ...
└── README.md

📊 Dataset :

The dataset contains news text with corresponding labels:
| Label | Meaning   |
| ----- | --------- |
| 0     | Real News |
| 1     | Fake News |

⚙️ Installation :

pip install numpy pandas scikit-learn tensorflow requests

▶️ How to Run :

jupyter notebook

Open :

Fake_news_detection.ipynb

The notebook will automatically :

1. Download GloVe embeddings
2. Preprocess text
3. Train the model
4. Evaluate performance

📈 Evaluation Metrics :

1. Accuracy
2. Precision
3. Recall
4. F1 Score
5. Using sklearn.metrics.classification_report.

🛠 Technologies Used :

1. Python
2. TensorFlow / Keras
3. NumPy
4. Pandas
5. Scikit-learn
6. GloVe Embeddings

🔮 Future Improvements :

1. Transformer models (BERT, RoBERTa)
2. Hyperparameter tuning
3. Web application deployment
4. Multi-class classification

👨‍💻 Author :

Shubhranshu Acharya
B.Tech CSE | Full Stack Developer | Machine Learning Enthusiast

⭐ Support :

If you like this project, give it a ⭐ on GitHub!


# 📩 SMS & Email Classifier

A Machine Learning project that classifies incoming SMS or Email messages as **Spam** or **Ham (Not Spam)**.  
This project leverages Natural Language Processing (NLP) techniques and trained models for text classification, deployed with **Streamlit** for an interactive UI.

---

## 🚀 Features
- Classifies SMS/Email messages as **Spam** or **Ham**.
- Interactive **Streamlit web app** for easy usage.
- Uses a **pre-trained ML model** and **vectorizer** stored as `.pkl` files.
- Dataset included for reference (`spam.csv`).

---

## 📂 Project Structure
```

sms-email-classifier/
│-- app.py                # Streamlit app to run the classifier
│-- model.pkl             # Trained ML model
│-- vectorizer.pkl        # Fitted vectorizer for text preprocessing
│-- spam.csv              # Dataset used for training
│-- requirements.txt      # Project dependencies
│-- README.md             # Project documentation

````

---

## 🛠️ Tech Stack
- **Python 3.x**
- **Scikit-learn**
- **Streamlit**
- **Pandas, NumPy**
- **Pickle (for saving model & vectorizer)**

---

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/aryanaman07/SMS-Email-Classifier.git
   cd SMS-Email-Classifier


2. **Create virtual environment (optional but recommended)**

   ```bash
   python -m venv venv
   source venv/bin/activate     # For Linux/Mac
   venv\Scripts\activate        # For Windows
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Streamlit app**

   ```bash
   streamlit run app.py
   ```

5. **Open in browser**
   Navigate to 👉 `http://localhost:8501/`

---

## 📊 Dataset

The project uses the **SMS Spam Collection Dataset** (`spam.csv`) which contains labeled SMS messages as spam or ham.
You can replace it with your own email/SMS dataset for custom training.

---

## 📌 Usage

* Run the Streamlit app.
* Enter an SMS or Email text in the input field.
* The model will classify it as:

  * ✅ **Ham (Not Spam)**
  * 🚫 **Spam**

---

## 🔮 Future Improvements

* Deploy the model on **Streamlit Cloud / Hugging Face Spaces**.
* Add support for multiple languages.
* Improve accuracy with **deep learning models (LSTMs, Transformers)**.
* Extend classification to **phishing emails**.

---

## 🤝 Contributing

Contributions are welcome!
If you'd like to improve this project, feel free to **fork** the repo and submit a **pull request**.

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 🙌 Acknowledgments

* [SMS Spam Collection Dataset - UCI](https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection)
* Inspiration from NLP text classification projects.

---

## 👨‍💻 Author

**Aryan Aman**
B.Tech CSE (Data Science)
📫 [LinkedIn](https://www.linkedin.com/in/aryan-aman-b3334b270/) | 🛠️ [GitHub](https://github.com/aryanaman07) 

---

Made with ❤️ using Python, Streamlit

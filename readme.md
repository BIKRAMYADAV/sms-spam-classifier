A simple Machine Learning project that classifies SMS messages as **Spam** or **Not Spam** using basic ML concepts.  
Built using `Python`, `Pandas`, `NumPy`, `Matplotlib`, and `Scikit-Learn`.

## Features
- Classifies SMS messages into **Spam** or **Ham**
- Uses **TF-IDF Vectorization** for text-to-number conversion
- Trained using **Multinomial Naive Bayes** — fast and efficient
- Visualizes **dataset distribution** and **confusion matrix**
- Accepts **custom SMS input** for real-time prediction
- Saved model and vectorizer for **reuse or deployment**

##How it works
1. Loads and cleans the dataset  
2. Converts text to numerical form using TF-IDF  
3. Trains the Naive Bayes model  
4. Evaluates performance using Accuracy, Precision, Recall, F1-score  
5. Tests custom SMS inputs for live predictions 
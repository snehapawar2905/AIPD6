📌 **Project Title**
**Building and Testing an AI Model – Movie Recommendation System**

## 📖 Project Description

This project implements an AI-based Movie Recommendation System using machine learning techniques. The system suggests movies to users based on their preferences and past ratings.

Recommendation systems are widely used in platforms like Netflix, Amazon, and YouTube to improve user engagement and satisfaction.

The objective of this project is to build, train, and evaluate a recommendation model that predicts user preferences effectively.


## 🎯 Objective

* Develop an AI-based recommendation model
* Train the model on a movie ratings dataset
* Recommend movies to users based on predicted ratings
* Evaluate model performance using classification metrics


## 🧠 Use Case

**Movie Recommendation System**

* **Input:** User ID, Movie ID, Ratings dataset
* **Output:** Predicted rating / Recommended movies

## 🛠️ Tech Stack

**Language:** Python

**Libraries & Frameworks:**

* NumPy
* Pandas
* Scikit-learn
* PyTorch
* Matplotlib

## 📊 Dataset Description

Dataset used: MovieLens Dataset

The dataset contains:

* User ID
* Movie ID
* Movie Title
* Ratings (1–5)
* Timestamp

**Preprocessing Steps:**

* Remove unnecessary columns
* Encode categorical variables
* Normalize ratings
* Split dataset into training and testing sets

## 🧪 Model Architecture

The recommendation system is built using a Neural Network in PyTorch.

### Architecture:

* **Input Layer:** User and Movie embeddings
* **Hidden Layers:** Fully connected layers with ReLU activation
* **Output Layer:** Single neuron (Predicted rating)

**Loss Function:** Mean Squared Error (MSE)
**Optimizer:** Adam


## 🚀 Model Training

* Convert dataset into PyTorch tensors
* Create custom Dataset and DataLoader
* Train model using backpropagation
* Epoch-based training loop
* Minimize loss using Adam optimizer


## 📈 Model Evaluation

The model is evaluated using:

* **Accuracy** (after converting ratings into like/dislike classification)
* **Precision**
* **Recall**
* **F1-Score**

Example Output:

* Accuracy: ~80% – 88%
* Precision: ~82%
* Recall: ~79%
* F1-score: ~80%


## 🔍 Results and Analysis

* The model successfully predicts user preferences
* Provides personalized movie recommendations
* Demonstrates practical application of AI in real-world systems
* Shows how neural networks can improve recommendation accuracy

---

## 🧩 Future Enhancements

* Implement Collaborative Filtering
* Use Deep Learning models like Neural Collaborative Filtering (NCF)
* Deploy using Flask / FastAPI
* Add web interface for real-time recommendations
* Improve performance with hyperparameter tuning

## ▶️ How to Run the Project

### 1️⃣ Install Dependencies

```bash
pip install torch pandas numpy scikit-learn matplotlib
```

### 2️⃣ Download Dataset

Download MovieLens dataset from the official website.

### 3️⃣ Run the Notebook

```bash
jupyter notebook Pawar_Sneha_Prac6.ipynb
```


## 📌 Conclusion

This project demonstrates the successful development and testing of an AI-based Movie Recommendation System. It highlights how AI can enhance user experience by delivering personalized content recommendations.

The implementation showcases model training, evaluation using accuracy, precision, recall, and real-world applicability of AI in recommendation systems.


👩‍💻 **Author**
Pawar Sneha Sachin

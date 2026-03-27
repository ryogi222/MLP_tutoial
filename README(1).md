# MLP Depth Tutorial

## 📌 Project Overview
This project investigates how the depth of a Multilayer Perceptron (MLP) affects its performance in a classification task.

The focus is to understand whether increasing the number of hidden layers improves model accuracy or leads to issues such as overfitting and training complexity.

---

## 👤 Student Information
- Student ID: 22062312

---

## 🎯 Objectives
- Understand the concept of neural network depth
- Compare shallow, medium, and deep MLP models
- Analyse training and testing performance
- Visualise model behaviour using plots

---

## 🧠 Models Compared

| Model Type | Hidden Layers |
|-----------|--------------|
| Shallow   | (5,)         |
| Medium    | (10, 10)     |
| Deep      | (50, 50, 50) |

---

## 📊 Dataset
- make_moons dataset
- Non-linear classification problem
- Two input features (X1, X2)
- Binary output (0 or 1)

---

## 📈 Outputs (Plots)

The project generates the following visualisations:

1. Accuracy vs Depth
2. Decision Boundary
3. Training Loss Curve

All figures include the student ID (22062312) as required.

---

## ⚙️ How to Run the Project

### Step 1: Install dependencies
pip install -r requirements.txt

### Step 2: Run the Python script
python mlp_depth_tutorial.py

OR

### Step 3: Run the Jupyter Notebook
Open notebook.ipynb

---

## 📁 Repository Structure

MLP-Depth-Tutorial/
│
├── notebook.ipynb
├── mlp_depth_tutorial.py
├── MLP_Final_With_ID.docx
├── README.md
├── requirements.txt
└── LICENSE

---

## 📌 Key Findings

- Shallow networks underfit complex data
- Medium-depth networks provide the best balance
- Deep networks achieve high training accuracy but may overfit
- Increasing depth increases model capacity but also complexity

---

## ⚠️ Limitations

- Deep models require more training time
- Risk of overfitting with limited data
- Hyperparameter tuning becomes more difficult

---

## ⚖️ Ethical Considerations

- Neural networks can inherit bias from training data
- Deep models are less interpretable ("black box")
- Care must be taken in real-world applications

---

## 🔗 GitHub Repository Link

(Add your GitHub link here before submission)

---

## 📚 References

- Goodfellow et al. (2016). Deep Learning
- Bishop (2006). Pattern Recognition and Machine Learning
- Scikit-learn Documentation: https://scikit-learn.org

---

## 📜 License

This project is licensed under the MIT License.

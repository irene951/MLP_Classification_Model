**Implementing a Two-Layer MLP Classifier on the Iris Dataset using PyTorch**

---

## 📚 **1. Introduction**

This project implements a **two-layer Multilayer Perceptron (MLP)** to classify the Iris dataset using **PyTorch**.
The tasks include:

* Data preprocessing
* Building a two-layer MLP model
* Training and testing using PyTorch
* Achieving testing accuracy above **90%**

This implementation does **not** use `sklearn.neural_network.MLPClassifier`.
Instead, all neural network and training logic are implemented manually using PyTorch.

---

## 📊 **2. Dataset Description**

The Iris dataset contains **150 flower samples**, each with **4 numerical features**:

1. Sepal Length
2. Sepal Width
3. Petal Length
4. Petal Width

The target labels represent 3 classes:

* Setosa
* Versicolor
* Virginica

---

## ⚙️ **3. Methodology**

### **3.1 Data Preprocessing**

Steps:

1. Load the dataset using `sklearn.datasets.load_iris()`
2. Standardize features using `StandardScaler`
3. Split dataset:

   * 80% training
   * 20% testing
4. Convert numpy arrays into PyTorch tensors
5. Build DataLoader for batch training

---

### **3.2 MLP Model Architecture**

The MLP model contains **two linear layers**:

```
Input Layer (4 features)
↓
Hidden Layer (16 neurons, ReLU activation) (numbers of hidden units can be changed)
↓
Output Layer (3 classes)
```

Implementation:

```python
self.fc1 = nn.Linear(input_size, 16)
self.relu = nn.ReLU()
self.fc2 = nn.Linear(16, num_classes)
```

---

### **3.3 Training Configuration**

| Item          | Setting          |
| ------------- | ---------------- |
| Loss Function | CrossEntropyLoss |
| Optimizer     | Adam             |
| Learning Rate | 0.01             |
| Epochs        | 50 (changable)   |
| Batch Size    | 16 (changable)   |
| Metric        | Accuracy         |

During each epoch:

* Forward pass
* Compute loss
* Backpropagation
* Update weights
* Print loss for monitoring training performance

---

### **3.4 Testing**

During evaluation:

* Disable gradient computation
* Compute predicted class for each sample
* Compare predictions with ground truth
* Calculate accuracy

The final testing accuracy meets the homework requirement (> 0.9).

---

## ▶️ **4. How to Run**

### **Step 1 — Install Dependencies**

```bash
pip install torch scikit-learn
```

### **Step 2 — Run the Training Script**

```bash
python main.py
```

The script will train the model and print:

* Epoch losses
* Final test accuracy

---

## 📈 **5. Results**

| Metric        | Value                                   |
| ------------- | --------------------------------------- |
| Test Accuracy | ~0.93 – 0.98 (depending on random seed) |

The model consistently achieves **over 90% accuracy**, satisfying homework requirements.

---

## 📁 **6. File Structure**

```
HW2/
│── main.py          # Main program with MLP model, training, testing
│── README.md        # This document
│── HW2_report.pdf   # Homework report (if included)
```

---

## 🧠 **7. Key Learning Outcomes**

Through this assignment, we learned:

* How to preprocess data for neural networks
* How to build neural network models in PyTorch
* How to implement a training loop manually
* How to evaluate classification performance
* Importance of normalization and correct tensor data types

---

## 📧 **8. Contact**

If there are any questions regarding this assignment, feel free to contact the course instructor or TA.

---

如果你需要，我也可以：

✅ 幫你把完整程式碼加入 README
✅ 幫你做 Loss vs Epoch 的折線圖
✅ 幫你寫 HW2 報告（PDF 格式）

只要告訴我即可！

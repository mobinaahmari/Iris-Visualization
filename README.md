## 🌸 Iris Data Visualization — Parallel, Heatmap, Chernoff & Stick Figures

### 🧠 Overview

This project visualizes the **Iris dataset** using creative and analytical approaches in Python.
It combines multiple visualization styles — both statistical and artistic — to show relationships among flower features (*sepal length, sepal width, petal length, petal width*) across three species.

Libraries used: **pandas**, **numpy**, and **matplotlib**.

---

### 📊 Visualizations Included

#### 1️⃣ Parallel Coordinates

Displays all four flower features together for visual comparison.
Each colored line represents one flower sample, grouped by species.
Helps identify which features separate the species best.

#### 2️⃣ Heatmap (Correlation Matrix)

Shows correlation between every pair of features.
For example, petal length and petal width have a strong positive correlation, while sepal width is less correlated.

#### 3️⃣ Pixel-Oriented View

Each sample becomes a **row of colored pixels**, where color intensity represents feature values.
This visualization helps spot similarities and differences between species using color density.

#### 4️⃣ Chernoff Faces

Each data sample is turned into a **face** — head size, eyes, nose, and mouth represent numerical values.
It’s a creative way to visualize multivariate data intuitively.

#### 5️⃣ Stick Figures

Each flower sample is drawn as a **stick figure**, where parts of the body (arms, legs, head, torso) correspond to different features.
This helps you “see” data patterns in a human-like form and compare structural shapes between species.

---

### 🗃️ Dataset

Uses the classic `iris.csv` dataset with 150 samples and 5 columns:

| Feature       | Description       |
| ------------- | ----------------- |
| SepalLengthCm | Sepal length (cm) |
| SepalWidthCm  | Sepal width (cm)  |
| PetalLengthCm | Petal length (cm) |
| PetalWidthCm  | Petal width (cm)  |
| Species       | Flower type       |

---

### ⚙️ How to Run

1. Clone or download this repository:

   ```bash
   git clone https://github.com/<your-username>/Iris-Visualization.git
   cd Iris-Visualization
   ```

2. Install requirements:

   ```bash
   pip install pandas numpy matplotlib
   ```

3. Run the notebook:

   ```bash
   jupyter notebook main.ipynb
   ```

4. Execute all cells to view the different visualization types 🎨

---

### 💡 Highlights

* Mix of **analytical** and **artistic** visualizations
* Unique combination of *Chernoff faces* and *Stick figures*
* Fully custom Matplotlib style with Comic Sans typography 😄
* Great example for data visualization learners

---




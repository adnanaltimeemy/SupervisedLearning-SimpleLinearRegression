# Simple Linear Regression: Predicting Salaries Based on Experience

## 📘 Project Overview
This project demonstrates a **Simple Linear Regression** model to predict employee **salary based on years of experience**.  
It is an introductory-level machine learning project that explains how to perform linear regression using Python, visualize results, and interpret model performance.

The Jupyter Notebook `simple_linear_regression.ipynb` walks through every step — from data import and visualization to training and evaluating the model.

---

## 🧩 Dataset Description

The dataset used is **`Salary_Data.csv`**, which contains the following two columns:

| Column Name       | Description                            |
|--------------------|----------------------------------------|
| `YearsExperience`  | Number of years of professional experience |
| `Salary`           | Corresponding annual salary (in USD)      |

This dataset is ideal for exploring how salary tends to increase linearly with experience.

---

## 🧠 Methodology

1. **Data Loading & Exploration**
   - Imported data using `pandas`
   - Inspected summary statistics and plotted the data to identify trends

2. **Data Visualization**
   - Used `matplotlib` and `seaborn` to plot the relationship between `YearsExperience` and `Salary`

3. **Model Building**
   - Used `scikit-learn` to create a **LinearRegression** model
   - Trained the model on the dataset

4. **Model Evaluation**
   - Predicted salaries based on years of experience
   - Compared actual vs predicted values
   - Visualized the best-fit regression line

---

## 📊 Results

Key findings and outputs from the notebook include:

- A strong **positive linear correlation** between years of experience and salary  
- Visualization of the **regression line** fitting the data points  
- Model performance metrics (such as R² score) displayed in the notebook

*(Exact results and plots are available in the notebook output.)*

---

## ⚙️ How to Run

### 1. Clone the repository
```bash
git clone https://github.com/adnanaltimeemy/simple-linear-regression.git
cd simple-linear-regression
```

### 2. Install dependencies
Ensure Python 3.8+ is installed, then run:
```bash
pip install -r requirements.txt
```

### 3. Launch the Jupyter notebook
```bash
jupyter notebook simple_linear_regression.ipynb
```

---

## 🧰 Dependencies

This project requires the following Python libraries:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `jupyter`

---

## 📈 Example Output

Plots generated in the notebook include:

- **Scatter plot** of Years of Experience vs Salary  
- **Regression line** overlay showing the model’s predictions  
- **Comparison graph** between actual and predicted salaries  

---

## 🧑‍💻 Author

**Adnan Altimeemy**  
Data Scientist and Eductor - 
Educational Data Science & Machine Learning Enthusiast

---

## 📄 License

This project is licensed under the **MIT License**.  
You may use, modify, and distribute this work with attribution.


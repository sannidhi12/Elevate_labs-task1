# 🧹 Task 1: Data Cleaning & Preprocessing

## 📌 Objective
Clean and preprocess the Titanic dataset to make it ready for Machine Learning.  

---

## 🛠 Steps Done in Code
1. **Loaded dataset** from Seaborn (`sns.load_dataset("titanic")`).  
2. **Handled missing values**:  
   - `age` → filled with median  
   - `embarked` & `embark_town` → filled with mode  
   - `deck` → missing replaced with `"Unknown"`  
   - Dropped redundant columns (`alive`, `class`)  
3. **Encoded categorical features**:  
   - `sex` → converted to 0/1  
   - Other categorical columns → one-hot encoded  
4. **Standardized numerical features**:  
   - `age`, `fare` standardized using `StandardScaler`  
5. **Outlier handling**:  
   - Visualized with boxplot  
   - Removed using IQR method  

---

## 📊 Results
- **Original shape**: (891, 15)  
- **Final shape after cleaning**: ~820 rows, ~44 columns (varies slightly after outlier removal)  
- **Dataset is now ML-ready**

---

## 📦 Requirements
Install dependencies before running:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn

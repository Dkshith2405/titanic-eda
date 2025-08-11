# Titanic Dataset - Exploratory Data Analysis (EDA)

## Dataset
The dataset contains passenger details from the Titanic disaster.

### Train Dataset Columns
- `PassengerId` — Unique ID for each passenger  
- `Survived` — Survival status (0 = No, 1 = Yes)  
- `Pclass` — Passenger class (1 = 1st, 2 = 2nd, 3 = 3rd)  
- `Name` — Passenger name  
- `Sex` — Gender  
- `Age` — Age in years  
- `SibSp` — Number of siblings/spouses aboard  
- `Parch` — Number of parents/children aboard  
- `Ticket` — Ticket number  
- `Fare` — Passenger fare  
- `Cabin` — Cabin number  
- `Embarked` — Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)  

The **test dataset** contains the same features except `Survived`.

---

## Workflow
The notebook performs:

### 1. **Import Libraries**
- Data Handling: `pandas`, `numpy`
- Visualization: `matplotlib`, `seaborn`

### 2. **Load Datasets**
- Load `train.csv` and `test.csv` from the specified local directory.

### 3. **Initial Exploration**
- `.head()` to preview the first rows
- `.describe()` for summary statistics
- `.info()` for column data types and missing values
- Frequency counts (`value_counts`) for selected categorical columns

### 4. **Visualizations**
The following plots are generated:

1. **Histograms** (with KDE) for numerical columns:
   - Age
   - Fare
   - SibSp
   - Parch

2. **Box Plots**:
   - Age vs Survived
   - Fare vs Pclass
   - Fare vs Survived
   - Age vs Pclass

3. **Scatter Plot**:
   - Age vs Fare

4. **Pair Plot**:
   - Survived, Pclass, Age, Fare (pairwise relationships and distributions)

5. **Correlation Matrix Heatmap**:
   - Correlations between `Age`, `Fare`, `SibSp`, `Parch`, `Survived`, and `Pclass`

---

## Files in This Repository
- `test.csv` – test data
- `train.csv` – train data
- `TASK 5.ipynb` – Code of the work
- `README.md` – Summary of the work
```

## Author
Deekshith Patkar (Data Analyst Intern)

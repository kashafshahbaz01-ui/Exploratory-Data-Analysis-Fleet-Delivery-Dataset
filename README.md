# 🚚 Delivery Intelligence: What Really Drives Delivery Time?

> *Every late delivery has a story. This project reads it from the data.*

An exploratory data analysis (EDA) of **delivery-fleet operations**, built for the *Applied Machine Learning* course (Task 02). Using a dataset of 100 delivery trips, the notebook asks one practical question:

**Which factors (distance, traffic, stops, weather, vehicle, or driver) actually determine how long a delivery takes and how much fuel it burns?**

---

## ✨ Overview

Logistics runs on small margins: a few extra minutes per trip or a little less fuel per mile adds up to serious cost across a fleet. This project profiles each trip across **14 variables** and uses statistical exploration to separate the factors that matter from the ones that only look like they do.

The work covers:

- 📥 **Data loading and inspection**: structure, data types, and missing values
- 📊 **Summary statistics** for every numeric feature
- 🔍 **Pairwise visual exploration** of all numeric features with a seaborn pair plot
- 🔥 **Correlation analysis** with annotated heatmaps to surface relationships

---

## 🗂️ Dataset

`data.csv` contains **100 delivery records** with **14 features**:

| Feature | Type | Description |
|---|---|---|
| `Miles Travelled` | float | Total miles driven on the trip |
| `Number of Deliveries` | float | Deliveries completed on the trip |
| `Petrol Consumed` | float | Fuel used |
| `Traffic Conditions` | float | Traffic intensity score |
| `Number of Stops` | int | Stops made along the route |
| `Weather Condition` | categorical | Clear, Rainy, Snowy, Windy, etc. |
| `Vehicle Age` | float | Age of the vehicle (years) |
| `Driver Experience` | float | Driver's experience (years) |
| `Road Quality` | float | Road quality score |
| `Delivery Distance` | float | Distance of the delivery route |
| `Vehicle Load` | float | Weight carried |
| `Temperature` | float | Ambient temperature |
| `Fuel Efficiency` | float | Fuel efficiency of the trip |
| `Time Taken` | float | Total delivery time (the outcome of interest) |

> ⚠️ The dataset contains a few missing values (roughly 1 to 6 per column), which is worth handling before any modelling.

---

## 🔬 Key Findings

**What drives delivery time (`Time Taken`)?**

| Factor | Correlation with Time Taken |
|---|---|
| 🚦 Traffic Conditions | **+0.63** |
| 🛑 Number of Stops | **+0.62** |
| 📍 Delivery Distance | +0.45 |
| 🛣️ Miles Travelled | +0.44 |
| ⛽ Petrol Consumed | +0.41 |

**Other patterns worth noting:**

- **Traffic and stops matter most.** Congestion and the number of stops are stronger predictors of delivery time than raw distance.
- **Redundant features.** `Miles Travelled` and `Delivery Distance` are almost perfectly correlated (**0.99**), and both track `Petrol Consumed` (about **0.82 to 0.84**). A model likely only needs one of them.
- **Vehicle age and fuel efficiency are tightly linked.** The correlation is about **−1.00**, so older vehicles consistently show lower fuel efficiency.
- **Weak influences.** Temperature, road quality, and driver experience show little linear relationship with delivery time in this sample.

---

## 🛠️ Tech Stack

- **Python 3**
- **pandas**: data wrangling
- **NumPy**: numerical operations
- **Matplotlib**: plotting
- **seaborn**: pair plots and correlation heatmaps
- **Jupyter Notebook**

---

## 🚀 Getting Started

**1. Clone the repository**
```bash
git clone <your-repo-url>
cd <your-repo-name>
```

**2. Install dependencies**
```bash
pip install numpy pandas matplotlib seaborn jupyter
```

**3. Add the dataset**
Place `data.csv` in the project root, next to the notebook.

**4. Launch the notebook**
```bash
jupyter notebook AML_Task02.ipynb
```

---

## 📁 Project Structure

```
├── AML_Task02.ipynb   # Main analysis notebook
├── data.csv           # Delivery dataset (100 records, 14 features)
└── README.md
```

---

## 🔭 Where to Go Next

- 🧹 Impute or drop missing values
- 🏷️ Encode `Weather Condition` and test its effect on delivery time
- 🤖 Build regression models (Linear, Random Forest, Gradient Boosting) to predict `Time Taken`
- ✂️ Remove multicollinear features (e.g. `Miles Travelled` vs `Delivery Distance`) and compare model performance
- 🗺️ Use the predictions for route planning and fuel-cost optimisation

---

## 👤 Author

**Kashaf Shahbaz**
Software Engineer · Lahore, Pakistan

---

## 📄 License

This project is for educational purposes. Feel free to fork, learn from, and build on it.

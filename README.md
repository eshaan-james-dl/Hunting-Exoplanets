# Hunting Exoplanets in Outer Space 🚀✨

This project focuses on detecting **exoplanets** using stellar time-series data collected by **NASA’s Kepler Space Telescope**. By analyzing variations in star brightness (flux) through the **Transit Method**, we can identify periodic dips that indicate the presence of an orbiting planet.

---

## 📖 Introduction
Whenever a planet passes in front of its star (relative to the Kepler telescope), the recorded brightness decreases slightly. When it moves behind the star, brightness increases again.  
This periodic dimming produces a **wave-like light curve**, which can be analyzed to detect planets.  

- **Deeper dips** → Larger planets (e.g., Kepler-6b).  
- **Wider dips** → Longer orbital periods (e.g., Kepler-7b).  

[Learn more about the Transit Method →](https://science.nasa.gov/mission/roman-space-telescope/transit-method/)

---

## 🛠️ Methods
1. **Data Preprocessing**  
   - Loaded Kepler dataset into a Pandas DataFrame.  
   - Handled missing values and cleaned features.  
   - Encoded categorical labels for ML models.  

2. **Feature Engineering & Analysis**  
   - Explored time-series flux variations.  
   - Identified transit-like patterns using statistical methods and visualization.  

3. **Handling Imbalanced Data**  
   - Exoplanet candidates are rare compared to stars.  
   - Applied **SMOTE (Synthetic Minority Oversampling Technique)** to balance classes.  

4. **Machine Learning Models**  
   - Trained classifiers including:  
     - **Random Forest**  
     - **XGBoost**  
   - Evaluated with confusion matrix, classification report, and accuracy metrics.  

---

## 📊 Libraries & Tools
- **Python** (pandas, numpy, matplotlib, seaborn)  
- **scikit-learn** (RandomForest, preprocessing, metrics)  
- **XGBoost**  
- **imbalanced-learn** (SMOTE)  

---

## 🔍 Results
- Successfully identified transit-like patterns in stellar flux data.  
- Balanced dataset improved model robustness and reduced false negatives.  
- Classification models demonstrated reliable performance in distinguishing **exoplanets vs. non-exoplanets**.  

---

## 🚀 Future Work
- Explore deep learning models (e.g., LSTMs for time-series).  
- Apply feature selection to reduce noise.  
- Validate models on TESS (Transiting Exoplanet Survey Satellite) datasets.  

---
## ✨ Author
Developed as part of a research project to explore **machine learning applications in astrophysics**.  
Feel free to fork, contribute, or share ideas! 🌌  

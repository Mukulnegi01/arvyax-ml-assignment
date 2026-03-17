# arvyax-ml-assignment


# 🌿 ArvyaX ML Assignment — Emotional AI System


Data set -
Training Data:  https://docs.google.com/spreadsheets/d/1yLDum7yWr3IH0KivluCBEvqHGlfvFW_S/edit?usp=sharing&ouid=107676686611527271344&rtpof=true&sd=true

Test Data: https://docs.google.com/spreadsheets/d/1lCvTufEhGgtDJp6b9oYyFXpCZqWPirSX/edit?usp=sharing&ouid=107676686611527271344&rtpof=true&sd=true


## 🧠 Overview

This project focuses on building a human-aware AI system that goes beyond traditional prediction. The goal is to understand user emotions from messy, real-world inputs and guide them toward better mental states through meaningful actions.

The system follows a structured pipeline:

**Understand → Decide → Guide**

---

## ⚙️ Problem Statement

Users provide short, noisy reflections along with contextual signals such as sleep, stress, energy, and time of day. These inputs can be vague, incomplete, or contradictory.

The task is to design a system that:

- Predicts emotional state  
- Predicts emotional intensity (1–5)  
- Recommends what action the user should take  
- Decides when the action should be taken  
- Handles uncertainty in predictions  

---

## 🚀 Approach

### 1. Emotional Understanding
- Used TF-IDF for text feature extraction  
- Applied XGBoost classifier for predicting emotional state  
- Modeled intensity as a classification problem (1–5 scale)  

---

### 2. Decision Engine (Core)
A rule-based system that uses:
- predicted emotional state  
- intensity  
- stress level  
- energy level  
- time of day  

To recommend:
- **What to do** (e.g., breathing, journaling, deep work, rest)  
- **When to do it** (e.g., now, within_15_min, later_today, tonight)  

---

### 3. Uncertainty Modeling
- Confidence score derived from model probabilities  
- Uncertain flag triggered when confidence is low  

---

### 4. Feature Engineering
- Text features capture emotional signals  
- Metadata (stress, energy, sleep) provides contextual understanding  

---

## 📊 Key Insights

- Text helps in identifying emotional state  
- Metadata improves decision-making  
- Combining both results in a more robust system  

---

## 🛠️ Tech Stack

- Python  
- Pandas, NumPy  
- Scikit-learn  
- XGBoost  
- SciPy  

---

## 🎯 Output

The system generates:

- predicted_state  
- predicted_intensity  
- confidence  
- uncertain_flag  
- what_to_do  
- when_to_do  

---

## 💡 Key Highlight

This is not just an emotion classification model — it is a decision-making system that reasons under uncertainty and provides actionable guidance.

---

## 📌 Conclusion

This project demonstrates how machine learning can be combined with contextual reasoning to build systems that not only understand human emotions but also guide users toward better mental states.

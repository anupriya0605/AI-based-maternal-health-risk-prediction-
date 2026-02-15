# AI-Based Maternal Health Risk Prediction System  
## Requirements Specification Document

---

## 1. Introduction

This project focuses on developing an AI system to predict maternal health risks during pregnancy using patient medical data. The goal is to assist healthcare professionals in early detection of complications.

The system follows healthcare safety principles promoted by the :contentReference[oaicite:0]{index=0}.

---

## 2. Functional Requirements

### FR1 – Data Input
The system shall accept:
- Age
- Blood pressure
- Blood sugar
- Heart rate
- Hemoglobin level
- Pregnancy history

### FR2 – Data Processing
- Clean missing values
- Normalize numerical data
- Encode categorical values

### FR3 – Risk Prediction
- Predict risk as Low, Medium, or High

### FR4 – Result Display
- Show prediction clearly
- Provide basic medical suggestions

---

## 3. Non-Functional Requirements

### Performance
- Prediction response < 3 seconds
- Accuracy > 85%

### Security
- Encrypted health data
- Secure login system

### Usability
- Simple interface
- Easy data entry

### Reliability
- Continuous system availability
- Error handling

---

## 4. Software Requirements

- Python 3.x  
- Scikit-learn  
- Pandas  
- NumPy  
- Flask/Streamlit (optional frontend)

---

## 5. Hardware Requirements

- 4 GB RAM minimum  
- 8 GB recommended  
- Internet access for updates

---

## 6. Data Requirements

- Medical records (anonymized)
- Public health datasets
- CSV format preferred

---

## 7. Constraints

- Limited dataset availability
- Medical data privacy rules
- Hardware resources

---

## 8. Assumptions

- Users provide correct medical data  
- Model trained on reliable dataset  

---

## 9. Conclusion

The requirements ensure a secure, accurate, and efficient maternal risk prediction system using AI.
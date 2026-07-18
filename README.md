# ingredient-ner-recipe-text

# 🍲 Ingredient Named Entity Recognition from Recipe Text

An NLP-based system to automatically extract ingredient names from unstructured recipe text using Named Entity Recognition (NER) techniques.

## 📌 Overview

This project focuses on identifying and extracting ingredient entities from recipe text — a task useful for applications such as recipe recommendation systems, nutritional analysis, and automated cooking assistants.

## ❓ Problem Statement

Recipe text is unstructured and hard for machines to interpret directly. This project solves that by transforming raw recipe text into structured, machine-readable ingredient data using NLP techniques.

## 🎯 Objectives

- Build an NLP-based system for ingredient named entity recognition
- Implement and compare **CRF**, **BiLSTM-CRF**, and **BERT-based NER** models
- Evaluate model performance using standard entity-level metrics

## 📂 Dataset

- **Source:** Kaggle — Recipe NLG / Recipe Ingredient NER Dataset
- **Content:** Recipe ingredient lists and cooking instructions, with token-level annotated text for ingredient entities
- **Size:** Large-scale dataset containing thousands of recipes

## 🧠 Models Used

| Model | Description |
|---|---|
| **CRF** | Conditional Random Fields — traditional sequence labeling baseline |
| **BiLSTM-CRF** | Deep learning model combining LSTM with CRF layer |
| **BERT-NER** | Transformer-based model using contextual embeddings |

## 🔄 NLP Pipeline

1. Text Input
2. Preprocessing (tokenization, cleaning)
3. Feature Representation (embeddings)
4. Model Processing
5. Ingredient Entity Output

## 🛠️ Tools & Libraries

- Python
- PyTorch
- Hugging Face Transformers
- NLTK / SpaCy
- Scikit-learn
- Kaggle
- Gradio

## 📊 Results & Evaluation

Model performance was evaluated using standard entity-level metrics (Precision, Recall, F1-Score) with a confusion matrix analysis across entity types (NAME, QUANTITY, SIZE, STATE, TEMP, UNIT).

**BERT-based NER outperformed both CRF and BiLSTM-CRF**, showing the importance of contextual embeddings for domain-specific NER tasks.

## 💻 Demo (Sample Output)

**Input:**
> add milk and sugar with 1 litre water

**Extracted Entities:**
> add **milk** and **sugar** with 1 litre **water**

A simple **Gradio** interface was built to demonstrate ingredient extraction interactively.
<img width="1328" height="760" alt="Screenshot 2026-07-17 224025" src="https://github.com/user-attachments/assets/9783737d-9793-4c0c-9840-1412386d4d81" />

## 📊 Project Poster
This poster summarizes the complete workflow of the project — from problem definition to results. It highlights the use of CRF, BiLSTM-CRF, and BERT-based NER models to extract ingredient entities from unstructured recipe text, along with the dataset, NLP pipeline, evaluation metrics, and key conclusions of the study.
<img width="462" height="389" alt="ingredient-ner-recipe" src="https://github.com/user-attachments/assets/8d2b2aa0-e7f1-45a4-a9b5-b257ca6549c6" />




## ✅ Conclusion

This project demonstrates that NLP-based sequence labeling models can effectively extract ingredient entities from unstructured recipe text. Experimental results show that BERT-based NER outperforms traditional and deep learning approaches, highlighting the importance of contextual embeddings in domain-specific NER tasks.

## 👤 Author

**Muhammad Mubashir Aziz**
BS Software Engineering — University of Lahore, Sargodha Campus
Instructor: Dr. Tanzila Kehkashan | Class: BSSE-7B

## 📄 License

This project is for academic/educational purposes.

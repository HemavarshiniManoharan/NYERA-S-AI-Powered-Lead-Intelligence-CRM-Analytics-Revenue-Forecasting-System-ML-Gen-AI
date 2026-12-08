# 📊 NYERA'S – AI-Powered Lead Intelligence, CRM Analytics & Revenue Forecasting System

### 1. Project Title

📊 **NYERA'S – AI-Powered Lead Intelligence, CRM Analytics & Revenue Forecasting System**

An end-to-end data science and GenAI project developed using Python to analyze CRM lead data, evaluate customer payment patterns, build machine learning models for CRM status classification, and develop an intelligent business analytics assistant using a local Large Language Model (LLM) and Retrieval-Augmented Generation (RAG).

---

### 2. Short Description

NYERA'S is an AI-powered CRM analytics and lead intelligence system designed to transform raw customer relationship management data into meaningful business insights.

The project involves dataset exploration, data cleaning, exploratory data analysis, payment auditing, feature engineering, machine learning, and GenAI integration.

A Support Vector Machine (SVM) model is developed to classify CRM lead statuses. A local Qwen2.5-1.5B-Instruct model, integrated with Sentence Transformers and FAISS, powers a Retrieval-Augmented Generation (RAG) assistant that answers business questions using project knowledge and CRM analytics.

The system combines traditional data analytics, machine learning, and Generative AI in a unified workflow.

---

### 3. Tech Stack

- 🐍 **Python** – Used for data processing, analytics, and model development.
- 🐼 **Pandas** – Used for data cleaning, manipulation, and analysis.
- 🔢 **NumPy** – Used for numerical operations.
- 📊 **Matplotlib & Seaborn** – Used for exploratory data analysis and visualization.
- 🤖 **Scikit-learn** – Used for preprocessing, machine learning, and model evaluation.
- 🧠 **Support Vector Machine (SVM)** – Used for CRM lead status classification.
- 📈 **Machine Learning Evaluation** – Accuracy, precision, recall, F1-score, and confusion matrix.
- 🧩 **Hugging Face Transformers** – Used to load and run the local language model.
- 💬 **Qwen2.5-1.5B-Instruct** – Used as the local LLM for business question answering.
- 🔍 **Sentence Transformers** – Used to generate semantic embeddings.
- 🗂️ **FAISS** – Used for vector indexing and similarity-based document retrieval.
- 🧠 **RAG (Retrieval-Augmented Generation)** – Used to provide context-aware answers from project knowledge.
- ☁️ **Google Colab** – Used for development and GPU-based model execution.
- 📁 **Excel / CSV** – Used for dataset input and analytical outputs.

---

### 4. Data Source

The project uses the **NYERA'S CRM Lead Dataset**, provided in Excel format.

**Dataset file:** `Nyeras_Mainsheet.xlsx`

The dataset contains CRM lead information, including:

- Registration dates
- Customer domains
- Program and course details
- Counsellor information
- CRM lead status
- Pitched pricing
- Payment-related fields

The cleaned dataset contains 2,053 records, while 2,050 valid-date records are used for date-based exploratory analysis after excluding three date anomalies.

Personal identifiers such as customer names, email addresses, and phone numbers are excluded from the GenAI knowledge base.

---

### 5. Features

- 📂 CRM Dataset Loading and Understanding
- 🔍 Data Quality Assessment
- 🧹 Data Cleaning and Preprocessing
- 📊 Exploratory Data Analysis (EDA)
- 📅 Monthly Lead Trend Analysis
- 🏷️ Domain and Program Distribution Analysis
- 👥 Counsellor Performance Analysis
- 📌 CRM Status Distribution
- 💰 Payment Audit and Pitched Price Analysis
- ⚙️ Feature Engineering
- 🔒 Data Leakage Assessment
- 🤖 SVM-Based CRM Status Classification
- 📊 Model Evaluation and Confusion Matrix Analysis
- 📉 Forecasting Feasibility Assessment
- 🧠 Local LLM Integration
- 🔍 Semantic Search Using Sentence Transformers
- 🗂️ FAISS Vector Database
- 📚 Retrieval-Augmented Generation (RAG)
- 🛠️ CRM Analytics Tool Integration
- 💬 Intelligent Business Question Answering
- 🔗 Hybrid Machine Learning and GenAI Workflow

---

### Business Problem

Businesses generate large volumes of CRM data containing customer registrations, course interests, counsellor details, lead statuses, and payment information.

Analyzing this information manually can be time-consuming and makes it difficult to identify lead trends, understand customer status distributions, evaluate payment patterns, and retrieve business insights efficiently.

This project explores how data analytics, machine learning, and Generative AI can help organize CRM information, identify meaningful patterns, and make business data easier to query.

### Goal of the Project

The goal is to develop an intelligent CRM analytics system that:

- Analyzes customer lead data and identifies business trends.
- Evaluates CRM status patterns using machine learning.
- Audits payment-related fields and documents data limitations.
- Integrates a locally running LLM with RAG for context-aware question answering.
- Provides an interactive assistant for retrieving CRM analytics and project knowledge.

---

### Key Analysis Areas

- CRM Dataset Exploration
- Data Cleaning and Missing Value Analysis
- Registration Date Analysis
- Monthly Lead Trend Analysis
- Domain-Wise Lead Distribution
- Program-Wise Lead Distribution
- Counsellor-Wise Lead Analysis
- CRM Status Distribution
- Pitched Price Distribution
- Payment Audit and Data Consistency Checks
- Feature Engineering and Feature Selection
- Data Leakage Prevention
- SVM Model Development
- Chronological Train-Test Evaluation
- Classification Report and Confusion Matrix
- Revenue Forecasting Feasibility Analysis
- Local LLM Implementation
- Knowledge Base Development
- Semantic Embedding Generation
- FAISS Similarity Search
- RAG-Based Question Answering
- Analytics Function and Tool Routing
- Hybrid ML + GenAI Integration

---

### Key Outcomes & Insights

The project demonstrates:

- End-to-end analysis of 2,053 CRM records.
- Identification of lead trends, popular programs, domains, and counsellor distributions.
- Analysis of CRM status patterns, including unknown and incomplete records.
- Payment audit identifying exact arithmetic matches between payment-related fields and pitched price in 1,835 of 2,053 records (89.38%).
- Development of an SVM-based CRM status classification model with 75.82% accuracy and a macro F1-score of 0.4301 on the chronological test set.
- Integration of Qwen2.5-1.5B-Instruct as a locally executed language model.
- Creation of a semantic knowledge retrieval system using Sentence Transformers and FAISS.
- Development of a RAG-based assistant capable of answering CRM-related business questions.
- Integration of analytics functions for monthly leads, domain distribution, program distribution, counsellor analysis, CRM status distribution, and pitched price summaries.

---

### Important Data Limitations

- Pitched price cannot be treated as verified collected revenue.
- Transaction-level payment records and reliable payment dates are unavailable.
- Instalment-level payment linkage and refund information are not available.
- CRM status values may contain missing or inconsistent information.
- The SVM model is exploratory and requires further validation before production use.
- Reliable revenue prediction and forecasting cannot be established without verified revenue data.

These limitations are documented to ensure that the system does not present unsupported revenue figures or misleading predictions.

---

## 📁 Project Files

- `NYERAS_CRM_Analytics.ipynb` – Notebook containing data cleaning, EDA, payment audit, feature engineering, machine learning, and GenAI implementation.
- `README.md` – Project documentation.
- `nyeras_crm_status_svm_model.joblib` – Saved SVM classification pipeline.
- `crm_phase5_final_ml_dataset.csv` – Final machine learning dataset.
- `crm_phase6_model_summary.csv` – Machine learning model summary.
- `crm_phase8_classification_report.csv` – Model evaluation report.
- `crm_phase4_payment_audit_final_report.csv` – Payment audit results.
- `crm_phase7_forecasting_feasibility.csv` – Revenue forecasting feasibility assessment.

*Include only files that are actually present in your GitHub repository. The local LLM and RAG components may require separate setup and model downloads.*

---

## ▶️ How to Run

1. Clone or download this repository.
2. Open the project notebook in Google Colab.
3. Upload the `Nyeras_Mainsheet.xlsx` dataset.
4. Configure the dataset path and required dependencies.
5. Select a GPU runtime for local LLM execution.
6. Run the notebook cells sequentially.
7. Execute the data cleaning, EDA, payment audit, and machine learning workflows.
8. Load the local Qwen model and Sentence Transformer embedding model.
9. Build the FAISS vector index and initialize the RAG assistant.
10. Ask CRM-related business questions through the interactive assistant.

---

## 📷 Project Preview

The project includes:

- CRM data analysis and visualization.
- Monthly lead trend charts.
- Domain and program distribution charts.
- Counsellor and CRM status analysis.
- Payment audit summaries.
- Machine learning classification results.
- Confusion matrix and evaluation reports.
- RAG-based question answering using a local LLM.

These outputs demonstrate how traditional data analytics, machine learning, and Generative AI can work together in a CRM intelligence workflow.

---

## 🛠️ Tools Used

**Python | Pandas | NumPy | Matplotlib | Seaborn | Scikit-learn | SVM | Hugging Face Transformers | Qwen2.5-1.5B-Instruct | Sentence Transformers | FAISS | RAG | NLP | Machine Learning | Generative AI | Google Colab**

---

## 👩‍💻 Author

**Hemavarshini Manoharan**

[GitHub](https://github.com/HemavarshiniManoharan) | [LinkedIn](https://www.linkedin.com/in/hemavarshini-m-1b95072b3/)

---

**Disclaimer:** This project is developed for educational and analytical purposes. Machine learning predictions are exploratory and should not be treated as verified customer outcomes or financial forecasts. Pitched price is not equivalent to actual collected revenue.


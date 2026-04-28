NitiAI – Government Scheme Assistant

NitiAI is an AI-powered assistant designed to help Indian citizens identify and apply for government welfare schemes. The system leverages LangChain, Groq LLaMA 3 (70B), and ChromaDB to generate personalized scheme recommendations based on user demographics such as age, income, location, and category.

Features

Scheme Discovery: Identify relevant government schemes based on user information.

Eligibility Verification: Determine whether a user qualifies for a given scheme.

Document Guidance: Provide details regarding required documentation.

Benefit Overview: Summarize financial and non-financial assistance offered by schemes.

AI-Powered Interaction: Enable natural language queries through an intelligent chat interface.

Personalized Recommendations: Tailor results according to individual demographic profiles.

Technology Stack

Frontend: Streamlit

AI Model: Groq LLaMA 3 (70B)

Framework: LangChain

Vector Database: ChromaDB

Embeddings: HuggingFace Sentence Transformers

Summarization: Facebook BART

Language: Python 3.8+

Usage

Complete Profile – Enter demographic details (age, income, location, category).

Query the System – Submit natural language queries related to government schemes.

Receive Recommendations – Obtain scheme suggestions based on profile data.

Verify Eligibility – Check applicability for specific schemes.

Access Documentation – Retrieve information on required supporting documents.

System Architecture
User Input → Streamlit Interface → LangChain Agent → Tools → ChromaDB → Groq LLaMA → Response
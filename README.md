# ✨ AI-Powered DDR Generator

Transform raw site inspection data and thermal imaging reports into professional, engineering-grade **Detailed Diagnostic Reports (DDR)** in seconds.

![Banner](https://img.shields.io/badge/AI-Gemini%202.0-blueviolet)
![Status](https://img.shields.io/badge/Status-Live-success)
![Platform](https://img.shields.io/badge/Deployment-Streamlit-FF4B4B)

## 🧠 Overview

The **AI-DDR Generator** is a specialized tool designed for civil engineers, property inspectors, and facility managers. It uses Google's latest Gemini models to correlate structural observations with thermal data, identifying root causes that human inspection might miss.

### Key Features
- **PDF Intelligence**: Extracts high-fidelity text and thermal images using `PyMuPDF`.
- **Observation Merging**: AI-driven synthesis that combines structural and thermal findings into a cohesive narrative.
- **Multimodal Support**: Automatically detects and embeds relevant thermal evidence (images) into the final report.
- **7-Section Protocol**: Generates structured reports covering Property Issue Summary, Probable Root Cause, Severity Assessment (High/Medium/Low), and Recommended Actions.
- **Professional Exports**: One-click download for high-contrast PDF briefs and raw Markdown logs.

---

## 🚀 Quick Start

### 1. Installation
Clone the repository and install dependencies:
```bash
git clone https://github.com/GeethaPranathi/AI-DDR-Generator.git
cd AI-DDR-Generator
pip install -r requirements.txt
```

### 2. Run Locally
```bash
streamlit run app.py
```

### 3. Usage
1.  Enter your **Google AI API Key** in the sidebar.
2.  Upload your **Structural Inspection** and **Thermal Imaging** PDF reports.
3.  Select your desired model (e.g., `gemini-2.0-flash-lite` for speed or `gemini-1.5-pro` for deep analysis).
4.  Click **🚀 Generate Diagnostic Report**.

---

## 🛠️ Technology Stack
- **Frontend**: [Streamlit](https://streamlit.io/) (Custom Mint Professional Theme)
- **AI Engine**: [Google Gemini API](https://ai.google.dev/) via `langchain-google-genai`
- **PDF Processing**: `PyMuPDF` (fitz)
- **Report Generation**: `fpdf2`

---

## 🎨 Professional Redesign
The UI follows a **Mint Dashboard** aesthetic:
- **High-Contrast Typography**: Uses Google Fonts 'Outfit' for better readability.
- **Clean Layout**: A "white-label" professional look suitable for enterprise applications.
- **Interactive Console**: Real-time "Model Diagnostic" button to verify API connectivity and available models.

---

## 📋 PDF Protocol Output Sections
1.  **Property Issue Summary**
2.  **Area-Wise Observations** (with integrated evidence mapping)
3.  **Probable Root Cause**
4.  **Severity Assessment**
5.  **Recommended Actions**
6.  **Additional Notes**
7.  **Missing or Unclear Information**

---

## 📄 License
Custom Project for AI Builder Assignment. Built with ❤️ for Engineering Excellence.

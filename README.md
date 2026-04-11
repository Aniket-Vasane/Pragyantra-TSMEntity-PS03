# CreditBridge: AI-Powered Financial Inclusion for the Credit Invisible

[![Hackathon](https://img.shields.io/badge/Hackathon-Pragyantra--2026-blueviolet)](https://github.com/Aniket-Vasane/Pragyantra-TSMEntity-PS03)
[![Tech Stack](https://img.shields.io/badge/Stack-React%20%7C%20Spring%20Boot%20%7C%20FastAPI-blue)](https://github.com)

## 🚀 The Vision
In today's economy, millions of creditworthy individuals are "credit invisible"—they lack the traditional history (CIBIL/FICO) required for institutional loans. **CreditBridge** solves this by leveraging **Behavioral AI Analytics** to assess creditworthiness based on alternative data points like income stability, spending patterns, and savings ratios.

## 🛠️ System Architecture

```mermaid
graph TD
    User((User / Admin)) -->|React 19 Frontend| FE[Vite App]
    FE -->|REST API / JWT| BE[Spring Boot Backend]
    BE -->|PostgreSQL| DB[(PostgreSQL)]
    BE -->|Scoring Request| ML[FastAPI ML Engine]
    ML -->|Behavioral Analysis| XGB[XGBoost Model]
    ML -->|Explainability| SHAP[SHAP Explainer]
    BE -->|Email Alerts| SMTP[SMTP/Brevo]
    BE -->|AI Insights| GEMINI[Gemini AI]
```

## ✨ Key Features

### 🧠 Behavioral Scoring Engine (ML)
- **Invisible User Underwriting**: Predicts credit scores for users without traditional credit history.
- **Advanced Risk Metrics**: Calculates Probability of Default (PD) and Confidence Scores.
- **SHAP-based Explainability**: Provides transparent "Top Factors" that influenced the AI's decision.
- **Max Loan Recommendation**: Algorithmic determination of safe lending limits.

### 💼 Multi-Role Dashboards
- **User Portal**: Track financial health, view "Financial DNA," and discover matched schemes.
- **Bank Admin**: Seamlessly evaluate loan applications and view AI-driven risk assessments.
- **Super Admin**: Monitor global branch performance and manage system-wide access metrics.

### 💎 Modern UI/UX
- **Smooth Interaction**: Integrated **Lenis** smooth scrolling and **GSAP/Framer Motion** animations.
- **Data Visualization**: Rich, interactive charts using **Recharts** to visualize financial DNA.
- **Responsive Design**: Built with **Tailwind CSS 4** for a premium, mobile-first experience.

### 🛡️ Secure & Scalable Backend
- **Spring Boot 3**: Robust service architecture with JWT-based session management.
- **RBAC**: Fine-grained Role-Based Access Control for bank-grade security.
- **AI Integration**: Leverages Google Gemini for deep financial insights and automated reports.

## 💻 Tech Stack

| Component | technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, Tailwind CSS 4, Framer Motion, GSAP, Recharts |
| **Backend** | Spring Boot, Java, PostgreSQL, Spring Security (JWT), Hibernate |
| **ML Engine** | FastAPI, Python, XGBoost, SHAP, Scikit-learn, Pandas |
| **Third-Party** | Google Gemini API, Brevo (SMTP), Lucide Icons |

## ⚙️ Getting Started

### 1. ML Intelligence Engine
```bash
cd ml
pip install -r utils/requirements.txt
# Generate models if not present
python main.py 
# Run the API
python api.py
```

### 2. Spring Boot Backend
- Ensure **PostgreSQL** is running and a database named `credit_scoring` is created.
- Update `application.yml` with your credentials.
- Run the Maven project:
```bash
./mvnw spring-boot:run
```

### 3. Frontend Application
```bash
cd frontend
npm install
npm run dev
```

## 📈 Future Roadmap
- [ ] **Blockchain Integration**: Decentralized identity verification for faster KYC.
- [ ] **Real-time SMS Integration**: Instant loan approval notifications.
- [ ] **Enhanced Geo-Scoring**: Incorporating regional economic stability metrics into the ML model.

---
Developed with ❤️ for **Pragyantra Hackathon 2026**

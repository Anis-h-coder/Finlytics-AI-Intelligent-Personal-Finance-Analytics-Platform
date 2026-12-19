# Finlytics AI — Intelligent Personal Finance Analytics Platform

Finlytics AI is an AI-powered personal finance analytics platform that transforms transaction data into meaningful financial insights. It combines Machine Learning, Generative AI, and full-stack development to help users understand spending patterns, monitor budgets, identify unusual transactions, forecast expenses, and make informed financial decisions.

The platform provides an interactive financial dashboard, intelligent transaction categorization, anomaly detection, financial forecasting, budget planning, subscription tracking, and a Gemini-powered AI Financial Copilot.

## Key Features

### 1. Smart Financial Dashboard
- Total spending and income analysis.
- Average spending and highest expense tracking.
- Financial health and risk scores.
- Monthly spending trends.
- Category-wise expense distribution.
- Financial analytics and PDF report generation.

### 2. Intelligent Transaction Management
- Add and manage financial transactions.
- Import bank statements using CSV.
- Automatic transaction categorization.
- Merchant recognition and normalization.
- Transaction history and filtering.
- Individual and bulk transaction management.

### 3. ML-Based Transaction Categorization
Automatically classifies transaction descriptions into appropriate spending categories.

**Examples:**
- `STARBUCKS COFFEE` → Food
- `UBER TRIP` → Transport
- `NETFLIX` → Entertainment

**Techniques:**
- TF-IDF vectorization.
- Text similarity matching.
- Rule-based classification.
- Merchant intelligence.

### 4. Intelligent Anomaly Detection
Identifies unusual financial transactions using an Isolation Forest implementation in TypeScript.

Detects:
- Unusually high-value transactions.
- Spending spikes.
- Merchant-related irregularities.
- Category spending deviations.
- Unusual transaction patterns.

The platform also provides risk scores, transaction classifications, and anomaly explanations.

### 5. Financial Forecasting
Predicts future spending patterns using historical transaction data.

Features:
- Multi-horizon expense forecasting.
- Future spending projections.
- Daily and monthly financial trends.
- Forecast confidence intervals.
- Recommended financial buffers.

### 6. Gemini AI Financial Advisor
Integrates the Google Gemini API to generate personalized financial insights based on the user's transaction history.

Generates:
- Financial executive summaries.
- Spending and cash-flow analysis.
- Financial health reports.
- Savings opportunities.
- Personalized recommendations.
- Risk assessments.
- Budget optimization suggestions.

The application includes model fallback and local financial intelligence fallback handling when Gemini is temporarily unavailable.

### 7. AI Financial Copilot
An interactive conversational assistant that answers questions about financial activity using the user's transaction data.

Users can ask questions about:
- Spending trends.
- Monthly expenses.
- Recurring payments.
- Unusual transactions.
- Savings opportunities.
- Budget optimization.

### 8. Budget Planner
- Create category-wise budgets.
- Monitor allocated amounts.
- Track spending against budget limits.
- Identify potential overspending.
- Receive budget-related insights.

### 9. Subscription & Bills Tracking
- Identify recurring spending patterns.
- Track subscription payments.
- Monitor recurring expenses.
- Analyze fixed and variable commitments.
- Review upcoming payment information.

### 10. Financial Comparison & Insights
- Compare financial periods.
- Analyze category-level spending.
- Understand merchant spending patterns.
- Review financial health indicators.
- Generate actionable financial insights.

### 11. PDF Financial Reports
Generate downloadable financial reports containing:
- Executive summaries.
- Financial statistics.
- Spending distribution.
- Charts and analytics.
- Risk analysis.
- AI-generated recommendations.

### 12. User Authentication
- User registration.
- Login and logout.
- Password hashing using bcrypt.
- User-specific financial records.
- Session-based authentication.

---

## 🖥️ Platform Screenshots

### 1. Authentication & Landing Experience

<img width="1898" height="1004" alt="Finlytics AI Authentication" src="https://github.com/user-attachments/assets/77625ff0-bb9d-41cb-8a69-5fbc63d1afb7" />

### 2. Manual Transaction Entry

<img width="851" height="646" alt="Transaction Entry" src="https://github.com/user-attachments/assets/2bfdae7c-66d5-4076-ae63-8fbc68b45092" />

### 3. CSV Bank Statement Import

<img width="811" height="542" alt="CSV Import" src="https://github.com/user-attachments/assets/2bfdae7c-66d5-4076-ae63-8fbc68b45092" />

### 4. Financial Analytics Dashboard

<img width="1895" height="1010" alt="Financial Dashboard" src="https://github.com/user-attachments/assets/4a61e97e-abf5-4677-8d5b-9cc832473db1" />

### 5. Transaction Ledger

<img width="1896" height="1005" alt="Transaction Ledger" src="https://github.com/user-attachments/assets/05372b25-850e-4044-9900-0a51d879d1da" />

### 6. Budget Planner

<img width="1896" height="1015" alt="Budget Planner" src="https://github.com/user-attachments/assets/aaa0b917-ccc3-4adf-894a-f17a7022263e" />

### 7. Financial Insights

<img width="1896" height="942" alt="Financial Insights" src="https://github.com/user-attachments/assets/9d849e80-f7d3-4847-9c18-5eacbaa1e6a4" />

### 8. AI Financial Copilot

<img width="1898" height="1009" alt="AI Copilot" src="https://github.com/user-attachments/assets/2e8b2e02-1b76-49e3-82db-d829b022df59" />

### 9. Subscriptions & Bills

<img width="1898" height="1015" alt="Subscriptions" src="https://github.com/user-attachments/assets/17f026eb-41cf-430c-a67b-e0f92619489c" />

### 10. Unusual Expenses Detection

<img width="1893" height="1015" alt="Anomaly Detection" src="https://github.com/user-attachments/assets/b24da55a-2013-457e-bce8-32c45b38d453" />

### 11. Spending Forecast

<img width="1898" height="1011" alt="Spending Forecast" src="https://github.com/user-attachments/assets/f14e0ea1-9eaa-47d8-bf84-8e5628c653e1" />

---

## System Architecture

```text
Finlytics-AI/
│
├── src/
│   ├── components/
│   │   ├── AIAdvisor.tsx
│   │   ├── AddTransaction.tsx
│   │   ├── Anomalies.tsx
│   │   ├── Auth.tsx
│   │   ├── BudgetPlanner.tsx
│   │   ├── ComparisonEngine.tsx
│   │   ├── Copilot.tsx
│   │   ├── Dashboard.tsx
│   │   ├── Forecast.tsx
│   │   ├── Header.tsx
│   │   └── Subscriptions.tsx
│   │
│   ├── ml/
│   │   ├── categorizer.ts
│   │   ├── forecaster.ts
│   │   └── isolationForest.ts
│   │
│   ├── utils/
│   │   └── pdfGenerator.ts
│   │
│   ├── App.tsx
│   ├── main.tsx
│   ├── index.css
│   └── types.ts
│
├── server/
│   ├── db.ts
│   └── ml-helper.ts
│
├── finlytics.db
├── server.ts
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
├── index.html
└── README.md
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | SQLite |
| Generative AI | Google Gemini API |
| AI Integration | Google GenAI SDK |
| NLP | TF-IDF, Text Similarity |
| Machine Learning | Isolation Forest |
| Forecasting | Statistical Time-Series Analysis |
| Authentication | bcryptjs, Session Tokens |
| Data Visualization | Recharts |
| PDF Generation | jsPDF, jsPDF AutoTable |
| Icons | Lucide React |

## AI & Machine Learning Workflow

```text
             Financial Transactions
                       |
                       v
              Transaction Processing
                       |
                       v
             ML-Based Categorization
                  (TF-IDF)
                       |
                       v
             Financial Feature Analysis
                       |
           +-----------+-----------+
           |                       |
           v                       v
    Anomaly Detection         Spending Analysis
    (Isolation Forest)              |
           |                       v
           |                 Expense Forecasting
           |                       |
           +-----------+-----------+
                       |
                       v
              Financial Intelligence
                       |
             +---------+---------+
             |                   |
             v                   v
        Gemini AI Advisor   AI Copilot
             |                   |
             +---------+---------+
                       |
                       v
             Financial Dashboard
                       |
                       v
               PDF Report Export
```

## ⚙️ Installation & Setup

### Prerequisites

- Node.js (18 or later recommended).
- npm.
- Google Gemini API key.

### 1. Clone the Repository

```bash
git clone https://github.com/Anis-h-coder/Finlytics-AI-Intelligent-Personal-Finance-Analytics-Platform.git
```

### 2. Navigate to the Project

```bash
cd Finlytics-AI-Intelligent-Personal-Finance-Analytics-Platform
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Get your API key from [Google AI Studio](https://aistudio.google.com/apikey).

**Important:** Keep your API key private. Never commit your `.env` file or expose the key in frontend code.

### 5. Run the Application

```bash
npm run dev
```

Open the application at:

```text
http://localhost:3000
```

The Express server hosts the application and mounts Vite middleware during development.

---

## Production Build

Build the frontend and bundle the server:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

The application serves the production frontend from the `dist` directory.

## 🔌 API Overview

The Express backend exposes REST API endpoints for the application's core functionality.

| Module | Endpoint | Method |
|---|---|---|
| Authentication | `/api/auth/signup` | POST |
| Authentication | `/api/auth/login` | POST |
| Authentication | `/api/auth/me` | GET |
| Demo Login | `/api/auth/demo` | POST |
| Transactions | `/api/transactions` | GET, POST |
| Bulk Transactions | `/api/transactions/bulk` | POST |
| Delete Transaction | `/api/transactions/:id` | DELETE |
| Analytics | `/api/analytics` | GET |
| Forecast | `/api/forecast` | GET |
| Budgets | `/api/budgets` | GET, POST |
| Subscriptions | `/api/subscriptions` | GET |
| Financial Goals | `/api/goals` | GET, POST |
| Alerts | `/api/alerts` | GET |
| Financial Health | `/api/financial-health` | GET |
| Financial Comparison | `/api/comparison` | GET |
| Merchant Intelligence | `/api/merchant-intelligence` | GET |
| AI Copilot | `/api/copilot` | POST |
| AI Financial Advice | `/api/advice` | GET |
| OCR | `/api/ocr` | POST |

Authenticated endpoints require a valid Bearer session token.

## Security & Privacy Notes

- Passwords are hashed using bcryptjs.
- API requests for user financial data require authentication.
- Gemini API credentials are read from server-side environment variables.
- SQLite stores user and financial records locally.

**Production considerations:** The current session store is in-memory, so sessions do not persist across server restarts or multiple server instances. Use a persistent session store, stronger cryptographically generated tokens, HTTPS, appropriate rate limiting, and a secure database deployment before handling real financial information.

## Future Enhancements

- Open Banking API integration.
- Automated bank transaction synchronization.
- Receipt scanning and OCR improvements.
- Real-time financial notifications.
- Multi-currency support.
- Investment portfolio analytics.
- Voice-enabled financial assistant.
- Mobile application.
- Advanced personalized financial recommendations.

## Author

**Anish Fathima**

B.Tech — Artificial Intelligence & Data Science

GitHub: [Anis-h-coder](https://github.com/Anis-h-coder)

## License

This project is available under the MIT License.

---

**Finlytics AI — Turning Financial Data into Intelligent Decisions.**

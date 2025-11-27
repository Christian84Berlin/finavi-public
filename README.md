# Finavi - Privacy-First Financial Planning Platform for Germany

> **Note:** This repository serves as a public documentation showcase for the **Finavi** platform. The core application code is proprietary, but we are developing a core LLM privacy infrastructure that is open-source (see [SemAn](https://github.com/Christian84Berlin/seman)).

---

## Overview

**Finavi** is a comprehensive digital financial planning application designed to democratize access to professional financial advice. Unlike traditional robo-advisors or simple calculators, Finavi combines a detailed 10-step financial interview with sophisticated backend simulations to provide actionable, personalized retirement planning.

Crucially, Finavi is built on a **Privacy-First Architecture**. We use Large Language Models (LLMs) to explain complex financial data to users, but we developed a proprietary anonymization layer to ensure **no personal identifiable information (PII) ever leaves our secure infrastructure.**

🔗 **Live Application:** [https://signup.finavi.app](https://signup.finavi.app)

---

## Core Features & Tiers

The application is structured into three progressive tiers, guiding the user from initial assessment to detailed planning and personal coaching.

### 1. Check Tier (Free Assessment)
The entry point for all users, focusing on a status-quo analysis.
*   **Interactive Interview:** A dynamic, multi-stage data collection process (Income, Expenses, Assets, Real Estate, Pensions, Debts).
*   **Risk Assessment:** A psychological profiling tool to determine the user's investment risk tolerance (5 profiles from "Security Guard" to "Market Master").
*   **Financial Health Score:** An aggregate metric (0-100%) calculated from 6 key indicators (Spending, Emergency Fund, Debt, Sustainability, Provision, Income).
*   **Status Quo Simulation:** "Before" projections showing pension gaps, projected wealth at retirement, and safe withdrawal rates.

### 2. Planer Tier (Detailed Optimization)
The core planning engine that turns analysis into action.
*   **Recommendation Engine:** Analyzes the user's data to identify specific "Issues" (e.g., "High-risk portfolio mismatch", "Insufficient base pension", "Over-insurance").
*   **Simulation Control Center:** Users can interactively adjust variables (Savings Rate, Retirement Age, Investment Strategy) and see real-time recalculations via WebSockets.
*   **AI-Driven Narratives:** Generates personalized "Financial Stories" explaining the "Before" vs. "After" scenarios using anonymized context.
*   **Document Generation:** PDF export of the complete financial plan, including year-by-year cash flow projections.

### 3. Coach Tier (Hybrid Advice)
Combines digital planning with human expertise.
*   **Secure Document Vault:** Users upload contract documents via pre-signed URLs directly to encrypted object storage.
*   **Anonymized Review:** Documents are processed for coach review while maintaining strict privacy boundaries.
*   **Coaching Dashboard:** Interface for coaches to review the digital plan, answer specific user questions, and prepare for video sessions.

---

## Technical Architecture

Finavi is built as a modern Single Page Application (SPA) with a robust Node.js backend.

### Stack
*   **Frontend:** Vue.js 3 (Composition API), Vuex, Bulma CSS, Chart.js
*   **Backend:** Node.js, Express.js
*   **Database:** MongoDB (Mongoose)
*   **Real-time:** Socket.io for simulation updates
*   **AI Integration:** Anthropic Claude API (via [SemAn](https://github.com/Christian84Berlin/seman))
*   **Infrastructure:** Docker, Cloudflare R2 (Storage)

### Privacy & Data Flow
We implement a strict **"Privacy Gateway"** pattern for AI features:

1.  **Data Collection:** User data is encrypted at rest in MongoDB.
2.  **Local Calculation:** All financial math (Monte Carlo simulations, tax estimations) happens locally on our Node.js server.
3.  **Semantic Anonymization:** Before generating text explanations, data is passed through our **SemAn** library.
    *   *Example:* A debt of €12,450 becomes `{"debt_category": "medium", "urgency": "high"}`.
4.  **AI Processing:** The LLM receives only these abstract tokens, generating advice based on *patterns*, not *identity*.
5.  **Re-Contextualization:** The generic advice is displayed alongside the user's real local data in the frontend.

---

## Development Philosophy

*   **"Show, Don't Tell":** We prioritize interactive charts and simulations over static text.
*   **Granular Control:** Users can drill down into every assumption (e.g., adjusting the expected market return or inflation rate).
*   **User Agency:** The AI assists but never decides. All "Remedies" (actions) must be explicitly accepted by the user.

---

**Developed by Dr. Christian Westermeier**
*   Berlin, Germany
*   [GitHub Profile](https://github.com/Christian84Berlin)


# Cortex AI — Multi-Agent Platform Setup Guide

A step-by-step reference for configuring, running, and verifying the **Cortex AI** microservices stack locally.

---

## 1. Prerequisites & Project Structure

Ensure the following tools are installed on your machine before starting:
* **Node.js** (v18+ recommended)
* **Docker Desktop**
* **VS Code**

Extract the source code archive and open the root folder in VS Code.

```text
cortex-ai/
├── backend/
│   ├── docker-compose.yml   # Redis container configuration
│   ├── gateway/             # API Gateway (no .env changes needed)
│   └── services/
│       ├── agent/           # Core multi-agent service
│       ├── auth/            # Firebase + MongoDB authentication
│       ├── billing/         # Razorpay payment & credits integration
│       └── chat/            # Chat history & messaging
└── frontend/                # Client web application
```

---

## 2. External Accounts & API Keys Checklist

Create accounts and generate credentials from the following platforms before configuring your environment files:

| Service | Purpose | Credentials / Configuration Needed |
| :--- | :--- | :--- |
| **MongoDB Atlas** | Primary Database (shared cluster, distinct DB names per service) | Connection URI (Set **Network Access → IP Access List** to `0.0.0.0/0`) |
| **Google AI Studio** | Gemini LLM API | Google API Key |
| **Groq** | High-speed LLM inference | Groq API Key |
| **Tavily** | Real-time web search agent tool | Tavily API Key |
| **OpenRouter** | Multi-model LLM routing | OpenRouter API Key |
| **Qdrant Cloud** | Vector database for RAG | Free Cluster Endpoint URL & API Key |
| **AWS (S3)** | File storage for generated images, PDFs, and PPTs | Access Key ID, Secret Access Key, Bucket Name, Region (`ap-south-1`) |
| **Razorpay** | Billing & credit top-ups (Enable **Test Mode**) | Test Key ID & Test Key Secret |
| **Firebase** | Google OAuth login & backend token verification | Web App Config, Web API Key, & Admin Service Account JSON |

---

## 3. Backend Configuration

### A. Agent Service (`backend/services/agent/.env`)
Configure the core AI models, vector store, search tool, and AWS S3 storage variables:
* **MongoDB URL:** Paste your Atlas connection string and set the database name to `Agent`.
* **LLM & Tool Keys:** Add your **Google API Key**, **Groq API Key**, **Tavily API Key**, and **OpenRouter API Key**.
* **Vector DB:** Add your **Qdrant URL** (cluster endpoint) and **Qdrant API Key**.
* **AWS S3:** Add your **AWS Access Key ID**, **AWS Secret Access Key**, **Region** (`ap-south-1`), and **S3 Bucket Name**. *(All four are required for the Image, PDF, and PPT agents to function).*
* **Internal Service URLs:** Leave the default `chat`, `auth`, and `gateway` URLs unchanged.

### B. Auth Service (`backend/services/auth/`)
1. **`.env` file:** Paste your MongoDB Atlas connection string and set the database name to `Auth`.
2. **`serviceAccount.json` (or `serviceaccount.js`):**
   * In the [Firebase Console](https://console.firebase.google.com/), navigate to **Project Settings → Service Accounts → Generate New Private Key**.
   * Open the downloaded JSON file, copy its entire contents, and replace the template inside the auth service's service account file.

### C. Billing Service (`backend/services/billing/.env`)
* **MongoDB URL:** Paste your Atlas connection string and set the database name to `Billing`.
* **Razorpay:** Toggle **Test Mode ON** in your Razorpay Dashboard (**Account Settings → API Keys**), generate a key pair, and paste the **Key ID** and **Key Secret**.

### D. Chat Service (`backend/services/chat/.env`)
* **MongoDB URL:** Paste your Atlas connection string and set the database name to `Chat`.

> **Note:** `backend/gateway/` requires no environment modifications.

---

## 4. Frontend Configuration

1. **Enable Google Authentication in Firebase:**
   * In the Firebase Console, go to **Authentication → Get Started → Sign-in method**.
   * Select **Google**, toggle **Enable**, enter a support email, and click **Save**.
2. **Update Firebase Config (`frontend/firebase.js`):**
   * In Firebase **Project Settings → General**, register a Web App to view your `firebaseConfig` object.
   * Copy the fields from `authDomain` through `appId` and replace the placeholder values in `frontend/firebase.js`.
3. **Frontend `.env`:**
   * Add your **Firebase Web API Key**.
   * Add your **Razorpay Test Key ID** (the same Key ID used in the Billing service).

---

## 5. Running the Application (7 Parallel Terminals)

Ensure **Docker Desktop** is open and running first. Then, open **7 separate terminal tabs** in VS Code from the `cortex-ai` root directory and start each service in parallel (keep all terminals running):

### Terminal 1 — Redis (Docker)
```bash
cd backend
docker compose up
```

### Terminal 2 — API Gateway
```bash
cd backend/gateway
npm run dev
```

### Terminal 3 — Agent Service
```bash
cd backend/services/agent
npm run dev
```

### Terminal 4 — Auth Service
```bash
cd backend/services/auth
npm run dev
```

### Terminal 5 — Billing Service
```bash
cd backend/services/billing
npm run dev
```

### Terminal 6 — Chat Service
```bash
cd backend/services/chat
npm run dev
```

### Terminal 7 — Frontend
```bash
cd frontend
npm run dev
```

---

## 6. Verification Checklist

Once all backend terminals confirm successful **MongoDB** and **Redis** connections, open the local URL output by Terminal 7 in your browser:

1. **Authentication:** Click **Continue with Google** and verify login succeeds.
2. **Chat & Code Generation:** Send a basic message (`hello`) and a coding prompt (e.g., `Generate calculator`) to confirm LLM streaming and code preview work.
3. **S3 Artifact Agents:** Prompt the AI to generate a **PDF**, **PPT**, or **Image** (e.g., `dog vs cat`) and verify the file downloads properly from your AWS S3 bucket.
4. **Web Search:** Run a search prompt (e.g., `Game of Thrones`) to verify search API results.
5. **Credits & Billing:** Refresh the page to verify credit deduction and test a checkout flow using Razorpay Test Mode.
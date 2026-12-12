<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=6C63FF&height=200&section=header&text=Hey,%20I'm%20Keerthana!%20👋&fontSize=40&fontColor=ffffff&fontAlignY=38&desc=Building%20things%20that%20matter%20·%20VNR%20VJIET%20CSBS&descAlignY=58&descSize=18" width="100%" />

</div>

<br/>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=6C63FF&center=true&vCenter=true&multiline=true&width=600&height=80&lines=Full-Stack+Developer+%F0%9F%9A%80;AI+%2F+ML+Enthusiast+%F0%9F%A4%96;Cybersecurity+Explorer+%F0%9F%94%90" alt="Typing SVG" />
</div>

<br/>

<div align="center">
  <a href="https://github.com/keerthana9966">
    <img src="https://komarev.com/ghpvc/?username=keerthana9966&label=Profile%20Views&color=6C63FF&style=flat-square" alt="Profile views" />
  </a>
  &nbsp;&nbsp;
  <img src="https://img.shields.io/badge/-6C63FF?style=flat-square&logo=graduation-cap&logoColor=white" />
  &nbsp;&nbsp;
  <img src="https://img.shields.io/badge/Location-Hyderabad%2C%20India-orange?style=flat-square&logo=google-maps&logoColor=white" />
</div>

---

## 🧠 About Me

```python
keerthana = {
    "college"   : "VNR VJIET — B.Tech Computer Science & Business Systems (3rd Year)",
    "interests" : ["Full-Stack Engineering", "AI/ML & RAG", "Backend Systems", "AppSec"],
    "languages" : ["Python", "Java", "TypeScript", "JavaScript", "SQL", "HTML/CSS"],
    "currently" : "Building RAG & full-stack AI systems; applying for SWE / AI-ML internships",
}
```

**Experience:** AI Developer Intern, **VISWAM.AI Summer of AI** (IIIT Hyderabad & Swecha Telangana), May–Sep 2025.

---

## 🚀 Featured Projects

### 🎓 [CampusGPT](https://github.com/keerthana9966/campusgpt)
> Grounded RAG assistant for the VNR VJIET R22 academic regulations handbook and placement FAQs

- Hybrid retrieval (`ChromaDB` with `BAAI/bge-small-en-v1.5` + `rank_bm25`) fused with Reciprocal Rank Fusion, `cross-encoder/ms-marco-MiniLM-L-6-v2` reranking, and pre-LLM abstention gating (`0.35` threshold).
- Clickable page-level citations, SSE streaming (`/ask/stream`), multi-turn query rewriting, `Gemini -> Groq / Ollama` failover, Docker Compose setup, and GitHub Actions CI.
- Held-out evaluation on the 372-chunk R22 index (`n=25`, Gemini-judged + deterministic citation/numeric checks): `100%` (`20/20`) page-hit@5, `100%` (`20/20`) citation accuracy, `0` (`0/25`) unsupported answers, and `5/5` unanswerables handled.

`Python` `FastAPI` `React` `Tailwind CSS` `ChromaDB` `BM25` `Docker`

---

### 🛡️ [ClaimIQ](https://github.com/keerthana9966/ClaimIQ)
> Simulated insurance claims platform (synthetic data & transactions) with four role-based workspaces

- Separates a Java 21 / Spring Boot transactional core (`Customer`, `Claims Officer`, `Fraud Analyst`, `Admin`) from a stateless Python FastAPI OCR (`Tesseract`/`Poppler`) and fraud-scoring service.
- Prevents double submission and duplicate settlement via `SELECT ... FOR UPDATE` row locks, conditional coverage updates, and leased `processing_jobs` with bounded retries and `PENDING_MANUAL` fallback.
- Validation-selected Logistic Regression (1–100 review-priority index with four signed SHAP contributions) for triage—never auto-rejecting—and a citation-grounded policy assistant.

`Java 21` `Spring Boot` `FastAPI` `PostgreSQL` `React` `TypeScript` `Docker`

---

### 🖨️ [PrintEase](https://github.com/keerthana9966/printease)
> Full-stack campus print shop management system for document uploads, instant quotes, and order tracking

- Students upload PDF/DOCX/PPTX files (automatic page counting via `pdf-parse`, stored via Cloudinary), get instant pricing quotes, submit UPI payments, and track live order status.
- Separates customer and vendor JWT auth (`VENDOR_INVITE_CODE`) with a live vendor queue, revenue dashboard, and status controls.

`Node.js` `Express` `MongoDB` `JWT` `Cloudinary` `HTML/CSS/JS` `Vercel`

---

### 🔐 [SecureShop](https://github.com/keerthana9966/securityshop)
> Flask + SQLite e-commerce OWASP Top 10 security lab (`Build → Scan → Investigate → Fix → Retest`)

- Ships side-by-side `vulnerable_version/` (A01 Broken Access Control, A03 SQL Injection, A05 Security Misconfiguration, A07 MD5/missing rate limiting, A06 outdated Werkzeug) and remediated `fixed_version/`.
- Implements parameterized queries, `bcrypt` hashing, role guards, login rate limiting, OWASP ZAP scanning docs, and `pytest` verification suites.

`Python` `Flask` `SQLite` `pytest` `OWASP ZAP`

---

### 🌬️ [AirSense](https://github.com/keerthana9966/airsense)
> Hyper-local air quality monitoring dashboard with AQI visualizations, forecasting, and route suggestions

- Python FastAPI + SQLite REST API supporting IoT reading ingestion (`/api/sensor/reading`), composite sensor reliability scoring, and a weighted moving-average AQI forecast simulation.
- Multi-page Vanilla HTML/CSS/JS + Chart.js dashboard featuring live AQI metrics, pollutant breakdowns, sensor network status, and Dijkstra/A* route recommendations.

`Python` `FastAPI` `SQLite` `HTML/CSS` `JavaScript` `Chart.js`

---

## 📦 More Projects

- 🛡️ **[FraudShield](https://github.com/keerthana9966/fraud-detection-system)** — Real-time fraud detection system with FastAPI, Kafka, PostgreSQL, Redis, Isolation Forest + Autoencoder + SHAP, and a React/TypeScript dashboard.
- 🤖 **[AI YouTube Summariser](https://github.com/keerthana9966/youtube-summariser)** ([Live](https://youtube-summariser-k4lk.onrender.com/)) — FastAPI + React + Tailwind app that summarizes YouTube transcripts with Gemini Flash and an extractive NLP fallback.
- 🔍 **[Fraud Detection](https://github.com/keerthana9966/fraud-detection)** — Class-weighted LightGBM pipeline on the PaySim synthetic transaction dataset with feature engineering and a Streamlit simulator UI.
- ⚽ **[Football Playing Style Clustering](https://github.com/keerthana9966/football-playing-style-clustering)** — Unsupervised K-Means and PCA clustering of per-90 player stats in an interactive Streamlit dashboard.
- 🚨 **[Emergency Response Management System](https://github.com/keerthana9966/Emergency-Response-Management-Systems)** — Console Java OOP application with SQLite persistence for event management, emergency dispatch, and resource allocation.
- 🛡️ **[Cyber Security Tools](https://github.com/keerthana9966/cyber-security)** — In-browser HTML/CSS/JS educational security prototypes (authentication toolkit, simulated port/IP scanners, and payment-security demo).

---

## 🛠️ Tech Stack

<div align="center">

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Backend, Frontend & Databases**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

**AI / ML & Retrieval**

![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)

**Tools & Platforms**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)

</div>

---

## 📊 GitHub Stats

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=keerthana9966&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="170" />
  &nbsp;&nbsp;
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=keerthana9966&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" height="170" />
</div>

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=keerthana9966&theme=tokyonight&hide_border=true" height="170" />
</div>

---

## 🌟 What I'm Currently Working On

- 🎓 Evaluating and refining **CampusGPT** (`hybrid_rerank` retrieval, citation accuracy, and multi-turn queries on VNR VJIET regulations)
- 🛡️ Hardening **ClaimIQ** portfolio documentation, CI verification, and end-to-end demo workflows
- 💼 Applying for **Software Engineering** and **AI/ML** internships

---

<div align="center">

### 💬 Let's Connect!

*I'm always open to collaborating on interesting projects, internship opportunities, or discussing software and AI engineering.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Keerthana%20P-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/keerthana-p-8bb807329)
[![GitHub](https://img.shields.io/badge/GitHub-keerthana9966-181717?style=for-the-badge&logo=github)](https://github.com/keerthana9966)
[![Email](https://img.shields.io/badge/Email-keerthana9966%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:keerthana9966@gmail.com)

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=6C63FF&height=120&section=footer" width="100%" />

</div>

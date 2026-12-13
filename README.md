<!-- ============================================================
  Maryam Sohail Ahmed — GitHub profile README
  Repo: maryamsohail32/maryamsohail32
  Palette: navy #1B3A5C · amber #E8A33D
  ============================================================ -->

<div align="center">

<img src="https://raw.githubusercontent.com/maryamsohail32/maryamsohail32/main/banner.jpg" alt="Maryam Sohail Ahmed - Machine Learning, Karachi" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=600&size=22&duration=3200&pause=1100&color=E8A33D&center=true&vCenter=true&width=680&height=40&lines=Former+ML+Intern+%40+FlyRank+AI;BS+Artificial+Intelligence+%C2%B7+DUET+Karachi;Open+to+ML+%2F+AI+internships" alt="Typing intro"/>

<br/>

<a href="https://maryamsohailahmed.vercel.app"><img src="https://img.shields.io/badge/Portfolio-1B3A5C?style=for-the-badge&logo=vercel&logoColor=E8A33D" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/maryam-sohail-ahmed-685524341"><img src="https://img.shields.io/badge/LinkedIn-1B3A5C?style=for-the-badge&logo=linkedin&logoColor=E8A33D" alt="LinkedIn"/></a>
<a href="https://papers.ssrn.com/abstract=7453339"><img src="https://img.shields.io/badge/SSRN%20Preprint-1B3A5C?style=for-the-badge&logoColor=E8A33D" alt="SSRN preprint"/></a>
<a href="mailto:maryam786sohail@gmail.com"><img src="https://img.shields.io/badge/Email-1B3A5C?style=for-the-badge&logo=gmail&logoColor=E8A33D" alt="Email"/></a>

</div>

### 👋 Hi, I'm Maryam

I build ML systems, then I try to break my own claims before anyone else does.

I'm a 3rd-year **BS Artificial Intelligence** student at **Dawood University of Engineering & Technology (DUET), Karachi**, and a **former Machine Learning intern at FlyRank AI**. My work is applied ML for problems I can see around me: load-shedding, informal recycling, flood and heat risk, and AI literacy for students who don't get much of it.

What I care about most is the gap between *"the number looks good"* and *"the number means something."* One of my papers is literally about that.  Recent proof: completed all Steps 00 to 21 of Pakistan's First FDE Hackathon (Stockroom Inventory MCP server, submitted 13 Dec 2026), NASA Space Apps 2026 Runners Up in Karachi, and an SSRN preprint on why model rankings flip.

---

## 🧭 The rule I work by

Every result in this profile carries an **evidence tag**, and every project says what it does **not** claim.

| Tag | What it means |
|---|---|
| ![Observed](https://img.shields.io/badge/OBSERVED-1B3A5C?style=flat-square) | Measured directly, on data I can name |
| ![Directional](https://img.shields.io/badge/DIRECTIONAL-E8A33D?style=flat-square) | Points a way, but the evidence is thin or unstable |
| ![Decision-support](https://img.shields.io/badge/DECISION--SUPPORT-5B7FA6?style=flat-square) | Useful for a human making a call, not for automating it |
| ![Not claimed](https://img.shields.io/badge/NOT%20CLAIMED-9AA0A6?style=flat-square) | Things I deliberately refuse to say the work proves |

---

## 🔬 Selected work

| Project | What it is | Result | Evidence | Not claimed |
|---|---|---|---|---|
| **[Stockroom Inventory (FDE Hackathon capstone)](https://github.com/maryamsohail32/learn-mcp)** | Multi-tenant inventory MCP server, all Steps 00 to 21 of Pakistan's First FDE Hackathon, submitted 13 Dec 2026. TypeScript, Cloudflare Workers, Better Auth, D1, Neon Postgres, pgvector, row-level security. [Demo video](https://youtu.be/QHe5g2zCYaI) · [Defence video](https://youtu.be/rMH5vS2AfRE) | Live-tested in Claude and ChatGPT; 22 step tags; 4 of 5 early users understood the value immediately | ![Observed](https://img.shields.io/badge/OBSERVED-1B3A5C?style=flat-square) | Production customers, live payments |
| **[Chest X-Ray CNN comparison](https://github.com/maryamsohail32/ChestXRay-CNN-Temporal-Analysis)** | Three CNNs compared on the real RSNA Pneumonia Detection dataset (26,684 X-rays). [Live app](https://chestxray-cnn-temporal-analysis-msa.streamlit.app/) | MobileNetV2: AUC **0.838**, pneumonia recall **0.85**, accuracy 0.70. The Deep CNN scored higher accuracy (0.791) but caught only **0.39** of pneumonia cases | ![Observed](https://img.shields.io/badge/OBSERVED-1B3A5C?style=flat-square) | Clinical usefulness |
| **[FlyRank content opportunity scoring](https://maryamsohail32.github.io/flyrank-ml-internship/)** | Internship capstone: end-to-end ML pipeline for ranking content refresh opportunities, deployed as a research write-up ([repo](https://github.com/maryamsohail32/flyrank-ml-internship)) | After a self-audit fixed a label artifact, Logistic Regression Precision@50 = **0.68** led Random Forest (**0.62**, corrected down from an inflated 0.76). Both models **underperformed the base rate** on the May holdout | ![Directional](https://img.shields.io/badge/DIRECTIONAL-E8A33D?style=flat-square) | Production-ready ranking, stability over time |
| **[KarachiWatts](https://github.com/maryamsohail32/KarachiWatts)** | Random Forest load-shedding predictor across 15 Karachi neighborhoods, with a bilingual Groq-powered chatbot on Streamlit. [Live app](https://karachiwatts-msa.streamlit.app) | R² **0.991**, MAE **0.26 h** on 16,440 records | ![Observed](https://img.shields.io/badge/OBSERVED-1B3A5C?style=flat-square) on **synthetic data** | Real-world forecast accuracy |
| **[Drift Watch](https://github.com/maryamsohail32/drift-watch)** | Autonomous MLOps sentinel that detects silent ML pipeline failures and generates remediation patches. Built solo for the IBM TechXchange Dev Day Hackathon | Working submission with demo video | Not benchmarked | Detection rates on real production pipelines |
| **[SkyGuard PK](https://github.com/maryamsohail32/skyguard-pk)** | Bilingual flood and heatwave risk tool using NASA POWER satellite data and a Random Forest classifier (IBM AI Builders Challenge) | Published tool with demo | Not benchmarked | Operational early-warning use |
| **[Samajh AI](https://github.com/maryamsohail32/samajh-ai)** | Bilingual AI-literacy tutor for underserved Pakistani students. React + Vite + Tailwind on Vercel with serverless API routes. [Live app](https://samajh-ai-two.vercel.app) | Deployed prototype | Not benchmarked | Learning-outcome impact |
| **[Shikayat Saathi](https://github.com/maryamsohail32/shikayat-saathi)** | LangGraph multi-agent complaint system: Urdu voice or text in, English/Urdu complaint letters and tickets out. Ashri Tech final project | 60/60 tests; 8-person voice test, all 8 tickets correct | ![Observed](https://img.shields.io/badge/OBSERVED-1B3A5C?style=flat-square) | Official filing or government integration |
| **[ATLAS (ATLAS-ML)](https://github.com/maryamsohail32/atlas-ml-cca)** | NASA Space Apps 2026, Challenge #09 Karachi, Binary Knights team. My part: data pipeline, EDA, tests, repo and web app. [Live demo](https://atlas-ml-cca.netlify.app) | **Runners Up**, NASA Space Apps 2026 Karachi | ![Observed](https://img.shields.io/badge/OBSERVED-1B3A5C?style=flat-square) | Beyond Runners Up in Challenge #09 Karachi |
| **[Pakistan AQI Predictor](https://github.com/maryamsohail32/pakistan-aqi-predictor)** | ANN course paper, unpublished, 4 authors. Labelled course paper, unpublished | My ANN model: MAE **30.3**, R² **0.79** | ![Observed](https://img.shields.io/badge/OBSERVED-1B3A5C?style=flat-square) | Published or peer-reviewed work |

<sub>Also built: [Al-Bayan](https://github.com/maryamsohail32/AlBayan) (bilingual Quranic study app, React/Flask), a [DistilBERT sentiment analyzer](https://github.com/maryamsohail32/sentiment-analyzer) (~91% on SST-2), and an interactive [Pakistan socioeconomic dashboard](https://github.com/maryamsohail32/pakistan-socioeconmic-dashboard) in Streamlit.</sub>

---

## 📄 Research

**[Accuracy is not Enough: Why Two "Good" Models Disagree on Which One is Best](https://papers.ssrn.com/abstract=7453339)** · SSRN preprint · September 2026

Which model "wins" depends on whether you rank by accuracy or by the recall of the class that matters. In pneumonia screening, those two rankings point in opposite directions.

**[Pakistan AQI Predictor](https://github.com/maryamsohail32/pakistan-aqi-predictor)** · ANN course paper, unpublished · 4 authors

My part: the ANN model and the Abstract/Methodology. My ANN model reached MAE **30.3**, R² **0.79**. Labelled course paper, unpublished — not peer-reviewed.

**RaahIQ** · Karachi public transit dataset · [Zenodo DOI 10.5281/zenodo.23638165](https://doi.org/10.5281/zenodo.23638165)

Contributor (feedback and verification, not co-author) to an open Karachi public transit dataset: 70 routes, 677 stops.

<details>
<summary><b>🪞 Things I got wrong, and fixed</b></summary>

<br/>

- **Synthetic data, impossible metric.** My first chest X-ray model reported AUC = 1.0 on synthetic data. I noticed the result was internally inconsistent, retrained on the real RSNA dataset, and the honest numbers are above.
- **A label flaw in my FlyRank pipeline.** I caught it in a self-audit, fixed the label artifact, and re-ran the evaluation.
- **An inflated model ranking, corrected.** Random Forest Precision@50 was corrected down from an inflated 0.76 to 0.62; Logistic Regression (0.68) led after the fix. I reported the correction instead of hiding it.

Finding your own mistakes is the skill. Publishing them is the habit.

</details>

---

## 🧑‍💼 Roles

- **FlyRank AI** — ML Intern, Jun to Sep 2026, plus the General AI Fluency track
- **AICP-DUET** — Human Resource Coordinator, 2026-27, 17-member core team
- **RaahIQ** — open transport dataset contributor (feedback and verification, not co-author; 70 Karachi routes, 677 stops, Zenodo)

---

## 🛠️ Toolkit

Only things I have actually shipped with.

<p>
<img src="https://img.shields.io/badge/Python-1B3A5C?style=flat-square&logo=python&logoColor=E8A33D" alt="Python"/>
<img src="https://img.shields.io/badge/TypeScript-1B3A5C?style=flat-square&logo=typescript&logoColor=E8A33D" alt="TypeScript"/>
<img src="https://img.shields.io/badge/Cloudflare%20Workers-1B3A5C?style=flat-square&logo=cloudflare&logoColor=E8A33D" alt="Cloudflare Workers"/>
<img src="https://img.shields.io/badge/LangGraph-1B3A5C?style=flat-square&logo=langgraph&logoColor=E8A33D" alt="LangGraph"/>
<img src="https://img.shields.io/badge/DuckDB-1B3A5C?style=flat-square&logo=duckdb&logoColor=E8A33D" alt="DuckDB"/>
<img src="https://img.shields.io/badge/scikit--learn-1B3A5C?style=flat-square&logo=scikitlearn&logoColor=E8A33D" alt="scikit-learn"/>
<img src="https://img.shields.io/badge/TensorFlow-1B3A5C?style=flat-square&logo=tensorflow&logoColor=E8A33D" alt="TensorFlow"/>
<img src="https://img.shields.io/badge/Keras-1B3A5C?style=flat-square&logo=keras&logoColor=E8A33D" alt="Keras"/>
<img src="https://img.shields.io/badge/Hugging%20Face-1B3A5C?style=flat-square&logo=huggingface&logoColor=E8A33D" alt="Hugging Face"/>
<img src="https://img.shields.io/badge/pandas-1B3A5C?style=flat-square&logo=pandas&logoColor=E8A33D" alt="pandas"/>
<img src="https://img.shields.io/badge/NumPy-1B3A5C?style=flat-square&logo=numpy&logoColor=E8A33D" alt="NumPy"/>
<img src="https://img.shields.io/badge/Streamlit-1B3A5C?style=flat-square&logo=streamlit&logoColor=E8A33D" alt="Streamlit"/>
<img src="https://img.shields.io/badge/Flask-1B3A5C?style=flat-square&logo=flask&logoColor=E8A33D" alt="Flask"/>
<img src="https://img.shields.io/badge/React-1B3A5C?style=flat-square&logo=react&logoColor=E8A33D" alt="React"/>
<img src="https://img.shields.io/badge/Vite-1B3A5C?style=flat-square&logo=vite&logoColor=E8A33D" alt="Vite"/>
<img src="https://img.shields.io/badge/Tailwind-1B3A5C?style=flat-square&logo=tailwindcss&logoColor=E8A33D" alt="Tailwind"/>
<img src="https://img.shields.io/badge/Supabase-1B3A5C?style=flat-square&logo=supabase&logoColor=E8A33D" alt="Supabase"/>
<img src="https://img.shields.io/badge/Vercel-1B3A5C?style=flat-square&logo=vercel&logoColor=E8A33D" alt="Vercel"/>
<img src="https://img.shields.io/badge/SQL-1B3A5C?style=flat-square&logo=sqlite&logoColor=E8A33D" alt="SQL"/>
<img src="https://img.shields.io/badge/Git-1B3A5C?style=flat-square&logo=git&logoColor=E8A33D" alt="Git"/>
<img src="https://img.shields.io/badge/pytest-1B3A5C?style=flat-square&logo=pytest&logoColor=E8A33D" alt="pytest"/>
</p>

**LLM work:** Model Context Protocol servers in TypeScript on Cloudflare Workers (FDE Hackathon capstone), LangGraph agents (Shikayat Saathi), Groq (LLM and Whisper), Claude API, RAG.

---

## 🏅 Recognition

- **Top scorer**, Skkillo × Sync Backend & AI Engineering Intern Challenge — interview stage, PKR 10,000 prize
- **NASA Space Apps 2026 Runners Up**, Karachi (ATLAS, Binary Knights, Challenge #09)
- **DUET position holder**, 1st and 2nd year, merit scholarship
- **FlyRank Bosnia Challenge** cleared (11 assignments plus capstone)
- **Python for AI**, Ashri Tech (NASTP), completed 2 Dec 2026
- **FlyRank Machine Learning track** completed through a deployed capstone (certificate issued Sep 2026)
- Competitor, **LangChain Mysteries @ PROCOM'26** (FAST NUCES)

## 📜 Certificates

- **~20 Anthropic Academy certificates**, including Building with the Claude API, Model Context Protocol (intro and advanced), Agent Skills, and Subagents
- **IBM** Introduction to Artificial Intelligence (98%)
- **Deloitte** Data Analytics Job Simulation
- **Microsoft 365 Copilot Masterclass**
- **Generative AI Tools and Frameworks** session (AIS, DUET)

---

## 🌱 Right now

- Looking for my next **ML / AI internship**
- Just completed Pakistan's First FDE Hackathon: all Steps 00 to 21, Stockroom Inventory MCP server submitted 13 Dec 2026
- Preparing **Kabaad AI**, a marketplace connecting scrap sellers with verified buyers in Karachi, for the Wafi Tameer Awards RoadShow

---

## 🤝 Let's talk

Open to **ML / AI internships**, research collaborations, and projects where the honest answer matters more than the impressive one.

**[Book a look at my portfolio →](https://maryamsohailahmed.vercel.app)** · [LinkedIn](https://www.linkedin.com/in/maryam-sohail-ahmed-685524341) · [Email](mailto:maryam786sohail@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=120&color=1B3A5C" width="100%" alt=""/>

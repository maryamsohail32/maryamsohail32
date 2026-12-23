<p align="center">
  <img src="assets/banner.svg" alt="Maryam Sohail Ahmed, ML systems and Urdu-first AI tools, Karachi" width="100%">
</p>

<p align="center">
  <a href="https://maryamsohailahmed.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0B2340?style=for-the-badge&logo=vercel&logoColor=2DD4BF" alt="Portfolio"></a>
  <a href="https://maryamsohailahmed.vercel.app/Maryam-Sohail-Ahmed-CV.pdf"><img src="https://img.shields.io/badge/Download_CV-0B2340?style=for-the-badge&logoColor=2DD4BF" alt="Download CV"></a>
  <a href="https://www.linkedin.com/in/maryam-sohail-ahmed-685524341"><img src="https://img.shields.io/badge/LinkedIn-0B2340?style=for-the-badge&logo=linkedin&logoColor=2DD4BF" alt="LinkedIn"></a>
  <a href="https://www.agensi.io/creators/maryam-sohail-ahmed"><img src="https://img.shields.io/badge/Agensi-0B2340?style=for-the-badge&logoColor=C4B5FD" alt="Agensi"></a>
  <a href="https://www.fiverr.com/maryamsohail32"><img src="https://img.shields.io/badge/Fiverr-0B2340?style=for-the-badge&logo=fiverr&logoColor=2DD4BF" alt="Fiverr"></a>
  <a href="mailto:maryam786sohail@gmail.com"><img src="https://img.shields.io/badge/Email-0B2340?style=for-the-badge&logo=gmail&logoColor=C4B5FD" alt="Email Maryam"></a>
</p>

## Maryam Sohail Ahmed

**I build ML systems that tell the truth about their numbers.**

AI/ML engineering student at Dawood University, Karachi. I ship Urdu-first AI tools, evaluate models honestly, and show the evidence with every claim: what was observed, what was not claimed, and where the system still fails.

**How to read my evidence labels:** Observed means measured, Directional means early signal, Not claimed means not proven yet.

<p align="center">
  <img src="assets/panel-proof.svg" alt="Proof: 60/60 Shikayat Saathi tests user-tested with 12 people, NASA Space Apps Runners Up Karachi with team credit, SSRN preprint not peer-reviewed, Skkillo top scorer 100/100" width="100%">
</p>

---

## 01 Selected work, strongest first

Three solo projects I built, plus one internship evaluation audit, with the evidence for each.

<p align="center">
  <img src="assets/panel-work.svg" alt="Featured work: Shikayat Saathi with Saathi Guide observed 60/60 not legal advice, Stockroom MCP observed Steps 00 to 21 not live payments, Al-Bayan observed live app not generative tafseer" width="100%">
</p>

### Shikayat Saathi with Saathi Guide

<p align="center">
  <img src="assets/shikayat-saathi.png" alt="Shikayat Saathi live app screenshot" width="720">
</p>

**Problem:** people face real issues but writing a formal Urdu complaint letter feels hard.

**My contribution:** LangGraph assistant with voice and text input, Saathi Guide step-by-step help, letters in Urdu script, Roman Urdu and English.

**OBSERVED:** 60/60 tests, user-tested with 12 people, live app.
**NOT CLAIMED:** writing help only, not legal advice, no official filing or government integration.

[Live demo](https://shikayat-saathi-msa.streamlit.app/) · [GitHub](https://github.com/maryamsohail32/shikayat-saathi)

### Stockroom Inventory MCP Server

<p align="center">
  <img src="assets/stockroom-crop.png" alt="Stockroom Inventory MCP Server low stock table" width="520">
</p>

**Problem:** small shops track stock by memory and reorder too late.

**My contribution:** MCP server across FDE Steps 00 to 21, inventory checks, low-stock alerts and draft purchase orders.

**OBSERVED:** Steps 00 to 21 submitted, demo recorded.
**NOT CLAIMED:** no live payments, orders need human approval.

[Demo video](https://youtu.be/QHe5g2zCYaI) · [GitHub](https://github.com/maryamsohail32/learn-mcp)

### Al-Bayan

<p align="center">
  <img src="assets/al-bayan.jpg" alt="Al-Bayan live app screenshot" width="720">
</p>

**Problem:** finding the right verse with its source takes time and trust.

**My contribution:** cited verse retrieval with Quran browser, topics and Namaz timings, sources shown with every answer.

**OBSERVED:** live app, citations shown with results.
**NOT CLAIMED:** retrieval only, not generative tafseer.

[Live demo](https://maryam-al-bayan.pages.dev/) · [GitHub](https://github.com/maryamsohail32/AlBayan)

### FlyRank Evaluation Audit

**Internship work, not a solo product.** During my FlyRank ML internship I audited my own content-opportunity scoring pipeline on 187,778 labelled pages and found a label artifact inflating the result.

**OBSERVED:** claimed Random Forest Precision@50 **0.76**, corrected Logistic Regression **0.68**, corrected Random Forest **0.62**, base rate **0.628**. On the unseen May 2026 holdout, LR **0.40** and RF **0.34**, both below the base rate.
**NOT CLAIMED:** not deployed, and the corrected split does not prove the model generalises.

[GitHub: flyrank-ml-internship](https://github.com/maryamsohail32/flyrank-ml-internship)

**Also built:** HireBrief (rule-based hiring plan builder), ATLAS (NASA Space Apps, team), Pakistan AQI Predictor (unpublished team course paper), KarachiWatts (synthetic data, labelled), Drift Watch, SkyGuard PK.

---

## 02 Mistakes I caught

<p align="center">
  <img src="assets/panel-mistakes.svg" alt="FlyRank Precision at 50: claimed Random Forest 0.76, corrected Logistic Regression 0.68, corrected Random Forest 0.62, base rate 0.628, unseen holdout below base rate" width="100%">
</p>

At FlyRank I caught a label artifact in my own pipeline. Random Forest Precision@50 was corrected from an inflated **0.76** to **0.62**. Logistic Regression led after the fix at **0.68**, against a base rate of **0.628**. On the unseen May 2026 holdout both models fell below the base rate, LR **0.40** and RF **0.34**, and I reported that too.

A corrected split still does not guarantee a model generalises, so I report the holdout honestly instead of stopping at the nicer number.

---

## 03 Journey

- **FlyRank AI, ML Intern, 1 Jul 2026 to 7 Sep 2026.** Client-level evaluation audit on 187,778 labelled pages, label artifact caught and corrected, holdout reported honestly. [Evidence: flyrank-ml-internship](https://github.com/maryamsohail32/flyrank-ml-internship)
- **Ashri Tech, AI Trainee, Python for AI, Sep 2026 to Dec 2026.** Shikayat Saathi with Saathi Guide as the final project. [Live demo](https://shikayat-saathi-msa.streamlit.app/) · [GitHub](https://github.com/maryamsohail32/shikayat-saathi)
- **AICP-DUET, HR Coordinator, since Nov 2026.** Coordinate the core team.
- **QARC Mentorship Program.** Selected, joining January 2027.

---

## 04 Publications and research

- **Accuracy is not Enough**, SSRN preprint, sole author, not peer-reviewed. Chest X-ray CNN comparison on RSNA data: the higher-accuracy model caught far fewer pneumonia cases.

  [![Read on SSRN](https://img.shields.io/badge/Read_on_SSRN-0B2340?style=for-the-badge&logoColor=2DD4BF)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7453339)
- **RaahIQ**, Karachi commute dataset. Feedback and verification contributor, not co-author.

  [![View on Zenodo](https://img.shields.io/badge/View_on_Zenodo-0B2340?style=for-the-badge&logo=zenodo&logoColor=C4B5FD)](https://doi.org/10.5281/zenodo.23638165)
- **Pakistan AQI Predictor**, unpublished team course paper, 4 authors.

---

## 05 Tools I have shipped with

**Languages:** Python, SQL, TypeScript, C++

**ML and data:** Pandas, NumPy, Scikit-learn, TensorFlow, Keras, DuckDB, leakage and validation audits

**LLM and agents:** LangGraph, LangChain, MCP, RAG, Groq LLM and Whisper, Claude API, Hugging Face

**Build and deploy:** Streamlit, Flask, React, Cloudflare Workers and Pages, Neon Postgres, Supabase, Vercel, Git, pytest

---

## 06 Contact

Open to ML internships and research collaborations.

[Portfolio](https://maryamsohailahmed.vercel.app/) · [Download CV](https://maryamsohailahmed.vercel.app/Maryam-Sohail-Ahmed-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/maryam-sohail-ahmed-685524341) · [Agensi](https://www.agensi.io/creators/maryam-sohail-ahmed) · [Fiverr](https://www.fiverr.com/maryamsohail32) · [maryam786sohail@gmail.com](mailto:maryam786sohail@gmail.com)

*Number wohi, jo saboot ke saath khara ho. The number that stands with its evidence.*

**MSA**

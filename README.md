<div align="center">

<!-- Header Banner (GitSkins-inspired dark aesthetic) -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=175&color=0:0d1117,50:111b2e,100:0d1117&text=SYAM%20SAI%20KRISHNA%20GALI&fontSize=38&fontColor=e6edf3&fontAlignY=38&desc=AI%2FML%20Engineer%20%E2%80%A2%20AI%20Security%20%E2%80%A2%20Computer%20Vision%20%E2%80%A2%20Full-Stack%20AI&descSize=16&descColor=58a6ff&descAlignY=60&stroke=30363d&strokeWidth=1" alt="Syam Sai Krishna Gali Header" />

<a href="https://github.com/syamchowdary47">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=15&duration=3000&pause=1200&color=58A6FF&center=true&vCenter=true&width=760&lines=Deterministic+Rules+%2B+ML+%2B+LLMs+%E2%80%94+no+wrapper+demos.;AI+threat+detection%2C+code+review%2C+vehicle+inspection+%26+CRM+systems.;B.Tech+AI+%26+ML+'26+%7C+2x+AI%2FML+Intern+%7C+Guntur%2C+India" alt="Typing headline" />
</a>

<br/>

<!-- High-Signal Proof Strip -->
<img src="https://img.shields.io/badge/B.Tech_AI_%26_ML-'26_R.V.R._%26_J.C.-0d1117?style=for-the-badge&logo=googlescholar&logoColor=58a6ff&labelColor=161b22" alt="Education" />
<img src="https://img.shields.io/badge/Internships-CODTECH_%26_SmartED-0d1117?style=for-the-badge&logo=briefcase&logoColor=3fb950&labelColor=161b22" alt="Internships" />
<img src="https://img.shields.io/badge/Automated_Tests-62_Verified_Passing-0d1117?style=for-the-badge&logo=pytest&logoColor=3fb950&labelColor=161b22" alt="Tests" />
<img src="https://img.shields.io/badge/SSC_%7C_Inter-99.5%25_%7C_90.6%25-0d1117?style=for-the-badge&logo=target&logoColor=f0883e&labelColor=161b22" alt="Academics" />

<br/><br/>

<a href="https://www.linkedin.com/in/syamsai-krishna-29960b2b4">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:galisyamsai@gmail.com">
  <img src="https://img.shields.io/badge/Email-galisyamsai%40gmail.com-161b22?style=flat-square&logo=gmail&logoColor=ea4335" alt="Email" />
</a>
<a href="https://github.com/syamchowdary47?tab=repositories">
  <img src="https://img.shields.io/badge/Repositories-Browse_Code-161b22?style=flat-square&logo=github&logoColor=e6edf3" alt="Repositories" />
</a>

</div>

---

### What I Actually Build

Most AI projects stop at a prompt wrapper. I build **measurable, auditable systems** where deterministic engineering catches what models miss:

- **AI Cybersecurity & SOC Platforms** — hybrid detection combining sliding-window rules, supervised ML (`Random Forest`, `XGBoost`), unsupervised anomaly models (`Isolation Forest`, `PyTorch Autoencoder`), and `TreeSHAP` explanations over Zeek/Suricata telemetry.
- **Automated Code Review & Security Scanners** — deterministic AST complexity/OWASP/secret scanning paired with Gemini semantic review, unified diff patches, and `SARIF v2.1.0` CI reporting.
- **End-to-End Full-Stack AI Products** — async FastAPI and Next.js 14 systems backed by database migrations, RBAC, audit trails, PDF reporting, and real automated test suites (not screenshots).

---

### Selected Projects & Proof

| Project | What It Does | Core Stack | Verifiable Proof | Status |
| :--- | :--- | :--- | :--- | :---: |
| **[AI-Powered Cybersecurity Threat Detection & SOC Monitoring Platform](https://github.com/syamchowdary47/Sentinel-AI)** | Normalizes security logs, detects multi-stage attacks mapped to MITRE ATT&CK, correlates incidents & provides grounded RAG triage | `FastAPI` `React` `PostgreSQL` `PyTorch` `XGBoost` | Live repo — local v2 adds PyTorch Autoencoder, TreeSHAP & Zeek/Suricata (`26/26` tests documented, `vite build` 0 errors) | ![Live](https://img.shields.io/badge/Live-v1_Public-3fb950?style=flat-square) |
| **Real-Time Network Flow Threat Detection & Risk Scoring Engine** | Streams network flow telemetry, runs sliding-window behavioral rules + ML anomaly detection & computes transparent 0–100 risk scores | `FastAPI` `PostgreSQL` `Redis` `React` `Docker` | Complete backend/ML/frontend architecture with WebSocket live dashboard & 5 pytest modules | ![Local](https://img.shields.io/badge/Local-82%25_Prototype-8b949e?style=flat-square) |
| **Automated Code Review & Security Bug Detection System** | Combines deterministic Python AST analysis (complexity, secret leaks, OWASP rules) with Gemini semantic review & automated diff patches | `Python` `AST` `Gemini API` `FastAPI` `SARIF` | **`16/16` pytest passed in 1.66s**; CLI + web dashboard + SARIF v2.1.0 CI output | ![Ready](https://img.shields.io/badge/Ready-95%25_Publishing-58a6ff?style=flat-square) |
| **AI-Powered Vehicle Damage Detection & Insurance Inspection Platform** | Guides 6-angle exterior vehicle capture, manages claim review lifecycle & generates ReportLab PDF inspection certificates | `FastAPI` `React 19` `OpenCV` `PyTorch` | **`20/20` backend pytest passed**; leak-free 814-image / 9,046-bbox split audited (`Faster R-CNN` training pending) | ![Training](https://img.shields.io/badge/ML_Training-Pending-8b949e?style=flat-square) |
| **AI-Powered Real Estate CRM & Lead Qualification Platform** | Multi-tenant SaaS CRM with explainable 0–100 lead scoring, grounded RAG brochure chat, WhatsApp/Razorpay adapters & DPDP Act 2023 compliance | `Next.js 14` `TypeScript` `SQLite/PG` `Gemini` | `tsc --noEmit` 0 errors; `31/31` staging & `18/18` lifecycle tests documented | ![Staging](https://img.shields.io/badge/Staging-85%25-d29922?style=flat-square) |

<sub>*Status labels reflect actual repo verification — no inflated claims, no placeholder metrics.*</sub>

---

### Engineering Standards

```text
[01] No silent mocks         -> Synthetic/demo data is explicitly flagged (e.g. is_simulated=True).
[02] Security by default     -> Secret scans, JTI token revocation, RBAC, .env.example hygiene.
[03] Leak-free evaluation    -> Stratified splits, dHash duplicate checks, SHA-256 model integrity.
[04] Verifiable delivery     -> Automated pytest / TypeScript checks before calling anything "done".
```

---

### Experience & Credentials

| Period | Role / Program | Organization | Concrete Output |
| :--- | :--- | :--- | :--- |
| **Jan – Feb 2025** | Machine Learning Intern *(Certified)* | **CODTECH IT Solutions** | Cross-validated Scikit-learn pipelines, TensorFlow/Keras CNN image classifier, TF-IDF NLP sentiment pipeline |
| **Jun – Aug 2024** | AI Intern | **SmartED Innovations** | Real-time MediaPipe hand-tracking gesture classifier + intent bots (Botpress, Microsoft Bot Framework) |
| **2022 – 2026** | B.Tech — AI & Machine Learning | **R.V.R. & J.C. College of Engineering** | Coursework: ML, Deep Learning, NLP, Computer Vision, DSA, DBMS |
| **Prior** | Intermediate & SSC | **Oxford VIT (90.6%) • St. Mary's (99.5%)** | Consistent academic execution before specializing in AI systems |

<sub>Also certified: **Java Developer Intern** — CODTECH IT Solutions (2025)</sub>

---

### Core Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,ts,js,java,c,cpp&theme=dark&perline=6" alt="Languages" />
<br/>
<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv,fastapi,react,nextjs,tailwind&theme=dark&perline=8" alt="AI and Web" />
<br/>
<img src="https://skillicons.dev/icons?i=postgres,sqlite,redis,docker,git,githubactions,linux,vite&theme=dark&perline=8" alt="Infra and DevOps" />

</div>

---

### GitHub Telemetry

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=syamchowdary47&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=3fb950&text_color=c9d1d9&ring_color=58a6ff" alt="GitHub Stats" />
<img height="165" src="https://github-readme-streak-stats.herokuapp.com/?user=syamchowdary47&hide_border=true&background=0d1117&ring=58a6ff&fire=3fb950&currStreakLabel=58a6ff&sideLabels=c9d1d9&currStreakNum=e6edf3&sideNums=e6edf3&dates=8b949e" alt="GitHub Streak" />

</div>

<details>
<summary><b>📊 Expand top languages & contribution activity graph</b></summary>
<br/>
<div align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=syamchowdary47&layout=compact&langs_count=8&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9" alt="Top Languages" />
  <br/><br/>
  <img width="96%" src="https://github-readme-activity-graph.vercel.app/graph?username=syamchowdary47&bg_color=0d1117&color=58a6ff&line=58a6ff&point=3fb950&area=true&area_color=1f6feb&hide_border=true" alt="Contribution Graph" />
</div>
</details>

---

<div align="center">

<sub>Open to **AI/ML Engineer**, **Applied AI**, and **AI Security** roles · Guntur, India (Remote-friendly)</sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=80&section=footer&color=0:0d1117,50:111b2e,100:0d1117" alt="Footer" />

</div>

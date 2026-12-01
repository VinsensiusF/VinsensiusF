<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Vinsensius Ferdinando, Full-Stack Software Engineer, Co-Founder, Applied AI"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vinsensius-ferdinando"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:vinsensius@student.ie.edu"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Based_in-Madrid,_Spain-30363d?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Madrid, Spain"/>
  <img src="https://img.shields.io/badge/Open_to-EU_|_US_|_Asia-238636?style=for-the-badge" alt="Open to EU, US, Asia"/>
</p>

<br/>

## About

Full-stack software engineer and co-founder with experience delivering **0-to-1 products and enterprise platforms**, from launching a startup's first product to rolling out a centralized applicant tracking system across a $3.8B retail group. I pair a strong foundation in web architecture, relational databases and cloud infrastructure with hands-on work in **applied AI and machine learning**, and I have a growing focus on **cybersecurity and blockchain**.

> I build systems where deterministic code handles what must be exact, AI handles what requires language, and people stay in control of the decisions that matter.

<br/>

## Featured Projects

<p align="center">
  <a href="https://github.com/VinsensiusF/TOKYO"><img src="./assets/card-tokyo.svg" width="49%" alt="TOKYO: Private AI Personal Assistant"/></a>
  <a href="https://github.com/VinsensiusF/aulaele-lingua-llm"><img src="./assets/card-aulaele.svg" width="49%" alt="AulaELE: AI Spanish Learning Platform"/></a>
</p>
<p align="center">
  <a href="https://github.com/VinsensiusF/tablesense"><img src="./assets/card-tablesense.svg" width="49%" alt="TableSense: Offline-First Restaurant POS"/></a>
  <a href="https://github.com/VinsensiusF/complaint-triage-copilot"><img src="./assets/card-complaint.svg" width="49%" alt="Complaint Triage Copilot: Human-in-the-Loop NLP for Banking"/></a>
</p>

<details>
<summary><b>TOKYO</b>: technical highlights</summary>

<br/>

- Local LLM (Qwen 2.5 via Ollama) with tool calling for Google Calendar, Gmail (read-only), weather and web search
- Speech-to-text and text-to-speech pipeline (faster-whisper, Piper) with automatic language detection
- Schedule answers computed deterministically in **~0.1 s**; 3B and 7B models benchmarked for speed and quality
- Security by design: owner confirmation for calendar changes, phishing warnings, password lockout and activity log
- ~170 automated tests with CI; containerized deployment with HTTPS

</details>

<details>
<summary><b>AulaELE</b>: technical highlights</summary>

<br/>

- 21 course units, graded readings, 8 AI role-play scenarios and a DELE A2 mock exam with AI marking
- Cost-efficient architecture: only open-ended speaking and writing tasks call the LLM; everything else runs client-side, local-first
- Spaced repetition, pronunciation checking and a real-time multiplayer quiz
- **WCAG 2.1 AA** accessibility enforced in CI across 15 pages

</details>

<details>
<summary><b>TableSense</b>: technical highlights</summary>

<br/>

- Branch-to-HQ synchronization through a transactional outbox and idempotent upserts, with no duplicate records
- Margin analytics and loss-prevention alerts on voids, refunds, discounts and cash discrepancies
- AI operations assistant (Claude, read-only tool use) for sales, inventory and staff queries, plus daily briefings
- QRIS payments, QR table ordering, kitchen display, reservations and thermal printing
- **135 automated tests** plus an end-to-end suite; containerized deployment with HTTPS and nightly backups

</details>

<details>
<summary><b>Complaint Triage Copilot</b>: technical highlights</summary>

<br/>

| Capability | Method | Result |
|:--|:--|:--|
| Routing | TF-IDF + logistic regression | **85.8%** accuracy, macro-F1 0.85 (baseline 25.4%) |
| Auto-routing | Confidence threshold 0.55 | **88%** of cases at 90.6% accuracy |
| Case retrieval | Sentence-BERT + FAISS | Same-issue P@5 0.382 (random 0.044) |
| Reply drafting | LLM grounded in retrieved cases | **78–81%** sendable after light edits |
| Quality control | LLM judge validated against human labels | Every reply approved by a human |

</details>

<br/>

## Professional Experience

#### Co-Founder & Lead Software Engineer | [Invique](https://invique.co.id/)
<sub>JUL 2025 – JAN 2026 &nbsp;|&nbsp; JAKARTA, INDONESIA</sub>

Digital wedding invitation platform for Indonesian couples, with browser-based invitations, RSVP, guest personalization, digital gift envelopes, livestreaming and a self-service editing dashboard.

- Designed and built the full-stack architecture from zero, taking the product to commercial launch in **7 months**
- Engineered scalable schemas and high-throughput APIs delivering invitations in **under one second** at peak load
- Delivered the core modules that enabled immediate client onboarding

![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

#### Full-Stack Developer Intern | PT Erajaya Swasembada Tbk
<sub>SEP 2024 – DEC 2024 &nbsp;|&nbsp; JAKARTA, INDONESIA</sub>

Member of the engineering team that delivered [Erajaya Careers](https://career.erajaya.com/), the group's centralized Applicant Tracking System.

- Contributed to the ATS rollout, completed in **4 months**, standardizing hiring operations across the group
- Integrated HR system **adopted by 100% of subsidiaries**
- Restructured relational database schemas to remove redundancy and improve stability for recruiters

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

#### Full-Stack Developer | Unimate.id (EdTech)
<sub>JAN 2024 – JUL 2024 &nbsp;|&nbsp; JAKARTA, INDONESIA</sub>

- Built a full-scale Learning Management System within a **6-month** deadline
- Integrated course commerce, live sessions, an exam engine and secure content delivery
- Ran bi-weekly Agile/Scrum sprints, meeting **100% of product milestones** on schedule

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

<br/>

## Research

#### Kubernetes Multi-Tenancy | Universitas Indonesia
<sub>2025 &nbsp;|&nbsp; SUBMITTED TO IEEE TRANSACTIONS ON PARALLEL AND DISTRIBUTED SYSTEMS (TPDS)</sub>

Empirical research on **multi-tenancy isolation in Kubernetes**, evaluating approaches for securely sharing a single cluster across tenants. Adopted as the foundation for follow-up PPM-framework studies.

- [hierarchical-namespace-controller-trial](https://github.com/K8s-Multitenancy/hierarchical-namespace-controller-trial): experimental setup using Hierarchical Namespaces (HNC)
- [app](https://github.com/K8s-Multitenancy/app): workload application deployed for the experiments

<br/>

## Tech Stack

| | |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![HTMX](https://img.shields.io/badge/HTMX-3366CC?style=flat-square&logo=htmx&logoColor=white) |
| **Backend** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![REST](https://img.shields.io/badge/REST_APIs-555555?style=flat-square) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) |
| **AI / ML** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) |
| **Cloud & DevOps** | ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) |
| **Testing** | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) |

<br/>

## Education

| | |
|:--|:--|
| **IE University**, School of Science and Technology <br/><sub>Master in Computer Science and Business Technology</sub><br/><sub>IE High Potential Student Award, IE Asia Pacific Scholarship</sub> | <sub>Madrid, Spain</sub><br/>**Expected Jul 2027** |
| **Universitas Indonesia** <br/><sub>Bachelor of Information Systems</sub> | <sub>Jakarta, Indonesia</sub><br/>**Jul 2025** |
| **Bangkit Academy** by Google, GoTo and Traveloka <br/><sub>Cloud Computing path, 500+ hours</sub> | <sub>Indonesia</sub><br/>**2024** |

<br/>

<p align="center">
  <sub>Indonesian (native) &nbsp;|&nbsp; English (proficient) &nbsp;|&nbsp; Spanish (basic)</sub>
</p>

<p align="center">
  Open to Full-Stack and Product Engineering opportunities.<br/>
  <a href="https://www.linkedin.com/in/vinsensius-ferdinando">LinkedIn</a> &nbsp;|&nbsp; <a href="mailto:vinsensius@student.ie.edu">Email</a>
</p>

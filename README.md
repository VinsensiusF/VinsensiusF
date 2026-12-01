<div align="center">
# Vinsensius Ferdinando
 
**Full-Stack Software Engineer · Co-Founder · Applied AI**
MSc Computer Science & Business Technology, IE University (Madrid)
 
<a href="https://www.linkedin.com/in/vinsensius-ferdinando"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:vinsensius@student.ie.edu"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
<img src="https://img.shields.io/badge/Madrid,_Spain-555555?style=flat-square&logo=googlemaps&logoColor=white" alt="Madrid, Spain"/>
 
</div>
---
 
## Summary
 
Full-stack software engineer and co-founder with experience delivering **0-to-1 products and enterprise platforms**, from launching a startup's first product to rolling out a centralized applicant tracking system across a $3.8B retail group. I combine a strong foundation in web architecture, relational databases and cloud infrastructure with hands-on work in **applied AI and machine learning**, and I have a growing focus on **cybersecurity and blockchain**.
 
I build systems where deterministic code handles what must be exact, AI handles what requires language, and people stay in control of decisions that matter.
 
**Currently:** MSc candidate at IE University · Open to Full-Stack and Product Engineering roles in Europe, the US and Asia.
 
---
 
## Professional Experience
 
### Co-Founder & Lead Software Engineer · [Invique](https://invique.co.id/)
*Jul 2025 – Jan 2026 · Jakarta, Indonesia*
 
Digital wedding invitation platform for Indonesian couples, with browser-based invitations, RSVP, guest personalization, digital gift envelopes, livestreaming and a self-service editing dashboard.
 
- Designed and built the full-stack architecture from zero, taking the product to commercial launch in **7 months**
- Engineered scalable schemas and high-throughput APIs delivering invitations in **under one second** at peak load
- Delivered the core modules that enabled immediate client onboarding and first revenue
**Stack:** Express.js, React.js, PostgreSQL
 
### Full-Stack Developer Intern · PT Erajaya Swasembada Tbk
*Sep 2024 – Dec 2024 · Jakarta, Indonesia*
 
Member of the engineering team that delivered **[Erajaya Careers](https://career.erajaya.com/)**, the group's centralized Applicant Tracking System.
 
- Contributed to the ATS rollout, completed in **4 months**, standardizing hiring operations across the group
- Integrated HR system **adopted by 100% of subsidiaries**
- Restructured relational database schemas to remove redundancy and improve stability for recruiters
**Stack:** Next.js, React.js, PostgreSQL
 
### Full-Stack Developer · Unimate.id (EdTech)
*Jan 2024 – Jul 2024 · Jakarta, Indonesia*
 
- Built a full-scale Learning Management System within a **6-month** deadline
- Integrated course commerce, live sessions, an exam engine and secure content delivery
- Ran bi-weekly Agile/Scrum sprints, meeting **100% of product milestones** on schedule
**Stack:** Java, Spring Boot, React.js
 
---
 
## Research
 
### Kubernetes Multi-Tenancy · Universitas Indonesia (2025)
 
Empirical research on **multi-tenancy isolation in Kubernetes**, evaluating approaches for securely sharing a single cluster across tenants. Submitted to **IEEE Transactions on Parallel and Distributed Systems (TPDS)** and adopted as the foundation for follow-up PPM-framework studies.
 
- [hierarchical-namespace-controller-trial](https://github.com/K8s-Multitenancy/hierarchical-namespace-controller-trial): experimental setup using Hierarchical Namespaces (HNC)
- [app](https://github.com/K8s-Multitenancy/app): workload application deployed for the experiments
**Stack:** Kubernetes, HNC, Google Cloud Platform
 
---
 
## Selected Projects
 
### [TOKYO](https://github.com/VinsensiusF/TOKYO): Private AI Personal Assistant
 
Privacy-first, self-hosted assistant that manages calendar and email and responds by voice in English, Indonesian and Spanish, without sending personal data to a cloud AI.
 
- Local LLM (Qwen 2.5 via Ollama) with tool calling for Google Calendar, Gmail (read-only), weather and web search
- Speech-to-text and text-to-speech pipeline (faster-whisper, Piper) with automatic language detection
- Schedule answers computed deterministically in **~0.1 s**; 3B vs 7B models benchmarked for speed and quality
- Security by design: owner confirmation for calendar changes, phishing warnings, password lockout, activity log
- ~170 automated tests with CI; containerized deployment with HTTPS
**Stack:** Python, Ollama, faster-whisper, Piper, Streamlit, Telegram Bot API, Google APIs, Docker
 
### [AulaELE](https://github.com/VinsensiusF/aulaele-lingua-llm): AI-Powered Spanish Learning Platform
 
Open-source platform covering CEFR A1 to DELE A2, with AI conversation tutoring, real-life role-plays and timed exam simulations.
 
- 21 course units, graded readings, 8 AI role-play scenarios and a DELE A2 mock exam with AI marking
- Cost-efficient architecture: only open-ended speaking and writing tasks call the LLM; everything else runs client-side, local-first
- Spaced repetition, pronunciation checking and a real-time multiplayer quiz
- **WCAG 2.1 AA** accessibility enforced in CI across 15 pages
**Stack:** Next.js, React, TypeScript, Tailwind CSS, Supabase, Gemini API, Vitest, Playwright
 
### [TableSense](https://github.com/VinsensiusF/tablesense): Offline-First Restaurant POS
 
AI-assisted point-of-sale system for multi-branch restaurants, designed to keep operating through internet outages.
 
- Branch-to-HQ synchronization via transactional outbox and idempotent upserts, with no duplicate records
- Margin analytics and loss-prevention alerts on voids, refunds, discounts and cash discrepancies
- AI operations assistant (Claude, read-only tool use) for sales, inventory and staff queries plus daily briefings
- QRIS payments, QR table ordering, kitchen display, reservations and thermal printing
- **135 automated tests** plus end-to-end suite; containerized deployment with HTTPS and nightly backups
**Stack:** Python, FastAPI, SQLModel, PostgreSQL, SQLite, HTMX, Anthropic API, Docker
 
### [Complaint Triage Copilot](https://github.com/VinsensiusF/complaint-triage-copilot): Human-in-the-Loop NLP for Banking
 
AI system that routes, researches and drafts replies to customer complaints, evaluated on **19,533** public CFPB cases.
 
| Capability | Method | Result |
|---|---|---|
| Routing | TF-IDF + logistic regression | **85.8%** accuracy, macro-F1 0.85 (baseline 25.4%) |
| Auto-routing | Confidence threshold 0.55 | **88%** of cases at 90.6% accuracy |
| Case retrieval | Sentence-BERT + FAISS | Same-issue P@5 0.382 (random 0.044) |
| Reply drafting | LLM, grounded in retrieved cases | **78–81%** sendable after light edits |
| Quality control | LLM judge, validated against human labels | Every reply approved by a human |
 
**Stack:** Python, scikit-learn, gensim, FAISS, Sentence-BERT, OpenAI API
 
<!-- ADD MORE PROJECTS HERE, following the same structure:
### [Project Name](https://github.com/VinsensiusF/REPO): Short Descriptor
One-sentence summary of the problem and solution.
- Key technical decision
- Key feature
- Measurable result
**Stack:** ...
-->
 
---
 
## Technical Skills
 
| Area | Technologies |
|---|---|
| **Languages** | Python, Java, TypeScript, JavaScript (ES6+), SQL |
| **Frontend** | React.js, Next.js, Tailwind CSS, HTMX |
| **Backend** | Spring Boot, Express.js, FastAPI, REST APIs |
| **Data** | PostgreSQL, SQLite, Supabase, SQLAlchemy |
| **AI / ML** | scikit-learn, NLP, RAG (FAISS, Sentence-BERT), LLM integration (OpenAI, Claude, Gemini), local LLMs (Ollama) |
| **Cloud & DevOps** | Kubernetes, Google Cloud Platform, Docker, GitHub Actions, Vercel |
| **Testing** | pytest, Vitest, Playwright |
| **Practices** | Full-stack architecture, Agile/Scrum, CI/CD, accessibility (WCAG) |
 
---
 
## Education
 
**IE University, School of Science and Technology**, Madrid, Spain
Master in Computer Science and Business Technology · *Expected Jul 2027*
IE High Potential Student Award · IE Asia Pacific Scholarship
 
**Universitas Indonesia**, Jakarta, Indonesia
Bachelor of Information Systems · *Jul 2025*
 
**Bangkit Academy** (Google, GoTo, Traveloka) · Cloud Computing path, 500+ hours · *2024*
 
---
 
<div align="center">
**Languages:** Indonesian (native) · English (proficient) · Spanish (basic)
 
Open to Full-Stack and Product Engineering opportunities. Feel free to reach out via [LinkedIn](https://www.linkedin.com/in/vinsensius-ferdinando) or [email](mailto:vinsensius@student.ie.edu).
 
</div>
 

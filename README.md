# Harshini B

**Applied AI & Software Engineering | AI & Data Science Graduate, 2026**

I build practical software across applied AI, accessible technology, and full-stack engineering. I care about reliable implementation: clear data boundaries, testable components, reproducible setup, and honest documentation of what a project does—and does not do.

[Portfolio](https://harshini-portfoliotech.vercel.app) · [LinkedIn](https://www.linkedin.com/in/harshini-b-95a08b28b) · [GitHub](https://github.com/Harsha05-17)

[![Mindscribe CI](https://github.com/Harsha05-17/Mindscribe/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Harsha05-17/Mindscribe/actions/workflows/ci.yml) [![Mindscribe CodeQL](https://github.com/Harsha05-17/Mindscribe/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/Harsha05-17/Mindscribe/actions/workflows/codeql.yml) [![Portfolio CI](https://github.com/Harsha05-17/portfolio/actions/workflows/ci.yml/badge.svg?branch=update)](https://github.com/Harsha05-17/portfolio/actions/workflows/ci.yml) [![Portfolio CodeQL](https://github.com/Harsha05-17/portfolio/actions/workflows/codeql.yml/badge.svg?branch=update)](https://github.com/Harsha05-17/portfolio/actions/workflows/codeql.yml) [![Faculty Module CI](https://github.com/Harsha05-17/faculty_module/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Harsha05-17/faculty_module/actions/workflows/ci.yml) [![Faculty Module CodeQL](https://github.com/Harsha05-17/faculty_module/actions/workflows/codeql.yml/badge.svg?branch=master)](https://github.com/Harsha05-17/faculty_module/actions/workflows/codeql.yml) [![Verse Hub CI](https://github.com/Harsha05-17/verse-hub-main/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Harsha05-17/verse-hub-main/actions/workflows/ci.yml) [![Verse Hub CodeQL](https://github.com/Harsha05-17/verse-hub-main/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/Harsha05-17/verse-hub-main/actions/workflows/codeql.yml) [![Verse Hub Dependency Audit](https://github.com/Harsha05-17/verse-hub-main/actions/workflows/dependency-audit.yml/badge.svg?branch=main)](https://github.com/Harsha05-17/verse-hub-main/actions/workflows/dependency-audit.yml) [![Portfolio High-Severity Audit](https://github.com/Harsha05-17/portfolio/actions/workflows/dependency-audit.yml/badge.svg?branch=update)](https://github.com/Harsha05-17/portfolio/actions/workflows/dependency-audit.yml)

---

## Featured work

### [Mindscribe](https://github.com/Harsha05-17/Mindscribe)
**Accessible communication prototype · TypeScript · React · Browser APIs**

An early-stage browser application exploring user-controlled assistive communication, with local speech controls and explicit data boundaries.

- Editable phrase-board composition, browser speech synthesis, and configurable speech rate/pitch.
- Local notes and speech preferences with defensive parsing and guarded browser-storage access.
- Local image preview with MIME-type and file-size validation.
- Adjustable speech rate and pitch, persisted locally with defensive parsing and safe defaults.
- 20 Node.js regression tests covering storage, parsing, image metadata, and speech-preference persistence.
- CI, dependency auditing, and CodeQL workflows.

[Source code](https://github.com/Harsha05-17/Mindscribe) · [Architecture and data boundaries](https://github.com/Harsha05-17/Mindscribe/blob/main/docs/ARCHITECTURE.md)

**Scope and limitations:** This prototype does not decode EEG signals, interpret images, infer emotions, provide medical advice, or contact emergency services. Notes and speech preferences remain in browser localStorage; they are not encrypted or synchronised. Speech synthesis uses the browser/OS voice engine.

### [Personal portfolio](https://github.com/Harsha05-17/portfolio)
**React · TypeScript · Vite**

A personal portfolio application presenting my background, projects, and technical interests. The repository includes automated CI and CodeQL checks.

### [Faculty Module](https://github.com/Harsha05-17/faculty_module)
**Next.js · React · Flask**

A faculty lifecycle dashboard prototype with a small Flask API example. The API currently serves demonstration metrics rather than live institutional records.

### [Verse Hub](https://github.com/Harsha05-17/verse-hub-main)
**React · TypeScript**

A React and TypeScript application prototype using synthetic demonstration data, with a separately testable Flask API example.

- Password hashing, JWT-protected endpoints, and server-controlled role assignment.
- Attendance and feedback endpoints scoped to the authenticated account.
- Request validation, backend regression tests, CI, and CodeQL analysis.

**Scope:** This remains a prototype, not a production identity service. It is not approved for real institutional records; rate limiting, token revocation, account recovery, and a full authorization review remain outstanding.

### [Cloud & AI Assignment](https://github.com/Harsha05-17/Cloud-AI-Assignment)
Technical learning notes covering cloud fundamentals, IAM/RBAC, prompt engineering, and AI compliance.

---

## Technical toolkit

| Area | Technologies and concepts |
|---|---|
| Languages | Python, Java, SQL, JavaScript, TypeScript |
| Applied AI | Machine learning, deep learning, computer vision, LLM applications, embeddings, RAG, retrieval evaluation |
| Backend | FastAPI, Flask, REST APIs, Node.js |
| Frontend | React, Next.js, Vite |
| Data | PostgreSQL, MongoDB |
| Engineering tools | Git, GitHub Actions, Docker, automated testing, CodeQL |

## Engineering principles

- **Evidence over claims:** document implemented behaviour, limitations, and test coverage.
- **Security by default:** keep credentials out of source control and minimise sensitive-data handling.
- **Maintainability:** favour typed interfaces, small changes, reproducible setup, and useful tests.
- **Responsible AI:** make data flow, model boundaries, and failure modes understandable.

## Current technical interests

Local-first RAG systems, hybrid retrieval, reranking, evaluation, AI agents, tool calling, and privacy-conscious AI application design.

---

*Project maturity varies. Prototypes and learning repositories are labelled as such and should not be interpreted as production deployments.*

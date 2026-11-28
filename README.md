# 🔐 ECDAT
### Cryptographic Discovery & Analysis Tool

**Smart India Hackathon 2026 | SIH26164 | NTRO | Team HackOrbit**

<p align="center">
  A Defensive Cybersecurity Prototype for Cryptographic Asset Discovery, Risk Assessment, CBOM Generation and Post-Quantum Cryptography Readiness.
</p>

---

## 📌 Overview

ECDAT (Cryptographic Discovery & Analysis Tool) is a defensive cybersecurity software prototype designed to improve visibility into cryptographic assets used across software applications and source-code environments.

Modern applications depend on cryptographic algorithms, libraries, protocols and configurations. However, identifying where these mechanisms are used, understanding their security characteristics and assessing their long-term cryptographic risks can be challenging.

ECDAT addresses this challenge through a structured discovery and analysis workflow.

The platform analyses supported source-code and configuration files, identifies potential cryptographic references, organises discovered assets into an inventory, evaluates risk factors and provides recommendations to support Post-Quantum Cryptography (PQC) migration planning.

The project focuses on making cryptographic usage more visible, understandable and manageable.

## 🎯 Problem Statement

**SIH26164 – National Technical Research Organisation (NTRO)**

**Domain:** Blockchain & Cybersecurity

Organisations may lack a centralised understanding of:

- Which cryptographic algorithms are used across their applications.
- Where cryptographic libraries and API references exist.
- Whether legacy or potentially weak algorithms remain in use.
- Which applications depend on quantum-vulnerable public-key cryptography.
- How cryptographic dependencies affect migration planning.
- Which cryptographic assets should receive attention first.

Without sufficient visibility, cryptographic modernisation and Post-Quantum Cryptography preparation become difficult.

ECDAT explores a structured approach to addressing these challenges.

## 💡 Proposed Solution

ECDAT provides a browser-based workspace for discovering and analysing cryptographic references in supported software artefacts.

Its analysis workflow includes:

1. Source-code and configuration file ingestion.
2. Heuristic cryptographic pattern and API detection.
3. Algorithm and cryptographic library identification.
4. Source-location and code-context extraction.
5. Cryptographic asset inventory.
6. Multi-factor risk assessment.
7. Migration priority analysis.
8. CBOM prototype generation.
9. Post-Quantum Cryptography migration recommendations.
10. JSON, CSV and report generation.

The core browser-based analysis runs locally. An optional Python API is also provided for local integrations.

---

## 🚀 Key Features

### 1. Cryptographic Asset Discovery

Identifies potential cryptographic references in supported source files and configuration formats.

Detection categories include:

- RSA
- ECDSA
- ECDH
- ECC
- Diffie-Hellman
- AES
- DES and 3DES
- SHA families
- MD5
- HMAC
- PBKDF2
- bcrypt
- scrypt
- Argon2
- TLS and SSL
- OpenSSL
- Bouncy Castle
- libsodium
- Python cryptography
- Java Cryptography Architecture (JCA)

Supported file extensions include common Python, JavaScript, TypeScript, Java, C, C++, Go, Rust, PHP, C#, JSON, YAML, TOML, INI, XML and certificate-related files.

**Detection is heuristic and based on patterns and API references. It is not complete semantic or runtime analysis.**

### 2. Cryptographic Inventory

Organises discovered cryptographic artefacts into a searchable inventory.

The available data model includes:

- Algorithm and variant.
- Cryptographic primitive.
- Usage category.
- Library information.
- Source file and line number.
- Programming language.
- Application and environment.
- Detection confidence.
- Dependencies.
- Risk score and classification.
- Migration recommendation.

### 3. Cryptographic Bill of Materials (CBOM)

Generates a structured prototype cryptographic inventory.

The project includes:

- Structured JSON CBOM output.
- CSV inventory export.
- Component-level findings.
- Algorithm information.
- Source-location information.
- Risk and analysis metadata.

The output is an ECDAT-specific prototype format and is not a claim of formal CBOM standards conformance.

### 4. Multi-Factor Risk Assessment

ECDAT implements a deterministic risk-scoring model.

The model considers:

| Factor | Purpose |
|---|---|
| Quantum vulnerability | Cryptographic exposure category |
| Strength | Strength-related contribution |
| Criticality | Application importance |
| Data lifetime | How long protected data needs confidentiality |
| Exposure | Exposure assumptions |
| Migration complexity | Estimated transition difficulty |

Risk score bands:

| Score | Classification |
|---|---|
| 0–30 | LOW |
| 31–55 | MEDIUM |
| 56–75 | HIGH |
| 76–100 | CRITICAL |

The model is an illustrative prototype scoring system. Its inputs and weights require organisational calibration before operational use.

### 5. Post-Quantum Cryptography Readiness

ECDAT includes migration-planning recommendations for cryptographic assets that may require attention as organisations prepare for quantum-resistant cryptography.

The recommendation engine includes references to:

- **ML-KEM:** Key encapsulation.
- **ML-DSA:** Digital signatures.
- **SLH-DSA:** Hash-based digital signatures.

It also includes hybrid migration suggestions and a Mosca-style planning comparison involving:

- Protected-data lifetime.
- Migration time.
- Configurable threat horizon.

This is a planning scenario, not a prediction of when a cryptographically relevant quantum computer will exist.

### 6. Migration Priorities and Roadmap

Provides a separate deterministic priority score based on risk and other migration-related factors.

The application includes priority and roadmap views to help organise cryptographic assets for review and future migration planning.

### 7. Reports and Exports

The application supports:

- JSON exports.
- CSV exports.
- Executive and technical report views.
- Cryptographic inventory review.
- Risk analysis and migration planning.

### 8. Local Analysis and Privacy

The static browser application processes uploaded source content locally in browser memory.

The project does not require a remote analysis server for its core frontend workflow.

Do not upload source files containing real passwords, private keys, access tokens or other sensitive material to an untrusted environment.

---

## 🖥️ Application Modules

| Module | Purpose |
|---|---|
| Dashboard | Overview of analysis results |
| Discovery | Source-code and configuration analysis |
| Inventory | Browse identified cryptographic assets |
| CBOM | Structured cryptographic inventory |
| Risk Analysis | Review risk scores and contributing factors |
| Applications | Review application-level findings |
| Priorities | Migration prioritisation |
| Roadmap | Phased migration planning |
| Reports | Generate analysis reports |
| Methodology | Review detection methodology and limitations |

---

## 🏗️ Technology Stack

### Frontend

- React 18
- TypeScript
- Vite
- Lucide React
- Recharts
- JSZip

### Backend

- Python
- FastAPI
- Uvicorn
- Pydantic

### Testing

- Vitest
- Python unittest

### CI/CD

- GitHub Actions
- GitHub Pages

---

## 🔄 System Workflow

```mermaid
flowchart TD
    A["Source Code / Configuration Files / ZIP"] --> B["Local File Processing"]
    B --> C["Cryptographic Pattern & API Detection"]
    C --> D["Asset Identification"]
    D --> E["Cryptographic Inventory"]
    E --> F["Multi-Factor Risk Assessment"]
    F --> G["Dependency & Priority Analysis"]
    G --> H["CBOM Prototype Generation"]
    G --> I["PQC Migration Recommendations"]
    H --> J["JSON / CSV Exports"]
    I --> K["Migration Roadmap"]
    J --> L["Reports"]
    K --> L
```

## 🧩 Repository Structure

```text
ECDAT/
│
├── .github/
│   └── workflows/
│       ├── deploy.yml
│       └── test.yml
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── services/
│   │   └── engines.py
│   └── tests/
│
├── public/
│
├── scripts/
│
├── src/
│   ├── components/
│   ├── data/
│   ├── services/
│   │   ├── analysis.ts
│   │   └── analysis.test.ts
│   ├── types/
│   ├── App.tsx
│   ├── main.tsx
│   └── styles.css
│
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── vitest.config.ts
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js 20 or later.
- npm.
- Python 3.10 or later, only for the optional backend.

### 1. Clone the Repository

```bash
git clone https://github.com/Lesslie-Newbigin/ECDAT.git
cd ECDAT
```

### 2. Start the Application

The project provides a one-command launcher:

```bash
npm start
```

The launcher installs JavaScript dependencies when necessary, starts the local Vite development server and opens the default browser.

Alternatively:

```bash
npm install
npm run dev
```

Open the local address printed by Vite.

### Windows PowerShell

If PowerShell blocks the npm.ps1 shim, use:

```powershell
npm.cmd start
```

---

## 🐍 Optional Python Backend

The frontend analysis engine works without Python.

To run the optional FastAPI service:

### 1. Create a virtual environment

```bash
python -m venv backend/.venv
```

### 2. Activate the environment

Windows PowerShell:

```powershell
backend\.venv\Scripts\Activate.ps1
```

Linux / macOS:

```bash
source backend/.venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r backend/requirements.txt
```

### 4. Start the API

```bash
cd backend
python -m uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

API endpoints:

| Endpoint | Purpose |
|---|---|
| `/api/health` | Health check |
| `/api/analyze` | Analyse submitted source files |
| `/docs` | Interactive API documentation |

The optional API is intended for local integrations and is not required for GitHub Pages deployment.

---

## 🧪 Testing and Validation

Frontend tests:

```bash
npm test
```

Production build:

```bash
npm run build
```

Python backend tests:

```bash
python -m unittest discover -s backend/tests -v
```

GitHub Actions includes separate workflows for frontend testing, production builds and Python backend tests.

Actual test results should be taken from the relevant GitHub Actions run rather than assumed from the presence of a workflow.

---

## 🌐 GitHub Pages Deployment

ECDAT includes a GitHub Actions deployment workflow.

To enable deployment:

1. Push the repository to the `main` branch.
2. Open repository Settings.
3. Select Pages.
4. Set the publishing source to **GitHub Actions**.
5. Push changes or manually trigger the deployment workflow.

The Vite configuration uses the repository name as the base path during GitHub Actions builds.

Expected deployment pattern:

```text
https://Lesslie-Newbigin.github.io/ECDAT/
```

The actual URL depends on the repository name, account and successful deployment.

GitHub Pages serves the static frontend; it does not host the optional FastAPI backend.

---

## 🔬 Methodology and Limitations

ECDAT uses heuristic pattern and API matching to identify potential cryptographic references.

Important limitations:

- Detection is not exhaustive.
- False positives and missed findings are possible.
- Runtime-generated cryptographic operations may not be identified.
- Indirect dependencies are not comprehensively analysed.
- Binary artefacts are not comprehensively analysed.
- Risk scores are illustrative and depend on configured assumptions.
- CBOM output is a prototype format, not a conformance certification.
- PQC recommendations require engineering and compatibility review.
- Automatic cryptographic migration is not provided.

The project should be treated as a defensive research and development prototype, not a certified enterprise cryptographic audit solution.

---

## 🛡️ Security Considerations

- Use only source files you are authorised to analyse.
- Avoid uploading real credentials, private keys or secrets.
- Protect exported reports and analysis results.
- Review findings before making security decisions.
- Validate migration recommendations against official cryptographic standards.
- Treat heuristic findings as leads requiring verification.

---

## 🗺️ Future Development

Potential future development areas include:

- Expanded cryptographic language and API coverage.
- Improved semantic and dependency analysis.
- More detailed certificate and protocol inspection.
- Standards-aligned CBOM interoperability.
- Improved cryptographic library version identification.
- Configurable risk assessment policies.
- Enhanced PQC migration planning.
- Additional validation against real-world codebases.
- Expanded automated test coverage.

These are development directions, not claims of completed functionality.

---

## 👥 Team and Project Information

**Project:** ECDAT – Cryptographic Discovery & Analysis Tool

**Hackathon:** Smart India Hackathon 2026

**Problem Statement:** SIH26164

**Organisation:** National Technical Research Organisation (NTRO)

**Team:** HackOrbit

**Project Domain:** Blockchain & Cybersecurity

**Developer:** Lesslie Newbigin

---

## 📜 Disclaimer

ECDAT is a defensive cybersecurity prototype intended for authorised cryptographic asset discovery and analysis.

Its findings are based on heuristic detection and illustrative risk models. They do not guarantee complete cryptographic discovery, formal compliance, production readiness or safe automatic migration.

Post-Quantum Cryptography recommendations are intended to support planning and require independent technical validation.

---

## 🌟 Project Vision

**Discover cryptography. Understand risk. Build cryptographic visibility. Prepare for the future.**

ECDAT explores how structured cryptographic discovery and analysis can help organisations understand their cryptographic dependencies and prepare for evolving cybersecurity requirements.

<!-- cinematic-vfx-2026:begin -->
<p align="center"><img src="./readme-vfx/cinematic-2026.svg" width="100%" alt="Project-specific animated artwork" /></p>

## The file vault

> **Use only files you own or are authorized to process.** The project focuses on supported encrypted containers and user-supplied credentials.

**Reading guide:** file handling and supported formats are documented below, followed by configuration and security notes.

<!-- cinematic-vfx-2026:end -->


<div align="center">

# ⚡ CRYPTZERO

### `SECURE FILE ANALYSIS • ENCRYPTION DETECTION • DECRYPTION`

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=00F7FF&center=true&vCenter=true&width=750&lines=LOCAL-FIRST+FILE+UNLOCKING+PLATFORM;ENCRYPTION+CONTAINER+DETECTION;SECURE+DECRYPTION+WORKFLOWS;PRIVACY-FOCUSED+FILE+PROCESSING" alt="Typing SVG" />

<br/>

![Security](https://img.shields.io/badge/FOCUS-File%20Security-00F7FF?style=for-the-badge)
![Platform](https://img.shields.io/badge/PLATFORM-Local--First-8A2BE2?style=for-the-badge)
![Python](https://img.shields.io/badge/PYTHON-Compatible-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/DOCKER-Supported-2496ED?style=for-the-badge&logo=docker&logoColor=white)

<br/>

**A security-focused file unlocking platform built for controlled, local-first file analysis and supported decryption workflows.**

</div>

---

## 🧬 01 | SYSTEM OVERVIEW

**CRYPTZERO** is a local-first, security-focused file unlocking platform.

It allows users to upload files, identify their formats and encryption containers, provide the required password or key, and execute a real decryption workflow when the format and installed dependencies are supported.

The platform emphasizes secure file handling, dependency-aware processing, temporary job isolation, and honest reporting of unsupported formats.

### ⚡ Core Capabilities

| Capability | Description |
|:---|:---|
| 📦 Archive Processing | ZIP and 7Z encrypted archive handling |
| 📄 PDF Processing | Password detection and supported decryption |
| 🔍 Format Detection | File format and encryption-container identification |
| 🔐 Key-Based Processing | Password/key input for supported workflows |
| 🛡️ Secure Handling | Isolated temporary job directories |
| 🗄️ Job Management | SQLite-based job metadata |
| 📊 Administration | Admin dashboard |
| 🐳 Containerization | Docker support for web, worker, and Redis |

---

## 🛰️ 02 | FEATURE MATRIX

<table>
<tr>
<td width="50%">

### 🔐 File Security
- Encrypted ZIP archive handling
- Encrypted 7Z archive handling
- PDF password detection
- Supported PDF decryption
- Office ZIP-based document detection and handling when a compatible backend is present

</td>
<td width="50%">

### ⚙️ Processing Engine
- Real decryption workflows
- Dependency-aware capabilities
- Unsupported-format reporting
- Temporary job isolation
- Automatic cleanup
- Job metadata tracking

</td>
</tr>
<tr>
<td width="50%">

### 🛡️ Security Controls
- Password and key storage avoidance
- Isolated upload directories
- Path traversal safeguards
- ZIP-slip protection
- Temporary-file cleanup

</td>
<td width="50%">

### 🖥️ Deployment
- Windows-friendly local setup
- Local application on port `1630`
- SQLite metadata storage
- Admin dashboard
- Docker web, worker, and Redis support

</td>
</tr>
</table>

---

## 📂 03 | SUPPORTED FORMATS

CRYPTZERO identifies and processes supported file formats according to available libraries and installed tools.

| Format | Detection / Handling |
|:---|:---|
| ZIP | Encrypted archive handling |
| 7Z | Encrypted archive handling |
| PDF | Password-protected documents when supported by the installed library |
| Office Documents | ZIP-based documents when a compatible backend is present |
| GPG / PGP | Detection when the required tool is installed |
| age | Detection when the required tool is installed |
| Unknown Formats | Reported as unsupported or unknown |

<blockquote>
⚠️ <b>Compatibility Notice</b><br/>
Detection does not guarantee successful decryption. Actual processing depends on the format, encryption method, available libraries, and installed external tools. Unsupported formats are reported honestly.
</blockquote>

---

## 🏗️ 04 | SYSTEM ARCHITECTURE

```mermaid
flowchart TD
    A["👤 User"] --> B["🌐 CRYPTZERO Web Interface"]
    B --> C["📤 File Upload API"]
    C --> D["🔍 Format & Encryption Analysis"]
    D --> E["🗂️ Isolated Job Directory"]
    E --> F["🔐 Password / Key Input"]
    F --> G["⚙️ Decryption Workflow"]
    G --> H{"Supported?"}
    H -->|Yes| I["📄 Decrypted Output"]
    H -->|No| J["⚠️ Unsupported / Dependency Error"]
    I --> K["📥 Secure Download"]
    J --> L["📊 Job Status"]
    K --> L
    L --> M["🗄️ SQLite Job Metadata"]
    M --> N["🧹 Temporary File Cleanup"]
```

---

## 🚀 05 | QUICK START — WINDOWS

### Requirements

- Python installed
- PowerShell
- Project dependencies from `requirements.txt`

### Step 1 — Open project directory

Open PowerShell inside the CRYPTZERO project folder.

### Step 2 — Create virtual environment

```powershell
python -m venv venv
```

### Step 3 — Activate environment

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 4 — Install dependencies

```powershell
pip install -r requirements.txt
```

### Step 5 — Configure environment

Copy `.env.example` to `.env` and adjust the configuration values if needed.

### Step 6 — Start CRYPTZERO

```powershell
python run.py
```

### Step 7 — Open the application

<div align="center">

### 🌐 LOCAL ACCESS

[http://127.0.0.1:1630](http://127.0.0.1:1630)

</div>

---

## 🔌 06 | API REFERENCE

CRYPTZERO exposes API endpoints for file uploads, analysis, unlocking, job tracking, downloads, deletion, format discovery, and application capabilities.

| Method | Endpoint | Purpose |
|:---:|:---|:---|
| `POST` | `/api/files/upload` | Upload a file |
| `POST` | `/api/files/analyze` | Analyze file format and encryption |
| `POST` | `/api/files/unlock` | Start supported unlocking workflow |
| `GET` | `/api/jobs/<job_id>` | Retrieve job information |
| `GET` | `/api/jobs/<job_id>/progress` | Retrieve job progress |
| `GET` | `/api/jobs/<job_id>/download` | Download job output |
| `DELETE` | `/api/jobs/<job_id>` | Delete a job |
| `GET` | `/api/formats` | List supported formats |
| `GET` | `/api/health` | Application health check |
| `GET` | `/api/capabilities` | Discover available capabilities |

---

## 🛡️ 07 | SECURITY ARCHITECTURE

Security and privacy are core design considerations in CRYPTZERO.

### 🔐 Password & Key Protection

- Passwords and keys are not stored in the database.
- Decrypted file contents are not stored in the database.
- Sensitive processing data is handled through the file-processing workflow.

### 📁 Temporary File Isolation

- Uploaded files are placed in isolated job folders.
- Temporary job directories are used for processing.
- Temporary files are cleaned automatically.

### 🧱 File-System Protection

- Path traversal safeguards are enforced.
- ZIP-slip protections are enforced.
- File processing is organized around isolated job directories.

### 🔍 Honest Processing

CRYPTZERO distinguishes between supported and unsupported operations. A detected format is not automatically treated as successfully decryptable.

---

## 🐳 08 | DOCKER DEPLOYMENT

CRYPTZERO supports Docker deployment with separate services for:

- Web application
- Background worker
- Redis

### Build and start

```bash
docker-compose up --build
```

This starts the configured Docker Compose services.

---

## 🧪 09 | TESTING

Run the project test suite using:

```bash
pytest
```

Testing should be performed after installation and before deployment changes.

---

## 🏭 10 | PRODUCTION DEPLOYMENT

CRYPTZERO is designed as a local-first secure application.

For production-style serving:

| Environment | Recommended Server |
|:---|:---|
| Linux | Gunicorn |
| Windows | Waitress |

**Important:** The Flask development server is not used for production deployment.

---

## 🔄 11 | PROCESSING LIFECYCLE

```mermaid
stateDiagram-v2
    [*] --> Upload
    Upload --> Analysis
    Analysis --> FormatDetected
    FormatDetected --> DependencyCheck
    DependencyCheck --> Ready: Supported
    DependencyCheck --> Unsupported: Not Supported
    Ready --> Unlocking
    Unlocking --> Completed: Success
    Unlocking --> Failed: Error
    Completed --> Cleanup
    Failed --> Cleanup
    Unsupported --> Cleanup
    Cleanup --> [*]
```

---

## 📡 12 | PROJECT PRINCIPLES

| Principle | Implementation |
|:---|:---|
| Local-First | Designed for local application use |
| Privacy-Focused | No passwords, keys, or decrypted content stored in the database |
| Isolation | Separate temporary job directories |
| Reliability | Dependency-aware processing |
| Transparency | Honest unsupported-format reporting |
| Security | Path traversal and ZIP-slip safeguards |
| Maintainability | API-based application structure |

---

## ⚠️ 13 | IMPORTANT NOTES

- Successful decryption depends on the correct password/key and supported encryption format.
- Some PDF operations depend on the installed library.
- Office document handling requires a compatible backend.
- GPG/PGP and age detection require the relevant external tool.
- Unknown and unsupported formats are reported rather than falsely marked as decrypted.
- Local-first design does not automatically guarantee security when exposed to an untrusted network. Deployment access controls and network restrictions should be configured appropriately.

---

## 🎯 14 | PROJECT SUMMARY

<div align="center">

### CRYPTZERO — SECURE FILE PROCESSING

**DETECT → ANALYZE → VERIFY SUPPORT → DECRYPT → DOWNLOAD → CLEANUP**

A local-first file unlocking platform focused on secure processing, transparent compatibility, and controlled decryption workflows.

<br/>

![Local First](https://img.shields.io/badge/Architecture-Local--First-00F7FF?style=flat-square)
![File Security](https://img.shields.io/badge/Focus-File%20Security-8A2BE2?style=flat-square)
![Docker](https://img.shields.io/badge/Deployment-Docker-2496ED?style=flat-square)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:050A18,50:111B3D,100:00F7FF&height=3&section=footer" width="100%"/>

### ⚡ CRYPTZERO

`SECURITY • PRIVACY • CONTROL • TRANSPARENCY`

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=14&pause=1500&color=00F7FF&center=true&vCenter=true&width=550&lines=PROCESS+SECURELY.;DETECT+HONESTLY.;PROTECT+YOUR+DATA." alt="Footer Typing SVG"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00F7FF,50:111B3D,100:050A18&height=100&section=footer" width="100%"/>

</div>

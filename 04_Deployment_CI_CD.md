# 4. ⚙️ Deployment und Reproduzierbarkeit

## 4.1. Erklärung des Deployment-Prozesses

### 4.1.1. Bestandteile der CI/CD-Pipeline
* Trigger-Mechanismus
* Erstellung einer **SBOM**
* **SAST, SCA** und **Secret Scan**
* Build und Container-Build
* **Image Signing**
* **Quality Gate** mit Abbruch-Bedingungen
* Deployment des Container-Images in Kubernetes

### 4.1.2. Kubernetes Security (Least Privilege)
* Verwendung eines eigenen Namespace
* Minimaler Service Account
* Security Context (z.B. `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, etc.)
* Network Policy

## 4.2. Reproduzierbarkeit
* Erläuterung des **Makefile** und der Befehle

### 4.2.1. Struktur des Repository

#### 4.2.1.1. Frontend-Verzeichnis (`/frontend/`)
     `/api/v1/auth/`
        `├── login`
        `├── logout`
        `├── refresh`
        `└── session`
    `/api/v1/users/`
        `├── register`
        `├── profile`
        `├── password-reset`
        `└── delete`
    `/api/v1/vaults/`
        `├── list`
        `├── create`
        `├── update`
        `└── delete`
    `/api/v1/entries/`
        `├── create`
        `├── read`
        `├── update`
        `└── delete`
    `/api/v1/mfa/`
        `├── enable`
        `├── disable`
        `└── verify`

#### 4.2.1.2. Backend-Verzeichnis (`/backend/`)
    `/api/v1/auth/`
        `├── login`
        `├── logout`
        `├── refresh`
        `└── session`
    `/api/v1/users/`
        `├── register`
        `├── profile`
        `├── password-reset`
        `└── delete`
    `/api/v1/vaults/`
        `├── list`
        `├── create`
        `├── update`
        `└── delete`
    `/api/v1/entries/`
        `├── create`
        `├── read`
        `├── update`
        `└── delete`
    `/api/v1/mfa/`
        `├── enable`
        `├── disable`
        `└── verify`

#### 4.2.1.3. Infrastruktur, Pipeline und Artefakte
    `/api/v1/auth/`
        `├── login`
        `├── logout`
        `├── refresh`
        `└── session`
    `/api/v1/users/`
        `├── register`
        `├── profile`
        `├── password-reset`
        `└── delete`
    `/api/v1/vaults/`
        `├── list`
        `├── create`
        `├── update`
        `└── delete`
    `/api/v1/entries/`
        `├── create`
        `├── read`
        `├── update`
        `└── delete`
    `/api/v1/mfa/`
        `├── enable`
        `├── disable`
        `└── verify`
* **Root-Dateien:** `VERSION.txt`, `README.md`, `Makefile`
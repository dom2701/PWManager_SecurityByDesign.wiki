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
* Quellcode der Node.js-Anwendung
    * `/frontend/src/`: Hauptquellcode (z.B. Komponenten, Views, Redux-Store)
    * `/frontend/tests/`: Unit- und E2E-Tests
    * `/frontend/Dockerfile`: Konfiguration für den Container-Build
    * `/frontend/package.json`: Abhängigkeiten und Skripte

#### 4.2.1.2. Backend-Verzeichnis (`/backend/`)
* Quellcode der Go-Anwendung
    * `/backend/cmd/`: Hauptprogramm-Dateien (main)
    * `/backend/internal/`: Interne Pakete (Business-Logik, Datenbank-Anbindung)
    * `/backend/pkg/`: Wiederverwendbare externe Pakete
    * `/backend/Dockerfile`: Konfiguration für den Container-Build
    * `/backend/go.mod`, `/backend/go.sum`: Abhängigkeitsverwaltung

#### 4.2.1.3. Infrastruktur, Pipeline und Artefakte
* `/infrastructure/`: Manifeste und Helm-Charts für Kubernetes (`k8s/`)
* `/pipeline/`: Konfiguration der CI/CD-Pipeline
* `/evidence/`: Berichte der Pipeline-Runs
    * `/evidence/run/`: Run-Logs der Pipeline
    * `/evidence/sast/`: SAST-Berichte aller Runs
    * `/evidence/sbom/`: SBOM-Berichte aller Runs
    * `/evidence/secrets/`: Secret-Berichte aller Runs
    * `/evidence/signing/`: Signing/Verify-Berichte aller Runs
* **Root-Dateien:** `VERSION.txt`, `README.md`, `Makefile`
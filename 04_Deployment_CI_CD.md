# 4. ⚙️ Deployment und Reproduzierbarkeit

## 4.1. Erklärung des Deployment-Prozesses

### 4.1.1. Bestandteile der CI/CD-Pipeline
#### 4.1.1.1 Trigger-Mechanismus
Die CI/CD-Pipeline wird automatisch bei den folgenden Events ausgelöst:
> <img width="164" height="211" alt="image" src="https://github.com/user-attachments/assets/8ac8dbf8-2f0c-4e59-8c67-f66084698cb2" />
* Push-Events auf die Branches `main` oder `develop`
* Pull-Request für die Branches `main` oder `develop`

---
#### 4.1.1.2 Erstellung einer SBOM

---
#### 4.1.1.3 SAST, SCA und Secret Scan
SAST (Static Application Security Testing)
* **Backend**: `gosec` (Go Security Checker)
<img width="676" height="69" alt="image" src="https://github.com/user-attachments/assets/4b171908-e162-4ad6-b1e7-e2ed12c0e9c6" />

--- 
SCA (Software Composition Analysis)
* **Trivy** scannt Abhängigkeiten auf Schwachstellen:
<img width="676" height="127" alt="image" src="https://github.com/user-attachments/assets/c969ec02-6c6c-4e81-a741-828b50ad3bc8" />

---
Code Quality/Linting:
* **Backend:** `golangci-lint` für statische Codeanalyse
* **Frontend:** `npm run lint` für JavaScript/TypeScript

---

#### 4.1.1.4 Build und Container-Build
**Backend Build:**
Multi-stage Dockerfile:
> <img width="696" height="153" alt="image" src="https://github.com/user-attachments/assets/9e27b639-c909-4126-9588-fb44faa57648" />
* Build-Stage: Kompilierung des Go-Backends
* Runtime-Stage: Schlankes Alpine-Image mit nur dem Binary
* Security-Features: Non-root User (`appuser`), Minimales Base-Image, Healthcheck integriert

---
**Container Registry:**
> <img width="696" height="77" alt="image" src="https://github.com/user-attachments/assets/add9b264-9c71-44f0-929d-b47a73554d44" />
* Ziel: GitHub Container Registry (ghcr.io)

---
#### 4.1.1.5 Image Signing

--- 
#### 4.1.1.6 Quality Gate mit Abbruch-Bedingungen
Die Pipeline implementiert ein gestaffeltes Dependency-Modell:
> <img width="696" height="57" alt="image" src="https://github.com/user-attachments/assets/5e4c7fb1-7cab-4bee-bb25-0604b6c79616" />
**Abbruch-Bedingungen:**

* Wenn Backend- oder Frontend-Tests fehlschlagen, werden Security-Scans nicht ausgeführt
* Lint-Fehler führen zum Pipeline-Abbruch
* Security-Scans verwenden SARIF-Upload, aber keine harten Fehlschläge (-no-fail bei gosec)

---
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
```
frontend/
├── public/                                     📦 STATISCHE ASSETS
│   └── index.html                              • HTML Entry Point
│
├── src/                                        💻 HAUPTANWENDUNGSCODE
│   │
│   ├── components/                             🧩 UI-KOMPONENTEN
│   │   ├── auth/                               🔐 Authentifizierung
│   │   │   ├── AuthHeader.jsx                  • Header für Auth-Seiten
│   │   │   ├── AuthLayout.tsx                  • Layout für Login/Register
│   │   │   ├── LoginForm.tsx                   • Email + Passwort Input
│   │   │   └── RegisterForm.tsx                • Registrierungs-Formular
│   │   │
│   │   ├── layout/                             🎨 Seitenstruktur
│   │   │   ├── Footer.jsx                      • App-Footer
│   │   │   ├── LayoutWrapper.tsx               • Haupt-Layout Wrapper
│   │   │   └── Navbar.jsx                      • Navigationsleiste
│   │   │
│   │   ├── ui/                                 ✨ Generische Komponenten
│   │   │   ├── AuthButtons.tsx                 • Login/Logout Buttons
│   │   │   └── ThemeToggle.jsx                 • Dark/Light Mode
│   │   │
│   │   ├── CreateVaultModal.jsx                • Tresor erstellen Dialog
│   │   ├── MFADisableModal.jsx                 • MFA deaktivieren Dialog
│   │   ├── MFASetupModal.jsx                   • TOTP Setup Dialog
│   │   ├── ProtectedRoute.jsx                  • Route-Schutz für Auth
│   │   └── VaultEntryModal.jsx                 • Passwort-Eintrag Dialog
│   │
│   ├── context/                                🌍 GLOBALER STATE
│   │   └── AutoLogoutContext.jsx               • Auto-Logout nach 15 Min
│   │
│   ├── hooks/                                  🪝 CUSTOM LOGIC
│   │   ├── useAudit.js                         • Audit-Logs Daten
│   │   ├── useAutoLogout.js                    • Inaktivitäts-Timer
│   │   ├── useCrypto.js                        • AES-256 Verschlüsselung
│   │   ├── useLocalStorage.js                  • Browser Storage
│   │   ├── useMFA.js                           • MFA Setup/Verify
│   │   ├── useSession.js                       • Session Management
│   │   └── useVault.js                         • Tresor CRUD
│   │
│   ├── pages/                                  📄 SEITEN (ROUTES)
│   │   ├── Audit/                              📊 Audit-Logs
│   │   │   └── AuditPage.jsx                   • Aktions-Historie
│   │   │
│   │   ├── Auth/                               🔐 Authentifizierung
│   │   │   ├── ForgotPasswordPage.jsx          • Passwort zurücksetzen
│   │   │   ├── LoginPage.jsx                   • Login mit Email/Passwort
│   │   │   └── RegisterPage.jsx                • Neues Konto erstellen
│   │   │
│   │   ├── Dashboard/                          🏠 Startseite
│   │   │   └── DashboardPage.jsx               • Überblick & Statistiken
│   │   │
│   │   ├── Settings/                           ⚙️ Benutzereinstellungen
│   │   │   └── SettingsPage.jsx                • Profil, Passwort ändern, MFA
│   │   │
│   │   └── Vault/                              🔒 Tresore
│   │       └── VaultPage.jsx                   • Tresore verwalten
│   │
│   ├── services/                               🔌 API & LOGIK
│   │   ├── api/                                🌐 HTTP-Client
│   │   │   ├── client.js                       • Axios Konfiguration
│   │   │   └── endpoints.js                    • API-URLs
│   │   │
│   │   └── auth/                               🔑 Auth-Services
│   │       └── index.js                        • Login, Register, etc.
│   │
│   ├── types/                                  📝 TYPEN
│   │   └── auth.ts                             • TypeScript Definitionen
│   │
│   ├── utils/                                  🛠️ HELFER
│   │   ├── constants.js                        • App-Konstanten
│   │   ├── crypto.js                           • AES-256 Functions
│   │   ├── errors.js                           • Error-Handler
│   │   ├── formatters.js                       • Formatierung (Datum, etc)
│   │   ├── masterPassword.js                   • Passwort-Validierung
│   │   ├── security.js                         • XSS, CSRF Protection
│   │   └── validators.js                       • Input-Validierung
│   │
│   ├── App.jsx                                 🎯 Root Component
│   ├── index.css                               🎨 Globale Styles
│   └── main.jsx                                🚀 Entry Point
│
├── .env.local                                  🔒 UMGEBUNG (PRIVAT)
├── .env.example                                📋 Env Template
├── .gitignore                                  🚫 Git Ignore
├── eslint.config.js                            ✅ Code-Qualität
├── index.html                                  📄 HTML Shell
├── package.json                                📦 Dependencies
├── package-lock.json                           🔒 Lock File
├── postcss.config.js                           💅 CSS Processing
├── tailwind.config.js                          🎨 Tailwind Config
├── vite.config.js                              ⚡ Build Tool
└── README.md                                   📚 Dokumentation
```

#### 4.2.1.2. Backend-Verzeichnis (`/backend/`)
```
backend/
├── cmd/                                        🚀 ENTRY POINTS
│   ├── api/                                    🌐 API Server
│   │   └── main.go                             • Server Startup (Port 8080)
│   │
│   └── migrate/                                🗄️ Datenbank Migration
│       └── main.go                             • Migration Tool (up/down/force)
│
├── internal/                                   🔒 PRIVATE CODE
│   │
│   ├── auth/                                   🔐 Authentifizierung
│   │   └── session.go                          • Session Manager + Redis Store
│   │
│   ├── config/                                 ⚙️ Konfiguration
│   │   └── config.go                           • Config Loader + Env Parser
│   │
│   ├── handlers/                               🎯 HTTP Handler
│   │   ├── auth_handler.go                     • Login, Register, MFA, Password
│   │   ├── vault_handler.go                    • CRUD für Tresore
│   │   ├── entry_handler.go                    • CRUD für Einträge
│   │   └── audit_handler.go                    • Audit-Log Endpoints
│   │
│   ├── middleware/                             🔄 HTTP Middleware
│   │   ├── auth.go                             • JWT/Session Validierung
│   │   ├── cors.go                             • CORS Policy
│   │   └── logging.go                          • Request/Response Logging
│   │
│   ├── models/                                 📝 Datenstrukturen
│   │   ├── user.go                             • User + Auth Models
│   │   ├── vault.go                            • Vault Model
│   │   ├── vault_entry.go                      • Vault Entry Model
│   │   ├── mfa.go                              • MFA + TOTP Models
│   │   └── audit.go                            • Audit Log Model
│   │
│   ├── repository/                             💾 Datenzugriff
│   │   ├── user_repo.go                        • User DB Operations
│   │   ├── vault_repo.go                       • Vault DB Operations
│   │   ├── entry_repo.go                       • Entry DB Operations
│   │   ├── mfa_repo.go                         • MFA DB Operations
│   │   └── audit_repo.go                       • Audit DB Operations
│   │
│   └── (no direct /internal files)
│
├── pkg/                                        📦 REUSABLE PACKAGES
│   └── crypto/                                 🔐 Verschlüsselung
│       ├── aes.go                              • AES-256-GCM Encryption
│       └── argon2.go                           • Argon2id Password Hashing
│
├── migrations/                                 🗄️ DATABASE SCHEMA
│   ├── 000001_create_users.up.sql              • Users Tabelle
│   ├── 000001_create_users.down.sql            • Rollback Users
│   ├── 000002_create_vaults.up.sql             • Vaults Tabelle
│   ├── 000002_create_vaults.down.sql           • Rollback Vaults
│   ├── 000003_create_vault_entries.up.sql      • Vault Entries Tabelle
│   ├── 000003_create_vault_entries.down.sql    • Rollback Entries
│   ├── 000004_create_mfa_secrets.up.sql        • MFA Secrets Tabelle
│   ├── 000004_create_mfa_secrets.down.sql      • Rollback MFA
│   ├── 000005_create_audit_logs.up.sql         • Audit Logs Tabelle
│   └── 000005_create_audit_logs.down.sql       • Rollback Audit
│
├── docs/                                       📚 API DOKUMENTATION
│   ├── docs.go                                 • Swagger/OpenAPI Generated
│   ├── swagger.json                            • OpenAPI JSON
│   └── swagger.yaml                            • OpenAPI YAML
│
├── .env                                        🔒 UMGEBUNG (PRIVAT)
├── .env.example                                📋 Env Template
├── go.mod                                      📦 Go Module Definition
├── go.sum                                      🔒 Dependency Lock
├── Dockerfile                                  🐳 Container Image
├── quickstart.md                               📖 Setup Dokumentation
└── api                                         🏃 Compiled Binary (nach build)
```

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
```
frontend/
├── public/                                     📦 STATISCHE ASSETS
│   └── index.html                              • HTML Entry Point
│
├── src/                                        💻 HAUPTANWENDUNGSCODE
│   │
│   ├── components/                             🧩 UI-KOMPONENTEN
│   │   ├── auth/                               🔐 Authentifizierung
│   │   │   ├── AuthHeader.jsx                  • Header für Auth-Seiten
│   │   │   ├── AuthLayout.tsx                  • Layout für Login/Register
│   │   │   ├── LoginForm.tsx                   • Email + Passwort Input
│   │   │   └── RegisterForm.tsx                • Registrierungs-Formular
│   │   │
│   │   ├── layout/                             🎨 Seitenstruktur
│   │   │   ├── Footer.jsx                      • App-Footer
│   │   │   ├── LayoutWrapper.tsx               • Haupt-Layout Wrapper
│   │   │   └── Navbar.jsx                      • Navigationsleiste
│   │   │
│   │   ├── ui/                                 ✨ Generische Komponenten
│   │   │   ├── AuthButtons.tsx                 • Login/Logout Buttons
│   │   │   └── ThemeToggle.jsx                 • Dark/Light Mode
│   │   │
│   │   ├── CreateVaultModal.jsx                • Tresor erstellen Dialog
│   │   ├── MFADisableModal.jsx                 • MFA deaktivieren Dialog
│   │   ├── MFASetupModal.jsx                   • TOTP Setup Dialog
│   │   ├── ProtectedRoute.jsx                  • Route-Schutz für Auth
│   │   └── VaultEntryModal.jsx                 • Passwort-Eintrag Dialog
│   │
│   ├── context/                                🌍 GLOBALER STATE
│   │   └── AutoLogoutContext.jsx               • Auto-Logout nach 15 Min
│   │
│   ├── hooks/                                  🪝 CUSTOM LOGIC
│   │   ├── useAudit.js                         • Audit-Logs Daten
│   │   ├── useAutoLogout.js                    • Inaktivitäts-Timer
│   │   ├── useCrypto.js                        • AES-256 Verschlüsselung
│   │   ├── useLocalStorage.js                  • Browser Storage
│   │   ├── useMFA.js                           • MFA Setup/Verify
│   │   ├── useSession.js                       • Session Management
│   │   └── useVault.js                         • Tresor CRUD
│   │
│   ├── pages/                                  📄 SEITEN (ROUTES)
│   │   ├── Audit/                              📊 Audit-Logs
│   │   │   └── AuditPage.jsx                   • Aktions-Historie
│   │   │
│   │   ├── Auth/                               🔐 Authentifizierung
│   │   │   ├── ForgotPasswordPage.jsx          • Passwort zurücksetzen
│   │   │   ├── LoginPage.jsx                   • Login mit Email/Passwort
│   │   │   └── RegisterPage.jsx                • Neues Konto erstellen
│   │   │
│   │   ├── Dashboard/                          🏠 Startseite
│   │   │   └── DashboardPage.jsx               • Überblick & Statistiken
│   │   │
│   │   ├── Settings/                           ⚙️ Benutzereinstellungen
│   │   │   └── SettingsPage.jsx                • Profil, Passwort ändern, MFA
│   │   │
│   │   └── Vault/                              🔒 Tresore
│   │       └── VaultPage.jsx                   • Tresore verwalten
│   │
│   ├── services/                               🔌 API & LOGIK
│   │   ├── api/                                🌐 HTTP-Client
│   │   │   ├── client.js                       • Axios Konfiguration
│   │   │   └── endpoints.js                    • API-URLs
│   │   │
│   │   └── auth/                               🔑 Auth-Services
│   │       └── index.js                        • Login, Register, etc.
│   │
│   ├── types/                                  📝 TYPEN
│   │   └── auth.ts                             • TypeScript Definitionen
│   │
│   ├── utils/                                  🛠️ HELFER
│   │   ├── constants.js                        • App-Konstanten
│   │   ├── crypto.js                           • AES-256 Functions
│   │   ├── errors.js                           • Error-Handler
│   │   ├── formatters.js                       • Formatierung (Datum, etc)
│   │   ├── masterPassword.js                   • Passwort-Validierung
│   │   ├── security.js                         • XSS, CSRF Protection
│   │   └── validators.js                       • Input-Validierung
│   │
│   ├── App.jsx                                 🎯 Root Component
│   ├── index.css                               🎨 Globale Styles
│   └── main.jsx                                🚀 Entry Point
│
├── .env.local                                  🔒 UMGEBUNG (PRIVAT)
├── .env.example                                📋 Env Template
├── .gitignore                                  🚫 Git Ignore
├── eslint.config.js                            ✅ Code-Qualität
├── index.html                                  📄 HTML Shell
├── package.json                                📦 Dependencies
├── package-lock.json                           🔒 Lock File
├── postcss.config.js                           💅 CSS Processing
├── tailwind.config.js                          🎨 Tailwind Config
├── vite.config.js                              ⚡ Build Tool
└── README.md                                   📚 Dokumentation
```

#### 4.2.1.2. Backend-Verzeichnis (`/backend/`)
```
backend/
├── cmd/                                        🚀 ENTRY POINTS
│   ├── api/                                    🌐 API Server
│   │   └── main.go                             • Server Startup (Port 8080)
│   │
│   └── migrate/                                🗄️ Datenbank Migration
│       └── main.go                             • Migration Tool (up/down/force)
│
├── internal/                                   🔒 PRIVATE CODE
│   │
│   ├── auth/                                   🔐 Authentifizierung
│   │   └── session.go                          • Session Manager + Redis Store
│   │
│   ├── config/                                 ⚙️ Konfiguration
│   │   └── config.go                           • Config Loader + Env Parser
│   │
│   ├── handlers/                               🎯 HTTP Handler
│   │   ├── auth_handler.go                     • Login, Register, MFA, Password
│   │   ├── vault_handler.go                    • CRUD für Tresore
│   │   ├── entry_handler.go                    • CRUD für Einträge
│   │   └── audit_handler.go                    • Audit-Log Endpoints
│   │
│   ├── middleware/                             🔄 HTTP Middleware
│   │   ├── auth.go                             • JWT/Session Validierung
│   │   ├── cors.go                             • CORS Policy
│   │   └── logging.go                          • Request/Response Logging
│   │
│   ├── models/                                 📝 Datenstrukturen
│   │   ├── user.go                             • User + Auth Models
│   │   ├── vault.go                            • Vault Model
│   │   ├── vault_entry.go                      • Vault Entry Model
│   │   ├── mfa.go                              • MFA + TOTP Models
│   │   └── audit.go                            • Audit Log Model
│   │
│   ├── repository/                             💾 Datenzugriff
│   │   ├── user_repo.go                        • User DB Operations
│   │   ├── vault_repo.go                       • Vault DB Operations
│   │   ├── entry_repo.go                       • Entry DB Operations
│   │   ├── mfa_repo.go                         • MFA DB Operations
│   │   └── audit_repo.go                       • Audit DB Operations
│   │
│   └── (no direct /internal files)
│
├── pkg/                                        📦 REUSABLE PACKAGES
│   └── crypto/                                 🔐 Verschlüsselung
│       ├── aes.go                              • AES-256-GCM Encryption
│       └── argon2.go                           • Argon2id Password Hashing
│
├── migrations/                                 🗄️ DATABASE SCHEMA
│   ├── 000001_create_users.up.sql              • Users Tabelle
│   ├── 000001_create_users.down.sql            • Rollback Users
│   ├── 000002_create_vaults.up.sql             • Vaults Tabelle
│   ├── 000002_create_vaults.down.sql           • Rollback Vaults
│   ├── 000003_create_vault_entries.up.sql      • Vault Entries Tabelle
│   ├── 000003_create_vault_entries.down.sql    • Rollback Entries
│   ├── 000004_create_mfa_secrets.up.sql        • MFA Secrets Tabelle
│   ├── 000004_create_mfa_secrets.down.sql      • Rollback MFA
│   ├── 000005_create_audit_logs.up.sql         • Audit Logs Tabelle
│   └── 000005_create_audit_logs.down.sql       • Rollback Audit
│
├── docs/                                       📚 API DOKUMENTATION
│   ├── docs.go                                 • Swagger/OpenAPI Generated
│   ├── swagger.json                            • OpenAPI JSON
│   └── swagger.yaml                            • OpenAPI YAML
│
├── .env                                        🔒 UMGEBUNG (PRIVAT)
├── .env.example                                📋 Env Template
├── go.mod                                      📦 Go Module Definition
├── go.sum                                      🔒 Dependency Lock
├── Dockerfile                                  🐳 Container Image
├── quickstart.md                               📖 Setup Dokumentation
└── api                                         🏃 Compiled Binary (nach build)
```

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
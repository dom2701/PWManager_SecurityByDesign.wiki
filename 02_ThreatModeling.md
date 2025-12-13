# 2. Komponenten und Sicherheitsanalyse (Threat Modeling)

## 2.1. Komponentenbeschreibung

Das System folgt einer klassischen Client-Server-Architektur mit einem starken Fokus auf "Security by Design" durch clientseitige Verschlüsselung (Zero-Knowledge-Architektur).

### 2.1.1. Backend-Services
Das Backend ist als monolithische Go-Anwendung (basierend auf dem Gin-Framework) implementiert, die RESTful APIs bereitstellt.
*   **API-Layer**: Zentraler Einstiegspunkt für alle Anfragen. Implementiert Middleware für Authentifizierung (Session-basiert), CORS-Richtlinien und strukturiertes Logging.
*   **Auth-Service**: Verwaltet Identitäten, Registrierung und Anmeldung. Passwörter werden serverseitig mittels Argon2id gehasht. Unterstützt Multi-Faktor-Authentifizierung (MFA), wobei TOTP-Secrets und Backup-Codes serverseitig verschlüsselt (AES-GCM) gespeichert werden.
*   **Vault-Service**: Zuständig für die Verwaltung von Tresoren und Passworteinträgen. Wichtig: Dieser Service verarbeitet und speichert ausschließlich *verschlüsselte* Blobs (Ciphertext) und hat keinen Zugriff auf die Klartextdaten oder den Master-Key.
*   **Audit-Service**: Protokolliert sicherheitsrelevante Ereignisse (z.B. Anmeldeversuche, Datenzugriffe) unveränderbar in der Datenbank, um Nachvollziehbarkeit zu gewährleisten.

### 2.1.2. Frontend-Komponenten
Das Frontend ist eine React-basierte Single Page Application (SPA), die im Browser des Benutzers ausgeführt wird. Sie übernimmt die kritische Aufgabe der kryptographischen Operationen.
*   **Crypto-Engine (utils/crypto.js)**: Kernkomponente für die Sicherheit. Führt die Schlüsselableitung (PBKDF2) aus dem Master-Passwort durch und verschlüsselt/entschlüsselt Daten lokal mittels AES-GCM. Das Master-Passwort verlässt niemals den Browser-Kontext.
*   **Session Management**: Verwaltet den Authentifizierungsstatus und implementiert Sicherheitsmechanismen wie Auto-Logout bei Inaktivität (AutoLogoutContext).
*   **UI-Komponenten**: Stellt Formulare für Authentifizierung und Tresorverwaltung bereit, wobei sensitive Eingaben (wie das Master-Passwort) isoliert verarbeitet werden.

### 2.1.3. Infrastruktur-Komponenten
Die Infrastruktur wird containerisiert (Docker/Kubernetes) betrieben und trennt strikt zwischen Datenhaltung und Verarbeitung.
*   **Ingress Controller (Traefik)**: Fungiert als Reverse Proxy und Load Balancer. Er terminiert TLS-Verbindungen und routet Anfragen an Frontend oder Backend.
*   **PostgreSQL Datenbank**: Relationale Datenbank zur persistenten Speicherung von Benutzerdaten (gehasht), verschlüsselten Tresor-Daten und Audit-Logs. Sie läuft in einem isolierten Netzwerksegment.
*   **Redis Cache**: In-Memory Key-Value Store. Wird primär für das schnelle Speichern und Abrufen von Session-Informationen verwendet, um die Zustandsbehaftung des Backends zu minimieren.

## 2.2. Threat Modeling

### 2.2.1. Systemmodell mit Data Flow Diagram (DFD)
<img width="1103" height="695" alt="DataFlowDiagram" src="https://github.com/user-attachments/assets/8979a576-944c-4620-9387-bb1e910e9bdb" />



## Erklärung der Datenflüsse

### User <--> Application

1. User sendet verschlüsselte Anfrage an Traefik.
2. Traefik leitet Anfrage an Frontend Pods weiter.
3. Traefik leitet API-Anfragen an Backend Pods weiter.
4. Frontend Pods liefern statische Assets zurück an Traefik.
5. Backend prüft Gültigkeit der Session in Redis. 
6. Redis liefert Session-Data zurück an das Backend.
7. Backend führt Datenbank-Operationen auf PostgreSQL aus.
8. PostgreSQL liefert Abfrageergebnisse zurück an das Backend.
9. Backend sendet API-Antworten an Traeffik zurück.
10. Traefik leitet verschlüsselte Antwort zurück an den User.

### Developer <--> Kubernetes

11. Developer pusht Code-Änderungen zu GitHub.
12. GitHub benachrichtigt CI/CD über neuen Commit.
13. CI/CD erstellt Docker-Images aus dem Code.
14. CI/CD lädt Images in Registry hoch.
15. Kubernetes zieht neue Images aus der Registry.
16. CI/CD deployed aktualisierte Pods in Kubernetes.

### 2.2.2. STRIDE-Bedrohungsanalyse (Tabellarisch)

Die Analyse betrachtet Bedrohungen über die Vertrauensgrenze "Client <-> Backend" hinweg.

| STRIDE | Komponente / Datenfluss | Bedrohung | Status | Gegenmaßnahme / Begründung |
| :--- | :--- | :--- | :--- | :--- |
| **S**poofing | Auth Handler / Login Flow | Angreifer gibt sich als anderer Benutzer aus (Session Hijacking). | Implementiert | **Session Management**: Verwendung von serverseitigen Sessions (Redis) und `HttpOnly` Cookies verhindert Session Hijacking via XSS. Strenge Passwort-Validierung (Argon2id). |
| **T**ampering | Database / Storage Flow | Manipulation von Passwörtern oder Tresor-Daten in der DB durch Admin oder Angreifer. | Implementiert | **Hashing & Encryption**: Passwörter sind mit Argon2id gehasht. Tresor-Daten sind mit AES-GCM authentifiziert verschlüsselt (erkennen von Manipulation durch Tag-Check beim Entschlüsseln im Client). |
| **I**nformation Disclosure | Database / Storage Flow | DB-Admin oder Angreifer liest Tresor-Inhalte im Klartext. | Implementiert | **Zero-Knowledge Architektur**: Die Datenbank enthält nur verschlüsselte Blobs. Der Schlüssel verlässt niemals den Client. Selbst bei vollem DB-Zugriff sind die Daten unlesbar. |
| **D**enial of Service | API Gateway / Ingress Flow | Überlastung der API durch viele Anfragen (Flooding). | Nicht umgesetzt | **Risikoakzeptanz für MVP**: Rate Limiting ist im aktuellen Prototyp nicht implementiert, da der Fokus auf Vertraulichkeit liegt. In Produktion wird dies durch Infrastruktur-Komponenten (z.B. AWS Shield, Nginx Rate Limiting) mitigiert. |
| **R**epudiation | Audit Log / Logging Flow | Benutzer leugnet eine Aktion (z.B. Tresor gelöscht) oder Admin manipuliert Logs. | Nicht umgesetzt | **Vertrauen in Admin**: Logs werden geschrieben, sind aber nicht kryptographisch signiert oder auf WORM-Storage gespeichert. Für den internen Einsatzzweck wird dem Datenbank-Administrator vertraut. |
| **E**levation of Privilege | API / Frontend / User Input | CSRF-Angriffe zwingen authentifizierten User zu ungewollten Aktionen. | Nicht umgesetzt | **Teilweise Mitigation**: `SameSite=Lax` Cookies bieten einen Basisschutz. Vollständige CSRF-Token-Validierung wurde zugunsten der Entwicklungsgeschwindigkeit zurückgestellt und ist für v2 geplant. |

### 2.2.3. Attack Tree (Worst Case: "Compromise Backend")

Das Szenario betrachtet den Fall, dass ein Angreifer volle Kontrolle über den Backend-Container erlangt (z.B. durch RCE).

**Ziel:** Entschlüsselung der Tresore aller Benutzer.

[ROOT GOAL] Zugriff auf sensible Vault-Daten aller Nutzer erhalten (OR)
│
├── 1.0 🔑 Master Password Stealing (Client-Side Attack) (OR)
│   │   *Ziel: Abfangen des Klartext-Passworts.*
│   │
│   ├── 1.1 XSS-Angriff zur Extraktion des Master PW (OR)
│   │   ├── 1.1.1 Stored XSS in einem Vault Entry
│   │   └── 1.1.2 Reflected XSS über URL-Parameter
│   │
│   ├── 1.2 Keylogger auf User-Gerät installieren (AND)
│   │   ├── 1.2.1 Malware auf dem Endgerät installieren
│   │   ├── 1.2.2 Master Password bei Eingabe abfangen
│   │   └── 1.2.3 Gespeichertes PW an C2-Server exfiltrieren
│   │
│   └── 1.3 Phishing zur Erlangung des Master PW (OR) (KRITISCH)
│       ├── 1.3.1 Fake Login-Seite erstellen und Link versenden
│       └── 1.3.2 Social Engineering für den Master PW Reset
│
├── 2.0 💻 Session Hijacking (API-Level Attack) (OR)
│   │   *Ziel: Übernahme einer aktiven User-Session.*
│   │
│   ├── 2.1 CSRF-Attacke (Cross-Site Request Forgery) (AND)
│   │   ├── 2.1.1 Malicious Website hostet CSRF-Payload
│   │   └── 2.1.2 Opfer klickt auf Link, während eingeloggt
│   │
│   ├── 2.2 Session Cookie Theft (AND)
│   │   ├── 2.2.1 XSS-Injection gelingt (siehe 1.1)
│   │   └── 2.2.2 Session Cookie via `document.cookie` extrahieren (Bedingung: `HttpOnly` fehlt?)
│   │
│   └── 2.3 Man-in-the-Middle (MitM) auf HTTPS (AND)
│       ├── 2.3.1 TLS-Zertifikat kompromittieren
│       └── 2.3.2 Session Cookie aus entschlüsseltem Stream extrahieren
│
├── 3.0 💾 Database Breach (Infrastructure Attack) (OR)
│   │   *Ziel: Direkter Zugriff auf Backend-Datenbanken.*
│   │
│   ├── 3.1 SQL Injection im Backend-API (OR)
│   │   ├── 3.1.1 Union-Injection zur Daten-Extraktion
│   │   └── 3.1.2 Blind- oder Time-based SQLi zum Erraten von Hashes
│   │
│   ├── 3.2 Direkter Zugriff auf PostgreSQL (AND)
│   │   ├── 3.2.1 Backend-Container via Exploit kompromittieren
│   │   └── 3.2.2 Datenbank-Traffic mitsniffen (Bedingung: DB-SSL muss deaktiviert sein)
│   │
│   └── 3.3 Redis Session Cache Breach (AND)
│       ├── 3.3.1 Redis-Container oder Host-Node kompromittieren
│       └── 3.3.2 Alle Session Keys auslesen
│
└── 4.0 ⛓️ Supply Chain Attack (Integrity Attack) (OR)
    │   *Ziel: Malicious Code in den ausgelieferten Client injizieren.*
    │
    ├── 4.1 Dependency Poisoning (AND) (HOCHRISIKO)
    │   ├── 4.1.1 Typosquatting eines beliebten npm-Pakets
    │   └── 4.1.2 Backdoor-Code in Frontend-Build injizieren
    │
    └── 4.2 Kompromittiertes Docker Base Image (OR)
        ├── 4.2.1 Malicious Code in offizielles Base Image einschleusen
        └── 4.2.2 CI/CD-Pipeline kompromittieren (z.B. GitHub Actions)

**Fazit:** Durch das Zero-Knowledge-Design ist das Backend selbst kein "Single Point of Failure" für die Vertraulichkeit der gespeicherten Daten, solange der Client-Code vertrauenswürdig bleibt. Der kritische Pfad verlagert sich auf die Integrität der Frontend-Auslieferung (Supply Chain Attack).

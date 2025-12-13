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

Das folgende Diagramm beschreibt den Datenfluss zwischen den Komponenten, wobei die Vertrauensgrenzen (Trust Boundaries) hervorgehoben sind.

```mermaid
graph TD
    subgraph Client ["Client (Browser)"]
        User[Benutzer]
        FE[Frontend SPA (React)]
        Crypto[Crypto Engine (WASM/JS)]
        Store[Local Storage / Memory]
    end

    subgraph Infrastructure ["Infrastruktur (Kubernetes)"]
        Ingress[Traefik Ingress / TLS Termination]
        
        subgraph BackendZone ["Backend Zone"]
            API[Backend API (Go)]
            Auth[Auth Handler]
            Vault[Vault Handler]
        end
        
        subgraph DataZone ["Data Zone"]
            DB[(PostgreSQL)]
            Redis[(Redis Cache)]
        end
    end

    %% Data Flows
    User -- "1. Master Password (Input)" --> FE
    FE -- "2. Derive Key (PBKDF2)" --> Crypto
    Crypto -- "3. Encrypt Data (AES-GCM)" --> FE
    FE -- "4. HTTPS Request (Encrypted Payload)" --> Ingress
    Ingress -- "5. Forward Request" --> API
    API -- "6. Validate Session" --> Redis
    API -- "7. Store/Retrieve Encrypted Blob" --> DB
    
    %% Trust Boundaries
    style Client fill:#e1f5fe,stroke:#01579b
    style Infrastructure fill:#fff3e0,stroke:#ff6f00
    style DataZone fill:#ffebee,stroke:#b71c1c
    
    linkStyle 3 stroke-width:2px,fill:none,stroke:red;
```

**Erläuterung der Datenflüsse:**
1.  Der Benutzer gibt sein Master-Passwort im Frontend ein.
2.  Die Crypto-Engine leitet daraus lokal den Schlüssel ab.
3.  Daten werden lokal verschlüsselt.
4.  Nur die verschlüsselten Daten (Ciphertext) verlassen den Client über HTTPS.
5.  Das Backend empfängt die Daten, kann sie aber nicht lesen.
6.  Das Backend speichert die verschlüsselten Blobs in der Datenbank.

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

*   **Angriffspfad 1: Direkter Datenbank-Zugriff (Erfolglos)**
    *   1.1. Angreifer extrahiert DB-Credentials aus Environment-Variablen.
    *   1.2. Angreifer dumpt `vault_entries` Tabelle.
    *   1.3. Ergebnis: Nur AES-verschlüsselte Blobs. Ohne Master-Passwörter der User wertlos.
    *   *Gegenmaßnahme:* Zero-Knowledge Architektur (Implementiert).

*   **Angriffspfad 2: Manipulation der Auslieferung (Kritisch)**
    *   2.1. Angreifer kontrolliert Backend-Server.
    *   2.2. Angreifer modifiziert die API-Antworten oder (falls Backend Frontend ausliefert) den Frontend-Code.
    *   2.3. **Ziel:** Einschleusen von bösartigem JavaScript (XSS) in den Browser des Opfers.
    *   2.4. Das manipulierte Skript greift das Master-Passwort *während der Eingabe* ab und sendet es an den Angreifer.
    *   *Gegenmaßnahme:* Content Security Policy (CSP) und Subresource Integrity (SRI). (Aktuell nicht strikt implementiert).

**Fazit:** Durch das Zero-Knowledge-Design ist das Backend selbst kein "Single Point of Failure" für die Vertraulichkeit der gespeicherten Daten, solange der Client-Code vertrauenswürdig bleibt. Der kritische Pfad verlagert sich auf die Integrität der Frontend-Auslieferung (Supply Chain Attack).

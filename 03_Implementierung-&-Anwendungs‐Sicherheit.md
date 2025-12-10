# 3. 💻 Implementierung und Anwendungs-Sicherheit

## 3.1. Erklärung der Anwendung mit allen Sicherheitsfeatures
### 3.1.1. Backend – Secure Coding & App-Security
#### 3.1.1.1. Authentifizierung und Autorisierung
* 3.1.1.1.1. Implementierung der gültigen Anmeldung (Mechanismus, z.B. JWT)
* 3.1.1.1.2. Autorisierungsstrategie (RBAC, ABAC)
* 3.1.1.1.3. *Optional: Umsetzung von SSO oder MFA*
#### 3.1.1.2. Daten- und Protokollsicherheit
* 3.1.1.2.1. TLS-Readiness (Zertifikatslösung, z.B. eigene CA)
* 3.1.1.2.2. Eingabevalidierung und Schutz vor Injections
* 3.1.1.2.3. Kryptografie (Passwort-Hashing-Verfahren)
* 3.1.1.2.4. Saubere Fehlerbehandlung (gegen Informationslecks)
#### 3.1.1.3. Secret-Management
* 3.1.1.3.1. Maßnahmen zur Secret-Hygiene (Verzicht auf hartcodierte Secrets)
* 3.1.1.3.2. Verwaltung von Secrets zur Laufzeit
### 3.1.2. Frontend – Secure Coding & Features
#### 3.1.2.1. Schutz vor Web-Angriffen
* 3.1.2.1.1. Schutzmechanismen gegen XSS (z.B. Framework-intern)
* 3.1.2.1.2. Schutzmechanismen gegen CSRF
* 3.1.2.1.3. Content Security Policy (CSP)
#### 3.1.2.2. Daten- und Sitzungssicherheit
* 3.1.2.2.1. Sichere Handhabung von Sitzungs- und Authentifizierungsdaten (Storage)
* 3.1.2.2.2. API-Kommunikation und CORS-Regeln

## 3.2. Erklärung aller nicht-sicheren Parts & Begründung
* Liste bekannter, bewusster Risiken und Kompromisse (Known Risks)
* Begründung für die Abweichung von idealen Standards und Akzeptanz des Risikos
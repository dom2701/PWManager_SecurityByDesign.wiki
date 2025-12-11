## 1. 🚀 Projektübersicht und Architektur
Diese Seite dient als Einstiegspunkt in diese Projektdokumentation. Sie soll eine kurzen und klaren Überblick über das Projekt und die verwendeten Technologien geben. Außerdem werden die wichtigsten Security Requirements kurz aufgelistet und das Architektur Diagramm ermöglicht eine kompakte Darstellung des Projekts.
   
### 1.1. Ziel der Webanwendung
Ziel dieses Projekts ist die Implementierung eines sichern Online-Passwort-Manager zur zentralen Verwaltung und Verschlüsselung von Zugangsdaten für Privatpersonen. Das Backend basiert auf Golang und einer SQL-Datenbank, die API-Endpoints und Datenspeicherung bereitstellen. Das Frontend wird mit React und TailwindCSS entwickelt und bietet dadurch eine intuitive, responsive Benutzeroberfläche.

### 1.2. Architektur-Schaubild
<img width="1161" height="785" alt="Architekturdiagramm" src="https://github.com/user-attachments/assets/ad2eecaa-aa48-4c54-9c97-fb877eb0b0e3" />


### 1.3. Definiert Security Requirements
1. Sichere Speicherung von Passwörtern und Zugangsdaten
2. Passwort-Generator für starke und zufällige Passwörter
3. Automatisches Löschen der Passwörter aus der Zwischenablage
4. Session-Management mit automatischem Timeout (15 Minuten)
5. Audit-Logging aller sicherheitskritischen Aktionen

--> Auf die Security Requirements wird in der [SecurityRequirements.md](SecurityRequirements) im Detail eingegangen.

### 1.4. Tech-Stack 
Dieser Abschnitt beschreibt den für dieses Projekt verwendeten Tech-Stack, untergliedert in Backend, Frontend & Infrastruktur.

#### 1.4.1. 💻 Backend-Technologien
Golang
SQL-Datenbank
RESTful API

#### 1.4.2. 🖥️ Frontend-Technologien
React
Tailwind CSS
Responsive Design

#### 1.4.3. ☁️ Infrastruktur-Technologien
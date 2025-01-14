### Dokumentation des Codes

#### **Allgemeine Beschreibung**
Dieser Code implementiert einen Flask-Webserver, der einen Studienberater-Bot bereitstellt. Der Bot nutzt ein vektorisiertes Suchmodell (VectorStoreIndex), um Antworten auf Benutzeranfragen zu geben, basierend auf in einer lokalen Datenquelle gespeicherten Dokumenten.

---

#### **Code-Module und Funktionen**

1. **Importierte Bibliotheken**:
   - `os`: Zugriff auf Umgebungsvariablen (z. B. API-Schlüssel).
   - `flask`: Erstellung eines Webservers und Verarbeiten von HTTP-Anfragen.
   - `llama_index.core`: Bereitstellung eines Vektorindex für die Verarbeitung von Anfragen.
   - `openai`: Integration mit OpenAI-API.
   - `flask_cors`: Aktivierung von Cross-Origin Resource Sharing (CORS) für den Server.

2. **API-Schlüssel**:
   - Der OpenAI-API-Schlüssel wird aus der Umgebungsvariablen `OPEN_AI_KEY` geladen.

3. **Dokumentenverwaltung und Indexierung**:
   - `SimpleDirectoryReader` liest Daten aus dem Ordner `data`.
   - Die Daten werden als Vektorindex (`VectorStoreIndex`) gespeichert, um effiziente Anfragen zu ermöglichen.

4. **Prompt-Vorlage**:
   - Eine Vorlage definiert, wie Anfragen formuliert werden, einschließlich einer kurzen und prägnanten Antwortstrategie für Schülerfragen.

5. **Routen**:
   - `/chat` (POST): Nimmt Benutzeranfragen im JSON-Format entgegen, verarbeitet sie mit dem Suchmodell und liefert eine Antwort.
   - `/` (GET): Begrüßungsnachricht, die die Funktion des Bots erklärt.

6. **Server-Start**:
   - Der Flask-Server wird über `app.run()` gestartet.

---
### Dokumentation des Frontend-Codes

#### **Allgemeine Beschreibung**
Dieses React-Frontend implementiert eine Benutzeroberfläche für den "StudyBot", einen Studienberater-Chatbot. Es verbindet sich mit einem Flask-Backend, um Benutzeranfragen zu verarbeiten und Antworten basierend auf vektorisierten Daten zu liefern. Das Design umfasst eine dynamische Chat-Funktion, Vorschläge und ein anpassbares Theme.

---

#### **Code-Module und Komponenten**

1. **Importierte Bibliotheken und Dateien**:
   - `React, useState, useEffect, useRef`: Zustandsverwaltung, Nebenwirkungen und Referenzen.
   - `axios`: HTTP-Anfragen an das Backend.
   - `Chat.css`: Stylesheet für das Chat-Design.
   - `arrow_upward_alt.svg` und `background.mp4`: Icons und Hintergrundvideo für die Benutzeroberfläche.

2. **State-Variablen**:
   - `messages`: Liste der Nachrichten (Benutzer und Bot).
   - `input`: Text des Eingabefelds.
   - `isDarkTheme`: Boolean zur Steuerung des Themes (dunkel/hell).
   - `suggestions`: Vorschläge für Benutzeraktionen.
   - `showStartPage`: Boolean zur Steuerung der Startseite.

3. **Startseite**:
   - Zeigt ein Video mit einer Begrüßungsnachricht und einem Startknopf.
   - Das Video wird automatisch abgespielt, um die Benutzererfahrung zu verbessern.

4. **Chat-Funktionalität**:
   - **Autoscrolling**: Das Chatfenster scrollt automatisch zum neuesten Beitrag.
   - **Willkommensnachricht**: Beim Laden der Seite wird eine Begrüßungsnachricht vom Backend geladen.
   - **Benutzerinteraktionen**:
     - Benutzer kann Nachrichten eingeben und absenden.
     - Vorschläge können direkt als Nachricht verwendet werden.
   - **Fehlerbehandlung**: Zeigt Fehlermeldungen an, falls die Verbindung zum Backend fehlschlägt.

5. **Theme-Umschaltung**:
   - Ermöglicht die Auswahl zwischen einem dunklen und hellen Theme.
   - Optische Anpassungen basieren auf der CSS-Klasse `dark-theme` oder `light-theme`.

6. **Backend-Kommunikation**:
   - `GET`-Anfrage für die Begrüßungsnachricht (`/`).
   - `POST`-Anfrage für Benutzeranfragen (`/chat`).
   - Fehler werden abgefangen und dem Benutzer als Nachricht angezeigt.

7. **Styling und Struktur**:
   - Vorschläge, Chatfenster und Eingabefeld sind in einem responsiven Layout organisiert.
   - CSS-Dateien und Assets wie Videos und Icons sorgen für ein modernes Design.

---

#### **Besonderheiten**
- Integration eines Hintergrundvideos für eine ansprechende Benutzererfahrung.
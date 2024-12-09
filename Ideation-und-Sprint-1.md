Nachfolgendes Protokoll dokumentiert die wesentlichen Schritte und Entscheidungen bei der Einrichtung und Anpassung eines Chatbots, bestehend aus einem Flask-Backend, der Integration der OpenAI API, der Verwendung von LlamaIndex sowie der Anbindung eines React-Frontends:

---

**Datum:** 09.12.2024
**Beteiligte:** Jonas Groh und Stefan Geier

**Ziel:** Aufbau eines Chatbots, der Benutzereingaben über ein Web-Frontend entgegennimmt, mithilfe von OpenAI und LlamaIndex auf bereitgestellte Dokumente zugreift und entsprechende Antworten generiert.

---

### Verlauf

1. **Vorbereitung der Umgebung**  
   - **Python-Installation geprüft**: Sicherstellung, dass Python 3.7+ vorhanden ist.  
   - **Node.js- und npm-Verfügbarkeit kontrolliert**: Gewährleistung einer lauffähigen React-Umgebung.

2. **Backend-Einrichtung**  
   - **Projektstruktur erstellt**: Anlegen eines `backend`-Verzeichnisses sowie eines Unterordners `data` für die Dokumente.  
   - **Virtuelle Umgebung eingerichtet**: `python -m venv venv` ausgeführt und aktiviert, um Paketabhängigkeiten separat zu verwalten.  
   - **Installation der benötigten Pakete**:
     - `pip install flask flask-cors openai llama-index`  
   - **.env-Datei erstellt**: OpenAI API-Schlüssel als Umgebungsvariable `OPENAI_API_KEY` hinterlegt.

3. **Implementierung `app.py`**  
   - **OpenAI API-Schlüssel gesetzt**: Über `os.getenv` aus der `.env` geladen.  
   - **Index-Erstellung mit LlamaIndex**: Lade der Dokumente über `SimpleDirectoryReader`, Erstellung eines `GPTVectorStoreIndex` und Ableitung einer `query_engine`.  
   - **API-Endpunkt `/chat`** definiert (POST-Methode):  
     - Annahme von JSON mit Schlüssel `message`.  
     - Prompt-Kombination: System-Prompt + Benutzernachricht.  
     - Anfrage an `query_engine` und Rückgabe der generierten Antwort als JSON.  
   - **CORS aktiviert**, um Zugriffe vom React-Frontend zu ermöglichen.

4. **Start des Backends**  
   - **Flask-Server gestartet** (`python app.py`): Erfolgreicher Start auf `http://localhost:5000`.

5. **Frontend (React) einrichten**  
   - **Neues React-Projekt** mit `npx create-react-app frontend` erstellt.  
   - **Axios installiert** im Frontend: `npm install axios`.  
   - **Chat-Komponente (`Chat.js`)** implementiert:
     - Eingabe eines Textes im Browser.  
     - Senden einer POST-Anfrage an `http://localhost:5000/chat` mit der Benutzernachricht.  
     - Darstellung der vom Backend gelieferten Antwort im Chatfenster.  
   - **Integration in `App.js`**: Ausgabe des Chatfensters im Browser-UI.  
   - **Frontend gestartet** (`npm start`): Erreichbar unter `http://localhost:3000`.

6. **Test und Überprüfung**  
   - Eingabe von Testnachrichten im Browser-Frontend.  
   - Erhalt von Antworten aus dem Backend (OpenAI-basiert).  
   - Bestätigung, dass Antworten korrekt angezeigt werden.

7. **Anpassen des KI-Verhaltens**  
   - **System-Prompt modifiziert**: Änderung des Tonfalls/Verhaltens der KI durch Anpassung des Strings im Backend.  
   - Optional: Parameter wie `temperature`, `max_tokens` direkt bei OpenAI API-Anfragen ändern (sofern notwendig).  
   - Einbindung weiteren Kontexts oder Konversationshistorie wurde als Option notiert.

8. **Dokumentation und Protokollierung**  
   - Erstellung einer umfassenden Dokumentation zum Vorgehen.  
   - Erstellung dieses Protokolls, um den Projektverlauf nachvollziehbar festzuhalten.

---

### Ergebnis

- Es wurde ein lauffähiger Chatbot erstellt, der über ein React-Frontend bedienbar ist, ein Flask-Backend zur Anfrageverarbeitung nutzt, mithilfe von LlamaIndex auf lokale Dokumente zugreift und die OpenAI API verwendet, um kontextbezogene Antworten zu generieren.  
- Das Verhalten der KI kann durch Anpassung des System-Prompts, Hinzufügen oder Entfernen von Dokumenten sowie Justieren von OpenAI-Parametern weiter verfeinert werden.  
- Das Setup ist modular, gut dokumentiert und kann bei Bedarf erweitert oder für den Produktivbetrieb ausgebaut werden.

---

### **CSS Änderungen - Dokumentation**

Hier ist eine Übersicht der vorgenommenen Änderungen im CSS sowie die Gründe dafür:

---

#### **1. Einbindung von Schriftarten**
Neue Schriftarten wie *Geist* und *Poppins* wurden hinzugefügt, um dem Design eine moderne und ansprechende Ästhetik zu verleihen. Unterschiedliche Schriftgewichte wurden definiert, um eine flexiblere Typografie zu ermöglichen.

---

#### **2. Verwendung von CSS-Variablen**
Farben und Schriftarten wurden als Variablen zentral definiert. Das erleichtert spätere Änderungen und stellt sicher, dass das Design konsistent bleibt.

---

#### **3. Layout-Optimierungen**
Die Hauptstruktur wurde durch flexibles Layout (`flexbox`) angepasst, um ein responsives Verhalten zu gewährleisten. Insbesondere die `body`- und `container`-Elemente wurden optimiert, um Inhalte sauber zu zentrieren.

---

#### **4. Anpassung des Eingabebereichs**
Der Eingabebereich wurde durch runde Kanten, moderne Farben und eine klare Trennung von Eingabefeld und Button verbessert. Fokuszustände wurden angepasst, um störende Standardstile der Browser zu vermeiden.

---

#### **5. Design der Nachrichten**
Die Nachrichten des Nutzers und des Bots wurden visuell klar unterschieden. Nutzer-Nachrichten haben eine blaue Hintergrundfarbe, während Bot-Nachrichten in Grau gehalten sind. Textumbrüche und Ausrichtung wurden für eine bessere Lesbarkeit hinzugefügt.

---

#### **6. Entfernung der Scrollbar**
Die Scrollbar wurde in der Chat-Anzeige versteckt, um das Design minimalistischer zu gestalten. Das Scrollen bleibt jedoch weiterhin möglich.

---

#### **7. Modernisierung des Buttons**
Der Senden-Button wurde in eine runde Form gebracht und visuell in das Design integriert, um ihn intuitiv und ansprechend zu gestalten.

---

#### **8. Optimierung der Fußzeile**
Die Fußzeile wurde dezent gestaltet, um zusätzliche Informationen wie Copyright-Hinweise bereitzustellen, ohne den Fokus vom Hauptinhalt abzulenken.

---

### **Zusammenfassung**
Die vorgenommenen Änderungen verbessern die Benutzerfreundlichkeit, sorgen für ein modernes Design und machen den Code pflegbarer und konsistenter.

**Ende des Protokolls**
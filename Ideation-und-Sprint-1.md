Nachfolgendes Protokoll dokumentiert die wesentlichen Schritte und Entscheidungen bei der Einrichtung und Anpassung eines Chatbots, bestehend aus einem Flask-Backend, der Integration der OpenAI API, der Verwendung von LlamaIndex sowie der Anbindung eines React-Frontends:

---

**Datum:** TT.MM.JJJJ  
**Ort:** Lokale Entwicklungsumgebung  
**Beteiligte:** Entwickler*in (Eigenleistung)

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
     - `pip install flask flask-cors openai llama-index python-dotenv`  
     - Optional: `pip install PyPDF2 python-docx` für erweiterte Dokumentformate.  
   - **.env-Datei erstellt**: OpenAI API-Schlüssel als Umgebungsvariable `OPENAI_API_KEY` hinterlegt.

3. **Implementierung `app.py`**  
   - **Laden der Umgebungsvariablen** mit `python-dotenv` umgesetzt.  
   - **OpenAI API-Schlüssel gesetzt**: Über `os.getenv` aus der `.env` geladen.  
   - **Dokumentenverzeichnis geprüft**: Falls `data` nicht existiert oder keine Dokumente vorliegen, Abbruch mit Fehlermeldung.  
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
   - Fehleranalyse mittels Browser-Konsole und Terminal-Logs im Backend.  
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

**Ende des Protokolls**
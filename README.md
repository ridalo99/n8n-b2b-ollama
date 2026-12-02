# B2B-Anfragen mit n8n und lokaler KI vorsortieren

Dieser Prototyp nimmt deutsch- und englischsprachige Firmenanfragen entgegen und schlägt **Vertrieb**, **Recruiting** oder **Manuelle Prüfung** als Ziel vor. Ein lokales Ollama-Modell klassifiziert die Anfrage und schreibt einen Antwortentwurf. n8n prüft das Ergebnis und verzweigt anhand des Felds `team`. Der Eingang erfolgt im Prototyp über einen Webhook. Das Ergebnis kommt als JSON zurück und der Entwurf ist zur menschlichen Prüfung markiert.

## Ablauf

```mermaid
flowchart LR
    W[POST-Webhook] --> E[Eingabe prüfen]
    E --> G{Eingabe gültig?}
    G -->|Nein| F[Fehlermeldung 400]
    G -->|Ja| M{KI-Modus aktiv?}
    M -->|Ja| P[Ollama-Anfrage vorbereiten]
    P --> O[Ollama lokal]
    M -->|Nein| D[Demo-Regeln]
    O --> Z[Ergebnis prüfen und zuordnen]
    D --> Z
    Z --> S{Switch nach team}
    S -->|Vertrieb| R[JSON zurückgeben]
    S -->|Recruiting| R
    S -->|Manuelle Prüfung| R
    F --> R
```

- **Webhook und Eingabeprüfung:** Der Workflow erwartet ein JSON-Objekt mit `message`. Nach dem Entfernen äußerer Leerzeichen muss der Text 10 bis 2.000 Zeichen lang sein.
- **Ollama-Anfrage vorbereiten:** Hier stehen der System-Prompt, ein Beispiel, das Modell und das erwartete JSON-Schema. Die aktuelle Eingabe wird als letzte User-Nachricht ergänzt.
- **Ollama lokal:** Der HTTP-Request schickt das vorbereitete Objekt an `/api/chat`. Ollama liefert seine Antwort in `message.content`.
- **Ergebnis prüfen und zuordnen:** JavaScript parst die Modellantwort, prüft Kategorie, Sprache und Textfelder und ergänzt `team` und `reviewRequired`. Bei einem fehlgeschlagenen Modellaufruf oder einer unbrauchbaren Antwort fällt der Workflow auf **Manuelle Prüfung** zurück.
- **Switch:** Vergleicht `{{ $json.team }}` mit drei festen Teamnamen. Die drei Pfade münden in der Demo in dieselbe HTTP-Antwort. Die Abzweigung ist in den Ausführungsdaten sichtbar.

## Lokal starten

1. Starte n8n und [Ollama](https://ollama.com/). Lade das Modell mit `ollama pull qwen2.5:3b`. Wenn Ollama noch nicht läuft, starte die Ollama-App oder im Terminal `ollama serve`.
2. Importiere [den Workflow](workflows/b2b-anfragen.json) im n8n-Editor über das Menü **⋯ → Import JSON**. Der Export stammt aus n8n **3.4.1**.
3. Der Knoten **Ollama lokal** nutzt für Docker Desktop `http://host.docker.internal:11434/api/chat`. Wenn n8n direkt auf demselben Rechner läuft, ändere die URL auf `http://localhost:11434/api/chat`.
4. Klicke **Execute**. Sobald der Webhook wartet, schicke die Anfrage unten. Starte den Test-Webhook vor jeder weiteren Anfrage erneut. Seine genaue Adresse steht unter **Anfrage per POST → Test URL**.

```bash
curl -sS -X POST http://localhost:5678/webhook-test/b2b-anfrage-lokal \
  -H 'Content-Type: application/json' \
  --data-binary @examples/vertrieb.json
```

Der Befehl wird aus dem Repository-Ordner aufgerufen. Die Einrichtung nutzt das lokale Modell, sodass keine Abrechnung über eine Modell-API anfällt. Wenn du gerade kein Ollama laufen hast, setze **KI-Modus aktiv?** auf `{{ false }}`. Der Demo-Zweig verwendet Schlüsselwörter und vorbereitete Entwürfe. Für diesen Modus eignet sich der Fall `examples/recruiting.json`.

## Testfälle für die Demo

| Eingabe | Erwarteter Pfad | Was der Test zeigt |
| --- | --- | --- |
| [vertrieb.json](examples/vertrieb.json) | Vertrieb, Englisch | Das Modell erkennt Kundengewinnung über den Kontext. |
| [recruiting.json](examples/recruiting.json) | Recruiting, Deutsch | Eine Personalsuche führt auf den Recruiting-Pfad. |
| [unklar.json](examples/unklar.json) | Manuelle Prüfung | Zwei plausible Zuständigkeiten erfordern eine Rückfrage. |
| [ungueltig.json](examples/ungueltig.json) | HTTP 400 | Zu kurze Eingaben gehen direkt in den Fehlerpfad. |

Die Erwartungen beschreiben das gewünschte Verhalten. Kleine Sprachmodelle können sich bei Sprache, Kategorie und Entwurf irren. Prüfe den tatsächlichen Pfad mit **Logs → Switch** und vergleiche bei Abweichungen die Rohantwort in **Ollama lokal → Output** mit der geprüften Ausgabe. Die englische Vertriebsanfrage lieferte im lokalen Test `mode: ollama`, `language: en` und `team: Vertrieb`. Der generierte Entwurf enthielt dabei eine voreilige Zusage. Der Prototyp gibt Entwürfe ausschließlich zur Prüfung aus.

Beim Aufbau des Switches führte ein Leerzeichen hinter dem Ausdruck dazu, dass `Vertrieb ` mit `Vertrieb` verglichen wurde und der Switch 0 Items ausgab. Die Ausführungsdaten zeigten, dass das Team im vorherigen Knoten korrekt war. Im Export stehen die Vergleichsausdrücke ohne zusätzliches Leerzeichen.

## Ausblick

Ein E-Mail-Trigger könnte Betreff und Nachrichtentext an den Workflow übergeben. Die drei Switch-Ausgänge könnten dann je ein Label auf der ursprünglichen Nachricht setzen. Diese Demo verwendet den Webhook und simuliert das Routing bis zur JSON-Antwort.

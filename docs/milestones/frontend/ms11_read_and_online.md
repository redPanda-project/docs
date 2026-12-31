# Frontend MS11: Gelesen, Online, zuletzt online

## Status: Done (2026-12-31)

> **Backend-Abhängigkeit**: Keine. Die Knoten erfahren nichts davon; es gibt keinen
> Dienst, der weiß, wer online ist.

## Goal

In 1:1-Chats sehen, ob eine Nachricht gelesen wurde und ob der Kontakt gerade da ist.
Beides ist abschaltbar und gilt dann in beide Richtungen. Nichts wird ohne Anlass
gesendet.

## Prerequisites

- Frontend MS03b Done — Kanal-Ratchet
- Frontend MS06 Done — Zustellzustände

## Current State

| Component | File | Status |
|-----------|------|--------|
| Zeichen | LC `domain/sign.dart`, `protos/client/channel_message.proto` (Feld 15) | Done |
| Wann eines geht, was eines bedeutet | App `services/sign_service.dart`, `repositories/sign_repository.dart` | Done |
| Oberfläche | App `screens/chat/chat_header.dart`, `screens/chat/chat_screen.dart`, Einstellungen | Done |
| Database | `database.dart` (`contact_signs`, `messages.read_state`) | Done, nicht destruktiv |

## Spec

### 1. Ein Zeichen für alles

```
message Sign {
  Presence presence = 1;     // nicht gesagt, da, fort
  bool ask = 2;              // bitte antworten; eine Antwort fragt nie
  bytes last_seen = 3;       // das neueste vom anderen erhaltene Zeichen
  repeated bytes read = 4;   // gelesene Nachrichten, höchstens 64
  bytes pad = 5;             // alle Zeichen sind gleich lang
}
```

Ein Zeichen ist nie eine Chatnachricht und wird nie bestätigt. Weil jedes das zuletzt
erhaltene nennt, weiß der Absender trotzdem, was angekommen ist, und Verlorenes reist
mit dem nächsten.

### 2. Online

- Ist ein Chat offen, fragt die App; danach etwa alle 45 s.
- „Online" steht im Kopf, wenn die Antwort ein eigenes Zeichen der letzten 100 s nennt.
  Alte Einträge und falsche Uhren können es nicht erzeugen.
- „Last online" folgt der Empfangszeit im Postfach, nicht der Uhr des Kontakts.
- Ein Zeichen „da", das nach einem jüngeren „fort" ankommt, zeigt nichts mehr an.

### 3. Gelesen

Gelesen ist eine Nachricht, wenn mindestens die Hälfte ihrer Blase im Bild war, der Chat
offen und die App im Vordergrund. Gemeldet wird gesammelt, kurz danach. „Gelesen" fällt
nie zurück und belegt zugleich die Zustellung.

### 4. Grenzen

- Höchstens 20 Zeichen, ohne dass vom Kontakt etwas kommt; dann ist Ruhe.
- Zeichen zählen bei der Grenze für Nachsendungen mit und enden vor den Texten.
- Wer nur liest und nie schreibt, meldet nach etwa 100 Lesungen höchstens alle 10 min.

### 5. Einstellungen

„Read receipts" und „Show when I'm online", beide ab Werk an. Aus heißt: weder senden
noch sehen. Was bei ausgeschaltetem Schalter gelesen wird, wird auch später nie gemeldet.

## Acceptance Criteria

- [x] Zwei offene Chats antworten einander, ohne eine Kette auszulösen
- [x] Kein Zeichen ohne Anlass, höchstens ein laufender Wecker
- [x] Verlust, Verspätung, Doppeltes, Neustart und Uhrsprung (Zufallstest beider Seiten)
- [ ] Stromverbrauch auf einem Handy gemessen

## Nicht enthalten

Gruppen, „schreibt gerade".

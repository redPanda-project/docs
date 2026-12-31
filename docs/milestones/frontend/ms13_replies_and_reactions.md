# Frontend MS13: Antworten, Reaktionen, Weg einer Nachricht

## Status: Done (2026-12-31)

> **Backend-Abhängigkeit**: Keine. Für die Knoten sind es gewöhnliche Postfach-Einträge.

## Goal

Auf eine Nachricht antworten, mit einem Emoji reagieren und sehen, welchen Weg eine
Nachricht genommen hat. In Einzelchats und Gruppen gleich.

## Prerequisites

- Frontend MS06 Done — Zustellzustände, Nachsenden
- Frontend MS08 Done — bewiesener Absender in Gruppen
- Frontend MS11 Done — Gelesen

## Current State

| Component | File | Status |
|-----------|------|--------|
| Felder `reply_to`, `reaction` | `protos/client/channel_message.proto` (Felder 16, 17), LC `domain/reaction.dart`, `domain/message_body.dart` | Done |
| Reaktionen speichern, senden, empfangen | App `repositories/reaction_repository.dart`, `services/outbox_service.dart`, `services/message_sync_service.dart` | Done |
| Zeiten je Zustand | App `repositories/message_repository.dart`, `screens/chat/delivery_sheet.dart` | Done |
| Oberfläche | App `screens/chat/` | Done |
| Database | `database.dart` (`reactions`; `messages.reply_to`, `routed_at`, `delivered_at`, `read_at`) | Done, nicht destruktiv |

## Spec

### 1. Wire

```
bytes reply_to = 16;     // message_id der Nachricht, auf die geantwortet wird
Reaction reaction = 17;  // nie eine Chatzeile, aber bestätigt wie eine Nachricht

message Reaction {
  enum Kind { UNSPECIFIED = 0; NONE = 1; THUMBS_UP = 2; HEART = 3; LAUGH = 4;
              SURPRISED = 5; SAD = 6; THANKS = 7; }
  bytes target = 1;
  Kind kind = 2;         // NONE: zurückgenommen
}
```

Ein Zitat reist **nie als Text**, nur als Kennung. Die Art ist eine Zahl statt eines
Textes: Unbekanntes ist nicht darstellbar, und die Länge steht fest.

### 2. Antworten

Der Empfänger schlägt die Kennung in seinem Chat nach. Fehlt die Nachricht, steht dort
„Message not available", auch wenn sie aus der Zeit vor dem eigenen Beitritt stammt.

### 3. Reaktionen

- Eine je Person und Nachricht. Es gilt die neueste nach (Zeit des Absenders, Kennung);
  wer reagiert, zählt seine Zeit dabei immer weiter, auch bei verstellter Uhr. Zweimal
  oder vertauscht Zugestelltes ändert so nichts.
- Eine zurückgenommene bleibt als leerer Eintrag stehen, damit eine verspätete ältere
  sie nicht zurückholt.
- Gesendet wird über dieselbe Warteschlange wie eine Nachricht, mit denselben Grenzen
  fürs Nachsenden. Eine neue ersetzt die noch nicht bestätigte.
- Sie zählt nicht als ungelesen, erscheint nicht in der Übersicht und löst keinen
  Hinweis aus.
- Eine Reaktion darf vor ihrer Nachricht ankommen. Aufgehoben werden je Person und Chat
  höchstens 64 solche, 30 Tage lang.
- In Gruppen gilt der bewiesene Absender.

### 4. Weg einer Nachricht

„Info" zeigt: geschrieben, im Postfach, zugestellt, gelesen. Jede Zeit ist die, zu der
**dieses Handy** davon erfuhr, nicht die des Ereignisses. Was nicht bekannt ist, steht
ohne Zeit da; das gilt auch für alles von vor diesem Stand. In Gruppen zählt der
Zeitpunkt, zu dem alle bestätigt hatten.

- Gelesen beweist zugestellt: Kommt „gelesen" zuerst, gilt seine Zeit auch für die
  Zustellung, und eine Zeit fürs Postfach wird nicht mehr nachgetragen.
- Nur eine neue Bestätigung gibt eine Zeit. Eine wiederholte, oder ein Austritt, der die
  Gruppe vollständig macht, ändert höchstens den Zustand.
- Bei einem Bild zählt das Ende der Übertragung.

## Acceptance Criteria

- [x] Beide Seiten (und drei in einer Gruppe) zeigen am Ende dieselben Reaktionen, bei
      Verlust, Vertauschen, Verdoppeln, Neustart und verstellter Uhr (Zufallstest)
- [x] Kontakt entfernen oder Gruppe löschen nimmt alles mit
- [x] Bedienbar mit Vorlesen und großer Schrift

## Nicht enthalten

Wer in einer Gruppe reagiert hat (nur die Anzahl), andere Emojis, Hinweise auf
Reaktionen, „schreibt gerade", Lesezeiten in Gruppen.

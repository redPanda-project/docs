# Frontend MS10: Bilder im Einzelchat

## Status: Done (2026-12-31)

> **Backend-Abhängigkeit**: Keine. Für die Knoten sind Stücke eines Bildes gewöhnliche Postfach-Einträge.

## Goal

Kleine Bilder (höchstens 50 KB) in 1:1-Chats, so verlässlich wie ein Text, ohne
Texte aufzuhalten. Ort, Aufnahmezeit und Gerät des Fotos verlassen das Handy nicht.

## Prerequisites

- Frontend MS03b Done — Kanal-Ratchet
- Frontend MS04 Done — Garlic-Routing
- Frontend MS06 Done — Empfangsbestätigungen

## Current State

| Component | File | Status |
|-----------|------|--------|
| Verweis, Rückmeldung | LC `domain/picture_reference.dart`, `protos/client/channel_message.proto` (Felder 12, 13) | Done |
| Stücke versiegeln und öffnen | LC `crypto/picture_pieces.dart` | Done |
| Zustand, Nachfragen, Nachschicken | App `services/picture_service.dart`, `repositories/picture_repository.dart` | Done |
| Dateien | App `services/picture_files.dart` | Done, iOS ungeprüft |
| Auswahl und Neuberechnung | App `services/picture_picker.dart`, `services/picture_preparation.dart` | Done, iOS ungeprüft |
| Oberfläche | App `screens/chat/picture_*.dart` | Done |
| Database | `database.dart` (`pictures`, `picture_pieces`, `messages.type = 2`) | Done, nicht destruktiv |

## Spec

### 1. Drei Dinge reisen

1. Die **Bildnachricht**: eine normale Chatnachricht mit einem Verweis (Feld 12);
   `content` ist die Bildunterschrift. Sie läuft durch dieselbe Warteschlange wie
   ein Text und wird ebenso bestätigt.
2. Die **Stücke**: eigene Postfach-Einträge, versiegelt mit einem Schlüssel nur für
   dieses Bild. Sie bewegen den Ratchet nicht.
3. Die **Rückmeldung** des Empfängers (Feld 13): was fehlt, was vollständig ist, was
   er ablehnt. Nie eine Chatnachricht, nie bestätigt.

```
message Picture {
  uint32 version = 1; bytes key = 2; uint32 size = 3; bytes sha256 = 4;
  oneof place { MailboxPieces mailbox = 5; }
}
message MailboxPieces { bytes id = 1; uint32 count = 2; uint32 piece_size = 3; }
```

Der Ablageort steht getrennt vom Bild; ein anderer Ort wäre ein weiterer Zweig von
`place`. Eine unbekannte Version zeigt den Text und den Satz, dass eine neuere App
nötig ist.

### 2. Envelope v7 — ein Stück

```
[0x07][id 16][nonce 12][AES-256-GCM(index 2 BE + Daten) + tag 16]
```

Schlüssel: 32 Zufallsbytes je Bild. Nonce: bei jedem Senden neu, auch beim
Nachschicken. Chat, Bild und Aufteilung stehen in den authentisierten Daten, der
Index im Verschlüsselten. Die Stückgröße wird aus dem berechnet, was vier Stationen
tragen (heute 1630 Byte, 32 Stücke für 50 KB).

**Was Knoten sehen:** Die Bild-Id steht offen auf jedem Stück. Ein Knoten kann Stücke
eines Bildes zusammenzählen, aber weder den Inhalt noch den Chat erkennen.

### 3. Senden

- Höchstens acht unbestätigte Bilder je Chat. Das neunte wartet, Texte gehen vorbei.
- Die Stücke folgen, sobald die Bildnachricht im Postfach liegt. Vor jedem Stück geht
  wartender Text.
- „Fehlend" startet eine neue Runde nach 30 s, 2 min, 10 min, 1 h, 6 h, dann täglich.
  Bleibt der Empfänger still, geht in größer werdenden Abständen ein einzelnes Stück.
- Ende nach 30 Tagen, oder wenn der Empfänger ablehnt.

### 4. Empfangen

- Stücke dürfen vor ihrer Nachricht ankommen und werden bis zu 7 Tage aufgehoben, mit
  fester Obergrenze (300 je Chat, 1000 insgesamt).
- Nachgefragt wird nach 45 s Ruhe, dann seltener.
- Fertig ist ein Bild erst, wenn Größe und Prüfsumme stimmen und Datei und Zeile stehen.
- Höchstens 2048 Punkte je Seite, nur JPEG.

### 5. Vor dem Senden

Das Foto wird entschlüsselt, gedreht, verkleinert und aus den nackten Bildpunkten neu
geschrieben, bis es in 50 KB passt. Angaben zu Ort, Zeit und Gerät können so nicht
mitkommen.

### 6. Chat-UI

Knopf links neben dem Eingabefeld (Kamera oder Galerie), Vorschau, Bildunterschrift bis
900 Byte. In der Blase quadratisch beschnitten, in der Vollansicht ganz, dort „Save".
„Delivered" und „Read" stehen erst da, wenn das ganze Bild angekommen ist.

## Acceptance Criteria

- [x] Beide Seiten haben am Ende dieselben Bytes, bei Verlust, Vertauschen, Neustart
      und verstellter Uhr (Zufallstest beider Seiten)
- [x] Ein Text wartet nie auf ein Bild
- [x] Kontakt entfernen löscht Zeilen und Dateien
- [ ] iOS geprüft (Auswahl, Speichern, Ausschluss vom Backup)
- [ ] Stromverbrauch und Dauer auf einem Handy gemessen

## Nicht enthalten

Bilder in Gruppen, Videos, andere Dateien.

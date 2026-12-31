# Frontend MS12: Namen beim Koppeln

## Status: Done (2026-12-30)

> **Backend-Abhängigkeit**: Keine.

## Goal

Wer einen Code zeigt, muss nicht mehr eintippen, wer ihn gescannt hat. Der eigene Name
aus den Einstellungen reist verschlüsselt im Chat mit.

## Prerequisites

- Frontend MS03b Done — Kanal-Ratchet

## Current State

| Component | File | Status |
|-----------|------|--------|
| Feld `sender_name` | `protos/client/channel_message.proto` (Feld 14), LC `crypto/channel_message.dart` | Done |
| Säubern und Speichern | App `repositories/profile_repository.dart`, `services/message_sync_service.dart` | Done |
| Database | `database.dart` (`channels.name_by_hand`) | Done, nicht destruktiv |

## Spec

- Der Name geht mit jeder Chatnachricht mit, in die er noch passt, und mit der letzten
  Nachricht des Wörtervergleichs. Kein eigenes Paket. Ein neuer Name kommt so mit der
  nächsten Nachricht an.
- Er wird **nie unter den Schlüsseln gesendet, die der QR-Code verrät**: Vor der ersten
  Antwort des Kontakts trägt ihn nichts, und ein empfangener zählt erst ab dieser Antwort.
- Er kostet eine Nachricht weder ihren Platz in einem Paket noch ihre Bestätigung.
- Ein selbst getippter Name wird nie ersetzt.
- Empfangene Namen werden gesäubert (Steuer-, Richtungs- und unsichtbare Zeichen,
  Zeilenumbrüche) und gekürzt wie der eigene. Sie stehen in keinem Protokoll.
- „Who scanned your code?" erscheint nur noch, wenn kein Name kam oder die Wörter nicht
  verglichen werden können.

Der Name ist eine Angabe des Kontakts, kein Beweis. Ob niemand dazwischen sitzt, klärt
der Vergleich der Wörter.

## Acceptance Criteria

- [x] Beide Seiten zeigen nach dem Koppeln den Namen des anderen
- [x] Kein Name vor der ersten Antwort des Kontakts
- [x] Ein getippter Name bleibt

## Bekannte Grenze

Eine verspätete ältere Nachricht kann einen früheren Namen zurückbringen, bis die nächste
ankommt.

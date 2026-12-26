# KONTEKST

---
service: "<nazwa-uslugi>"
owners:
  team: "<zespol-odpowiedzialny>"
  approvers: ["<osoba-lub-grupa-1>", "<osoba-lub-grupa-2>"]
channels:
  slack: "#<kanal-uslugi>"
  incidents: "#<kanal-incydentow>"
context_version: "1.0.0"
last_reviewed: "YYYY-MM-DD"
---

# Kontekst usługi: <nazwa-uslugi>

## 1. Kod źródłowy i zakres
- Główne moduły: `src/...`
- Pliki wrażliwe / krytyczne: `src/payments/...`, `migrations/...`

## 2. Architektura i zależności
- Zależności synchroniczne: `<usluga-a>`, `<zewnetrzne-api>`
- Zależności asynchroniczne / kolejki: `<temat-pubsub-lub-broker>`
- Uwagi o spójności i współbieżności (np. klucze idempotencyjne, OCC, blokady).

## 3. Standardy i bezpieczeństwo
- Zasady kodu: `<link-do-standardow-lub-reguly>`
- Polityki wdrożeniowe / egress / auth: `<ograniczenia-iam-zero-trust>`
- Wymagane akceptacje PR: kto musi zatwierdzić zmiany (szczególnie przy płatnościach i retry).

## 4. Testowanie i weryfikacja
- Wymagane testy przed merge: unit / integracyjne / kontraktowe / testy idempotencji.
- Ostatni wynik / komenda uruchomieniowa: `cargo test` / `go test ./...` / `pytest`

## 5. Przepływ pracy agenta (7 kroków)
1. Analiza zadania i repozytorium.
2. Pobranie architektury i ograniczeń (w tym tego pliku).
3. Plan implementacji (z uwzględnieniem ryzyk, np. podwójnych płatności).
4. Wprowadzenie zmian + aktualizacja kontekstu.
5. Uruchomienie kontroli i testów.
6. Utworzenie PR z odniesieniem do właścicieli.
7. Powiadomienie zespołu na właściwym kanale.

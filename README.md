# Quizomator PWA

Quizomator to uniwersalna aplikacja do quizów z wymiennymi bazami pytań JSON.

## Funkcje

- Menedżer baz pytań JSON.
- Import jednej albo wielu baz naraz.
- Zapis baz lokalnie w IndexedDB.
- Wybór jednej albo kilku baz do quizu.
- Walidator formatu JSON.
- Kafelkowe odpowiedzi.
- Mapa pytań.
- Tryb ciemny.
- Muzyka generowana w JavaScripcie + mute.
- Quiz tylko z błędnych odpowiedzi.
- Kontynuacja ostatniego quizu.
- PWA: manifest + service worker + ikony.
- Tryb offline po pierwszym uruchomieniu przez HTTP/HTTPS.

## Format bazy pytań

```json
[
  {
    "question": "Treść pytania",
    "answers": ["A", "B", "C"],
    "correctAnswers": [1]
  }
]
```

Pola opcjonalne: `category`, `difficulty`, `explanation`.

Indeksy w `correctAnswers` liczą się od zera.

## Uruchomienie lokalne

W folderze projektu wpisz:

```bash
python -m http.server
```

Potem otwórz:

```text
http://localhost:8000
```

## Hosting

Najprościej wrzucić zawartość folderu `quizomator-pwa` na GitHub Pages albo Netlify.

## iPhone

Otwórz link w Safari → udostępnianie → „Dodaj do ekranu początkowego”.

## Android

Otwórz link w Chrome → menu → „Zainstaluj aplikację” albo „Dodaj do ekranu głównego”.

## Ważne

Bazy pytań są przechowywane lokalnie na urządzeniu. Jeśli wyczyścisz dane strony/przeglądarki, zapisane bazy mogą zniknąć. Dlatego aplikacja ma opcję eksportu bazy do JSON.

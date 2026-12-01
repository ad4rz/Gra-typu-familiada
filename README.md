# Familiada Weselna

Aplikacja desktopowa (Electron) z grą w stylu „Familiady”, stworzona do prowadzenia zabawy na weselu. Działa w dwóch oknach: **Panel Prowadzącego** dla wodzireja i **Plansza** wyświetlana gościom na projektorze. Całość działa offline.

![Electron](https://img.shields.io/badge/Electron-31-47848F?logo=electron&logoColor=white)
![Platformy](https://img.shields.io/badge/platformy-Windows%20%7C%20macOS-lightgrey)
![Licencja](https://img.shields.io/badge/licencja-MIT-green)

## Jak to działa

| Okno | Dla kogo | Zawartość |
| --- | --- | --- |
| **Panel Prowadzącego** | wodzirej / starosta | konfiguracja gry, odsłanianie odpowiedzi, przyznawanie punktów, dodawanie X, edytor pytań, ustawienia ekranów |
| **Plansza** | goście (projektor) | tablica odpowiedzi, wyniki drużyn i błędy – bez żadnych przycisków sterujących |

Okna komunikują się przez Electron IPC. Stan gry jest wysyłany z panelu na planszę na żywo, bez internetu i bez przeglądarki. Dźwięki odtwarzane są tylko w oknie prowadzącego.

## Funkcje

- **Przebieg gry** – ekran konfiguracji (nazwy drużyn, wybór i kolejność pytań) → rundy → ekran zwycięzcy z konfetti lub remisem.
- **Rundy** – odsłanianie odpowiedzi, pula punktów, mnożnik rundy, do 3 błędów (X), przejście do poprzedniej i następnej rundy, ręczna korekta punktów drużyn.
- **Edytor pytań** – dodawanie, usuwanie i edycja pytań oraz odpowiedzi z punktacją. Zachowuje pozycję przewijania i kursora podczas edycji.
- **Bank pytań** – autozapis w katalogu danych użytkownika (przeżywa restart), import i eksport do pliku JSON przez natywne okna systemowe. Aplikacja startuje z gotowym zestawem 6 pytań weselnych, w tym finałowym.
- **Obsługa ekranów** – tryb automatyczny (plansza trafia na drugi monitor lub projektor w pełnym ekranie, a przy jednym ekranie okna układają się obok siebie bez nakładania) albo ręczny wybór monitora i trybu pełnoekranowego dla każdego okna. Ustawienia są zapamiętywane.
- **Skróty** – `F11` przełącza pełny ekran, `Esc` z niego wychodzi (osobno dla każdego okna).
- **Odporność na pomyłki** – zamknięta przez przypadek plansza wraca przyciskiem **„Pokaż okno Planszy”** z aktualnym stanem gry.
- **Dźwięk** – efekty poprawnej i błędnej odpowiedzi z plików MP3, z syntetycznym zapasem (Web Audio), gdy pliku brakuje; przełącznik wyciszenia w panelu.

## Wymagania

- [Node.js](https://nodejs.org) 18 lub nowszy (zawiera `npm`)
- Windows lub macOS do uruchomienia gotowej aplikacji

## Uruchomienie w trybie deweloperskim

```bash
npm install
npm start
```

Otworzą się oba okna. Przy dwóch monitorach plansza sama przejdzie na drugi ekran.

## Budowanie wersji instalacyjnej

```bash
npm run dist:win            # Windows: instalator NSIS + wersja portable (x64)
npm run dist:win:portable   # tylko wersja portable – wygodna na pendrive
npm run dist:mac            # macOS: DMG + ZIP (x64 i arm64)
```

Gotowe pliki trafiają do katalogu `release/`. Budowanie najpewniej działa na docelowym systemie (cross-build bywa zawodny).

### Automatyczny build w chmurze

Workflow GitHub Actions (`.github/workflows/build.yml`) buduje aplikację na `windows-latest` i `macos-latest` przy każdym pushu na `main` oraz ręcznie z zakładki **Actions**. Gotowe pliki są dostępne jako artefakty (`familiada-weselna-windows`, `familiada-weselna-macos`).

> **Uwaga:** aplikacja nie jest podpisana certyfikatem. Windows SmartScreen może pokazać ostrzeżenie („Więcej informacji” → „Uruchom mimo to”), a macOS zablokować pierwsze uruchomienie (prawy przycisk na aplikacji → „Otwórz”).

## Struktura projektu

```
.
├── main.js                  # proces główny: okna, układ na ekranach, IPC, dialogi plików, zapis danych
├── preload.js               # bezpieczny most (contextBridge) między procesem głównym a oknami
├── src/
│   ├── host.html            # struktura okna prowadzącego
│   ├── host-renderer.js     # logika gry: rundy, punkty, X, edytor pytań, dźwięk
│   ├── board.html           # struktura okna planszy (tylko wyświetlanie)
│   ├── board-renderer.js    # odbiera stan gry przez IPC i rysuje planszę
│   ├── style.css            # wspólny styl obu okien
│   └── Minecraft.ttf        # czcionka planszy
├── assets/                  # ikony, logo, dźwięki (MP3)
├── .github/workflows/       # CI: build Windows i macOS
└── package.json             # konfiguracja npm i electron-builder
```

## Bezpieczeństwo

Okna działają z izolacją kontekstu: dostęp do systemu plików i dialogów jest wystawiony wyłącznie przez wąskie API w `preload.js` (`contextBridge`), a strony mają restrykcyjną politykę Content-Security-Policy.

## Dane aplikacji

Bank pytań (`pytania-bank.json`) i ustawienia ekranów (`display-settings.json`) są zapisywane w katalogu danych użytkownika (np. `%APPDATA%\familiada-weselna` na Windows), a nie w folderze instalacyjnym.

## Autor i licencja

Adrian Węglarz – licencja MIT.

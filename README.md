# Tysiąc Legends (iOS)

Aplikacja iOS to WebView, który otwiera grę z `assets/game/index.html`. Ta sama gra działa w przeglądarce i w aplikacji.

## GitHub
Wrzuć całą zawartość folderu do repozytorium (najlepiej prywatnego) na branch `main`.

## Codemagic
- Workflow `tysiac-ios` z `codemagic.yaml`.
- Przy pierwszym buildzie skrypt tworzy folder `ios/`.
- Wymagane: konto Apple Developer i połączenie App Store Connect (bundle ID `pl.igor.tysiac`).

## Uwaga
Login i hasło developera są w `assets/game/index.html`. Przed publikacją w App Store usuń zakładkę Developer.

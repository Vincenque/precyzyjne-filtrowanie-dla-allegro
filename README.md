<!-- Treści są generowane przez AI na podstawie promptów Vincenque (https://github.com/Vincenque) -->

# Precyzyjne Filtrowanie dla Allegro

Rozszerzenie do przeglądarki Chrome (Manifest V3) zaprojektowane jako uzupełnienie wyszukiwarki w serwisie Allegro.pl. Umożliwia precyzyjne filtrowanie ofert według własnych widełek ocen produktu i minimalnej liczby opinii, a także poprawia czytelność listy wyników.

## Główne funkcje

- **Precyzyjny zakres ocen:** Filtrowanie produktów według dokładnych progów od–do (np. od `4.75` do `5.00`).
- **Minimalna liczba opinii:** Opcjonalne odfiltrowanie ofert z małą liczbą recenzji.
- **Nieskończone przewijanie:** Automatyczne doczytywanie kolejnych stron wyników podczas przewijania w dół.
- **Wyróżnianie ofert płatnych:** Delikatne kolorowanie tła dla ofert oznaczonych jako **Sponsorowane** (jasnoniebieskie tło) oraz **Promowane** (jasnożółte tło).
- **Szybki przełącznik i legenda:** Wygodny suwak włączania/wyłączania rozszerzenia wraz z legendą kolorów dostępny zarówno w okienku rozszerzenia (popup), jak i na górnym pasku strony.

## Sposób użycia

1. Zainstaluj rozszerzenie w przeglądarce Chrome (lub przeglądarce opartej na Chromium). Na Macu możesz też [wypróbować je w Safari](#safari-na-macu-eksperymentalnie).
2. Otwórz listę produktów w serwisie Allegro.pl.
3. W lewym panelu filtrów wybierz opcję **Własny precyzyjny zakres** w sekcji **Ocena produktu** (lub skorzystaj z sekcji zastępczej **Ocena produktu (Własny zakres)**).
4. Wpisz docelowy zakres ocen i opcjonalnie zaznacz pole **Min. liczba opinii**, podając próg.
5. Kliknij **Zastosuj filtry**, aby przefiltrować listę i automatycznie doczytać pasujące oferty.
6. Aby tymczasowo przywrócić oryginalny widok Allegro, wyłącz rozszerzenie suwakiem w górnym pasku strony lub po kliknięciu ikony wtyczki.

## Safari na Macu (eksperymentalnie)

Safari wczytuje ten sam kod, bez Xcode i bez konta deweloperskiego Apple:

1. Pobierz repozytorium (**Code → Download ZIP**) i rozpakuj je.
2. W **Safari → Ustawienia → Zaawansowane** włącz **Pokaż funkcje dla deweloperów www**. Jeśli widzisz już kartę **Deweloper**, pomiń ten krok.
3. W **Ustawienia → Deweloper** kliknij **Dodaj rozszerzenie tymczasowe…** i wskaż folder z plikiem `manifest.json`.
4. W **Ustawienia → Rozszerzenia** włącz **Precyzyjne Filtrowanie dla Allegro**.
5. Otwórz Allegro.pl, kliknij ikonę rozszerzenia na pasku narzędzi, zezwól na dostęp do tej witryny i odśwież stronę.

Safari usuwa rozszerzenie tymczasowe po zamknięciu przeglądarki lub po 24 godzinach.

## Prywatność

Rozszerzenie działa w pełni lokalnie w przeglądarce i nie przesyła żadnych danych do serwerów zewnętrznych. Szczegóły znajdują się w pliku [PRIVACY.md](PRIVACY.md).

## Autorstwo

Głównym twórcą kodu i dokumentacji tego projektu jest **AI**, natomiast **Vincenque** ([github.com/Vincenque](https://github.com/Vincenque)) pełni rolę pomysłodawcy i promptera kierującego rozwojem rozszerzenia. Kod źródłowy jest w pełni otwarty i dostępny w repozytorium: [https://github.com/Vincenque/precyzyjne-filtrowanie-dla-allegro](https://github.com/Vincenque/precyzyjne-filtrowanie-dla-allegro).

## Zastrzeżenie

Projekt jest niezależnym, nieoficjalnym rozszerzeniem i nie jest powiązany z Allegro sp. z o.o.

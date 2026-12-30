<!-- Treści są generowane przez AI na podstawie promptów Vincenque (https://github.com/Vincenque) -->

<h1 align="center"><img src="icon128.png" width="44" align="middle" alt=""> Precyzyjne Filtrowanie dla Allegro</h1>

<p align="center">
  Własny zakres ocen, minimalna liczba opinii i wyróżnione oferty płatne na <a href="https://allegro.pl/"><strong>Allegro.pl</strong></a>.
</p>

<p align="center">
  <a href="manifest.json"><img src="https://img.shields.io/github/manifest-json/v/Vincenque/precyzyjne-filtrowanie-dla-allegro?label=wersja&color=ff5a00" alt="Wersja rozszerzenia"></a>
  <a href="#instalacja"><img src="https://img.shields.io/badge/Chrome-Manifest%20V3-1b68ac" alt="Chrome, Manifest V3"></a>
  <a href="#safari-na-macu"><img src="https://img.shields.io/badge/Safari-macOS-0a84ff" alt="Safari na macOS"></a>
  <a href="PRIVACY.md"><img src="https://img.shields.io/badge/dane-tylko%20lokalnie-7353aa" alt="Dane zostają w przeglądarce"></a>
</p>

<p align="center">
  <a href="#instalacja">Instalacja</a> ·
  <a href="#pierwszy-filtr">Pierwszy filtr</a> ·
  <a href="#najczęstsze-pytania">Pytania</a> ·
  <a href="PRIVACY.md">Prywatność</a> ·
  <a href="https://github.com/Vincenque/precyzyjne-filtrowanie-dla-allegro/issues">Zgłoś błąd</a>
</p>

![Makieta Safari z rozszerzeniem. Po lewej własny zakres ocen od 4.90 do 5.00 i minimum 100 opinii, obok trzy pasujące czajniki, a nad nimi okienko z przełącznikiem i legendą kolorów.](docs/makieta-safari.webp)

<p align="center"><em>Rozszerzenie w Safari na przykładowej stronie. Tak samo działa w Chrome i przeglądarkach opartych na Chromium.</em></p>

## Główne funkcje

- **Precyzyjny zakres ocen.** Allegro ma trzy progi: 5,0, od 4,8 i od 4,6. Tutaj wpisujesz dowolny zakres, na przykład od `4.75` do `5.00`.
- **Minimalna liczba opinii.** Produkt z oceną 5,00 i sześcioma opiniami nie musi wygrywać z produktem, który oceniło 300 osób.
- **Nieskończone przewijanie.** Kolejne strony wyników doczytują się podczas przewijania w dół.
- **Wyróżnione oferty płatne.** Oferty **sponsorowane** mają jasnoniebieskie tło, a **promowane** jasnożółte.
- **Szybki przełącznik.** Rozszerzenie wyłączysz suwakiem na górze strony lub w okienku na pasku przeglądarki.

## Pierwszy filtr

1. [Zainstaluj rozszerzenie](#instalacja) i wyszukaj dowolny produkt na [Allegro.pl](https://allegro.pl/).
2. W lewej kolumnie znajdź sekcję **Ocena produktu**. Często jest blisko końca filtrów i trzeba ją rozwinąć.
3. Wybierz **Własny precyzyjny zakres** i wpisz oceny od–do. Możesz też zaznaczyć **Min. liczba opinii** i podać próg.
4. Kliknij **Zastosuj filtry**. Zostaną tylko pasujące oferty, a kolejne doczytają się same.

![Dwa okna Safari obok siebie. Po lewej filtr Allegro od 4,8 pokazuje sześć czajników. Po prawej własny zakres od 4.90 do 5.00 i minimum 100 opinii zostawiają trzy.](docs/makieta-filtr.webp)

<p align="center"><em>Po lewej filtr Allegro „od 4,8”, po prawej własny zakres i minimum 100 opinii.</em></p>

## Instalacja

[**Pobierz ZIP z kodem**](https://github.com/Vincenque/precyzyjne-filtrowanie-dla-allegro/archive/refs/heads/main.zip) i rozpakuj go. Ten sam folder działa w Chrome i w Safari.

### Chrome i przeglądarki oparte na Chromium

1. Otwórz `chrome://extensions` i włącz **Tryb dewelopera**.
2. Kliknij **Załaduj rozpakowane** i wskaż folder z plikiem `manifest.json`.
3. Odśwież otwarte karty Allegro.

### Safari na Macu

Bez Xcode i bez konta deweloperskiego Apple:

1. W **Safari → Ustawienia → Zaawansowane** włącz **Pokaż funkcje dla deweloperów www**. Jeśli widzisz już kartę **Deweloper**, pomiń ten krok.
2. W **Ustawienia → Deweloper** kliknij **Dodaj rozszerzenie tymczasowe…** i wskaż folder z plikiem `manifest.json`.
3. W **Ustawienia → Rozszerzenia** włącz **Precyzyjne Filtrowanie dla Allegro**.
4. Otwórz Allegro.pl, kliknij ikonę rozszerzenia na pasku narzędzi, zezwól na dostęp do tej witryny i odśwież stronę.

![Makieta ustawień Safari. Na karcie Rozszerzenia, w sekcji Tymczasowe, włączone jest Precyzyjne Filtrowanie dla Allegro.](docs/makieta-ustawienia.webp)

> [!NOTE]
> Safari usuwa rozszerzenie tymczasowe po zamknięciu przeglądarki lub po 24 godzinach. Wtedy powtórz kroki 2–4.

## Najczęstsze pytania

<details>
<summary><strong>Nie widzę opcji „Własny precyzyjny zakres”</strong></summary>

Rozwiń sekcję **Ocena produktu** w lewej kolumnie. Jeśli dana lista jej nie ma, rozszerzenie dodaje własną sekcję **Ocena produktu (Własny zakres)**.

Jeśli brakuje też białego paska na górze strony, sprawdź, czy rozszerzenie jest włączone i ma dostęp do Allegro.pl, a potem odśwież kartę.

</details>

<details>
<summary><strong>Jak wrócić do zwykłego widoku Allegro?</strong></summary>

Wyłącz rozszerzenie suwakiem na górze strony lub w okienku po kliknięciu ikony. Strona się odświeży, a stan przełącznika zostanie zapamiętany.

</details>

<details>
<summary><strong>Dlaczego filtr nie ukrywa ofert na liście ofert jednego produktu?</strong></summary>

Na stronach „zobacz oferty” kafelki nie mają ocen produktu, dlatego filtr jest tam wstrzymany.

</details>

## Prywatność

Rozszerzenie działa w pełni lokalnie i nie wysyła żadnych danych na zewnętrzne serwery. Prosi tylko o dostęp do Allegro.pl i o pamięć na własne ustawienia. Szczegóły są w pliku [PRIVACY.md](PRIVACY.md).

## Autorstwo

Głównym twórcą kodu i dokumentacji tego projektu jest **AI**, natomiast **Vincenque** ([github.com/Vincenque](https://github.com/Vincenque)) pełni rolę pomysłodawcy i promptera kierującego rozwojem rozszerzenia. Kod źródłowy jest w pełni otwarty i dostępny w [repozytorium](https://github.com/Vincenque/precyzyjne-filtrowanie-dla-allegro).

## Zastrzeżenie

Projekt jest niezależnym, nieoficjalnym rozszerzeniem i nie jest powiązany z Allegro sp. z o.o.

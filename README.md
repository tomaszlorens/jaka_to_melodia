# Jaka to melodia? · Skolim Edition

Imprezowa gra muzyczna polegająca na rozpoznawaniu utworów Skolima po krótkich fragmentach odtwarzanych z YouTube.

## Uruchomienie lokalne

Aplikacja jest statyczną stroną HTML/CSS/JavaScript, bez procesu buildowania i zależności npm.

1. Sklonuj repozytorium.
2. Uruchom serwer statyczny w katalogu projektu, np.:

```bash
python -m http.server 8000
```

3. Otwórz http://localhost:8000.

Nie zaleca się uruchamiania przez `file://`, ponieważ YouTube IFrame Player API i niektóre przeglądarkowe mechanizmy wymagają kontekstu HTTP/HTTPS.

## Mechanika

- Każda runda rozpoczyna się od 3 sekund utworu.
- Kolejne naciśnięcia „DŁUŻEJ!” odkrywają dodatkowe 2 sekundy tego samego materiału, aż do 15 sekund.
- Fragment jest kontynuowany od poprzedniego punktu końcowego, a nie losowany na nowo.
- Punktacja: 5, 4, 3, 2, 1, 1, 1.
- Ponowne odtworzenie aktualnie odkrytej części nie obniża punktów.
- Każda runda losuje nowy punkt startowy w przedziale 45–100 sekund. Odtwarzacz wymusza skok do tego punktu, zanim rozpocznie odliczanie fragmentu.
- Katalogi do wyboru: Skolim, Ariana Grande, Lady Gaga oraz miks Ariana + Lady Gaga z naprzemienną kolejką wykonawców.
- Dostępne tryby: klasyczny, drużynowy, kto pierwszy.
- Katalog można edytować oraz importować/eksportować w JSON.

## Motyw graficzny

W nagłówku wykorzystywana jest grafika palmowa z oficjalnego sklepu SKOLIM: [źródło grafiki](https://www.sklepskolim.pl/environment/cache/images/500_500_productGfx_100/IMG_7005.jpg). Obraz jest ładowany z serwera sklepu, nie jest kopiowany do repozytorium.

## YouTube

Aplikacja korzysta z oficjalnego YouTube IFrame Player API. Nie pobiera ani nie wyodrębnia plików audio. Niektóre filmy mogą mieć wyłączone osadzanie, ograniczenia regionalne lub inne ograniczenia; taki utwór jest pomijany. Zawartość obrazu w osadzonym playerze pozostaje pod kontrolą YouTube i właściciela materiału.

Katalog zawiera wybrane oficjalne teledyski z kanałów artystów: SKOLIM, Ariana Grande i Lady Gaga. Tytuły oraz identyfikatory YouTube zostały zweryfikowane podczas przygotowania katalogu.

## Dane i prywatność

Baza utworów, którą edytuje użytkownik, jest zapisywana w localStorage przeglądarki. Dane nie są wysyłane do serwera aplikacji. Eksport JSON pozwala przenieść bazę między urządzeniami.

## Publikacja

Projekt można opublikować przez GitHub Pages: w ustawieniach repozytorium wybierz Pages, źródło Deploy from a branch, gałąź `main` i katalog `/(root)`.

## Uwagi

To fanowska gra inspirowana teleturniejem muzycznym. Nie jest oficjalną aplikacją Skolima ani jego sklepu.

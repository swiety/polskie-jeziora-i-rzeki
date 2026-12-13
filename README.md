# Jeziora Polski

Wystarczy otworzyć `index.html`. Wszystkie dane, rysunki, style, kod i czcionki są w tym pliku. Gra działa offline. Nie potrzebuje serwera, konta ani instalacji. Odświeżenie strony zeruje wyniki i rekord serii.

## Publikacja na GitHub Pages

1. Umieść `index.html` w katalogu głównym repozytorium i zapisz zmianę w gałęzi `main`. Do publikacji wystarczy sam plik HTML.
2. W repozytorium przejdź do **Settings → Pages → Build and deployment**.
3. Wybierz **Deploy from a branch**, gałąź **main**, folder **/(root)** i **Save**.
4. Po ukończeniu publikacji otwórz link podany przez GitHub Pages.

[Instrukcja GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Nauka

- **Atlas jezior** pozwala przechodzić od listy do mapy i od punktu do nazwy. Wyszukiwarka przyjmuje nazwy oboczne i nazwy województw.
- **Wskaż na mapie** pozwala ćwiczyć położenie. Przy bliskich punktach kliknięcie lub dotknięcie najpierw powiększy mapę. Przyciski + i −, kółko myszy oraz gest dwoma palcami zmieniają skalę. Mała mapa przywraca pełny widok.
- **Podaj nazwę** wymaga samodzielnego wpisania odpowiedzi. Gra pomija wielkość liter, polskie znaki i opcjonalne słowo „jezioro” lub skrót „J.”. Celowo nie akceptuje innych literówek.
- Pierwsza runda zaczyna się od Śniardw. Pozostałe pytania są losowane bez powtórzeń. W ustawieniach można ćwiczyć grupy regionalne albo wybrać pełną rundę 64 pytań. Grupy to podział do ćwiczeń, nie granice administracyjne.
- Każde samodzielne trafienie daje 100 pkt i do 50 pkt premii za serię. Odpowiedź po podpowiedzi jest warta 50 pkt. Po zakończeniu rundy można osobno powtórzyć pomyłki, pominięcia i pytania z podpowiedzią.

## Mapa i weryfikacja

Zakres obejmuje wyłącznie 64 czerwone oznaczenia z mapy Sławomira Dmowskiego (geografia24.eu, Warszawa 2026) przekazanej do zadania. Nie publikujemy skanu. Grafika mapy jest niezależna. Rzeki i granice pochodzą z [Natural Earth](https://www.naturalearthdata.com/), skala 1:10 mln. Ilustracje drzew i gór są dekoracyjne. Punkty symbolizują akweny, nie pokazują ich linii brzegowych.

Porównanie z [oryginalnym arkuszem](https://www.purposegames.com/worksheet/geo-jeziora-game) i [Państwowym Rejestrem Nazw Geograficznych](https://dane.gov.pl/pl/dataset/780/resource/30103) wykonano na podstawie eksportu PRNG z 9 grudnia 2026 r. Weryfikacja obejmowała nazwę główną, nazwy oboczne, położenie i rodzaj obiektu. Poniższe numery oznaczają kolejność w arkuszu. Pominięto wpisy 65 i 66.

| Nr | Pisownia w quizie | Pisownia w grze |
|---:|---|---|
| 3 | Tatły | Tałty |
| 4 | Śniadrwy | Śniardwy |
| 11 | Selmet Wielki | Selmęt Wielki |
| 17 | Różnowskie | Rożnowskie |
| 18 | Czortyńskie | Czorsztyńskie |
| 22 | Gołczakowickie | Goczałkowickie |
| 33 | Głuszczyskie | Głuszyńskie |
| 34 | Głopło | Gopło |
| 35 | Podwidzkie | Powidzkie |
| 36 | Styrkowskie | Strykowskie |
| 37 | Zbąszńskie | Zbąszyńskie |
| 52 | Źarnowieckie | Żarnowieckie |
| 60 | Dręwieckie | Drwęckie |

### Różnice względem wcześniejszych danych

- Dla punktu 53 szkolny obrys obejmuje dwa sąsiednie akweny na Kaszubach. Oryginalny znacznik leży bliżej Raduńskiego Górnego, ale podpis szkolny brzmi „Raduńskie”. W grze jest jedno pytanie z tym podpisem i umownym punktem pośrodku między punktami PRNG dla Raduńskiego Górnego (114157) i Dolnego (114156). Gra przyjmuje każdą z tych trzech odpowiedzi. Osobny obiekt PRNG 114158 leży w innym miejscu.
- W punktach 62 i 63 wcześniejszy GeoJSON wskazywał rzeki. Dla Omulwi użyto jeziora PRNG 93150 zamiast rzeki 93151, a dla Dadaju jeziora 21196 zamiast rzeki 21198.
- Pozostałe 61 par współrzędnych zgadza się z wcześniejszym plikiem, w tym Żywieckie (164622) i Pilchowickie (101113). Wszystkie punkty wyznaczono od nowa na podstawie współrzędnych geograficznych.
- Betyń jest nazwą oboczną Wielkiego Bytynia. W grze występuje pod szkolną nazwą. Białe Włodawskie jest nazwą oboczną Jeziora Białego. Druzno jest nazwą główną, a Drużno oboczną.
- Współrzędne w `jeziora.geojson` mają kolejność długość, szerokość geograficzna. Plik służy do weryfikacji i dalszego wykorzystania. Gra ma własną kopię punktów w układzie mapy w `index.html`. Zmiana samego GeoJSON nie aktualizuje gry.

Font Nunito jest dołączony z licencją SIL Open Font License 1.1 wewnątrz pliku HTML.

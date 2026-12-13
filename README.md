# Polskie jeziora i rzeki

Wystarczy otworzyć `index.html`. Wszystkie dane, rysunki, style, kod i czcionki są w tym pliku. Gra działa offline. Nie potrzebuje serwera, konta ani instalacji. Odświeżenie strony zeruje wyniki i rekord serii.

## Publikacja na GitHub Pages

1. Umieść `index.html` w katalogu głównym repozytorium i zapisz zmianę w gałęzi `main`. Do publikacji wystarczy sam plik HTML.
2. W repozytorium przejdź do **Settings → Pages → Build and deployment**.
3. Wybierz **Deploy from a branch**, gałąź **main**, folder **/(root)** i **Save**.
4. Po ukończeniu publikacji otwórz link podany przez GitHub Pages.

[Instrukcja GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Nauka

Przełączniki **Jeziora** i **Rzeki** zmieniają temat. Każdy zachowuje własną rundę i rekord serii do czasu odświeżenia strony. Oba tematy działają w obu trybach. Wszystkie pytania, w tym pierwsze, są losowane bez powtórzeń w obrębie rundy.

- **Atlas jezior** pozwala przechodzić od listy do mapy i od punktu do nazwy. Wyszukiwarka przyjmuje nazwy oboczne i nazwy województw.
- **Atlas rzek** pokazuje przebieg rzeki, grupę ćwiczeniową i informację o ujściu. Po otwarciu dowolnej pozycji można wybierać kolejne rzeki na mapie.
- **Wskaż na mapie** pozwala ćwiczyć położenie. Wybierz punkt jeziora lub kliknij dowolny odcinek rzeki. Przy niejednoznacznym wskazaniu w miejscu połączenia rzek mapa powiększy się. Spróbuj ponownie nieco dalej od ujścia. Przy bliskich punktach kliknięcie lub dotknięcie najpierw powiększy mapę. Przyciski + i −, kółko myszy oraz gest dwoma palcami zmieniają skalę. Mała mapa przywraca pełny widok.
- **Podaj nazwę** wymaga samodzielnego wpisania odpowiedzi. Gra pomija wielkość liter, polskie znaki oraz opcjonalne określenia „rzeka”, „jezioro” i „J.”. Celowo nie akceptuje innych literówek.
- W **Ustawieniach rundy** można wybrać grupę, liczbę pytań lub pełny zestaw 64 jezior albo 100 rzek.
- Każde samodzielne trafienie daje 100 pkt i do 50 pkt premii za serię. Odpowiedź po podpowiedzi jest warta 50 pkt. Po zakończeniu rundy można osobno powtórzyć pomyłki, pominięcia i pytania z podpowiedzią.

## Mapa i weryfikacja

Zakres wyznaczają czerwone oznaczenia na dwóch mapach Sławomira Dmowskiego (geografia24.eu, Warszawa 2026). Granice i rzeki w tle trybu jezior pochodzą z [Natural Earth](https://www.naturalearthdata.com/), skala 1:10 mln. Ilustracje drzew i gór są dekoracyjne.

### Rzeki

Gra obejmuje 100 rzek opisanych na mapie, w tym odcinki poza Polską. Bystrzyca uchodząca do Odry oraz Bystrzyca uchodząca do Wieprza mają osobne pytania. W trybie wskazywania rozróżnia je opis, a w trybie wpisywania dla każdej wystarczy „Bystrzyca”.

Linie są uproszczonymi przebiegami odczytanymi z mapy szkolnej i przeliczonymi na współrzędne geograficzne. Zasięg mapy ogranicza długość części odcinków. Podział na sześć grup służy ćwiczeniom. Przykładowo Narew i Bug mają osobną grupę, choć należą do dorzecza Wisły.

Nazwy sprawdzano w [PRNG](https://www.geoportal.gov.pl/pl/dane/panstwowy-rejestr-nazw-geograficznych-prng/) oraz w materiałach Zintegrowanej Platformy Edukacyjnej o [systemach rzecznych](https://zpe.gov.pl/a/wisla-i-odra---walory-przyrodnicze-charakterystyka-systemow-rzecznych/DMxFNhiBz). Plik `rzeki.geojson` zawiera 100 linii w kolejności długość i szerokość geograficzna. Gra korzysta z wbudowanej kopii w układzie mapy. Zmiany w samym pliku GeoJSON nie aktualizują gry.

### Jeziora

64 punkty symbolizują akweny. Ich położenie odczytano z rejestru, z wyjątkiem opisanego poniżej wspólnego punktu dla jezior Raduńskich.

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

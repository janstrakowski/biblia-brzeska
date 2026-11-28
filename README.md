# Biblia Brzeska (1563)

Repozytorium zawiera pełny tekst **Biblii Brzeskiej** (zwanej również *Biblią Radziwiłłowską*) z 1563 roku w czystym formacie tekstowym (`UTF-8`), podzielony na 66 ksiąg Starego i Nowego Testamentu oraz poszczególne rozdziały i wersety.

📖 **Czytnik online (GitHub Pages):** [janstrakowski.github.io/biblia-brzeska](https://janstrakowski.github.io/biblia-brzeska/)

## O przekładzie

**Biblia Brzeska** została wydana w 1563 roku w Brześciu Litewskim nakładem księcia Mikołaja Radziwiłła Czarnego. Była pierwszym w historii pełnym polskim przekładem Pisma Świętego dokonanym bezpośrednio z języków oryginalnych: hebrajskiego, aramejskiego i greckiego (z uwzględnieniem m.in. łacińskich i francuskich przekładów humanistycznych). Nad tłumaczeniem przez sześć lat w Pińczowie pracował zespół polskich i zagranicznych uczonych oraz teologów reformacyjnych (m.in. Grzegorz Orszak, Piotr Statorius-Stojeński, Jean Thenaud, Jan Łaski, Marcin Krowicki, Szymon Zacjusz, Andrzej Trzecieski, Jakub Lubelczyk).

## Struktura repozytorium

- W głównym katalogu znajduje się **66 katalogów** odpowiadających księgom biblijnym w kolejności kanonicznej, nazwanych według schematu `NN-Nazwa-Ksiegi` (gdzie `NN` to dwucyfrowy numer księgi od `01` do `66`).
- Wewnątrz katalogu każdej księgi znajdują się pliki tekstowe poszczególnych rozdziałów o nazwach `NNN.txt` (gdzie `NNN` to trzycyfrowy numer rozdziału dopełniony zerami wiodącymi, np. `001.txt`, `002.txt`, ..., `150.txt`).
- W każdym pliku `NNN.txt` **jedna linijka odpowiada dokładnie jednemu wersetowi** (numer linii w pliku = numer wersetu w rozdziale, bez dodatkowych prefiksów liczbowych).

### Przykład (`01-1-Ksiega-Mojzeszowa/001.txt`)

```text
Naprzód stworzył Bóg niebo i ziemię.
A ziemia była niekształtowna i próżna i były ciemności nad przepaściami, a duch Boży przenaszał się nad wodami.
Tedy rzekł Bóg: Niech będzie światłość! I stała się światłość.
```

## Spis ksiąg

### Stary Testament (01–39)

| Nr | Katalog | Księga | Liczba rozdziałów | Liczba wersetów |
|---:|---|---|---:|---:|
| 01 | `01-1-Ksiega-Mojzeszowa` | 1 Księga Mojżeszowa (Rodzaju) | 50 | 1533 |
| 02 | `02-2-Ksiega-Mojzeszowa` | 2 Księga Mojżeszowa (Wyjścia) | 40 | 1213 |
| 03 | `03-3-Ksiega-Mojzeszowa` | 3 Księga Mojżeszowa (Kapłańska) | 27 | 859 |
| 04 | `04-4-Ksiega-Mojzeszowa` | 4 Księga Mojżeszowa (Liczb) | 36 | 1288 |
| 05 | `05-5-Ksiega-Mojzeszowa` | 5 Księga Mojżeszowa (Powtórzonego Prawa) | 34 | 959 |
| 06 | `06-Ksiega-Jozuego` | Księga Jozuego | 24 | 658 |
| 07 | `07-Ksiega-Sedziow` | Księga Sędziów | 21 | 618 |
| 08 | `08-Ksiega-Rut` | Księga Rut | 4 | 85 |
| 09 | `09-1-Ksiega-Samuela` | 1 Księga Samuela | 31 | 811 |
| 10 | `10-2-Ksiega-Samuela` | 2 Księga Samuela | 24 | 695 |
| 11 | `11-1-Ksiega-Krolewska` | 1 Księga Królewska | 22 | 817 |
| 12 | `12-2-Ksiega-Krolewska` | 2 Księga Królewska | 25 | 719 |
| 13 | `13-1-Ksiega-Kronik` | 1 Księga Kronik | 29 | 942 |
| 14 | `14-2-Ksiega-Kronik` | 2 Księga Kronik | 36 | 822 |
| 15 | `15-Ksiega-Ezdrasza` | Księga Ezdrasza | 10 | 280 |
| 16 | `16-Ksiega-Nehemiasza` | Księga Nehemiasza | 13 | 406 |
| 17 | `17-Ksiega-Estery` | Księga Estery | 10 | 167 |
| 18 | `18-Ksiega-Hioba` | Księga Hioba | 42 | 1070 |
| 19 | `19-Ksiega-Psalmow` | Księga Psalmów | 150 | 2530 |
| 20 | `20-Przypowiesci-Salomona` | Przypowieści Salomona | 31 | 915 |
| 21 | `21-Ksiega-Kaznodziei-Salomona` | Księga Kaznodziei Salomona | 12 | 222 |
| 22 | `22-Piesn-nad-Piesniami` | Pieśń nad Pieśniami | 8 | 117 |
| 23 | `23-Ksiega-Izajasza` | Księga Izajasza | 66 | 1291 |
| 24 | `24-Ksiega-Jeremiasza` | Księga Jeremiasza | 52 | 1364 |
| 25 | `25-Treny` | Treny | 5 | 154 |
| 26 | `26-Ksiega-Ezechiela` | Księga Ezechiela | 48 | 1273 |
| 27 | `27-Ksiega-Daniela` | Księga Daniela | 12 | 357 |
| 28 | `28-Ksiega-Ozeasza` | Księga Ozeasza | 14 | 197 |
| 29 | `29-Ksiega-Joela` | Księga Joela | 3 | 73 |
| 30 | `30-Ksiega-Amosa` | Księga Amosa | 9 | 146 |
| 31 | `31-Ksiega-Abdiasza` | Księga Abdiasza | 1 | 21 |
| 32 | `32-Ksiega-Jonasza` | Księga Jonasza | 4 | 48 |
| 33 | `33-Ksiega-Micheasza` | Księga Micheasza | 7 | 105 |
| 34 | `34-Ksiega-Nahuma` | Księga Nahuma | 3 | 47 |
| 35 | `35-Ksiega-Habakuka` | Księga Habakuka | 3 | 56 |
| 36 | `36-Ksiega-Sofoniasza` | Księga Sofoniasza | 3 | 53 |
| 37 | `37-Ksiega-Aggeusza` | Księga Aggeusza | 2 | 38 |
| 38 | `38-Ksiega-Zachariasza` | Księga Zachariasza | 14 | 211 |
| 39 | `39-Ksiega-Malachiasza` | Księga Malachiasza | 3 | 49 |

### Nowy Testament (40–66)

| Nr | Katalog | Księga | Liczba rozdziałów | Liczba wersetów |
|---:|---|---|---:|---:|
| 40 | `40-Ewangelia-Mateusza` | Ewangelia św. Mateusza | 28 | 1070 |
| 41 | `41-Ewangelia-Marka` | Ewangelia św. Marka | 16 | 678 |
| 42 | `42-Ewangelia-Lukasza` | Ewangelia św. Łukasza | 24 | 1151 |
| 43 | `43-Ewangelia-Jana` | Ewangelia św. Jana | 21 | 879 |
| 44 | `44-Dzieje-Apostolskie` | Dzieje Apostolskie | 28 | 1005 |
| 45 | `45-List-do-Rzymian` | List św. Pawła do Rzymian | 16 | 433 |
| 46 | `46-1-List-do-Koryntian` | 1 List św. Pawła do Koryntian | 16 | 437 |
| 47 | `47-2-List-do-Koryntian` | 2 List św. Pawła do Koryntian | 13 | 256 |
| 48 | `48-List-do-Galacjan` | List św. Pawła do Galacjan | 6 | 149 |
| 49 | `49-List-do-Efezjan` | List św. Pawła do Efezjan | 6 | 155 |
| 50 | `50-List-do-Filipian` | List św. Pawła do Filipian | 4 | 104 |
| 51 | `51-List-do-Kolosan` | List św. Pawła do Kolosan | 4 | 95 |
| 52 | `52-1-List-do-Tesaloniczan` | 1 List św. Pawła do Tesaloniczan | 5 | 89 |
| 53 | `53-2-List-do-Tesaloniczan` | 2 List św. Pawła do Tesaloniczan | 3 | 47 |
| 54 | `54-1-List-do-Tymoteusza` | 1 List św. Pawła do Tymoteusza | 6 | 113 |
| 55 | `55-2-List-do-Tymoteusza` | 2 List św. Pawła do Tymoteusza | 4 | 83 |
| 56 | `56-List-do-Tytusa` | List św. Pawła do Tytusa | 3 | 46 |
| 57 | `57-List-do-Filemona` | List św. Pawła do Filemona | 1 | 25 |
| 58 | `58-List-do-Hebrajczykow` | List do Hebrajczyków | 13 | 303 |
| 59 | `59-List-Jakuba` | List św. Jakuba | 5 | 108 |
| 60 | `60-1-List-Piotra` | 1 List św. Piotra | 5 | 105 |
| 61 | `61-2-List-Piotra` | 2 List św. Piotra | 3 | 61 |
| 62 | `62-1-List-Jana` | 1 List św. Jana | 5 | 105 |
| 63 | `63-2-List-Jana` | 2 List św. Jana | 1 | 13 |
| 64 | `64-3-List-Jana` | 3 List św. Jana | 1 | 15 |
| 65 | `65-List-Judy` | List św. Judy | 1 | 25 |
| 66 | `66-Objawienie-Jana` | Objawienie św. Jana | 22 | 405 |

## Statystyki

- **Księgi:** 66 (39 Starego Testamentu + 27 Nowego Testamentu)
- **Rozdziały:** 1 188
- **Wersety:** 31 164

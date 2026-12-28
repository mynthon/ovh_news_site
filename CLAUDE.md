# Serwis z newsami

Strona z newsami zebranymi z internetu, **uproszczonymi** (bez SEO-slopu: lania wody, powtórzeń,
akapitów pisanych pod wyszukiwarkę) i **przetłumaczonymi na kilka języków**.

Czytelnik ma dostać samą treść, krótko i w swoim języku. Projekt jest hobbystyczny, nie krytyczny,
więc przy wyborze między prostym a niezawodnym wygrywa proste.

Ten plik opisuje całość i powody decyzji. Szczegóły są w dokumentacji poszczególnych części
i nie powtarzamy ich tutaj.

## Elementy

| Element  | Katalog          | Gdzie działa                     | Stan                               |
|----------|------------------|----------------------------------|------------------------------------|
| dbapi    | `dbapi/`         | współdzielony hosting (PHP)      | działa: kolejka `to_scrap`, tagi   |
| scraper  | `news_scrapers/` | lokalnie, w kontenerze           | planowanie, kodu jeszcze nie ma    |
| front    | jeszcze nie ma   | współdzielony hosting (PHP)      | nierozpoczęty                      |

W `news_scrapers/` będą dwa rodzaje procesów: **scrapery** (zbierają adresy i pobierają oryginały)
oraz **przetwarzanie** (upraszcza i tłumaczy oryginały). To osobne procesy, które łączy tylko dbapi.

Pomocniczo `deploy/`: skrypt budujący paczki do ręcznego wgrania po FTP. Nie jest częścią serwisu.

Przed pracą nad daną częścią przeczytaj:

- `dbapi/CLAUDE.md`: zasady API, bazy i migracji, ograniczenia hostingu,
- `news_scrapers/PLAN.md`: ustalenia o scraperze i docelowy schemat tabel,
- `deploy/README.md`: jak działa deploy.

## Przepływ danych

    serwisy źródłowe
          |
          v
    +---- lokalnie ---------------+
    |  scraper    przetwarzanie   |
    +-----|-------------|---------+
          |             |   HTTP + passphrase
          v             v
    +---- hosting ----------------+
    |   dbapi  <--HTTP--  front   | --> czytelnik
    |     |                       |
    |  MariaDB                    |
    +-----------------------------+

Treść przechodzi przez trzy tabele (na razie istnieje tylko pierwsza):

1. `to_scrap`: kolejka adresów do pobrania, zapełnia ją scraper,
2. `scrapped`: oryginał artykułu, okrojony do prostego HTML-a, zapisuje go scraper,
3. `articles`: wersje uproszczone i przetłumaczone, po jednej na język, zapisuje je przetwarzanie.
   To jest produkt i to czyta front.

Języki docelowe: `zh-Hans`, `hi`, `es`, `fr`, `ar`, `en`. Języków źródłowych jest więcej (np. polski)
i to osobny, otwarty zbiór.

## Dlaczego tak to wygląda

**Dlaczego jest dbapi, a nie bezpośrednie połączenie z bazą.** Do bazy mają dostęp tylko serwisy
działające na tym samym hostingu. Scraper działa gdzie indziej, więc HTTP to jedyna droga, którą
może coś zapisać.

**Dlaczego scraper nie stoi na hostingu.** Hosting to PHP, FTP i ograniczony cron: bez procesów
w tle, kontenerów i Pythona. Lokalnie scraper nie ma tych ograniczeń.

**Dlaczego przetwarzanie jest osobnym procesem, a nie krokiem scrapera.** Pobieranie i tłumaczenie
psują się z różnych powodów. Gdy padnie tłumaczenie, oryginał jest już zapisany i wystarczy ponowić
sam ten krok, bez ponownego pobierania strony. Można też zmienić prompt albo model, nie ruszając scrapera.

**Dlaczego front jest w PHP.** Tylko to uruchomimy na hostingu, a renderowanie po stronie serwera
pozwala wołać dbapi bez ujawniania passphrase.

**Dlaczego front też korzysta z dbapi, choć mógłby sięgnąć do bazy wprost.** API i tak musi istnieć.
Dzięki temu SQL i znajomość schematu są w jednym miejscu, a zmiana tabeli nie wymaga zmian we froncie.

**Dlaczego tabele i endpointy mają prefiksy.** Baza może być współdzielona z innymi serwisami,
a dbapi ma w przyszłości obsługiwać także inne projekty. Prefiks zapobiega kolizjom nazw:

- tabele: `<DB_PREFIX>_<projekt>_<nazwa>`, np. `dbapi_news_to_scrap`,
- endpointy: `/v1/<projekt>/<zasób>`, np. `/v1/news/to_scrap`.

Ten projekt to `news`.

**Dlaczego dbapi jest osobnym repo.** Ma służyć też innym serwisom, więc nie może należeć do tego
jednego.

## Zasady obowiązujące w całym projekcie

- **Do bazy dostaje się tylko dbapi.** Scraper i front nie łączą się z MariaDB, nawet gdy technicznie
  mogą. Brakuje danych? Dodaj endpoint.
- **dbapi nie zna logiki newsów ponad dane.** Selektory, normalizacja adresów i konfiguracja serwisów
  należą do scrapera, wygląd do frontu.
- **W dbapi nic, co zakłada, że `news` to jedyny projekt.** Kod newsów siedzi w `routes/news.php`
  i `db/migrations/news/`.
- **Passphrase nie może trafić do przeglądarki.** Daje też prawo zapisu, więc front woła dbapi
  wyłącznie po stronie serwera, nigdy z JS-a u czytelnika.
- **Kierunek pisma ustala front** na podstawie języka (`dir="rtl"` dla `ar`). W treści go nie ma,
  bo scraper wycina wszystkie atrybuty HTML.
- **Treść escapuj albo filtruj przy wyświetlaniu**, mimo że scraper ją czyści. Pochodzi z obcych stron.

## Repozytoria

Główne repo to `mynthon/ovh_news_site`. Podział:

- `dbapi/`: submoduł, `mynthon/ovh_dbapi`,
- `deploy/`: submoduł, `mynthon/ovh_deployer`,
- `news_scrapers/`: bezpośrednio w głównym repo. Historia sprzed włączenia została
  w `mynthon/ovh_news_scrapper`, tam już nic nie commitujemy.

Submodułami są części, które przydadzą się też innym projektom. Scraper służy tylko temu.

Klonowanie: `git clone --recurse-submodules git@github.com:mynthon/ovh_news_site.git`.

Zmiany w submodule commituj i wypchnij najpierw w nim, potem zapisz nowy wskaźnik w głównym repo. Nie zmieniaj położenia `deploy/` względem `dbapi/`:
`dbapi/src/Makefile` szuka skryptu pod `../../deploy/deploy.sh`.

## Do ustalenia

Nie zgaduj tych rzeczy. Jeśli zadanie od nich zależy, zapytaj.

- **Jaki model upraszcza i tłumaczy** oraz ile to będzie kosztować przy sześciu językach na artykuł.
- **Framework i katalog frontu.** Wiadomo tylko, że PHP renderowane na serwerze. Kandydat: Slim, jak w dbapi.
- **Limit rozmiaru bazy na hostingu.** Decyduje o tym, jak długo trzymamy oryginały. Szacunek
  w `PLAN.md` to około 2 GB rocznie, do sprawdzenia przed startem.

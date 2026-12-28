# news_scrapers -- notatki do planowania

Stan: **planowanie**. Nic jeszcze nie napisane, `src/` pusty.

## Ustalenia

- Osobny projekt, nie czesc `dbapi`. Odpalany **tylko lokalnie, w kontenerze**, wiec nie
  dotyczy go ograniczenie wspoldzielonego hostingu i nie musi byc w PHP. Kandydat: Python.
- **Brak deployu.** Zadnego `deploy/`, zadnego `make deploy`.
- Dwa niezalezne procesy chodzace w tle, o roznej charakterystyce.

## Schemat dzialania

### 1. Listing scraper -- osobny dla kazdego serwisu

Wiele procesow, po jednym na serwis, kazdy z **wlasnym harmonogramem** (portal newsowy
co 5 minut, blog raz dziennie). Zbiera adresy artykulow ze stron z lista, normalizuje je
i wysyla do `to_scrap` przez API.

**Ustalone: listing nadaje typ** -- `news` albo `evergreen`. Typ jest wlasciwoscia
**listingu, nie artykulu**: scraper wie tylko, z ktorej strony wzial link, wiec kazdy wpis
w `urls` niesie wlasny typ. Stad `urls` to lista obiektow, nie golych adresow.

Typ jest wymagany przy kazdym adresie, bez wartosci domyslnej -- domyslny `news` po cichu
skazalby tresc wieczna na skasowanie, a domyslny `evergreen` zapchalby baze.

Ten sam artykul widziany na dwoch listingach o roznych typach dostanie typ z tego listingu,
ktory zobaczyl go pierwszy -- `url` jest unikalny w `to_scrap`, a powtorzony zapis zwraca
istniejacy rekord bez zmieniania go. Do przezycia; gdyby przeszkadzalo, zapis musialby
aktualizowac typ.

**Ustalone: bez stronicowania.** Scrapujemy pojedyncze strony wymienione w `urls`, a nie
chodzimy po kolejnych stronach listingu. Lista `urls` sluzy do podania kilku listingow
(np. kategorii), nie do paginacji.

Wynika z tego jedno: **interwal musi byc gestszy niz rotacja listingu**. Jesli miedzy
przebiegami pojawi sie wiecej artykulow, niz miesci pierwsza strona, nadmiar przepadnie
bezpowrotnie -- nikt po nie nie wroci. Stad `interval` per serwis w konfiguracji.

Nie musi pamietac, co juz wyslal -- powtorzony adres API zwraca ze statusem 200 zamiast
bledu, a `UNIQUE` na `to_scrap.url` odrzuca duplikat. Moze wiec wysylac cala liste za kazdym
razem.

### 2. Megascraper artykulow -- jeden, wspolny

Jeden proces dla wszystkich serwisow:

1. pobiera z API liste adresow do zescrapowania (dzis `GET /v1/news/to_scrap`,
   na razie zrobione na prosto -- do poprawy),
2. dla kazdego adresu ustala, **z ktorego serwisu pochodzi**, i laduje jego konfiguracje
   artykulu (selektory tresci),
3. odpala pod-scraper, ktory wyciaga tresc,
4. zapisuje ja przez API do tabeli artykulow (**endpointu jeszcze nie ma**, bo nie ma
   jeszcze schematu tabeli).

Czyli konfiguracja jest **dwuczesciowa na serwis**: sekcja `listing` (gdzie szukac linkow)
i sekcja `article` (jak wyciagnac tresc). Listing scraper czyta pierwsza, megascraper druga.

## Rozpoznawanie serwisu -- domena czy service_id

Megascraper dostaje z kolejki goly adres i musi z niego wywnioskowac konfiguracje.

**Propozycja: po domenie, przy czym konfiguracja deklaruje swoje domeny.**

    "domains": ["strona.com", "www.strona.com", "m.strona.com"]

Zalety: `to_scrap` zostaje bez zmian, adres i tak zawiera domene, a jeden serwis pod kilkoma
domenami jest zalatwiony lista w konfiguracji. Zero pracy po stronie `dbapi`.

Kiedy to przestanie wystarczac: gdy jedna domena bedzie hostowac dwa rozne serwisy
(np. `portal.com/sport` i `portal.com/biznes` o roznej strukturze), albo gdy serwis zmieni
domene i stare adresy w kolejce zostana osierocone. Wtedy `service` jako kolumna w `to_scrap`,
wypelniana przez listing scraper, ktory przeciez wie, kim jest. To jednak zmiana schematu
i endpointu, wiec nie robimy jej, zanim nie bedzie potrzebna.

Adres dodany recznie, spoza listingu, dziala tak samo -- domena wystarczy, zeby go rozpoznac.

## Kolejka: skad wiadomo, co juz zrobione

**Ustalone: osobna tabela (roboczo `scrapped`) z `to_scrap_id` i anti-join.**

API oddaje tylko te adresy, ktorych nie ma jeszcze w `scrapped` albo ktore maja tam
nieudane proby ponizej limitu:

    SELECT t.id, t.url
    FROM {to_scrap} t
    LEFT JOIN {scrapped} s ON s.to_scrap_id = t.id
    WHERE s.to_scrap_id IS NULL
       OR (s.scraped_at IS NULL AND s.attempts < 3)
    ORDER BY t.created_at
    LIMIT ?

Anti-join robi `dbapi`, nie scraper -- megascraper wola jeden endpoint i dostaje gotowa liste.

**Bez klucza obcego, sieroty w jedna strone sa dozwolone.** `scrapped.to_scrap_id` bedzie
czasem wskazywac na nieistniejacy juz rekord i tak ma byc -- slad po zescrapowanym artykule
ma przezyc czyszczenie kolejki. FK by to zablokowal albo skasowal kaskadowo.
Sieroty w druga strone (wpis w `to_scrap` bez pary w `scrapped`) to po prostu adres
do zrobienia, wiec czyszczenie nie moze ich tworzyc przypadkiem -- stad regula nizej.

### Czym to grozi i o czym pamietac

- **`to_scrap_id` musi byc indeksowany** -- jako `PRIMARY KEY` tabeli `scrapped` dostajemy
  to za darmo. Bez indeksu anti-join przy rosnacych tabelach zamienia sie w pelny skan,
  a to jedyne zapytanie, ktore megascraper robi w kolko.
- **Ustalone: kasowanie w `scrapped` kasuje tez w `to_scrap`.** Skasowanie starych wpisow
  z samego `to_scrap` jest nieszkodliwe -- zostaja sieroty w `scrapped` i nikomu nie wadza.
  Ale skasowanie wpisu ze `scrapped`, gdy odpowiadajacy rekord `to_scrap` wciaz istnieje,
  **wskrzesiloby ten adres jako niezrobiony** i artykul pojechalby drugi raz.

  To nie jest klucz obcy -- FK dziala w druga strone. To regula czyszczenia, wiec **musi byc
  jednym zapytaniem**, zeby nie dalo sie zrobic polowy roboty:

      DELETE t, s
      FROM {scrapped} s
      JOIN {to_scrap} t ON t.id = s.to_scrap_id
      WHERE s.scraped_at < ?
        AND t.type = 'news'

  Sieroty w `scrapped` (te bez pary w `to_scrap`) trzeba czyscic osobnym zapytaniem --
  ten `JOIN` ich nie ruszy.

### Czy `scrapped` to nie jest po prostu tabela artykulow

Gdyby `scrapped` mialo zawierac tylko `to_scrap_id` i date, tabela artykulow zalatwialaby
to sama -- anti-join szedlby po niej, po adresie.

`scrapped` zarabia na siebie dopiero wtedy, gdy zapisuje **kazda probe, takze nieudana**:
404, zmieniony layout, timeout. Wtedy jednym mechanizmem zalatwiamy dwie rzeczy -- kolejke
i to, zeby padniety link nie byl probowany w nieskonczonosc.

**Ustalone: odpuszczamy po 3 probach.** Serwis jest hobbystyczny, nie krytyczny -- nie ma
sensu budowac wykladniczego ponawiania ani rozrozniac timeoutu od 404. Trzy razy i koniec.

Ksztalt tabeli: **jeden wiersz na adres, nie na probe** -- inaczej warunek kolejki wymaga
grupowania.

Adres znika z kolejki, gdy `scraped_at` jest wypelnione **albo** `attempts` dobilo do 3.
Odstepu miedzy probami nie ma -- kolejny przebieg crona sam je rozsuwa w czasie.

Pelny schemat tabeli w sekcji nizej -- `scrapped` trzyma nie tylko ksiegowosc, ale i sama
tresc oryginalu.

### Licznik prob a petla zapytan do API

**API nie jest opcja do rozwazenia, tylko warunkiem.** Baza siedzi na wspoldzielonym
hostingu, scraper chodzi lokalnie -- nie ma miedzy nimi innego kanalu. Ponizsze nie jest
wiec szukaniem sposobu, zeby API ominac, tylko ulozeniem sie z jego kosztem.

Licznik `attempts` zyje po drugiej stronie API, a nie w scraperze -- i to jest zrodlo
klopotu, ale tez powod, dla ktorego ten licznik w ogole cos znaczy. Licznik trzymany
lokalnie zerowalby sie przy kazdym restarcie kontenera, wiec limit trzech prob nie
obowiazywalby nigdy. Cena tej trwalosci to zapytanie po sieci.

**Dwa rozne bledy, dwie przeciwne reakcje.** Mieszanie ich to najlatwiejszy sposob
na petle albo na spalenie prob zdrowemu artykulowi:

- **Pada artykul** (404, zmieniony layout, wyjatek przy parsowaniu) -- `attempts` rosnie,
  po trzech probach adres wypada z kolejki. Tak ma byc.
- **Pada API** (500, timeout, zly passphrase) -- `attempts` **nie moze rosnac**, bo artykul
  byl w porzadku, zepsula sie ksiegowosc. Inaczej godzina awarii API skasowalaby z kolejki
  wszystko, co akurat przez nia przechodzilo.

**Probe zapisujemy przed pobraniem strony, nie po.** To jedna zmiana, ktora zamyka petle:
podbicie `attempts` idzie do API **zanim** scraper dotknie artykulu, a tresc leci osobnym
zapytaniem dopiero po sukcesie.

    POST /v1/news/scrapped   {"url": "..."}   -- attempts + 1, last_attempt_at = NOW()
    POST /v1/news/articles   {...}            -- tresc, ustawia scraped_at

Dzieki temu **twardy crash scrapera tez sie liczy** -- proces moze zginac na OOM w polowie
artykulu, a licznik juz jest podbity. Artykul, ktory wywala proces, znika z kolejki
po trzech przebiegach zamiast wieszac scrapera na zawsze.

Koszt: jedno dodatkowe zapytanie na **udany** artykul (przy zapisie po fakcie wystarczylo
jedno). Nieudany artykul kosztuje tyle samo co wczesniej. Warte tego, bo alternatywa
to petla bez gornego ograniczenia.

**Awaria API przerywa caly przebieg, nie tylko jeden artykul.** Jesli trzy zapytania pod rzad
skoncza sie bledem, megascraper konczy prace i czeka na nastepny cykl crona. Skoro API nie
odpowiada, nastepny artykul i tak nie ma szans, a proba za proba to dokladnie ta petla
zapytan, ktorej chcemy uniknac.

Do tego dwa tanie ograniczniki:

- **limit na przebieg** -- API i tak oddaje kolejke z `LIMIT`, wiec jeden cykl przerobi
  najwyzej tyle adresow. Nawet patologiczny przypadek jest ograniczony z gory,
  a cron rozsuwa przebiegi w czasie.
- **zbior adresow tknietych w tym przebiegu** -- gdyby scraper z jakiegos powodu pobral
  kolejke drugi raz w tej samej turze, nie zabierze sie za to samo ponownie.

Znany kompromis: jesli zapytanie podbijajace `attempts` dojdzie, ale odpowiedz zginie
po drodze, scraper policzy je jako blad API i sprobuje ponownie -- licznik urosnie o dwa
zamiast o jeden. Artykul dostanie wtedy mniej prob, niz mu sie nalezy. Przy limicie trzech
i hobbystycznym serwisie nie warto tego pilnowac.

### Redis by pasowal lepiej, ale go nie ma

Na hostingu jest tylko MariaDB. Przy jednym megascraperze to bez znaczenia -- anti-join
wystarcza i nikt sie z nikim nie sciga. Gdyby kiedys mialo chodzic kilka rownoleglych
workerow, odpowiednikiem atomowego `pop` z Redisa jest `SELECT ... FOR UPDATE SKIP LOCKED`
(MariaDB od 10.6) albo `UPDATE ... LIMIT 1` znaczace rekord jako wziety. Wtedy trzeba
sprawdzic, jaka wersje MariaDB ma hosting.

## Oryginal i wersje pochodne -- dwie tabele, nie jedna

**Ustalone: `scrapped` trzyma oryginal, `articles` wersje pochodne.** Pochodne to tresci
przeredagowane, skrocone i **przetlumaczone na kilka jezykow**.

**Jeden artykul ma dokladnie jeden oryginal.** Sklejanie kilku zrodel w jedna tresc nie jest
planowane, wiec `scrapped_id` zostaje pojedyncza kolumna -- bez tabeli laczacej.

To zmienia trzy rzeczy w tym, co bylo zaplanowane wczesniej:

1. `scrapped` przestaje byc sama ksiegowoscia kolejki -- dochodzi do niej tresc. Wiersze
   po nieudanych probach maja tresc pusta, i tak ma byc.
2. `articles` przestaje byc jeden-do-jednego ze zrodlem. Jeden oryginal rodzi tyle wierszy,
   ile jezykow -- dokladnie jeden na jezyk.
3. **`url` przestaje byc kluczem unikalnym w `articles`.** Kilka wersji dzieli ten sam adres
   zrodlowy, wiec tozsamoscia artykulu staje sie para `(zrodlo, jezyk)`, a nie adres.

### Tabela scrapped -- oryginal

    CREATE TABLE {scrapped} (
        id              VARCHAR(32)  NOT NULL PRIMARY KEY,  -- flake, rodzic dla articles
        to_scrap_id     VARCHAR(32)  NOT NULL,              -- anti-join z kolejka
        url             VARCHAR(500) NOT NULL,              -- adres z kolejki, bajt w bajt
        service         VARCHAR(64)  NOT NULL,
        type            VARCHAR(16)  NOT NULL,              -- news | evergreen
        lang            VARCHAR(12)  NULL,                  -- jezyk oryginalu
        title           VARCHAR(500) NULL,
        body            MEDIUMTEXT   NULL,                  -- uproszczony HTML, NULL po porazce
        published_at    DATETIME     NULL,
        attempts        INT          NOT NULL DEFAULT 0,
        scraped_at      DATETIME     NULL,                  -- wypelnione tylko po sukcesie
        last_attempt_at DATETIME     NULL,
        last_error      VARCHAR(255) NULL,
        extra           LONGTEXT     NULL,                  -- JSON
        UNIQUE KEY uniq_to_scrap (to_scrap_id),
        UNIQUE KEY uniq_url (url),
        KEY idx_type_published (type, published_at)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

**`url`, `service` i `type` sa tu powtorzone z `to_scrap` celowo.** To luka, ktora ta zmiana
odslonila: wczesniej `scrapped` mialo tylko `to_scrap_id`, a ustalilismy, ze wpisy w `to_scrap`
beda kasowane i `scrapped` zostanie z sierocym wskaznikiem. Dopoki `scrapped` bylo sama
ksiegowoscia, nie szkodzilo. Teraz siedzi tam tresc i sierocy wiersz **nie wiedzialby nawet,
z jakiego adresu pochodzi ani czy wolno go skasowac** -- bo `type` byl tylko w `to_scrap`.
Po powtorzeniu tych trzech kolumn `scrapped` jest samowystarczalne.

**`id` jako flake, a nie `to_scrap_id` jako PK.** Potrzebny jest stabilny rodzic dla wierszy
w `articles`, ktory przezyje czyszczenie kolejki. `to_scrap_id` zostaje jako `UNIQUE`,
bo na nim stoi anti-join.

### Tabela articles -- wersje pochodne

    CREATE TABLE {articles} (
        id           VARCHAR(32)  NOT NULL PRIMARY KEY,  -- flake
        url          VARCHAR(500) NOT NULL,              -- adres zrodla, tozsamosc artykulu
        lang         VARCHAR(12)  NOT NULL,              -- jezyk wersji, jeden wiersz na jezyk
        service      VARCHAR(64)  NOT NULL,              -- przepisane, zeby przezyc scrapped
        type         VARCHAR(16)  NOT NULL,              -- przepisane, zeby czyscic bez JOIN-a
        source_lang  VARCHAR(12)  NOT NULL,              -- jezyk oryginalu
        title        VARCHAR(500) NOT NULL,
        body         MEDIUMTEXT   NOT NULL,
        generator    VARCHAR(64)  NULL,                  -- co to wyprodukowalo (model, wersja promptu)
        published_at DATETIME     NULL,
        created_at   DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
        extra        LONGTEXT     NULL,
        UNIQUE KEY uniq_version (url, lang),
        KEY idx_type_published (type, published_at),
        KEY idx_lang (lang)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

**`UNIQUE (url, lang)`** -- jedna wersja na jezyk, bez kolumny `variant`. Daje idempotentny
zapis: ponowne wygenerowanie wersji nadpisuje ja zamiast tworzyc duplikat, co ratuje przed
podwojnym zapisem po timeoucie API.

**Bez `scrapped_id`.** `articles` maja przezyc `scrapped`, wiec wskaznik na rodzica i tak
staly by sie wiszacy. Adres zrodlowy jest tozsamoscia artykulu niezaleznie od tego, czy
oryginal jeszcze istnieje -- i to on laczy wszystkie wersje jezykowe w jeden artykul.

**`service`, `type` i `source_lang` powtorzone** z tego samego powodu, dla ktorego `scrapped`
powtarza `url`, `service` i `type` z `to_scrap`: wiersz ma byc samowystarczalny po skasowaniu
tabel powyzej. To nie jest nadmiarowosc, tylko warunek przezycia.

**`type` powtorzony z `scrapped`** z tego samego powodu co wyzej -- czyszczenie starych
newsow nie powinno wymagac `JOIN`-a do tabeli, ktora moze byc juz wyczyszczona.

### Jezyki

**Ustalone: szesc jezykow docelowych.** Kody wedlug BCP 47, bo to ten sam zapis,
ktory idzie potem do atrybutu `lang` w HTML:

    zh-Hans   chinski mandarynski, pismo uproszczone
    hi        hindi
    es        hiszpanski
    fr        francuski
    ar        arabski
    en        angielski

`zh` samo w sobie nie wystarcza -- dla tekstu liczy sie pismo, nie odmiana mowiona.
`zh-Hans` to standard Chin kontynentalnych; `zh-Hant` (Tajwan, Hongkong) to osobny zapis
i gdyby kiedys byl potrzebny, jest osobnym jezykiem w tabeli, nie wariantem.

`VARCHAR(12)`, nie `(8)` -- `zh-Hans` ma siedem znakow, ale zapas jest darmowy, a dokladanie
go pozniej to `ALTER TABLE` na duzej tabeli na wspoldzielonym hostingu.

**Lista jest zamknieta i walidowana w API** przy zapisie, tak samo jak `type`. Bez tego
literowka (`fr-FR` zamiast `fr`) utworzy po cichu osobny wiersz zamiast nadpisac istniejacy,
bo `UNIQUE (scrapped_id, lang)` potraktuje to jako inny jezyk.

#### Jezykow zrodlowych jest wiecej niz docelowych

**`scrapped.lang` i `articles.lang` to dwa rozne zbiory** i nie wolno walidowac ich ta sama
lista. Zrodla beda po polsku, niemiecku, portugalsku i w czym tam jeszcze -- zbior otwarty,
rosnacy razem z lista serwisow. Wyjscie to zawsze jedna z szesciu pozycji wyzej.

Z tego wynika odpowiedz na wczesniejsze pytanie: **oryginal nie dostaje wiersza w `articles`.**
Artykul po polsku nie rodzi polskiej wersji wynikowej -- rodzi szesc tlumaczen. Oryginal
czyta sie wprost ze `scrapped`, gdzie i tak lezy jako archiwum.

Przypadek szczegolny, ktory tylko wyglada na wyjatek: zrodlo po angielsku. Wtedy wiersz
`en` w `articles` **nie jest kopia oryginalu**, tylko jego przeredagowana i skrocona wersja,
dokladnie tak samo jak pozostale piec -- rozni sie tym, ze nie przeszlo tlumaczenia.

**`scrapped.lang` bierze sie z konfiguracji serwisu, nie z wykrywania.** Wiemy, w jakim
jezyku pisze dany serwis, a automatyczne rozpoznawanie myli sie na krotkich tekstach
i na cytatach w obcym jezyku. Konfiguracja juz istnieje, wiec jedno pole wiecej nic
nie kosztuje.

#### Arabski jest pisany od prawej -- i to zderza sie z wczesniejsza decyzja

Biala lista znacznikow wycina **wszystkie atrybuty**, wiec w zapisanej tresci nie ma
jak trzymac `dir="rtl"`. To nie jest problem, tylko konsekwencja do zapamietania:
**kierunek pisma wynika z `lang` i ustala sie go przy wyswietlaniu**, na kontenerze
artykulu, a nie w samej tresci. Dla `ar` to `dir="rtl"`.

Gdyby kiedys pojawila sie potrzeba mieszania kierunkow **wewnatrz** akapitu (cytat po
angielsku w arabskim tekscie), trzeba by dopuscic atrybut `dir` na `p` -- ale to wylom
w regule "zero atrybutow" i nie robimy go na zapas.

### Co to robi z czyszczeniem

**Ustalone: `articles` przezywaja `scrapped` i `to_scrap`.** Po przetlumaczeniu news nie
potrzebuje ani kolejki, ani oryginalu -- produktem sa wersje jezykowe. Evergreen zachowuje
oryginal dluzej, bo przy dolozeniu siodmego jezyka trzeba bedzie z czego tlumaczyc.

Czyszczenie idzie wiec **z gory, nie z dolu**: kasujemy `to_scrap` i `scrapped` dla newsow,
ktore maja juz komplet tlumaczen, a `articles` zostawiamy.

### Polityka retencji -- hybryda po typie

Docelowo czyszczenie ma chodzic cyklicznie i rozroznac typy:

- **`news`** -- `to_scrap` i `scrapped` kasowane po X dniach. Tlumaczenia zostaja, oryginal
  nie jest juz do niczego potrzebny, bo nikt nie wraca do tygodniowego newsa.
- **`evergreen`** -- oryginal zostaje. Gdy kiedys dojdzie siodmy jezyk, bedzie z czego
  tlumaczyc; przy newsach to bez znaczenia, bo i tak sa nieaktualne.

To zdejmuje wiekszosc ciezaru: oryginal to ~5 z 23 KB na artykul, a newsy beda wiekszoscia
wsadu. `articles` rosna dalej bez ograniczen -- i tak maja, bo to produkt.

Progu X nie ustalamy teraz; zalezy od limitu bazy na hostingu.

### Skad wiadomo, co juz zrobione, gdy archiwum znika

To jest pytanie, ktore psuje caly pomysl, jesli sie go przeoczy: po skasowaniu `to_scrap`
i `scrapped` adres przestaje byc gdziekolwiek odnotowany, wiec listing wrzuci go z powrotem
do kolejki przy nastepnym przebiegu i artykul zostanie zescrapowany i przetlumaczony drugi raz.

**Rozwiazanie bez nowej tabeli i bez nowej kolumny: markerem jest `articles.url`.**
Adres w `articles` i tak musi byc -- bez niego artykul nie wie, z czego powstal i nie pokazesz
linku do zrodla. Skoro jest, to samo jego istnienie znaczy "ten adres zostal juz przerobiony".

Kolejka dostaje wiec drugi warunek:

    SELECT t.id, t.url, t.type
    FROM {to_scrap} t
    LEFT JOIN {scrapped} s ON s.to_scrap_id = t.id
    WHERE NOT EXISTS (SELECT 1 FROM {articles} a WHERE a.url = t.url)
      AND (s.to_scrap_id IS NULL OR (s.scraped_at IS NULL AND s.attempts < 3))
    ORDER BY t.created_at
    LIMIT ?

`NOT EXISTS`, a nie kolejny `LEFT JOIN` -- przy szesciu wersjach jezykowych join zwielokrotnilby
kazdy wiersz kolejki szesciokrotnie.

Wymaga indeksu `KEY idx_url (url)` w `articles`. Jest juz w schemacie jako czesc
`UNIQUE (url, lang)`, a MariaDB uzyje przedrostka takiego klucza, wiec osobny indeks
nie jest potrzebny.

Dodatkowo **`POST /v1/news/to_scrap` powinien odmowic dodania adresu, ktory jest juz
w `articles`** -- inaczej kazdy przebieg listingu bedzie wsadzal do kolejki stare adresy,
ktore zaraz i tak zostana pominiete, i `to_scrap` bedzie puchlo smieciem.

**Jedna szczelina, swiadoma:** adres, ktory trzy razy nie dal sie zescrapowac, nie ma wpisu
w `articles` -- wiec po wyczyszczeniu `scrapped` wroci do kolejki i dostanie kolejne trzy
proby. Przy newsach listing i tak zdazy go zrotowac, a okresowe ponowienie trwale padnietego
adresu nikomu nie szkodzi. Gdyby szkodzilo, trzeba by zostawiac wiersze `scrapped`
z `attempts = 3` przy czyszczeniu.

### Cena: rozmiar

Wczesniej ustalilismy, ze rozmiar nie jest argumentem, bo uproszczony HTML wazy tyle co tekst.
Przy oryginale plus szesciu tlumaczeniach mnozy sie to przez siedem -- i wtedy znowu jest.

**Zalozenia** (do zweryfikowania po pierwszym tygodniu, nie wczesniej):

    200 artykulow dziennie
    oryginal w scrapped          ~5 KB   (uproszczony HTML, 400-800 slow)
    6 wersji w articles          ~3 KB kazda, bo skrocone
    razem na artykul             ~23 KB

    dziennie        ~4,6 MB
    miesiecznie     ~140 MB
    rocznie         ~1,7 GB

Z narzutem InnoDB i indeksami realnie **okolo 2 GB rocznie**. Wiersze w `to_scrap`
(sam adres) sa przy tym pomijalne.

Hindi i arabski w UTF-8 zajmuja mniej wiecej dwa bajty na znak przy podobnej liczbie znakow
co lacinka, wiec te wersje beda ciezsze od reszty. Chinski ma trzy bajty na znak, ale duzo
mniej znakow, wiec wychodzi podobnie. Powyzsze `~3 KB` to srednia, nie gorny przypadek.

**Co z tego wynika praktycznie**

Liczba sama w sobie nie jest problemem -- problemem jest limit bazy na hostingu.
**To trzeba sprawdzic przed startem**, bo przy limicie 1 GB kolejka zapcha sie w szostym
miesiacu, a na wspoldzielonym hostingu nie ma jak tego szybko odkrecic.

Czyszczenie `news` ustawia sie na stan ustalony: retencja 30 dni to okolo 140 MB w kazdej
chwili, retencja 90 dni to okolo 420 MB. Dlatego `type` powstal.

**`evergreen` nigdy nie jest czyszczony**, wiec rosnie bez konca. Przy malym udziale
w ruchu to nic, ale jesli okazaloby sie polowa wsadu, trzeba mu dac wlasna polityke --
na razie tylko do zapamietania, nie do rozwiazywania. Na wspoldzielonym hostingu warto
to policzyc, zanim ruszy.

### Stare uzasadnienia, ktore nadal obowiazuja

**`published_at` musi byc NULL-owalne.** Sporo serwisow nie podaje daty albo podaje smieci.
Przy `NOT NULL` nieudane sparsowanie daty wywali zapis calego artykulu -- tresc przepadnie
przez metadana.

**`service` trzymany wprost** w `scrapped`, mimo ze da sie go wyliczyc z domeny. Bez tego
kazde "pokaz artykuly z serwisu X" to parsowanie adresow w SQL-u.

**`extra` jako JSON** -- odpowiedz na "nie wiem jeszcze, co chce tam trzymac". Autor, sekcja,
lead, adres docelowy po przekierowaniu, cokolwiek wyplynie przy drugim serwisie, laduje tam
bez migracji. Gdy zaczniesz czegos faktycznie szukac zapytaniem, promujesz to do prawdziwej
kolumny. Jesli po dwoch serwisach `extra` bedzie puste -- kolumna do wyrzucenia.

**`MEDIUMTEXT`, nie `TEXT`.** `TEXT` to 64 KB; dlugi artykul z listami potrafi sie w to
nie zmiescic, a obciecie w polowie zdania widac dopiero przy czytaniu.

**`type` decyduje, co wolno skasowac.** `news` sie starzeje i idzie do czyszczenia,
`evergreen` zostaje. Typ ustala scraper listingu, wiec **musi byc takze w `to_scrap`**
i stamtad jest przepisywany do artykulu -- megascraper go nie wymysla, tylko kopiuje
to, co przyszlo z kolejki.

`VARCHAR(16)`, nie `ENUM`. Dolozenie trzeciej wartosci do `ENUM` to `ALTER TABLE`
na duzej tabeli, na wspoldzielonym hostingu, bez CLI i z limitem czasu zapytania.
Lista dozwolonych wartosci pilnowana w API przy zapisie.

**Indeks `(service, published_at)` od razu**, mimo ze dzis niepotrzebny. Dokladanie indeksu
do duzej tabeli na wspoldzielonym hostingu, bez CLI i z limitem czasu zapytania, jest
znacznie gorsze niz zalozenie go na pustej. `(type, published_at)` obsluguje czyszczenie
starych newsow -- to jedyny powod, dla ktorego `type` w ogole istnieje.

Twarda regula, ktora zostaje w mocy: **`scrapped` zapisuje dokladnie ten adres, ktory dostal
z kolejki**, bajt w bajt, bez ponownej normalizacji. Wazne przy przekierowaniach -- jesli
adres z kolejki przekierowuje gdzie indziej, do bazy i tak idzie adres z kolejki, bo to on
wiaze wiersz z kolejka. Adres docelowy moze trafic do `extra`.

### Czego celowo nie ma

- **`content_hash` w `scrapped` i `source_hash` w `articles`** -- sluzylyby do wykrywania,
  ze oryginal sie zmienil i wersje pochodne sa nieaktualne. Nie ma takiego momentu:
  tlumaczenie jest jednorazowe i nie wracamy do niego, a zescrapowany adres wypada z kolejki
  na zawsze, wiec drugi raz i tak go nie pobierzemy. Nie byloby czego z czym porownac.
- **`lead`** -- to pierwszy `<p>` z `body`, nie ma po co go dublowac.
- **tagi** -- patrz nizej; nie moga wisiec na `scrapped`, bo ono znika.

### Tresc: uproszczony HTML

**Ustalone: zapisujemy HTML, ale okrojony do naglowkow, paragrafow, list i lamania linii.**
Cala reszta leci, lacznie z obrazkami.

Biala lista znacznikow:

    h1 h2 h3 h4 h5 h6 p ul ol li br

**Biala lista, nie czarna.** Wypisujemy, co zostaje, a nie co usuwamy.
Czarne listy pekaja przy pierwszym nieprzewidzianym znaczniku, a serwisy potrafia wsadzic
w tresc `<figure>`, `<aside>`, `<iframe>` z playerem albo wlasny web component.

**Atrybuty wycinamy wszystkie**, nie tylko `style` i `class`. Przy tak waskiej bialej liscie
znacznikow i zerze atrybutow w zapisanej tresci nie ma juz czego wstrzyknac -- zostaje
czysty tekst w `<p>`, `<h*>` i `<li>`. Nie zwalnia to z escapowania przy wyswietlaniu, ale usuwa
cala klase problemow u zrodla.

Przy okazji odpada wczesniejsza obawa o rozmiar: tak okrojony HTML wazy tyle co tekst
plus kilkanascie znacznikow, wiec miejsce w bazie przestaje byc argumentem.

**Cena, swiadoma:** po zapisie nie da sie juz odtworzyc tego, co wycielismy. Jesli biala
lista okaze sie za ostra, trzeba zescrapowac artykul jeszcze raz -- a przy starszych
adresach moze go juz nie byc.

### Co zrobic ze znacznikami, ktorych nie zostawiamy

Samo wyciecie znacznika to za malo -- liczy sie, czy zostawia po sobie odstep:

- **`<a>`, `<strong>`, `<em>`, `<span>` wewnatrz paragrafu** -- zdejmujemy znacznik,
  **zostawiamy tekst w miejscu**, bez odstepu. Zdanie ma zostac zdaniem.
  Uwaga: linki w tresci znikaja bezpowrotnie.
- **`<br>`** -- zostaje (patrz biala lista), wiec problem sklejania linii znika sam.
  Warto tylko zwinac serie `<br><br><br>` do jednego -- CMS-y udaja nimi odstepy
  miedzy akapitami.
- **`<ul>` / `<ol>` / `<li>`** -- zostaja (patrz biala lista). Punkty nie sklejaja sie
  w jeden ciag i nie trzeba ich udawac paragrafami. Listy zagniezdzone zostawiamy takie,
  jakie sa -- to wciaz tylko te trzy znaczniki.
- **`<figure>`, `<img>`, `<script>`, `<iframe>`, reklamy** -- wycinamy razem z zawartoscia,
  nie tylko sam znacznik. Podpis pod zdjeciem wsrod akapitow tresci bardziej przeszkadza,
  niz pomaga.

Regula ogolna: znacznik blokowy usuwany -> separator, znacznik liniowy usuwany -> bez
separatora, znacznik z trescia do wyrzucenia -> znika razem z zawartoscia.

W Pythonie robi to `bleach.clean(html, tags={...}, attributes={}, strip=True)` -- jedno
wywolanie. Alternatywa bez zaleznosci: `lxml` z wlasnym przejsciem po drzewie.

## Normalizacja adresow

Sedno: `to_scrap.url` ma `UNIQUE`, wiec **deduplikacje robi baza**. Zeby to dzialalo, adres
musi trafic do API w jednej, kanonicznej postaci -- inaczej ten sam artykul wjedzie kilka
razy pod roznymi adresami.

Stad lista istotnych parametrow w konfiguracji listingu. Parametry spoza listy sa wycinane
(losowe tokeny, identyfikatory sesji, znaczniki kampanii), a te, ktore zostaja, ida
**posortowane alfabetycznie**, zeby kolejnosc w zrodle nie tworzyla nowych wariantow.

### Tryby obslugi parametrow

**Ustalone: tryb w osobnym polu, bez wartosci specjalnych upchanych w liste.**

    "params": { "mode": "none" }                      -- wytnij wszystkie (DOMYSLNY)
    "params": { "mode": "listed", "keep": ["id"] }    -- zostaw wymienione
    "params": { "mode": "as_is" }                     -- nie ruszaj adresu

`mode` to nazwana decyzja we wlasnym polu, a nie `-1` czy `"keep_all"` udajace nazwe
parametru. Literowka wywala sie glosno, a dolozenie czwartego trybu (np. czarna lista)
nic nie kosztuje.

**Domyslny jest `none`** -- brak sekcji `params` w konfiguracji znaczy "wytnij wszystko".
To celowo najbardziej agresywny wariant, bo jego awaria jest **glosna**: jesli serwis
trzyma identyfikator artykulu w parametrze, po wycieciu wszystkie adresy zleja sie w jeden
i widac to przy pierwszym uruchomieniu. `as_is` psuje sie po cichu -- baza po tygodniu
puchnie od duplikatow tego samego artykulu i nikt tego nie zauwaza.

`mode: "listed"` z pusta lista `keep` znaczy dokladnie tyle co `none` -- traktujemy to
jako `none`, a nie blad.

    zrodlo:  http://strona.com/new?rnd=ejk2j34321&usr=j22342&id=10
    params:  { "mode": "listed", "keep": ["id"] }
    wynik:   http://strona.com/new?id=10

### Co jeszcze rozbija unikalnosc

Sam filtr parametrow nie wystarczy -- te przypadki tez daja dwa rozne ciagi znakow dla tego
samego artykulu, a kosztuja po jednej linii:

- `#fragment` na koncu -- do wyciecia, serwera i tak nie obchodzi,
- `HTTP://Strona.com` vs `http://strona.com` -- schemat i host do malych liter,
- `/new/` vs `/new` -- ujednolicic koncowy ukosnik,
- `:80` / `:443` -- domyslny port do wyciecia,
- linki wzgledne (`href="/news/123"`) -- rozwijane do pelnego adresu wzgledem strony listingu;
  to nie jest opcja, na kazdej stronie takie beda,
- powtorzony parametr (`?id=1&id=2`) -- pierwszy czy oba.

Kolejnosc: rozwin wzgledny -> male litery w schemacie i hoscie -> wytnij fragment
-> wytnij port domyslny -> przefiltruj parametry -> posortuj -> zloz z powrotem.

Normalizacja dzieje sie **w scraperze, nie w API** -- tylko scraper zna konfiguracje serwisu,
wiec tylko on wie, ktore parametry sa istotne. `dbapi` zapisuje to, co dostal.
Cena: bledna konfiguracja da duplikaty, ktorych `UNIQUE` nie zlapie, bo to formalnie rozne
adresy. Do przezycia przy jednym producencie.

Uwaga na pozniej: normalizacja domen w adresach (`www.` / `m.`) musi byc zgodna z lista
`domains` w konfiguracji, bo inaczej megascraper nie rozpozna wlasnego serwisu.

## Szkic konfiguracji serwisu

    {
      "name": "strona",
      "lang": "pl",
      "domains": ["strona.com", "www.strona.com"],
      "listing": {
        "urls": [
          { "url": "https://strona.com/news",      "type": "news" },
          { "url": "https://strona.com/poradniki", "type": "evergreen" }
        ],
        "link_selector": "article h2 a",
        "params": { "mode": "listed", "keep": ["id"] },
        "interval": "5m"
      },
      "article": {
        "title_selector": "h1",
        "body_selector": "div.article-body",
        "published_at_selector": "time[datetime]"
      }
    }

## Ograniczenia po stronie API

Scraper chodzi lokalnie w kontenerze i moze byc w czym chce, ale **wszystko, o co poprosi
`dbapi`, musi sie zmiescic w PHP + MariaDB**. Bez Redisa, Elasticsearcha, Mongo i RabbitMQ.
Stad kolejka na tabeli i anti-join zamiast czegokolwiek zgrabniejszego.

Po stronie hostingu cykliczne zadania odpala cron, ktory jest ograniczony -- w praktyce
wywoluje sie je **`curl`-em na adres**. Dlatego endpointy przyjmuja `GET` i passphrase
w query stringu, nawet gdy zmieniaja stan (`/v1/news/init`). To nie pomylka, tylko
dostosowanie do tego, co hosting potrafi odpalic.

Dla scrapera oznacza to jedno: wszystko, czego potrzebuje, ma byc osiagalne zwyklym
zapytaniem HTTP z passphrase, bez zadnego dodatkowego kanalu.

## Styk z dbapi

Jest:

    POST /v1/news/to_scrap   {"url": "...", "type": "news|evergreen"}
    GET  /v1/news/to_scrap                    -- czyta kolejke, ?limit=, oddaje takze type
    GET  /v1/news/tags                        -- slownik tagow (16 pozycji)

Kolumna `type` w `to_scrap` juz istnieje (migracja `004_to_scrap_type.sql`), jest wymagana
przy zapisie i walidowana po stronie API. Powtorzony adres nie nadpisuje typu.

Kazde zapytanie wymaga passphrase (`X-Passphrase`).

Czego brakuje, zeby megascraper mial z czego zyc:

- **filtrowanie kolejki po tym, co jeszcze niezrobione** -- dzis `GET /v1/news/to_scrap`
  oddaje wszystko od najnowszego. Rozwiazanie ustalone: anti-join z tabela `scrapped`
  (patrz wyzej), czyli nowy parametr albo osobny endpoint,
- **zapis proby do `scrapped`** -- osobny endpoint, wolany **przed** pobraniem strony,
- **endpoint zapisu artykulu** (czeka na schemat tabeli).

## Propozycje czekajace na decyzje

1. **Tresc artykulu do `dbapi`**, nie lokalnie u scrapera -- scraper zostaje bezstanowy
   i wymienny, cala wiedza jest w bazie.
2. **Uruchamianie**: jeden obraz, jeden entrypoint CLI, komenda przy starcie --
   `scrape <serwis> listing` / `scrape articles`. Zauwaz asymetrie: listing bierze nazwe
   serwisu, megascraper nie, bo obsluguje wszystkie.
3. **Logika serwisu w kodzie, nie w konfiguracji**: JSON na adresy, selektory i `params`,
   ale sama obsluga serwisu jako modul Pythona. Drugi serwis bedzie mial paginacje przez JS
   albo inny format daty i deklaratywna konfiguracja i tak urosnie w kod.

## Tagi

Tag opisuje **tresc, nie jej jezyk**, wiec zestaw jest wspolny dla wszystkich szesciu wersji.
Nie moze przy tym wisiec na `scrapped`, bo tamto jest kasowane, a artykuly maja zostac.

Propozycja: **kluczem jest adres, nie wiersz**:

    CREATE TABLE {article_tags} (
        url    VARCHAR(500) NOT NULL,
        tag_id VARCHAR(32)  NOT NULL,
        PRIMARY KEY (url, tag_id),
        KEY idx_tag (tag_id)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

Jeden zestaw tagow na artykul, bez powielania razy szesc, i przezywa skasowanie `scrapped`
tak samo jak `articles`. Zmiana tagu to jeden wiersz, nie szesc.

Konwencjonalna alternatywa `(article_id, tag_id)` jest nudniejsza, ale wymaga szesciu wierszy
na kazdy tag i rodzi pytanie, co zrobic, gdy wersje jezykowe rozjada sie tagami -- a nie
powinny, bo to ta sama tresc.

## Do rozstrzygniecia -- baza

1. **Limit bazy na hostingu** -- jedyna liczba, ktorej nie znamy, a ktora decyduje
   o retencji. Szacunek: ~2 GB rocznie przy 200 artykulach dziennie (patrz wyzej).
   Do sprawdzenia w panelu hostingu **przed** uruchomieniem.
2. **Czy `{article_tags}` kluczowane adresem** (propozycja wyzej) czy konwencjonalnie
   przez `article_id`.

## Odlozone do etapu scraperow

Nic z tego nie dotyka schematu bazy, wiec nie blokuje pisania migracji. Wracamy do tego,
gdy zaczniemy pisac same scrapery.

- **Tempo wobec pojedynczej domeny.** Kolejka jest wymieszana, wiec megascraper moze
  uderzyc w jeden serwis seria zapytan pod rzad -- realne ryzyko blokady IP albo captchy.
  Rozwazane warianty: stala przerwa miedzy zapytaniami (jedna linia, przepustowosc i tak
  nieistotna przy 200 artykulach dziennie), przerwa liczona per domena (szybsza, ale wymaga
  pamietania stanu), przeplatanie partii po domenach (nie pomaga, gdy jedna domena dominuje
  w partii -- a tak wyglada typowy przebieg listingu).
  Zazebia sie z tym `429`/`503` ze zrodla: dzis zuzylyby jedna z trzech prob tak samo jak
  404, mimo ze sa przejsciowe.
- **Powtorzony parametr** w adresie zrodlowym (`?id=1&id=2`) -- pierwszy czy wszystkie.
- **Ile serwisow na start** -- jeden na probe czy od razu kilka.
- **Jak scraper dostaje adres API i passphrase** -- wlasny `.env` w kontenerze.

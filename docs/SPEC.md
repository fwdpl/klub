# Aplikacja wyjazdowa dla grupy — specyfikacja (PWA)

Wersja specyfikacji: 1.8 (1.11.2026). Źródła: podsumowanie ustaleń z 3.10.2026 + uzupełnienia i harmonogram z tej samej sesji; decyzje z 28.10.2026 (powiadomienia, logowanie, widoczność uczestników, format planu, adres, nazwa, motywy i kolory); konfiguracja z 31.10.2026 (projekty, organizator, pierwsze logowanie, ikona, ekran startowy); decyzje A–L i powiadomienie organizatora z 1.11.2026; format planu „klub-plan” 1.0 sprawdzony na prawdziwym harmonogramie; stan bramki technicznej.

---

## 1. Cel i założenia

Własna aplikacja dla grupy wyjazdowej: lista wyjazdów, plan dni, informacje, checklisty i wspólne wydatki w jednym miejscu, dostępne offline na telefonach.

- Grupa: do 10 osób, ok. 50% Android / 50% iPhone.
- Główne treści (wyjazdy, plan, informacje) wprowadza Jacek (organizator). Uczestnicy dodają miejsca do listy życzeń i wydatki (v2).
- Bilety na atrakcje i PDF-y NIE są w aplikacji (wysyłane innym kanałem).
- Koszt utrzymania: docelowo zero.
- Plan wyjazdu układa Claude poza aplikacją (z eksportu listy życzeń); aplikacja go importuje (JSON).

---

## 2. Technologia

### Wybrane
- **PWA**: HTML/CSS/JS, manifest (nazwa, ikona), service worker (offline, aktualizacje). Bez App Store i Google Play. Jeden kod: Android, iPhone, tablet, laptop.
- **Firebase na planie Blaze** (karta + alert budżetowy; przy 10 osobach koszt ~0 zł): Auth (logowanie), Firestore z trwałym cache offline, FCM (powiadomienia), Hosting, Cloud Functions (wysyłka pushy, jednorazowe kody logowania). Region funkcji i bazy: `europe-central2` (Warszawa).
- **Pogoda**: Open-Meteo (bez klucza) — v2.
- **Słońce/Księżyc**: lokalnie biblioteką SunCalc (wschód/zachód, złota i niebieska godzina, faza Księżyca, noc astronomiczna) — offline, dowolna data.
- **Kursy walut**: API NBP (tabela A) — v2.

### Propozycja stosu (do potwierdzenia na starcie)
- Vite + TypeScript, bez ciężkiego frameworka (ewentualnie Preact/Lit, jeśli UI urośnie).
- `vite-plugin-pwa` (Workbox), `registerType: 'prompt'` → komunikat „Jest nowa wersja, odśwież”.
- Firebase modular SDK v10+; Firestore `persistentLocalCache` + `persistentMultipleTabManager`.
- Testy: Firebase Emulator Suite + `@firebase/rules-unit-testing` (reguły), Vitest (logika: strefy czasowe, kolizje, salda).

### Odrzucone (nie wracać bez nowego powodu)
Aplikacja natywna (99 USD/rok Apple, recenzje), gotowe aplikacje typu Wanderlog (nie pokrywają całości), no-code na arkuszu (brak prywatności per osoba, słaby offline), Supabase (usypia darmowe projekty), iframe z PWA wewnątrz innej aplikacji, GitHub Actions jako serwer pushy (opóźnienia, brak wyzwalania z aplikacji), logowanie mailem i hasłem (zastąpione jednorazowym kodem), wspólny format planu z FrameTrails J01 (inny cel i model czasu — patrz §9).

### Środowiska
- **Dwa projekty Firebase**, oba na planie Blaze (Functions są potrzebne w obu), wspólne konto rozliczeniowe, osobne alerty budżetowe:
  - testowy `klub-test-bakutis` — dane testowe; dostęp Claude wyłącznie przez GitHub Actions (konto serwisowe `github-deploy`, klucz w sekrecie `FIREBASE_SERVICE_ACCOUNT_TEST`); Firestore bez kopii zapasowych,
  - produkcyjny `klub-bakutis` — Claude nie ma dostępu; Firestore w `europe-central2` z codzienną kopią zapasową (Scheduled backups → Daily, przechowywanie 98 dni; założone 3.11.2026); konto serwisowe `github-deploy` (Editor + Project IAM Admin), klucz w sekrecie `FIREBASE_SERVICE_ACCOUNT_PROD` środowiska GitHub `production`, dostępnego tylko dla gałęzi `main`.
- Okres próbny Google Cloud (300 USD / 90 dni): przed końcem stycznia 2027 aktywować pełne konto rozliczeniowe („Activate full account”), inaczej usługi mogą stanąć.
- **Adres produkcyjny: `klub.bakutis.pl`** (ustalone 28.10.2026). To stały adres aplikacji, nie tylko adres instalacji — logowanie, dane offline i zgoda na powiadomienia są przypisane do niego.
- **Stały adres testowy: `klub2.bakutis.pl`** (ustalone 28.10.2026) zamiast kanałów podglądu — kanały mają zmienne adresy i wygasają, nie nadają się do instalacji na ekranie.
- **Nazwa aplikacji: „Klub”** (pełna i krótka). Wersja testowa: „Klub TEST” + ikona z żółtym paskiem „TEST”, żeby Jacek odróżniał dwie instalacje.
- **GitHub**: jedno publiczne repozytorium `fwdpl/klub` (kod jawny, dane chronią reguły Firestore), aplikacja Claude GitHub App tylko do niego, ruleset na `main`: wymagany PR, blokada force push i usunięcia (merge wyłącznie przez Jacka), klucze Firebase w GitHub Secrets.
- **Deploy**: PR → testy (logika, reguły w emulatorze, logowanie kodem w emulatorach) i automatyczny deploy na projekt testowy (`.github/workflows/test-deploy.yml`); merge do `main` → testy i deploy produkcyjny (`.github/workflows/prod-deploy.yml`, środowisko `production`).
- Repozytorium jest publiczne, więc logi GitHub Actions też: nigdy nie wypisywać sekretów, kodów logowania ani tokenów. Cofnięcie wersji: revert w Git / poprzednia wersja w Firebase Hosting.

### Raz na stałe, przed pierwszą instalacją u grupy
Adres (`klub.bakutis.pl` — ustalony), nazwa, ikona (512 px + wersja maskable), kolor tła ekranu startowego. Zmiana adresu wymaga ponownej instalacji u wszystkich; iOS nie odświeża nazwy, ikony ani ekranu startowego.

---

## 3. Dostęp, statusy i bezpieczeństwo

### Zasady
- Dostęp wyłącznie dla maili z listy prowadzonej przez Jacka. Brak samodzielnej rejestracji.
- Indywidualne konta. Logowanie dopiero po instalacji, w aplikacji (na iOS pamięć Safari i aplikacji są rozdzielne).
- Bez magic linków; ostrożnie z logowaniem Google (na iOS otwiera Safari).
- Ukryty link ani wspólne hasło nie są zabezpieczeniem. Kod może być publiczny — dane chronią reguły Firestore sprawdzające użytkownika i jego status przy każdym odczycie.
- Każda osoba ma status osobno dla każdego wyjazdu; status decyduje, co widzi.
- Rezygnację osoby zatwierdzonej zmienia tylko Jacek; jej wydatki zostają w historii rozliczeń.
- **Lista osób** (od 1.11.2026): organizator dodaje osobę w panelu „Osoby” (mail + imię). Kod logowania można wygenerować tylko dla osoby z listy; mail spoza listy nie zaloguje się nawet kodem wpisanym w konsoli (wyjątek: mail organizatora — awaryjne wejście). Wyłączenie osoby: od razu brak dostępu do danych (reguły sprawdzają `active`), wylogowanie na wszystkich urządzeniach, unieważnienie niewykorzystanych kodów. Organizator nie wyłączy sam siebie.
- **Decyzja A (1.11.2026)**: imię nadaje organizator; uczestnik go nie zmienia. Zmiana imienia przez organizatora aktualizuje też listy osób przy wyjazdach.
- **Stany wyjazdu**: szkic (widzi tylko organizator), otwarty (widoczny, zapisy otwarte), zamknięty (widoczny, zapisy wstrzymane), archiwum.
- **Decyzja B (1.11.2026)**: wyjazdy w archiwum widzą tylko osoby zatwierdzone na nie + organizator (wszystkie warstwy).
- **Decyzja C (1.11.2026)**: po rezygnacji wpisanej przez organizatora osoba nie zgłasza się ponownie sama — przywraca ją tylko organizator.
- **Powiadomienie organizatora (1.11.2026, dopisane do v1 decyzją Jacka)**: gdy ktoś kliknie „też tam chcę” albo wycofa zgłoszenie, organizator dostaje push (z pominięciem zmian, które robi sam, i przy włączonym „wycisz”).
- **Decyzja D (1.11.2026)**: uczestnik dostaje push, gdy organizator zatwierdzi jego udział, wpisze rezygnację albo przywróci zgłoszenie (także przy dopisaniu od razu jako zatwierdzony).
- Organizator może dopisać do wyjazdu osobę z listy od razu jako zatwierdzoną (potwierdzenie poza aplikacją).
- Widoczność uczestników (ustalone 28.10.2026, wariant C): zainteresowani i zatwierdzeni danego wyjazdu widzą imiona osób zainteresowanych i zatwierdzonych przy tym wyjeździe. Członkowie, którzy nie kliknęli „też tam chcę”, nie widzą listy.
- Kto nie kliknął „też tam chcę”, nie dostaje powiadomień o danym wyjeździe. Dodatkowo globalny przełącznik „wycisz”.
- Dane offline po odebraniu dostępu zostają na telefonie do następnej synchronizacji (ograniczenie, nie błąd).

### Statusy

| Status | Kto nadaje | Co widzi i może |
|---|---|---|
| Członek grupy | Jacek (mail na liście) | Lista wyjazdów: kierunek, orientacyjne daty, opis. Przycisk „też tam chcę”. |
| Zainteresowany | Uczestnik sam (może wycofać) | Ogólny plan wyjazdu i koszty. Tylko ważne powiadomienia (koszty, termin decyzji). |
| Zatwierdzony | Tylko Jacek, po potwierdzeniu poza aplikacją | Loty, hotele, plan dni, lista życzeń, wydatki, checklisty, potwierdzenia zmian. Wszystkie powiadomienia wyjazdu. |
| Organizator | — | Wszystko + panel zarządzania. |

### Wymóg projektowy: trzy warstwy danych
Reguły Firestore działają na poziomie dokumentów, nie pól. Dane wyjazdu muszą być fizycznie rozdzielone:
1. opis dla grupy (członkowie),
2. ogólny plan i koszty (zainteresowani + zatwierdzeni),
3. szczegóły (tylko zatwierdzeni).

### Konta użytkowników
- **Logowanie jednorazowym kodem** (ustalone 28.10.2026). Przepływ:
  1. Jacek w panelu organizatora generuje kod dla osoby z listy i przekazuje go osobiście lub SMS-em.
  2. Osoba w zainstalowanej aplikacji wpisuje mail i kod.
  3. Cloud Function sprawdza kod i zwraca własny token Firebase (custom token); aplikacja loguje się nim i sesja zostaje na stałe.
- Kod: jednorazowy, ważny ograniczony czas (propozycja 48 h), limit nieudanych prób, przechowywany wyłącznie jako skrót (hash) w kolekcji niedostępnej dla klienta. Nowy telefon lub wyczyszczone dane → Jacek generuje nowy kod.
- Szczegóły (od 31.10.2026): kod 8 znaków bez mylących znaków (0/O, 1/I/L), pokazywany jako `XXXX-XXXX`; wielkość liter, spacje i myślniki nie mają znaczenia; kod wpisany ręcznie w konsoli musi mieć co najmniej 6 znaków; ważny 48 h; wygenerowanie nowego kodu unieważnia poprzednie niewykorzystane kody tej osoby; 5 nieudanych prób dla maila → blokada na 15 min.
- Bez haseł i resetu hasła przez Safari. Konto Firebase Auth i dokument `users/{uid}` tworzy funkcja przy pierwszym użyciu kodu.
- **Mail organizatora** jest wyłącznie w sekrecie GitHub `ORGANIZER_EMAIL` (nie w repozytorium — repo jest publiczne). Automat zapisuje go przy wdrożeniu do `functions/.env.<projectId>` (plik ignorowany przez Git). Rolę `organizer` dostaje konto z tym mailem przy pierwszym logowaniu; pozostali `member`. Zmiana sekretu nie zmienia ról istniejących kont — przeniesienie roli trzeba zrobić osobno. Emulator i testy używają `organizator@example.com` (`functions/.env.demo-klub`).
- **Pierwsze logowanie i awaryjne wejście organizatora**: Jacek w konsoli Firebase (Firestore → `loginCodes` → dodaj dokument) wpisuje pola `email` i `code` (dowolny wymyślony kod). Funkcja przyjmuje go raz i usuwa dokument. Do bazy przez konsolę pisze tylko właściciel projektu.

---

## 4. Model danych (projekt — do dopracowania w pierwszej sesji)

Wszystkie dokumenty planu mają pole `schemaVersion`. Schemat planu jest wspólny z FrameTrails (patrz §9) i trzymany w jednym module (`src/model/`).

```
users/{uid}                       # tworzy/zmienia tylko funkcja (panel „Osoby”); użytkownik czyta swój i zmienia fcmTokens/prefs, organizator czyta wszystkie
  email, displayName, role: 'organizer'|'member', active: bool
  prefs: { theme: 'auto'|'light'|'dark', accent?: string, muted: bool }
  fcmTokens: string[]             # każda instalacja ma własny token

trips/{tripId}                    # WARSTWA 1 — każdy aktywny użytkownik
  title, destination, approxDates, description, status: 'draft'|'open'|'closed'|'archived'
  timezone (IANA, wymagana – decyzja E), accentColor?, schemaVersion, updatedAt

trips/{tripId}/members/{uid}      # status uczestnika
  uid, status: 'interested'|'approved'|'withdrawn', displayName, updatedAt
  # odczyt listy: organizator + zainteresowani i zatwierdzeni tego wyjazdu (wariant C); własny wpis zawsze
  # użytkownik: create tylko własnego wpisu jako 'interested' przy wyjeździe otwartym, z imieniem z users
  #   i updatedAt = czas serwera; delete własnego wpisu tylko gdy 'interested'
  # 'approved' / 'withdrawn': tylko organizator; wpis 'withdrawn' zostaje (decyzja C)
  # trips (warstwa 1): uczestnik czyta open/closed (zapytanie musi filtrować po status), archived tylko zatwierdzony
  # wszystkie warstwy wyjazdu w archiwum: tylko zatwierdzeni (decyzja B)

trips/{tripId}/overview/main      # WARSTWA 2 — interested + approved + organizer
  planSummary, costEstimate, decisionDeadline?
trips/{tripId}/overview/countries # WARSTWA 2 — karty krajów { countries: CountryCard[] } (1.2.0, §5)

trips/{tripId}/info/main          # WARSTWA 3 — approved + organizer
  flights[]: { id, number, airline, from, to, departure, departureTz, arrival, arrivalTz, notes, audience }
    # departure/arrival: czas lokalny lotniska 'YYYY-MM-DDTHH:mm' + strefa lotniska (IANA)
  hotels[]: { id, name, address, localName?, localAddress?, checkIn, checkOut, phone, notes, audience }   # czas lokalny miejsca; local* – karta „pokaż kierowcy” (1.3.0)
  emergencyContacts[]: { id, name, role, phone }
  insurance: string
  # audience: 'all' | uid[] – „dla kogo” (decyzja G); uczestnik widzi pozycje wspólne i swoje, organizator wszystkie
  # countryCard – karta kraju przeniesiona do „Szybko po v1”
trips/{tripId}/days/{date}        # WARSTWA 3 — approved + organizer (wszyscy zatwierdzeni widzą wszystkie plany: „gdzie jest reszta”)
  date, title?, note?, timezone? (strefa dnia, gdy inna niż wyjazdu), baseLocation,
  weatherDependent?: 'beach'|'viewpoint'|'night-sky', items: PlanItem[], revision (z importu)
  # import zastępuje tylko dni z pliku (decyzja I); organizator poprawia pojedyncze punkty (decyzja H)
trips/{tripId}/tasks/{taskId}     # WARSTWA 3 — zadania przed wyjazdem (1.19.0, zastępuje checklistTemplate)
  id: string                      # stały slug z pliku importu, np. "esim-usa" = id dokumentu
  text (≤200), details? (≤1000, zwykły tekst), links?: { label (≤40), url (tylko https://, dosłownie), sponsored }[] (≤5)
  audience: string[]              # ['all'] albo lista uid; nigdy pusta (reguły + zapytanie array-contains-any)
  due?: 'YYYY-MM-DD' (data lokalna, bez strefy), category?, order: number, archived: bool, updatedAt, schemaVersion: 1
  # zapis: tylko organizator (import JSON albo edytor); odczyt: organizator albo zatwierdzony, gdy audience ∩ ['all', uid]
  # zapytanie uczestnika: where('audience','array-contains-any',['all',uid]) + where('archived','==',false) (indeks złożony)
trips/{tripId}/checklists/{uid}   # postęp osoby: właściciel (zatwierdzony) + organizator
  done: { [taskId]: Timestamp }   # brak klucza = nieodhaczone; import zmienia tylko na wyraźne polecenie (resetDone, delete, replace)
  items: { id, text, done }[]     # własne punkty osoby pod zadaniami (decyzja Jacka z 27.11.2026: zostają)
  # właściciel zapisuje tylko done i items; organizator wszystko. Po usunięciu osoby z wyjazdu odhaczenia zostają.

loginCodes/{codeId}               # tylko Cloud Functions (klient: brak dostępu)
  # wygenerowany w panelu:
  email (znormalizowany), codeHash, salt, expiresAt, usedAt?, createdBy, createdAt
  # wpisany ręcznie w konsoli (pierwsze logowanie / awaryjne): usuwany po użyciu
  email, code
loginAttempts/{sha256(email)}     # tylko Cloud Functions: failures, lockedUntilMs?

# v2
trips/{tripId}/wishes/{wishId}    # lista życzeń (4.11.2026); id: osm-{N|W|R}{id} albo n-{nazwa}-{lat}_{lng}
  name, place?: { lat?, lng?, address?, osm? }, link?, preferredTime?: 'rano'|'południe'|'wieczór'|'dowolna'
  durationMin?, fixedTime?: 'HH:MM', note?, addedBy, addedByName, createdAt
  votes: { [uid]: { name, priority: 'must'|'nice' } }   # „też chcę”; każdy zmienia tylko swój klucz
trips/{tripId}/expenses/{expenseId}   # wspólne wydatki (5.11.2026); czytają i dodają zatwierdzeni + organizator
  kind: 'expense'|'transfer', title, amount, currency (ISO 4217), date 'YYYY-MM-DD', category?
  paidBy: uid, split: 'equal'|'amounts', shares: { [uid]: kwota }   # suma udziałów = amount (sprawdza aplikacja)
  names: { [uid]: imię }, note?, viaPln?: bool (zwrot z rozliczenia w PLN), createdBy, createdAt, updatedAt
  # poprawia i usuwa: createdBy albo organizator
trips/{tripId}/payments/{uid}         # wpłaty na wyjazd (5.11.2026); czyta osoba (swoje) i organizator, pisze organizator
  name, items: { id, title, amount, currency, due?: 'YYYY-MM-DD', paidOn?: 'YYYY-MM-DD' }[]
trips/{tripId}/arrivals/{arrivalId}   # „Jestem na miejscu” (5.11.2026): uid, name (= imię z konta), to: 'all'|'organizer', note? (≤ 80), createdAt
  # tworzy zatwierdzony (sam za siebie); „organizer” widzą nadawca i organizator; bez zmian, usuwa organizator
trips/{tripId}/changes/{changeId}   # potwierdzenia odczytu (5.11.2026) – zapisuje funkcja notifyTrip
  title, body, audience: 'approved'|'interested', requireAck: bool, createdAt, createdBy
  reads/{uid}: seenAt (czas serwera), ackAt? („Przyjąłem”, raz, bez cofania), name – zapisuje osoba sama; widzi ona i organizator
destinations/{destId}                # kierunki do rozważenia (5.11.2026): name, dates?, sortDate? 'YYYY-MM', note?, createdAt – pisze organizator
  interest/{uid}: name, at           # „interesuje mnie” – osoba widzi tylko swoje, organizator wszystkich
```

### PlanItem
```
id, type: 'activity'|'meal'|'transport'|'flight'|'checkin'|'meeting'|'free'
title, start: 'YYYY-MM-DDTHH:mm', end?: 'YYYY-MM-DDTHH:mm', tz?: IANA   # brak tz = strefa wyjazdu
endTz?: IANA                                                               # loty między strefami
audience: 'all' | uid[]           # „dla kogo”
pinnedToDate: bool                # loty, check-in, bilety na godzinę — nie przenoszą się przy zamianie dni
place?: { name, address?, lat?, lng? }
notes?, route?                    # tekst z pogrubieniem **…**; route – dojazd
meet?: { place, time? }           # spotkanie po rozdzieleniu
options?: { name, rating?, address? }[]   # propozycje (np. restauracje)
nearby?, important?: bool         # „w pobliżu”; wyróżnienie (stała godzina, rezerwacja)
tags?: string[]                   # np. 'foto' – filtr i zestawienia
```

### Format pliku planu – `klub-plan` 1.0 (ustalone 1.11.2026)
Opis: `docs/plan-format.md`, schemat: `docs/plan.schema.v1.json`, przykład: `docs/plan-example.json` (sprawdzany testami).
Pola ustalone po analizie prawdziwego harmonogramu wyjazdu (8 dni, 80 punktów – przechodzi walidację; sam harmonogram poza repozytorium).
Osoby w pliku po imieniu (tylko zatwierdzeni), czas lokalny miejsca, nowe pola w 1.x ignorowane, zmiana znaczenia = 2.0.
Skill dla Claude (eksport planu z rozmowy): `docs/claude-skill/klub-plan-export` – instrukcja, kopia schematu, walidator w Pythonie
zgodny z aplikacją (testy pilnują zgodności kopii i wyniku walidacji).

### Zasady modelu
- Czas: zawsze czas lokalny miejsca + strefa IANA, nigdy UTC jako źródło prawdy. Telefon może być w innej strefie niż wyjazd.
- **Decyzja E (1.11.2026)**: strefa wyjazdu (`trips.timezone`) dotyczy całego harmonogramu, więc nie ma wartości domyślnej — organizator wybiera ją świadomie przy tworzeniu wyjazdu (lista z przesunięciem względem UTC). Punkt planu może mieć własną strefę (`tz`, `endTz` – loty). Dzień w innej strefie niż wyjazd (wyjazd przez kilka krajów): `days.timezone`. Orientacyjne daty wyjazdu to tekst, strefa ich nie dotyczy.
- Własne statusy na wszystkich wyjazdach: zapytanie collection group `members` z filtrem `uid == zalogowany` (reguła `/{path=**}/members/{id}`, indeks collection group na `uid`).
- Reguły nie są filtrami: każde zapytanie klienta musi być zgodne z regułami (np. nie odpytywać kolekcji, do której użytkownik ma dostęp tylko częściowo).
- Kopia zapasowa: codzienne kopie Firestore w produkcji (Blaze, ustawiane przy tworzeniu bazy) + przycisk „eksport całego wyjazdu do JSON” w panelu organizatora jako kopia do trzymania u siebie.

---

## 5. Funkcje

### v1 (rdzeń)
- **Logowanie**, lista dozwolonych maili (panel „Osoby”), statusy per wyjazd, trzy warstwy danych.
- **Powiadomienie organizatora** o „też tam chcę” i wycofaniu zgłoszenia (dopisane 1.11.2026).
- **Lista wyjazdów** z „też tam chcę” (i wycofaniem) oraz zatwierdzaniem przez Jacka. Kolejność chronologiczna według `approxDates` (uwaga Jacka z 1.11.2026): pole zostaje tekstem, aplikacja odczytuje z niego miesiąc i rok (polskie nazwy miesięcy, pory roku, zapis liczbowy; przy zakresie – początek); nieodczytane na końcu, archiwum na samym końcu; formularz pokazuje, jak daty zostały odczytane.
- **Informacje o wyjeździe**: loty (godziny w czasie lotnisk), noclegi (nawigacja, telefon), kontakty awaryjne (dzwonienie), ubezpieczenie; loty i noclegi z „dla kogo” (decyzja G). Offline.
- **Checklisty** przed wyjazdem (od 1.19.0, zadanie `docs/tasks/zadanie-checklisty.md`): zadania (`tasks`) ustala Jacek w osobnym czacie z Claude i wgrywa plik JSON (format `trip-checklist` 1 – `docs/checklist-import-format.md`) na ekranie wyjazd → Lista → „Checklista: zadania, import, postęp”. Obowiązkowy podgląd (nowe, zmienione „było → będzie”, archiwizacja/usunięcie z liczbą odhaczeń, reset, „N zadań bez zmian”, błędy blokują zapis); zapis writeBatch, powyżej 500 operacji w partiach z postępem. Merge tylko dopisuje i poprawia – odhaczeń nie rusza bez `resetDone`/`delete`; replace (pierwszy import) czyści zadania, odhaczenia i starą wspólną checklistę po wpisaniu nazwy wyjazdu (własne punkty uczestników zostają). Obok: prosty edytor zadań (dodaj, zmień, archiwizuj/przywróć, usuń, opcjonalnie wyczyść odhaczenia – decyzja Jacka z 27.11.2026), „Eksport checklisty” (tripId, zatwierdzeni po imieniu, wszystkie zadania z archiwalnymi, liczba odhaczeń – do wklejenia w czacie), tabela postępu (zadania × osoby, ✓ z datą, „Tylko niezrobione”) i podgląd listy wybranej osoby. Po zapisie importu propozycja powiadomienia jak po zmianie planu (wysyłka ręczna). Uczestnik: „Do zrobienia przed wyjazdem” – tylko zadania dla siebie, bez archiwalnych, pogrupowane po kategorii, wg `order`; termin i odznaka „po terminie”; linki jako przyciski (`target=_blank`, `rel="noopener noreferrer"` + `sponsored`, etykieta „link partnerski” – `PARTNER_LINK_LABEL` w `src/config.ts`); treść wyłącznie jako tekst; odhaczanie offline (zapis pojedynczego klucza z merge). Pod zadaniami własne punkty osoby (dopisywanie, przesuwanie za uchwyt ⠿ – SortableJS, MIT; zapis od razu, także offline).
- **Plan dni z planami indywidualnymi**: każdy punkt ma „dla kogo” (wszyscy / wybrane osoby / jedna osoba). Uczestnik widzi swoją oś czasu: punkty wspólne + swoje. Punkty wspólne wyróżnione, z adresem i nawigacją (link do Google Maps). Podgląd „gdzie jest reszta” (plany wszystkich obok siebie). Ostrzeżenie o kolizji punktu prywatnego ze wspólnym.
- **Import planu z JSON** (format „klub-plan”, §4) z walidacją (wszystkie błędy naraz, po polsku, z miejscem) i podglądem przed zapisem; zastępuje tylko dni z pliku (decyzja I).
- **Ręczna edycja punktu** planu przez organizatora: dodanie, zmiana, usunięcie (decyzja H).
- **Widok planu**: „Mój plan” / „Wszyscy” (decyzja J; kolumny dla osób – układ tabletowy v2), filtr etykiet (np. #foto), kolizje ⚠, nawigacja do miejsc i propozycji.
- **Logowanie awaryjne organizatora – Google Authenticator (1.18.0, decyzja Jacka z 16.11.2026)**: TOTP (RFC 6238, SHA1, 6 cyfr, 30 s, tolerancja ±1 okres, bez ponownego użycia kroku). Ustawienia (tylko organizator): `totpSetup` → link `otpauth://` + kod QR (generowany lokalnie, `qrcode-generator`) + klucz do wpisania; `totpConfirm` aktywuje klucz po poprawnym kodzie; `totpDisable`. Klucz w `secrets/{uid}` (reguły: brak dostępu dla aplikacji, czyta tylko funkcja), znacznik `users/{uid}.totpEnrolled` (zapisuje funkcja). Logowanie: to samo okienko – gdy kod nie pasuje do żadnego z `loginCodes`, a ma 6 cyfr, `redeemLoginCode` sprawdza Authenticator aktywnego organizatora; blokada po 5 błędach jak dla kodów. Kodów awaryjnych nie ma – Jacek ma Authenticator na kilku urządzeniach (telefon, zapasowy, tablet). 1.18.1: `totpSetup` zwraca ten sam niepotwierdzony klucz przez 30 min (Android przeładowywał Klub po przejściu do Authenticatora, a nowy klucz unieważniał dodany wpis), `fresh: true` przy „Połącz ponownie”; `totpCheck` – sprawdzenie kodu bez wylogowania.
- **Trwała pamięć (1.17.1, 16.11.2026)**: po zalogowaniu `navigator.storage.persist()` (bez okienka) – przy braku miejsca system nie powinien kasować danych aplikacji (logowanie Firebase, pamięć Firestore offline); stan w Ustawieniach („Pamięć na telefonie”). Nie chroni przed ręcznym czyszczeniem danych ani resetem przeglądarki.
- **Pomoc i ustawienia u góry (1.15.0, prośba Jacka z 5.11.2026)**: po zalogowaniu na każdym ekranie u góry ikony „?” (pomoc, `#/pomoc`) i ⚙ (ustawienia); pomoc to lista ikon z jednym zdaniem „co tu jest / co można zrobić” (organizator widzi też ✏️ i 🔔) i link do pełnej instrukcji `/instrukcja`.
- **Ekran wyjazdu jako ikony (1.6.0, prośba Jacka z 4.11.2026)**: pod tytułem siatka ikon sekcji (Dziś – tylko w dniach z planu i wtedy otwarta na start; Plan, Loty, Noclegi, Lista, Kraj, Kontakty, Polisa, Koszty, Kto), pod spodem tylko wybrana sekcja; wybór zapamiętany (sesja + urządzenie). Ikony: plansza Jacka, warianty Dzisiaj A, Plan A, Loty A, Noclegi B, Kontakty B, Koszty A, Kto A – wycięte jako maski (`scripts/cut_section_icons.py` → `public/sections/*.png`, kolor z motywu przez CSS mask); Lista, Kraj, Polisa – wektorowe w tym stylu. Zamiast okienka „Jesteś na liście” znaczek „✓ jedziesz”; organizator: ikony ✏️ i 🔔 przy tytule, podgląd jako uczestnik w „Kto” (z liczbą czekających zgłoszeń na ikonie). Okienka z akcją (Też tam chcę, Wycofaj zgłoszenie, Jadę – dopisz mnie) zostają.
- **Ekran „Dziś” (1.6.0)**: karta na górze ekranu wyjazdu, gdy dzisiejsza data (w strefie dnia) jest w planie: teraz / dalej (z odliczaniem) / zbiórka najbliższego punktu z godziną i odliczaniem / nawigacja / nocleg na dziś (zameldowanie ≤ dziś < wymeldowanie) z Nawiguj, Zadzwoń, Pokaż kierowcy; po ostatnim punkcie – pierwszy punkt kolejnego dnia. Uczestnik: „Mój plan”, organizator spoza listy: cały plan. Odświeżanie co 30 s, offline. Logika w `src/plan/today.ts` (testy). Pogoda – v2.
- **Eksport do kalendarza (1.5.0)**: w sekcji planu „📅 Dodaj do kalendarza telefonu” → plik iCalendar (`src/plan/ics.ts`, RFC 5545) z „Mojego planu” (uczestnik) albo całego planu (organizator spoza listy); wydarzenia w UTC wyliczonym z czasu lokalnego + strefy (źródłem prawdy zostaje czas lokalny), punkt bez końca = 30 min, stały UID `{trip}-{data}-{punkt}@klub.bakutis.pl`, przypomnienie do wyboru (bez / 15 / 30 / 60 / 120 min; zapamiętane na urządzeniu). iPhone: arkusz udostępniania (Kalendarz / Zachowaj w Plikach), pozostali: pobranie pliku. Kalendarz nie aktualizuje się sam – po zmianie planu plik trzeba dodać ponownie (subskrypcja z automatyczną aktualizacją – ewentualnie później).
- **Edycja szczegółów (1.4.0, uwaga Jacka z 4.11.2026)**: sekcje zwijane jak na ekranie wyjazdu (stan zapamiętany), każdy lot/nocleg/kontakt zwinięty do jednej linii z opisem odświeżanym na bieżąco; nowa pozycja rozwinięta; błąd walidacji rozwija sekcję i pozycję.
- **Karta „pokaż kierowcy” (1.3.0, prośba Jacka z 4.11.2026)**: przy każdym noclegu przycisk „🚕 Pokaż kierowcy” – cały ekran, duży kontrastowy tekst: „Please take me to this address”, nazwa i adres w lokalnym języku/piśmie (pola `localName`, `localAddress` noclegu, wpisuje organizator – np. z maila z rezerwacją), pod spodem mniejszy adres łaciński i telefon do stuknięcia. Bez wersji lokalnej duży jest adres łaciński. Przycisk „🗺 Pokaż na mapie” (Google Maps z pinezką; po adresie lokalnym, a bez niego po nazwie i adresie; wymaga internetu). Aplikacja celowo nie tłumaczy adresów (błędny adres u kierowcy gorszy niż brak; tłumaczenie wymagałoby sieci). Ekran nie gaśnie, póki karta jest otwarta (Wake Lock, gdzie działa). Działa bez internetu. Zamknięcie: „Zamknij” lub Esc.
- **Karta kraju (1.2.0, decyzje Jacka z 4.11.2026)**: przy wyjeździe kilka krajów (do 10), każdy jako zwijana karta pod „Plan i koszty”; widzą zgłoszeni i zatwierdzeni (warstwa 2, dokument `trips/{id}/overview/countries`: `{ countries: CountryCard[], updatedAt }`, `CountryCard = { code, name?, zone?, currency?, plugs?, emergency?, tipping?, visa?, notes? }`). Dane wbudowane dla ok. 55 krajów (`src/data/countries.ts`: waluta, gniazdka + napięcie z oceną „polska wtyczka pasuje / potrzebna przejściówka”, numer alarmowy, napiwki, główna strefa) – organizator może każde pole poprawić; puste pole = dane wbudowane. Kraj spoza listy: kod `ZZ` + nazwa, pola wpisuje organizator. Różnica czasu względem Polski liczona ze strefy – teraz i w miesiącu wyjazdu (z „Orientacyjnych dat”). **Wiza/ESTA: aplikacja sama nic nie twierdzi** – notatka organizatora + link do informacji MSZ dla podróżujących. Edycja: `#/wyjazd/{id}/kraje`. Pobierane do trybu offline razem z wyjazdem.
- **Zwijane sekcje ekranu wyjazdu** (uwaga Jacka z 1.11.2026): każdą sekcję (plan, loty, noclegi, kontakty, ubezpieczenie, checklista, plan i koszty, kto jedzie / zgłoszenia) zwija się i rozwija stuknięciem w nagłówek; w nagłówku zostaje krótka informacja (liczba dni, punktów, pozycji, stan checklisty). Plan dwustopniowo: sekcja → lista dni → każdy dzień osobno, z „Rozwiń/Zwiń wszystkie dni”; dzisiejszy dzień (w strefie miejsca) oznaczony „dziś” i rozwinięty; filtr etykiety rozwija pasujące dni. Stan zapamiętany na urządzeniu (dni planu – od 1.6.0 tylko do zamknięcia aplikacji, na start zawsze zwinięte; „dziś” nie rozwija się samo, od tego jest ikona „Dziś”). Domyślnie rozwinięte: plan (sama lista dni), „Plan i koszty” dla zgłoszonych, „Zgłoszenia”, gdy ktoś czeka na decyzję albo lista jest pusta.
- **Tryb offline**: pobranie na telefon przy konkretnym wyjeździe – ikona pobierania obok tytułu (warstwy widoczne dla osoby + własna checklista + lista wyjazdów), pod ikoną „Na telefonie: …” albo „Nie pobrano na telefon” (uwaga Jacka z 1.11.2026: pobieranie per wyjazd, ikona zamiast napisu); pasek „Bez internetu”. Bez sieci odczyt od razu z pamięci telefonu; zmiany (np. checklista) czekają w kolejce i wysyłają się po połączeniu. „Nawiguj” wymaga internetu (albo map pobranych w Google Maps) – adresy są widoczne zawsze.
- **Powiadomienia** (Cloud Functions, plan Blaze) + przycisk „Włącz powiadomienia” + globalne „Wycisz” w ustawieniach.
- **Decyzja K (1.11.2026)**: zmiana planu/szczegółów nie powiadamia sama – po zapisie organizator dostaje propozycję powiadomienia (do zatwierdzonych) z gotowym tekstem, którą może poprawić, wysłać albo pominąć. Dostępny też przycisk „Wyślij powiadomienie” przy wyjeździe. Po wysłaniu na ekranie zostaje podsumowanie (dostali / bez włączonych powiadomień / wyciszone) do zamknięcia przyciskiem OK. Na ekranie „Osoby” przy imieniu osoby, która nie dostanie powiadomienia (wyciszone albo brak zarejestrowanego telefonu), jest przekreślony głośnik (uwaga Jacka z 1.11.2026) – do kontaktu inną drogą w pilnej sprawie.
- **Decyzja L (1.11.2026)**: zmiana planu w skrócie, kosztów albo terminu decyzji – tak samo, odbiorcy: zgłoszeni i zatwierdzeni.
- **Komunikat o nowej wersji** („Jest nowa wersja, odśwież”).
- **Motyw jasny/ciemny**: Auto (za systemem) + ręczny wybór; zapis w `users/{uid}.prefs`; ustawiany przed renderem (bez błysku). Na iOS pasek statusu `black-translucent`.
- **Układ telefonu** + **panel organizatora** (działający też na telefonie): wyjazdy, uczestnicy i statusy, konta, import planu, eksport kopii.
- **Podgląd jako uczestnik X** w panelu organizatora (tylko widok; reguły i tak egzekwuje baza). Na ekranie wyjazdu lista „Podgląd jako uczestnik…” (osoby przy wyjeździe); widok liczony jak w regułach (status osoby, stan wyjazdu, „dla kogo”), przyciski wyłączone, na liście „Do zrobienia” zadania i odhaczenia osoby bez jej własnych punktów (prywatne), „Zakończ podgląd” u góry i na dole.
- **Eksport kopii** (Ustawienia → „Kopia danych”, tylko organizator): plik `klub-kopia-RRRR-MM-DD-GGMM.json` (format `klub-backup` 1.0) z osobami (bez tokenów powiadomień), wyjazdami i ich warstwami (overview, members, info, days, tasks, checklists i pozostałe kolekcje wyjazdu); daty jako tekst ISO. Odtwarzanie z pliku – poza v1 (w razie potrzeby ręcznie, z pomocą Claude Code).
- **Organizator na wyjeździe**: zamiast „Też tam chcę” przycisk „Jadę – dopisz mnie” (od razu zatwierdzony) – wtedy ma „Mój plan” i własną checklistę.

### v2
- **Wspólna lista życzeń**: miejsce istnieje raz (wyszukiwarka miejsc, unikalny identyfikator, bez duplikatów). Inni klikają „też chcę” z własnym priorytetem. Pola: link/miejsce, priorytet („muszę” / „fajnie by było”), preferowana pora, szacowany czas pobytu, ewentualna stała godzina. Eksport do JSON jednym przyciskiem.
  - Zrobione (4.11.2026): miejsca z OpenStreetMap (wyszukiwarka Photon, bez klucza) albo z wklejonego linku Google Maps (nazwa i współrzędne z pełnego linku; krótki link tylko jako link). Widzą i dodają zatwierdzeni oraz organizator. Kolejność: punkty popularności („muszę” = 2, „fajnie” = 1). Edycja: autor albo organizator; usunięcie: organizator albo autor, gdy nikt inny się nie dopisał. Eksport (organizator): plik `klub-wishlist` 1.0 – miejsca od najpopularniejszych, z głosami i preferencjami, do ułożenia planu z Claude.
- **Wspólne wydatki**: kto płacił, kwota, waluta, podział (po równo / kwotami), kategorie. Salda i minimalna liczba przelewów. Przeliczenie na walutę bazową kursem NBP. Wpis offline wysyła się po odzyskaniu sieci. Oznaczanie przelewu jako wykonanego.
  - Zrobione w 1.9.0 (decyzje Jacka z 5.11.2026): rozliczenie **w walucie, w której płacono** (salda i przelewy osobno dla każdej waluty, kwoty w groszach/jednostkach całkowitych, zachłanne dopasowanie dłużników i wierzycieli – najwyżej n−1 przelewów). Przycisk „Przelicz całość na PLN” – **bieżący** kurs średni NBP (tabela A, uzupełniona tabelą B, np. MAD), kurs w pamięci urządzenia; różnice poniżej 1 zł pomijane. „✓ Oddane” zapisuje zwrot (`kind: 'transfer'`); zwrot zaznaczony w PLN (`viaPln`) przełącza wyjazd na rozliczenie wyłącznie w złotych. „📋 Kopiuj” / „📤 Udostępnij” – tekst rozliczenia do wysłania poza aplikacją. Wydatek dodaje każdy zatwierdzony (także za kogoś, kto płacił); poprawia i usuwa wpisujący albo organizator. Kategorie: jedzenie, transport, nocleg, bilety, zakupy, inne. Bez sieci wpis pokazuje się od razu i wysyła po połączeniu.
  - 1.16.0 (prośba Jacka z 5.11.2026): pola kwot (całość i kwoty osób) przyjmują działanie z + i − („35+2,50+5,50”, „100-11,50-5”); suma pod polem, zapisywany jest wynik (liczone w groszach, wynik musi być dodatni). Przyciski + i − przy polu (klawiatura liczbowa iOS ich nie ma).
- **Wpłaty na wyjazd**: zaliczki/raty za loty i hotele opłacone z góry przez Jacka.
  - Zrobione w 1.9.0 (decyzja Jacka z 5.11.2026): **osobno od wydatków**. W „Koszty” organizator dodaje wpłatę (np. „Lot”, kwota na osobę, waluta, termin) wybranym zatwierdzonym, poprawia ją u pojedynczej osoby i odhacza wpłatę (data); zestawienie „wpłaciło X z Y · brakuje …”. Uczestnik widzi tylko swoje: do wpłaty, najbliższy termin (po terminie – na czerwono), co wpłacone.
- **Potwierdzenia odczytu** – **zrobione w 1.17.0** (5.11.2026): każde powiadomienie organizatora (🔔) zapisuje zmianę; uczestnik widzi ją kartą na liście wyjazdów i na ekranie wyjazdu – „zobaczone” = karta pokazała się w aplikacji (zapis sam), przy „Ważna zmiana” przycisk „✓ Przyjąłem”; organizator pod lornetką u góry: kto zobaczył i kiedy, kto przyjął, „Przypomnij brakującym” (funkcja `remindChange`, wyciszeni pominięci). Uczestnik pod lornetką: ostatnie 10 powiadomień o zmianach (z „Przyjąłem”, otwarcie listy = przeczytanie), kosz „Wyczyść wszystkie” chowa listę na tym urządzeniu. Pierwotny opis: automatyczny zapis „zobaczył zmianę” przy każdej zmianie; przycisk „Przyjąłem” tylko przy zmianach „wymaga potwierdzenia”. Panel: kto zobaczył i kiedy, kto potwierdził, przypomnienie do brakujących. Grupa wie, że odczyty są widoczne. (Statystyki FCM są zbiorcze — odczyty logować w aplikacji.)
- **Pogoda**: prognoza dla lokalizacji dnia (temperatura, opady, zachmurzenie godzinowe, wiatr) tylko 5–7 dni do przodu, z datą pobrania. Słońce/Księżyc z SunCalc bez ograniczenia dni. **Zrobione w 1.7.0 (decyzje Jacka z 4.11.2026)**: Open-Meteo bez klucza (`src/weather/weather.ts`), miejsce dnia automatycznie: `weatherPlace` dnia (poprawka organizatora) → baza dnia (geokodowanie Open-Meteo, pełna nazwa, potem pierwsze słowo) → kierunek wyjazdu; prognoza 7 dni (`timezone=auto`, daty = daty planu), w pamięci urządzenia 3 h, bez sieci – ostatnia z godziną pobrania; znaczek w nagłówku dnia, blok w rozwiniętym dniu (opis, max/min, opady mm i %, wiatr, zachmurzenie co 3 h 6–21), linia na karcie „Dziś”; wschód/zachód i faza księżyca z SunCalc dla każdego dnia. Model: `days/{date}.weatherPlace?: {name, lat, lng}` (reguły + testy), zachowywane przy ponownym imporcie dnia. Alert pogodowy do Jacka – później, razem z zamianą dni.
- ~~**Zamiana dni**~~ – odpuszczona (decyzja Jacka z 5.11.2026: wszyscy są na miejscu, zmiany przekaże osobiście). Pierwotnie: podmiana treści dwóch dni razem z planami indywidualnymi. Punkty `pinnedToDate` zostają. Ostrzeżenie przy dniach w różnych bazach noclegowych. „Cofnij”. Po zamianie push z wymaganym potwierdzeniem.
- ~~**Dni zależne od pogody**~~ – odpuszczone razem z zamianą dni (5.11.2026). Pierwotnie: oznaczenie dnia; wieczorem alert tylko do Jacka, gdy prognoza na jutro jest zła, z propozycją zamiany.
- **Układ tabletowy**: plan + mapa, plany uczestników w kolumnach, panel organizatora.
  - Zrobione w 1.14.0 (zgoda Jacka z 5.11.2026): od 768 px ekran wyjazdu i lista osób na całą szerokość (do 1180 px), ikony sekcji w jednym rzędzie; w „Wszyscy” rozwinięty dzień w kolumnach: „Wszyscy” + osoby z własnymi punktami; od 1000 px obok planu mapa (Leaflet + OpenStreetMap, ładowana tylko na szerokim ekranie; od 1.19.1 – uwaga Jacka z 4.12.2026 – także tablet w pionie: od 600 px szerokości i wysokości mapa nad planem, przełączanie przy obrocie bez odświeżania; telefon w poziomie bez mapy; od 1.20.0 – prośba Jacka z 6.12.2026 – na telefonie w każdym dniu zwinięta „Mapa dnia” z punktami tego dnia, rozwijana strzałką, Leaflet ładowany przy pierwszym rozwinięciu) z ponumerowanymi punktami rozwiniętych dni (albo całego planu), w ciemnym motywie przyciemniona; lista osób w dwóch kolumnach. Telefon bez zmian.
- **Zestawy kolorów**: akcent per osoba lub kolor per wyjazd.
  - Zmiana zakresu i zrobione w 1.13.0 (decyzja Jacka z 5.11.2026): chodzi o **kolor aplikacji**, nie planu. Ustawienia → Motyw → „Kolor aplikacji”: 10 gotowych kolorów (każdy z wersją dla motywu jasnego i ciemnego, kontrast ≥ 4,5:1 do tła i kart) albo własny – aplikacja zachowuje odcień i zmienia jasność, aż kolor będzie czytelny w danym motywie (kolorów zlewających się z tłem nie da się ustawić). Napis na przyciskach biały albo ciemny – ten z większym kontrastem. Zapamiętany na urządzeniu (jak motyw), reguły CSS wstrzykiwane przed renderem – bez błysku. Logika: `src/accent.ts` z testami.
- ~~Wspólna lista „kto co bierze”~~ – nie robimy (decyzja Jacka z 5.11.2026). Szablony checklist kopiowane z poprzedniego wyjazdu – bez decyzji (docs/IDEAS.md).
- ~~Przydział aut i pokoi~~ – odpuszczone (decyzja Jacka z 5.11.2026).
- Głosowanie nad terminem – zastąpione **kierunkami** (decyzja Jacka z 5.11.2026, **zrobione w 1.17.0**): globus u góry, lista miejsc, które organizator chce odwiedzić (nazwa, „kiedy” opisowo, miesiąc do sortowania, notatka); uczestnik zaznacza „⭐ Interesuje mnie”; sortowanie A–Z albo wg terminu; każdy widzi tylko swoje zaznaczenia, organizator – kto co zaznaczył.
- Eksport listy życzeń i planu do KML/GPX – robimy (5.11.2026). **Zrobione w 1.11.0**: w planie „🗺️ Pobierz na mapę” – wybór: plan (uczestnik: „Mój plan”), noclegi, lista życzeń; KML (foldery = dni, „Noclegi”, „Lista życzeń”; kolorowe pinezki) dla Google Moje Mapy / Earth, GPX (punkty z typem = dzień) dla Organic Maps / OsmAnd. Brakujące współrzędne – wyszukiwarka OpenStreetMap (Photon) po nazwie i adresie, z dopiskiem „położenie przybliżone”; bez internetu tylko miejsca ze współrzędnymi.
- Przycisk „dotarłem” – robimy (5.11.2026). **Zrobione w 1.10.0**: jeden ogólny przycisk „📍 Jestem na miejscu” (w „Dziś” i w „Kto”), po stuknięciu wybór „Do wszystkich” (zatwierdzeni + organizator) albo „Do organizatora”, opcjonalny dopisek; powiadomienie wysyła funkcja `onArrival` (wyciszeni pominięci), tekst neutralny („Ania jest na miejscu”). Pod przyciskiem ostatnie zgłoszenia widoczne dla danej osoby.
- Kolejność po wydatkach i wpłatach (5.11.2026): „dotarłem”, eksport KML/GPX, układ tabletowy, zestawy kolorów.

### Szybko po v1 (tanie, wysoka wartość)
- ~~Eksport osobistego planu do kalendarza (.ics)~~ – zrobiony w 1.5.0 (opis w §5).
- ~~Ekran „Dziś”~~ – zrobiony w 1.6.0 (opis w §5); pogoda dojdzie z v2.
- ~~Karta kraju~~ – zrobiona w 1.2.0 (opis w §5).
- ~~Karta „pokaż kierowcy”~~ – zrobiona w 1.3.0 (opis w §5).

### Później / opcjonalnie
- Wysłanie lokalizacji: jednorazowy punkt GPS z pushem i linkiem do Google Maps; awaryjnie SMS z linkiem. Bez śledzenia na żywo.
- Termin decyzji z przypomnieniem, limit miejsc z listą rezerwową.
- Ostrzeżenia o godzinach otwarcia po zamianie dni.
- Własne edycje planu przez uczestników.
- Oceny miejsc po wizycie, podsumowanie wyjazdu + link do albumu Google Photos, archiwum i klonowanie wyjazdu.

### Celowo NIE budować
Czat (grupa ma komunikator; wystarczy tablica ogłoszeń organizatora), śledzenie na żywo, przechowywanie plików (biletów, zdjęć, paragonów), dane wrażliwe w profilach (numery paszportów, informacje zdrowotne).

---

## 6. Przepływ planowania wyjazdu
1. Jacek dodaje wyjazd z kierunkiem i orientacyjnymi datami.
2. Członkowie klikają „też tam chcę”; Jacek zatwierdza zdecydowanych.
3. Zatwierdzeni dodają miejsca do listy życzeń lub dopisują się do istniejących (v2).
4. Jacek eksportuje listy jednym przyciskiem do JSON.
5. Claude (poza aplikacją) układa plan: grupuje punkty geograficznie, pilnuje godzin otwarcia i dni zamknięcia, wstawia punkty wspólne tam, gdzie wszyscy są blisko.
6. Plan wraca do aplikacji importem; każdy widzi swój dzień.

---

## 7. Ograniczenia techniczne PWA (uwzględnić w projekcie i instrukcji dla grupy)
- iOS wymaga dodania do ekranu głównego (Safari → Udostępnij → „Do ekranu początkowego”). Bez tego nie działają powiadomienia, a iOS może czyścić dane. Potrzebna instrukcja instalacji ze zrzutami ekranu.
- Pushe na iOS: wymagany iOS 16.4+; zgoda tylko po geście użytkownika (przycisk „Włącz powiadomienia”).
- Brak działania w tle: synchronizacja przy otwarciu; push zachęca do otwarcia aplikacji po zmianach.
- Dźwięki: tylko systemowy dźwięk powiadomienia; brak przebicia trybu cichego; wzorzec wibracji tylko na Androidzie.
- Firebase Storage może wymagać planu Blaze — dlatego brak plików w aplikacji.
- Klucz Google Places (v2) będzie widoczny w kodzie: ograniczyć do domen aplikacji (produkcja, test, ewentualnie FrameTrails) i do Places API.
- Ekran startowy jest systemowy i wspólny dla wszystkich: Android — ikona + `background_color` z manifestu (jeden kolor, bez wersji ciemnej); iOS — `apple-touch-startup-image` w wielu rozdzielczościach (możliwy wariant ciemny, generować narzędziem np. pwa-asset-generator). Spersonalizowane powitanie = własny ekran w aplikacji.
- Cenniki i limity planów darmowych (Firebase, Google Places) zweryfikować przy starcie.

---

## 8. Powiadomienia — wymagają serwera
FCM tylko dostarcza pushe; wysyłka wymaga klucza konta serwisowego, którego nie wolno trzymać w kliencie.

**Decyzja (28.10.2026): Blaze z kartą + alert budżetowy.** Pushe wysyłają Cloud Functions wyzwalane zmianami w Firestore (natychmiast) oraz funkcje z harmonogramu (przypomnienia, alert pogodowy). Alert budżetowy tylko ostrzega, nie blokuje wydatków.
Odrzucone: GitHub Actions jako serwer (aplikacja nie może go wyzwolić bez tokenu w kliencie; harmonogram co ≥5 min i niepunktualny).

Typy pushy: zmiana planu (z/bez wymaganego potwierdzenia), nowe koszty/termin decyzji (zainteresowani), przypomnienia do niepotwierdzonych (v2), wieczorny alert pogodowy do Jacka (v2).

---

## 9. Integracja z FrameTrails (osobista aplikacja Jacka)
- FrameTrails czyta dane grupy przez **drugie połączenie Firebase** (druga instancja aplikacji, konto organizatora). Własne dane FrameTrails zostają w jego osobnym projekcie.
- Model danych planu definiowany w jednym miejscu (wspólny moduł), z numerem wersji schematu — zmiana tu nie może po cichu zepsuć FrameTrails.
- **Format JSON planu: osobny** (ustalone 28.10.2026). J01 to szkielet trasy samochodowej (postoje ze współrzędnymi, odcinki, kontrole pogody, punkty decyzyjne, czas z offsetem), a plan grupowy to punkty programu z „dla kogo” i czasem lokalnym + strefą IANA. Wspólny format wiązałby oba kontrakty — kontrakt J01 zmienia się wyłącznie w projekcie FrameTrails.
- Format grupowy dostaje te same zabezpieczenia co J01: plik schematu JSON (`schema.v1.json`), pole `format` i `version`, `revision` przy ponownym imporcie, walidację przed zapisem.
- Jeśli FrameTrails ma czytać plan grupy: jednokierunkowy konwerter plan grupowy → J01, z testami.
- Najpierw tylko odczyt w FrameTrails; zapis później. Ustalić, która aplikacja dostaje pushe grupowe (domyślnie jedna, bez duplikatów).
- Moduł w FrameTrails: kandydat na v2. W v1 wystarczy wspólny, wersjonowany schemat.

---

## 10. Personalizacja wyglądu
- v1: motyw Auto/Jasny/Ciemny, wszystkie kolory jako zmienne CSS, `theme-color` z `media` dla obu motywów.
- **Motyw (ustalone 28.10.2026)**: domyślnie „Auto” (za ustawieniem telefonu), z ręcznym przełącznikiem Auto / Jasny / Ciemny.
- **Kolory (ustalone 28.10.2026)** — wartości to propozycja do akceptacji na podglądzie w telefonie:
  - **Ciemny**: szare tło jak w aplikacji Claude, białe litery, słoneczny żółty dla nagłówków. Tło `#262624`, karty `#30302E`, tekst `#FFFFFF`, tekst drugorzędny `#BFBDB6`, nagłówki/akcent `#FFC83D`.
  - **Jasny**: białe tło, bez żółtego; nagłówki i akcent granatowe (navy). Tło `#FFFFFF`, karty `#F4F5F7`, tekst `#1A1A1A`, tekst drugorzędny `#5F6368`, nagłówki/akcent `#1F3A6B`.
  - `theme-color` w manifeście i meta osobno dla obu motywów (`media="(prefers-color-scheme: …)"`).
- **Ikona (31.10.2026)**: wariant 05 — kremowy glob ze strzałką (`#F4ECDA`) na morskim tle (`#063945`). Wersje generuje `scripts/generate_assets.py` z `assets-src/` (512/192, maskable, apple-touch-icon, favicon; wariant TEST z żółtym paskiem).
- **Ekran startowy (31.10.2026)**: nocne niebo z Drogą Mleczną i terenówką. iOS: `apple-touch-startup-image` dla 11 rozdzielczości iPhone'ów; Android: ikona na tle `#0B0B14` (kolor nieba). W aplikacji ten sam obraz jako ekran powitalny z animowanym paskiem postępu (pasek wtopiony w oryginał został usunięty).
- Obecne pliki pochodzą ze zrzutów o niskiej rozdzielczości (ikona ok. 300 px, ekran 863×1823). **Decyzja Jacka (3.11.2026): grafiki zostają na razie takie, jakie są**; podmiana na oryginały w pełnej rozdzielczości – gdy będą (nie blokuje v1).
- v2: zestawy kolorów (akcent per osoba) i kolor per wyjazd; sprawdzić kontrast w obu motywach.

---

## 11. Zakres wersji i kolejność budowy
1. **Bramka techniczna (pierwszy krok, zanim powstanie reszta)**: minimalna PWA — instalacja, logowanie, push — przetestowana na prawdziwym iPhonie i Androidzie. Jeśli coś nie działa: korekta założeń.
   - Stan 1.11.2026: komputer (Firefox) — logowanie ✓, powiadomienia ✓; Android (Chrome, zainstalowana) — instalacja ✓, logowanie ✓, powiadomienia ✓; **iPhone (iOS 26, Safari, zainstalowana, 1.11.2026) — instalacja ✓, logowanie ✓, zgoda na powiadomienia ✓, zgłoszenie i zatwierdzenie ✓, doręczenie powiadomienia ✓**. **Bramka techniczna zaliczona na wszystkich urządzeniach.** Kroki v1 niezależne od iPhone'a (1–4) szły równolegle; potwierdzenie z iPhone'a przed krokiem 5 (offline, powiadomienia) – uzyskane 1.11.2026.
   - Wnioski z Androida: blokada powiadomień bywa w Ustawieniach witryn Chrome (lista „Zablokowane”) — opisane w `docs/INSTRUKCJA.md` i w aplikacji.
2. **v1** według §5 (szacunek: 7–10 sesji po 2–3 h). Kolejność:
   1. logowanie, `users`, statusy, warstwy, reguły + testy reguł,
   2. lista wyjazdów, „też tam chcę”, zatwierdzanie, panel organizatora,
   3. informacje o wyjeździe, checklisty,
   4. plan dni, „dla kogo”, oś czasu, strefy czasowe, kolizje, import JSON,
   5. offline, powiadomienia, komunikat o nowej wersji,
   6. motyw, dopracowanie, instrukcja instalacji ze zrzutami.
      - Decyzja Jacka (3.11.2026): **instrukcja bez zrzutów** – krótki tekst pod linkiem. Strona `/instrukcja` (np. `klub.bakutis.pl/instrukcja`) otwiera się bez logowania, z sekcją dla wykrytego telefonu rozwiniętą; link na ekranie logowania, na ekranie instalacji iPhone’a i w Ustawieniach. Przy kodzie w „Osobach” przycisk „Wyślij zaproszenie z instrukcją” (arkusz udostępniania telefonu albo kopiowanie): imię, link do instrukcji, mail, kod i ważność.
3. **v2** według §5 (szacunek: 6–8 sesji).

### Harmonogram
- Start pisania v1: **16.11.2026** (wcześniej, jeśli decyzje i tożsamość są gotowe).
- Bramka techniczna: 9–13.11.
- Jednorazowa konfiguracja (ok. 1 h): GitHub, dwa projekty Firebase (Blaze + alert budżetowy w obu), GitHub Actions, DNS (`klub.bakutis.pl`, `klub2.bakutis.pl`), token Claude Code, ochrona `main`.
- Cel: v1 przetestowana przed **10.12.2026** (test offline w terenie).
- **Stan 4.11.2026: v1 (1.0.0) działa na produkcji** pod `https://klub.bakutis.pl`: logowanie organizatora ✓, instalacja ✓, powiadomienie testowe ✓. Wersja testowa zostaje pod `klub2.bakutis.pl` (osobna baza).
- **DNS produkcji (home.pl, pozycja `klub.bakutis.pl`)**: A `199.36.158.100`, TXT `hosting-site=klub-bakutis`, TXT `_acme-challenge` (certyfikat; wartość z Firebase Hosting → Advanced). CNAME nie da się dodać, bo home.pl prowadzi `klub.bakutis.pl` jako osobną strefę – stąd tryb Advanced (tak samo `klub2`). Rekordu `*.bakutis.pl` w strefie głównej nie ruszać.
- **Pierwsze logowanie organizatora** na nowym projekcie: w konsoli Firestore dokument w `loginCodes` z polami `email` (= sekret `ORGANIZER_EMAIL`) i `code` (≥ 6 znaków); działa raz.
- **Okres próbny Google Cloud** w obu projektach do 30.01.2027 – przejście na płatne konto rozliczeniowe przed tą datą (przypomnienie ustawione na 15.01.2027).

---

## 12. Sposób pracy i uprawnienia
1. Jacek opisuje zmianę.
2. Claude pisze kod i wysyła go na gałąź w repozytorium GitHub (PR).
3. GitHub Actions publikuje na stały adres testowy (projekt testowy Firebase).
4. Jacek testuje na telefonie i tablecie.
5. Jacek zatwierdza merge — dopiero wtedy wersja trafia do uczestników.

Uprawnienia (ograniczone celowo): token GitHub tylko do jednego repozytorium; klucze Firebase w GitHub Secrets, używane tylko przez automat; ochrona `main`; dwa projekty Firebase (Claude bez dostępu do produkcji); Claude Code pyta o zgodę przed poleceniami w terminalu; pełna historia w Git, cofnięcie wersji jednym kliknięciem.

---

## 13. DECYZJE

### Podjęte 28.10.2026
- [x] Wysyłka pushy: **Blaze z kartą** + alert budżetowy (§8).
- [x] Logowanie: **jednorazowy kod** przez Cloud Functions (§3).
- [x] Widoczność: **wariant C** — zainteresowani i zatwierdzeni widzą imiona zainteresowanych i zatwierdzonych danego wyjazdu (§3).
- [x] Format JSON planu: **osobny**, z własnym wersjonowanym schematem (§9).
- [x] Adres produkcyjny: **`klub.bakutis.pl`** (§2).
- [x] Adres testowy: **`klub2.bakutis.pl`** (§2).
- [x] Nazwa: **„Klub”** (§2).
- [x] Motyw: domyślnie za telefonem + przełącznik. Ciemny: szary/biały/żółty; jasny: biały/navy, bez żółtego (§10).

### Podjęte 31.10.2026
- [x] Mail organizatora: w sekrecie GitHub `ORGANIZER_EMAIL`, poza repozytorium (§3).
- [x] Pierwsze logowanie: kod wpisany ręcznie w konsoli Firebase, jednorazowy (§3).
- [x] Repozytorium publiczne `fwdpl/klub` z rulesetem na `main` (§2).
- [x] Projekty: `klub-test-bakutis`, `klub-bakutis` (§2).
- [x] Ikona: wariant 05; ekran startowy: nocne niebo z terenówką (§10).
- [x] Nazwa wersji testowej: „Klub TEST”.

### Podjęte 1.11.2026
- [x] A: imię nadaje organizator, uczestnik go nie zmienia (§3).
- [x] B: archiwum widzą tylko zatwierdzeni (§3).
- [x] C: po rezygnacji ponowne zgłoszenie tylko przez organizatora (§3).
- [x] Powiadomienie organizatora o zgłoszeniach i wycofaniach — dopisane do v1 (§3, §5).
- [x] D: powiadomienie uczestnika o zatwierdzeniu, rezygnacji i przywróceniu (§3).
- [x] E: strefa wyjazdu obowiązkowa, bez domyślnej; plan zawsze w czasie miejsca (§4). Wybór przez wyszukiwarkę po polskiej nazwie kraju lub miasta.
- [x] F: checklista = wspólna część od organizatora + własne punkty każdej osoby (§4, §5). Od 1.19.0 wspólna część to zadania z importu JSON/edytora (`tasks`), własne punkty zostają (27.11.2026).
- [x] G: loty i noclegi z „dla kogo” – wszyscy albo wybrane osoby (§4, §5).
- [x] H: organizator poprawia, dodaje i usuwa pojedyncze punkty planu w aplikacji (§5).
- [x] I: import zastępuje tylko dni zawarte w pliku (§4).
- [x] J: „gdzie jest reszta” na telefonie – przełącznik „Mój plan / Wszyscy”; kolumny w układzie tabletowym (v2) (§5).
- [x] Format pliku planu „klub-plan” 1.0 + skill eksportu dla Claude (§4).
- [x] K: powiadomienie o zmianie planu na żądanie organizatora, z gotowym tekstem (§5).
- [x] L: koszty i termin decyzji – tak samo, do zgłoszonych i zatwierdzonych (§5).
- [x] Kolory motywów zaakceptowane na telefonie (3.11.2026, §10).
- [x] Ikona i ekran startowy: zostają obecne wersje; oryginały w pełnej rozdzielczości – później, bez blokowania v1 (3.11.2026, §10).

### OTWARTE (Claude Code: pytaj, nie zakładaj)
Blokujące v1: brak.

Do v2 (nie blokują):
- [x] Wyszukiwarka miejsc: **OpenStreetMap (Photon) + wklejony link z Google Maps** (decyzja Jacka z 4.11.2026); bez ocen gwiazdkowych. Lista życzeń: widzą i dodają zatwierdzeni (i organizator).
- [x] Waluta rozliczeń: w walucie płatności + przycisk „całość w PLN” po bieżącym kursie średnim NBP; tekst rozliczenia do skopiowania (5.11.2026).
- [ ] Czy wprowadzać termin decyzji i limit miejsc.
- [ ] Która aplikacja (PWA czy FrameTrails) dostaje pushe grupowe Jacka.

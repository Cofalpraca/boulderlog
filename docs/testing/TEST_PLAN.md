# Plan i metodyka testowania BoulderLog

Dokumentacja do rozdziału 4 „Testowanie i ocena działania systemu” pracy inżynierskiej na kierunku Informatyka, Akademia WSB. Zakres stanowi aktualny kod repozytorium, a nie deklaracja certyfikacji jakości.

## Cel, obiekt i podział

Celem jest ocena zgodności wybranych algorytmów, funkcji, mechanizmów zapisu i trybu offline z jawnymi kryteriami. Chronione dane produkcyjne Supabase nie są modyfikowane przez procedurę raportowania.

| Kategoria | Zakres |
| --- | --- |
| T1 | Algorytmy i analityka |
| T2 | Funkcjonalności aplikacji i interfejs użytkownika |
| T3 | Baza danych, integralność i bezpieczeństwo |
| T4 | IndexedDB i synchronizacja offline |
| T5 | PWA, Service Worker i konfiguracja produkcyjna |

Przypadek należy do jednej kategorii głównej. Testy przypisano według faktycznych asercji, nie wyłącznie nazwy pliku. Oba katalogi src/test i src/lib są objęte przeglądem, a skan obejmuje wszystkie pliki src/**/*.{test,spec}.{ts,tsx} zgodnie z obecną konfiguracją Vitest.

## Poziomy i siła dowodu

- Jednostkowe: wywołują funkcje, reducery lub moduły aplikacji na kontrolowanych danych; mogą używać mocków zależności.
- Komponentowe: renderują rzeczywisty komponent w React Testing Library/jsdom i sprawdzają interakcje. Nie zastępują przeglądarki.
- Integracyjne: łączą moduły aplikacji albo wykonują SQL w lokalnym PostgreSQL/PGlite. Użyte symulacje i testowy schemat są jawne.
- Symulacyjne/deklaratywne: modele lokalne, kopie reguł, sztuczne CacheStorage/sieć lub placeholdery. PASS potwierdza ich asercje, nie automatycznie funkcję systemu.

## Kryteria statusów i zliczania

PASS nadawany jest wyłącznie konkretnemu testowi z passed w rzeczywistym raporcie. FAIL oznacza nieudaną asercję. SKIP oznacza jawne pominięcie/todo albo zarejestrowane pominięcie z przyczyną. NOT_RUN oznacza brak dowodu wykonania, brak gotowego środowiska lub błąd uniemożliwiający wykonanie.

Jednostką jest rozwinięty przypadek it/test; jedna pętla asercji wewnątrz testu nie tworzy osobnych przypadków. it.each generuje osobne ID dla każdej wartości. Numery ID są utrwalone w test-catalog.json i nie wynikają z chwilowego porządku reportera. Powodzenie = 100 × PASS / (PASS + FAIL); brak wykonanych przypadków daje „nie dotyczy”. Wynik npm run build i npm run lint nie zwiększa liczby przypadków T1–T5.

Błąd przygotowania pliku nie jest przedstawiany jako zbiór poprawnie pominiętych testów: przypadki bez wykonania otrzymują NOT_RUN z błędem pliku. Błędy hooków, kolekcji i nieobsłużone wyjątki pozostają w logach i kodzie wyjścia polecenia nawet przy zaliczonych asercjach.

## Wykonanie i odtworzenie

1. Użyj czystej, odizolowanej kopii badanego commita oraz zgodnych wersji Node/npm; odtwórz zależności przez npm ci z package-lock.json.
2. Sprawdź stan git status i porównaj wersje oraz source-manifest.json badanego przebiegu. Dla bieżącego przebiegu raport wskazuje także niezacommitowane pliki.
3. Uruchom kolejno npm test, npm run build i npm run lint.
4. Wyniki sprawdź w AUTOMATED_TEST_RESULTS.md, TEST_SUMMARY.md i TEST_RESULTS.csv. Surowe wyniki (JSON Vitest) i logi poleceń przebiegu z 6 grudnia 2026 r. znajdują się w katalogu history/2026-12-06T09-48-13-748Z_56f83bb5.

## Środowiska, bezpieczeństwo i dane

Dokładne wersje narzędzi i platformę zapisuje metadata.json. Standardem jest jsdom; dwa pliki wskazują node. PGlite odtwarza SQL na uproszczonym schemacie testowym, fake-indexeddb symuluje magazyn, a node:vm — workera. Dane są syntetyczne. Testy wykorzystują mocki Supabase i nie stanowią audytu produkcji. Build kompiluje lokalną konfigurację; procedura nie publikuje artefaktów ani nie uruchamia migracji chmurowych.

Nie zapisuj w historii plików .env, haseł ani tokenów. Manifest zawiera sumy jawnych plików źródłowych i konfiguracji, nie .env. Dla RLS używaj ról użytkowników i publicznego klienta w projekcie testowym; service_role pomija RLS i nie jest poprawnym zamiennikiem użytkownika.

## Kryteria oceny i ograniczenia

Zaliczenie testów automatycznych, poprawna kompilacja i wynik linta są oddzielnymi przesłankami. Raport nie sprowadza ich do jednego zielonego statusu. Testy automatyczne nie potwierdzają same w sobie produkcyjnego RLS, instalowalności PWA, responsywności ani niezawodności treningowej; te aspekty oceniono w pracy na podstawie testów eksploatacyjnych.

Nie wyznaczono pokrycia kodu ani istotności statystycznej. Wspólny wynik wielu podobnych lub deklaratywnych przypadków nie jest niezależną próbą statystyczną. Powtórzenia zestawu w historii służą odtwarzalności i analizie regresji, a nie mnożeniu mianownika liczby przypadków bieżącego przebiegu.

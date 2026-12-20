# Dokumentacja testów BoulderLog

Materiały do rozdziału 4 pracy inżynierskiej. Opisują testy automatyczne (Vitest) wykonane 6 grudnia 2026 r.: 292 przypadki w pięciu kategoriach (T1–T5), wszystkie z wynikiem PASS.

- [TEST_PLAN.md](TEST_PLAN.md): zakres, kategorie, poziomy dowodu i sposób zliczania.
- [AUTOMATED_TEST_RESULTS.md](AUTOMATED_TEST_RESULTS.md): wyniki wszystkich przypadków oraz kontroli build i lint.
- [TEST_SUMMARY.md](TEST_SUMMARY.md): zestawienia i ograniczenia wnioskowania.
- [TEST_RESULTS.csv](TEST_RESULTS.csv): te same wyniki w formie tabeli (UTF-8 z BOM, separator przecinek).
- [test-catalog.json](test-catalog.json): identyfikator, opis, cel i oczekiwany wynik każdego przypadku.
- [history/2026-12-06T09-48-13-748Z_56f83bb5/](history/2026-12-06T09-48-13-748Z_56f83bb5/): archiwum przebiegu z 6 grudnia 2026 r. Zawiera surowy wynik Vitest (`vitest-results.json`), logi poleceń test, build i lint, metadane środowiska (`metadata.json`), sumy SHA-256 plików źródłowych oraz kopie testów i skryptu raportującego z chwili wykonania. Archiwum pozostawiono bez zmian jako materiał dowodowy.

Testy na rzeczywistym urządzeniu i w trakcie treningów opisano w pracy jako testy eksploatacyjne (rozdział 4.3). Pierwotnie planowane scenariusze manualne (kategoria T6) nie były wykonywane i usunięto je z bieżącej dokumentacji; ich plan pozostał tylko w archiwum przebiegu.

## Ponowne uruchomienie testów

```bash
npm ci
npm test
npm run build
npm run lint
```

Testy nie łączą się z produkcyjnym projektem Supabase. Bazę danych symuluje PGlite (PostgreSQL w WebAssembly), IndexedDB biblioteka fake-indexeddb, a Service Worker środowisko `node:vm`.

# BoulderLog

Mobilna aplikacja webowa typu Progressive Web App (PWA) do zarządzania treningiem wspinaczkowym (bouldering) i monitorowania progresu.

Repozytorium jest częścią pracy dyplomowej inżynierskiej:

> **Bartosz Cofalik**, *Mobilna aplikacja webowa typu Progressive Web App do zarządzania treningiem wspinaczkowym i monitorowania progresu*, praca inżynierska napisana pod kierunkiem dr. inż. Pawła Buchwalda, Akademia WSB, kierunek Informatyka, 2026.

## Funkcje

- Rejestrowanie sesji **ON-WALL** (bouldering na ściance) i **OFF-WALL** (trening siłowy i uzupełniający).
- Obsługa wielu skal trudności (Font, V-Scale, kolory, skala liczbowa) i własnych mapowań trudności dla każdej ścianki.
- Szablony sesji, tygodniowy plan treningowy, biblioteka ćwiczeń i protokołów.
- Rejestrowanie bólu i urazów wraz ze wskazówkami kontekstowymi.
- Analityka: poziom wspinaczkowy (najlepsze 20 boulderów z ostatnich 90 dni, minimum 10), strefy rozwoju (komfort, rozwój, limit), objętość według stopni, indeks trudności ścianek, trendy tygodniowe.
- Import historii boulderów z tekstu (daty w formacie DD.MM.RRRR lub RRRR-MM-DD).
- Tryb offline: sesja zapisuje się lokalnie w IndexedDB i synchronizuje po odzyskaniu połączenia.
- Instalacja na telefonie jako PWA, język polski i angielski, motyw jasny i ciemny.
- Logowanie e-mailem i hasłem oraz przez Google.

## Technologie

| Warstwa | Technologie |
| --- | --- |
| Interfejs | React 18, TypeScript, Vite 5, Tailwind CSS, komponenty shadcn/ui (Radix UI), React Router |
| Dane po stronie klienta | TanStack Query, IndexedDB (tryb offline), i18next, Recharts |
| Backend | Supabase: PostgreSQL z Row-Level Security, uwierzytelnianie, funkcja RPC `save_completed_session` |
| PWA | Własny Service Worker budowany z `src/service-worker.js` przez wtyczkę `scripts/pwa.ts` |
| Testy | Vitest, React Testing Library, PGlite, fake-indexeddb |
| Wdrożenie | Vercel (frontend), Supabase (baza), GitHub Actions (migracje) |

## Struktura repozytorium

```
src/
  pages/            widoki aplikacji (sesje, analityka, ścianki, szablony, plan...)
  components/       komponenty wielokrotnego użytku (ui/ to komponenty shadcn/ui)
  contexts/         stan logowania, aktywnej sesji i motywu
  hooks/            m.in. zapis offline i odtwarzanie sesji
  lib/              logika domenowa: analityka, poziom użytkownika, import, synchronizacja
  integrations/     klient Supabase i typy bazy danych
  i18n/             tłumaczenia PL i EN
  test/             testy automatyczne
supabase/
  baseline/         schemat bazowy (pierwsza migracja projektu)
  migrations/       kolejne migracje SQL
scripts/pwa.ts      generowanie Service Workera przy budowaniu
docs/testing/       plan i wyniki testów automatycznych (rozdział 4 pracy)
```

## Uruchomienie lokalne

Wymagania: Node.js 22 lub nowszy, npm oraz projekt Supabase (adres URL i klucz publikowalny).

```bash
git clone https://github.com/Cofalpraca/boulderlog.git
cd boulderlog
npm ci
cp .env.example .env.local   # uzupełnij adres i klucz projektu Supabase
npm run dev                  # http://localhost:8080
```

Zmienne środowiskowe:

| Zmienna | Opis |
| --- | --- |
| `VITE_SUPABASE_URL` | Adres projektu Supabase |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Klucz publikowalny (anon). Trafia do przeglądarki, więc nie jest tajny; dostęp do danych chronią polityki RLS. |

Pozostałe polecenia:

```bash
npm run build     # wersja produkcyjna w dist/ (razem z dist/sw.js)
npm run preview   # podgląd wersji produkcyjnej
npm test          # testy automatyczne
npm run lint      # analiza statyczna ESLint
```

## Baza danych

Schemat tworzą dwa katalogi:

- `supabase/baseline/20260118151939_init_schema.sql`: schemat bazowy (typy, 16 tabel, polityki RLS, funkcje i wyzwalacze),
- `supabase/migrations/`: późniejsze zmiany, m.in. cykl życia sesji, agregaty tygodniowe, pamięć podręczna poziomu użytkownika i atomowy zapis sesji (`save_completed_session`).

Postawienie bazy od zera na nowym projekcie Supabase (Supabase CLI):

```bash
supabase link --project-ref <id_projektu>
psql "<connection_string_projektu>" -f supabase/baseline/20260118151939_init_schema.sql
supabase db push
```

Schemat bazowy leży poza `supabase/migrations`, ponieważ produkcyjna baza ma go już zastosowanego. Po zmianie plików w `supabase/migrations` na gałęzi `main` workflow `.github/workflows/supabase-migrations.yml` stosuje nowe migracje w produkcyjnym projekcie (wymaga sekretów `SUPABASE_ACCESS_TOKEN`, `SUPABASE_PROJECT_REF` i `SUPABASE_DB_PASSWORD`).

Najważniejsze tabele:

| Tabela | Zawartość |
| --- | --- |
| `sessions` | sesje treningowe ze statusem (draft, active, completed, discarded) |
| `boulder_logs` | przejścia boulderów (stopień, skala, liczba, notatki) |
| `session_items`, `session_sets` | ćwiczenia i serie sesji OFF-WALL |
| `gyms`, `gym_grade_mappings` | ścianki i mapowania ich stopni na wspólną skalę |
| `templates`, `template_items` | szablony sesji |
| `weekly_plans`, `planned_sessions` | plan tygodniowy |
| `weekly_aggregates`, `session_zone_summaries`, `user_level_cache` | dane wyliczane przy zakończeniu sesji |

## Tryb offline i PWA

Aplikację można zainstalować na telefonie: w Chrome na Androidzie przez „Dodaj do ekranu głównego”, a w Safari na iOS przez „Udostępnij”, potem „Do ekranu początkowego”.

Sesja rozpoczęta bez sieci jest przechowywana w IndexedDB. Po zakończeniu sesji jej dane i wszystkie wpisy zapisują się w jednej transakcji IndexedDB. Synchronizacja wywołuje funkcję `save_completed_session`, która zapisuje całą sesję w jednej transakcji PostgreSQL i pomija powtórzenia dzięki kluczowi `(user_id, offline_id)`. Dane lokalne są usuwane dopiero po potwierdzeniu zapisu przez serwer.

Service Worker powstaje tylko przy budowaniu wersji produkcyjnej. W trybie deweloperskim nie jest rejestrowany.

## Testy

`npm test` uruchamia 292 testy automatyczne w 22 plikach. Obejmują algorytmy analityczne, funkcje aplikacji, integralność danych i RLS (PGlite z rzeczywistą funkcją i wyzwalaczem), synchronizację offline (fake-indexeddb) oraz zbudowany Service Worker. Testy nie łączą się z produkcyjnym projektem Supabase.

Plan, wyniki i surowe dane przebiegu z 6 grudnia 2026 r. opisanego w pracy znajdują się w [docs/testing](docs/testing/README.md).

## Licencja

[MIT](LICENSE)

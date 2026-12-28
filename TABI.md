# Tabi

Planer podróży po Japonii. Nazwa 旅 znaczy „podróż”.

## Problem

Przy planowaniu miejsca są w Mapach Google, plan dnia w arkuszu, a linki w notatkach. Tabi trzyma to razem i odpowiada na pytanie: co robimy danego dnia, gdzie to jest, ile potrwa i ile kosztuje.

## Użytkownik

Planuje wyjazd do 1–2 miast, zwykle w parze. Planuje na laptopie, a w podróży zagląda w telefon. Dlatego widok dnia musi być wygodny na telefonie.

## Co robi aplikacja

- **Wyjazdy:** lista, dodawanie, zmiana nazwy, usuwanie z potwierdzeniem.
- **Dni:** data wynika z początku wyjazdu i kolejności dnia.
- **Miejsca:** katalog Tokio i Kioto z filtrem oraz własne miejsca.
- **Kolejność:** przesuwanie przyciskami, także z klawiatury.
- **Mapa:** numerowane punkty. Lista pokazuje te same informacje.
- **Czas dnia:** suma minut i ostrzeżenie, gdy dzień jest za długi.
- **Budżet:** ceny w jenach, sumy w jenach i złotych według kursu NBP.
- **Checklista:** rzeczy do załatwienia przed wyjazdem.

Interfejs jest po angielsku. Druga wersja językowa to rozszerzenie.

## Dane

```text
Place          id, name, city, category, coords, description, suggestedDurationMin, estimatedCostJpy?
Trip           id, name, startDate, days, expenses, checklist
Day            id, title?, stops
Stop           id, placeId albo własne { name, coords }, durationMin, costJpy?, note?
Expense        id, label, category, amountJpy, dayId?
ChecklistItem  id, label, done
```

- Kategorie miejsc: `shrine`, `temple`, `museum`, `food`, `nature`, `shopping`, `other`.
- Kategorie wydatków: `accommodation`, `transport`, `food`, `other`.
- Długi dzień: więcej niż 480 minut zwiedzania, bez dojazdów.

## Ekrany

1. Lista wyjazdów.
2. Wyjazd: dni, budżet, checklista.
3. Dzień: lista miejsc i mapa.
4. Katalog miejsc.

## Później: backend i AI (T20–T23)

Zanim dojdziesz do T20, pomiń tę część.

```text
React  →  api/ (NestJS)  →  PostgreSQL
             │ kolejka (Redis)
             ▼
          ai/ (FastAPI)  →  PostgreSQL + pgvector, Claude
```

- **Konta:** rejestracja i logowanie. Każda osoba widzi tylko swoje wyjazdy.
- **Budżet wyjazdu:** suma wydatków nie może go przekroczyć.
- **Notatki:** wiele krótkich tekstów w wyjeździe, na przykład o hotelu.
- **Wyszukiwarka notatek:** rozumie sens pytania i znajduje numery rezerwacji.
- **Asystent:** odpowiada tylko na podstawie notatek i pokazuje źródła. Gdy nie wie, mówi to.

```text
User   id, email, passwordHash
Trip   dochodzi: ownerId, budgetJpy
Note   id, tripId, body, indexedAt?
```

- Przeglądarka rozmawia tylko z `api/`.
- `ai/` ma własny schemat bazy i nie czyta tabel `api/`.
- Klucz do modelu jest tylko w `ai/`, poza repozytorium.
- Aplikacja bez asystenta nadal działa.

To inne notatki niż wspólna notatka wyjazdu z T19.

## Wymagania wszędzie

- Widok pusty, ładowanie i błąd są obsłużone.
- Wszystko działa z klawiatury, a informacja nigdy nie zależy tylko od koloru.
- Nic nie wychodzi poza ekran przy 375 px.

## Poza zakresem

Rezerwacje, wyznaczanie tras, płatności i inne kraje.

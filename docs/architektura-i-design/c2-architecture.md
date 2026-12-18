# Architektura aplikacji — C2 (Container)

## Cel i status

To wysokopoziomowa propozycja architektury dla responsywnego SaaS do koordynacji wspólnego ekwipunku i logistyki wyjazdów grupowych. Wynika z zakresu MVP opisanego w V2: jeden organizator, uczestnicy zapraszani do wyjazdu, szablon sprzętu, przypisania, status gotowości i ograniczona sugestia pogodowa. Nie jest opisem istniejącego wdrożenia ani decyzją ostatecznego dostawcy.

Rekomendowany kształt to **modularny monolit**: jeden webowy produkt z interfejsem i API po stronie serwera, wspólną bazą relacyjną oraz kilkoma zarządzanymi usługami. Rozdzielenie na mikroserwisy nie jest uzasadnione dla MVP.

## Diagram kontenerów C4

```mermaid
C4Container
    title Kontenery — SaaS do koordynacji ekwipunku i logistyki

    Person(organizer, "Organizator", "Tworzy wyjazd, zarządza listą i kontroluje gotowość grupy.")
    Person(participant, "Uczestnik", "Otwiera zaproszenie i aktualizuje status przypisanych mu rzeczy.")

    System_Boundary(product, "Aplikacja SaaS") {
        Container(web, "Aplikacja webowa", "Next.js, TypeScript, Tailwind CSS, shadcn/ui", "Responsywny interfejs organizatora i uczestnika; dostęp przez przeglądarkę, bez instalacji.")
        Container(api, "Backend aplikacji", "Next.js Server Actions / Route Handlers", "Logika domenowa, walidacja, autoryzacja, obsługa zaproszeń, synchronizacja i orkiestracja integracji.")
        ContainerDb(db, "Baza danych", "PostgreSQL (zarządzany)", "Dane organizacji, wyjazdów, uczestników, szablonów, pozycji, przypisań i statusów.")
        Container(auth, "Usługa uwierzytelniania", "Hosted Auth, np. Supabase Auth", "Logowanie organizatora i weryfikacja sesji; uczestnik otrzymuje ograniczony dostęp przez zaproszenie.")
        Container(realtime, "Usługa synchronizacji", "Realtime zarządzany przez platformę", "Dostarcza autoryzowane zmiany statusów do otwartych widoków.")
    }

    System_Ext(weather, "Dostawca prognozy", "Prognoza dla wybranego miejsca i terminu; dostawca i warunki komercyjne wymagają potwierdzenia.")
    System_Ext(email, "Dostawca e-mail", "Wysyła zaproszenia i niezbędne wiadomości transakcyjne.")

    Rel(organizer, web, "Tworzy wyjazd, listę, przypisania i sprawdza gotowość", "HTTPS")
    Rel(participant, web, "Otwiera prywatne zaproszenie i aktualizuje własne pozycje", "HTTPS")
    Rel(web, api, "Wysyła żądania i odbiera widoki", "HTTPS")
    Rel(api, auth, "Weryfikuje sesję organizatora; zarządza dostępem", "TLS")
    Rel(api, db, "Czyta i zapisuje dane po kontroli uprawnień", "TLS")
    Rel(api, realtime, "Publikuje autoryzowane zmiany; sprawdza zakres subskrypcji", "TLS")
    Rel(realtime, web, "Dostarcza zmiany widoczne dla danego wyjazdu", "TLS")
    Rel(api, weather, "Pobiera prognozę dla miejsca i daty; zapisuje czas i źródło", "HTTPS")
    Rel(api, email, "Wysyła zaproszenia z ograniczonym dostępem", "HTTPS")
```

## Kontenery i główne komponenty

| Kontener | Odpowiedzialność | Główne komponenty logiczne |
|---|---|---|
| Aplikacja webowa | Widoki działające na telefonie i komputerze; ta sama aplikacja obsługuje organizatora i uczestnika | Widok wyjazdu, edytor listy, wiersz checklisty, panel gotowości, ekran zaproszenia, stan prognozy; komponenty UI z systemu w [design-system.md](./design-system.md) |
| Backend aplikacji | Jedno miejsce egzekwowania reguł domenowych i uprawnień | Moduły `Trips`, `Participants`, `Templates`, `EquipmentItems`, `Assignments`, `Readiness`, `Invitations`, `Weather` i `Notifications`; adaptery integracji za interfejsami |
| PostgreSQL | Trwałe dane i relacje dla wielu organizacji | `Organization`, `Trip`, `Participant`, `Template`, `TemplateItem`, `TripItem`, `WeatherSnapshot`; ograniczenia integralności oraz indeksy według potrzeb |
| Uwierzytelnianie | Tożsamość organizatora i sesja | Zarządzany dostawca auth; aplikacja mapuje zweryfikowaną tożsamość na organizację i role |
| Synchronizacja | Aktualizacja widoków bez ręcznego odświeżania | Kanały ograniczone do konkretnego wyjazdu; autoryzacja subskrypcji i zapis w bazie pozostają nadrzędne wobec transportu realtime |
| Integracje zewnętrzne | Pogoda i e-mail poza granicą aplikacji | Adapter prognozy z cache/fallbackiem; adapter e-mail do wiadomości transakcyjnych |

Nazwy encji są modelem pojęciowym, nie zamrożonym schematem. Jeśli uczestnik nie ma osobnego konta, jego rekord i zaproszenie nadal muszą wskazywać konkretny wyjazd oraz zakres dozwolonych operacji.

## Przepływ danych

### Utworzenie wyjazdu i zaproszenie grupy

1. Organizator loguje się i w aplikacji tworzy wyjazd z nazwą, datą, jednym miejscem oraz listą uczestników.
2. Backend pobiera tożsamość z sesji, ustala organizację, waliduje dane i zapisuje wyjazd oraz uczestników w jednej transakcji, gdy to możliwe.
3. Organizator wybiera lub kopiuje szablon. Backend tworzy pozycje wyjazdu, a następnie zapisuje przypisania do uczestników.
4. Backend generuje dla każdego zaproszenia nieprzewidywalny sekret o ograniczonym zakresie, zapisuje jego bezpieczny skrót i termin ważności, po czym wysyła link przez dostawcę e-mail.
5. Uczestnik otwiera link HTTPS. Backend weryfikuje zaproszenie i ustanawia ograniczoną sesję/dostęp; uczestnik widzi tylko wskazany wyjazd i może zmieniać status własnych przypisań.

### Aktualizacja checklisty i gotowości

1. Użytkownik zmienia status pozycji. Backend sprawdza rolę, przynależność do wyjazdu i dozwolone przejście statusu.
2. Zmiana jest zapisywana w PostgreSQL. Baza pozostaje źródłem prawdy; aktualizacja realtime jest wysyłana dopiero po poprawnym zapisie.
3. Organizator i uprawnieni uczestnicy otrzymują zmianę w widoku otwartego wyjazdu. Po utracie połączenia interfejs ponownie pobiera aktualny stan z API.
4. Widok gotowości oblicza pozycje nieprzypisane, niespakowane i oznaczone jako problem. Nie traktuje utraconego zdarzenia realtime jako trwałej zmiany danych.

### Prognoza i powiadomienia

- Backend odpytuje dostawcę pogody dla jednego jawnie wybranego miejsca i terminu, najlepiej na żądanie z cache ograniczonym czasowo. Zapisuje źródło, czas pobrania i zakres prognozy.
- Prognoza poza horyzontem, błąd dostawcy lub brak lokalizacji daje czytelny stan „brak aktualnej prognozy”; lista i pozostałe funkcje działają nadal.
- Sugestia ma charakter informacyjny („sprawdź/rozważ”), podaje czas aktualizacji i nie zastępuje oficjalnych ostrzeżeń ani decyzji organizatora.
- E-mail obejmuje zaproszenia oraz niezbędne wiadomości transakcyjne. Rozbudowane przypomnienia, czat i powiadomienia push są poza zakresem MVP.

## Uwierzytelnianie i autoryzacja

- Organizator uwierzytelnia się przez zarządzaną usługę auth. Backend weryfikuje sesję przy każdym żądaniu i mapuje użytkownika na organizację oraz rolę.
- Uczestnik korzysta z prywatnego zaproszenia o minimalnym zakresie: konkretny wyjazd i własne przypisania. Link jest nieprzewidywalny, możliwy do odwołania, ograniczony czasowo i transportowany wyłącznie przez HTTPS.
- W bazie przechowywany jest skrót sekretu zaproszenia, nie jego jawna wartość. Sekretów nie umieszcza się w logach ani telemetrii; odpowiedź aplikacji powinna ograniczać ryzyko ujawnienia tokenu przez referrer/cache.
- Backend sprawdza uprawnienia przy każdym odczycie i zapisie — nie ufa identyfikatorom przesłanym przez klienta. Domyślna reguła: uczestnik nie edytuje przypisań innych osób ani ustawień organizatora.
- Ograniczenia dostępu w bazie (np. polityki RLS, jeśli wspiera je wybrana platforma) stanowią dodatkową warstwę, a nie zamiennik autoryzacji domenowej. Kanały realtime mają te same granice dostępu.
- Testy negatywne muszą potwierdzić, że użytkownik z innej organizacji, innego wyjazdu lub z odwołanym zaproszeniem nie odczyta ani nie zmieni danych.
- Nie zbierać danych szczególnych ani lokalizacji uczestników w czasie rzeczywistym w MVP. Ustalić retencję, usuwanie danych, kopie zapasowe i podstawy przetwarzania przed pilotem.

## Niezawodność i granice MVP

- Aplikacja pozostaje użyteczna przy niedostępności pogody lub e-maila; błędy integracji są jawnie raportowane, nie maskowane jako sukces.
- Zmiany statusu są zapisywane przed publikacją realtime. UI pokazuje stan ładowania/błędu i może odświeżyć dane z API.
- Proponowany stos: Next.js + TypeScript, PostgreSQL i zarządzane auth/realtime (np. Supabase), hosting zarządzany oraz jeden dostawca e-mail. Konkretne usługi są propozycją, nie wymogiem.
- Przed użyciem komercyjnym zweryfikować licencję, atrybucję, limity, retencję i koszty dostawcy prognozy. Nie przedstawiać prognozy jako ostrzeżenia bezpieczeństwa.
- Poza MVP: mikroserwisy, natywne aplikacje, offline-first, inventory magazynowy, płatności in-app, wiele ról organizacyjnych, czat i rozbudowana automatyzacja przypomnień.

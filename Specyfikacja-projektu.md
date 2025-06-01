# 1. Tytuł Projektu
System Rezerwacji Biletów do Kina

# 2. Cele
Projekt ma na celu stworzenie kompleksowej aplikacji umożliwiającej użytkownikom przeglądanie repertuaru kina, wybór filmów i seansów, rezerwację miejsc oraz symulację dokonywania płatności online. System będzie również wspierał zarządzanie kinem, filmami i seansami przez administratorów.

Bezpieczna rejestracja i logowanie użytkowników: Zapewnienie bezpiecznego dostępu do systemu.

Przeglądanie repertuaru: Umożliwienie użytkownikom łatwego wyszukiwania filmów i seansów.

Wybór miejsc: Intuicyjny interfejs do wyboru dostępnych miejsc na sali kinowej.

Proces rezerwacji i płatności: Sprawna i bezpieczna ścieżka rezerwacji i finalizacji transakcji.

Współpraca w czasie rzeczywistym (WebSocket): Aktualizacja dostępności miejsc w czasie rzeczywistym.

Zarządzanie treścią: Umożliwienie administratorom dodawania/edycji filmów, seansów, kin i sal.

Statystyki: Dostarczanie podstawowych statystyk dotyczących rezerwacji i seansów.

# 3. Wymagania Funkcjonalne

Aplikacja powinna oferować następujące funkcje:

Rejestracja, logowanie, zarządzanie sesją: Dla użytkowników i administratorów.

Obsługa filmów: Tworzenie, edycja, usuwanie, wyszukiwanie i filtrowanie filmów.

Obsługa kin i sal kinowych: Tworzenie, edycja, usuwanie kin i przypisywanie im sal.

Obsługa seansów: Tworzenie, edycja, usuwanie seansów, przypisywanie filmów do sal i terminów.

Wybór i rezerwacja miejsc: Interaktywny plan sali, wybór wielu miejsc, tymczasowa blokada miejsc.

Obsługa rezerwacji: Przeglądanie, anulowanie rezerwacji, zarządzanie statusem.

Proces płatności: Integracja z systemem płatności online.

Role użytkowników: Rozróżnienie ról (np. administrator, użytkownik).

Wyszukiwanie i filtrowanie danych: Po filmach, kinach, seansach, datach.

Aktualizacje w czasie rzeczywistym: Dostępność miejsc, status rezerwacji.

# 4. Wymagania Niefunkcjonalne
Wydajność: Czas odpowiedzi systemu na kluczowe operacje (np. wyszukiwanie seansów, rezerwacja) poniżej 1 sekundy.

Bezpieczeństwo: Użycie protokołu HTTPS, szyfrowanie haseł (np. bcrypt)**??? to do rewizji ???**

Użyteczność: Intuicyjny interfejs użytkownika

Zgodność: Responsywny interfejs użytkownika, dostosowany do urządzeń desktopowych, tabletów i mobilnych. **??? to do rewizji ???**

# 5. Architektura Systemu
Typ architektury: Klient-Serwer (np. Model-View-Controller/Service).

Komponenty:

Frontend: Interfejs użytkownika dostępny przez przeglądarkę.

Backend: Logika biznesowa, API, obsługa bazy danych.

Baza Danych: Przechowywanie danych o filmach, kinach, użytkownikach, rezerwacjach.

WebSocket: Do komunikacji w czasie rzeczywistym (np. aktualizacja dostępności miejsc).

Autoryzacja: Mechanizm uwierzytelniania i autoryzacji (np. JWT). **?? to do rewizji ??**

# 6. Zastosowane Algorytmy (Przykłady) **?? TO BARDZO WAZNE DO REWIZJI CALOSC ??**
Algorytmy uwierzytelniania: Tokenizacja i walidacja JWT, szyfrowanie haseł (bcrypt). 

Zarządzanie sesją: Wygasanie tokenów, mechanizmy odświeżania sesji. 

Algorytmy notyfikacji: Sprawdzanie zbliżających się seansów, wyzwalanie powiadomień. 

Algorytmy kolejkowania wiadomości: Buforowanie i kolejkowanie aktualizacji dostępności miejsc dla wielu klientów (WebSocket).

# 7. Struktura Klas (na podstawie diagramu)
## Jak przedstawiono na diagramie klas, system będzie składał się z następujących kluczowych klas:

User: Reprezentuje użytkownika systemu z danymi takimi jak userId, name, email, password, phoneNumber.

Admin: Reprezentuje administratora systemu z danymi takimi jak adminId, name, email, password. Odpowiada za zarządzanie filmami, kinami, seansami.

Movie: Przechowuje informacje o filmie (movieId, title, description, language, genre, durationMinutes, releaseDate, posterUrl).

Theatre: Reprezentuje kino (theatreId, name, address, city).

Screen: Reprezentuje salę kinową w danym kinie (screenId, name, capacity, theatreId).

Seat: Reprezentuje pojedyncze miejsce w sali kinowej (seatId, seatNumber, rowNumber, type, screenId).

Show: Reprezentuje pojedynczy seans filmowy (showId, showTime, showDate, price, movieId, screenId).

Booking: Reprezentuje rezerwację dokonaną przez użytkownika (bookingId, bookingTime, totalAmount, status, userId, showId).

Payment: Przechowuje dane dotyczące płatności za rezerwację (paymentId, amount, paymentMethod, transactionId, paymentStatus, bookingId).

BookedSeat: Klasa asocjacyjna, która łączy Booking, Seat i Show, śledząc które miejsca są zarezerwowane dla danego seansu w ramach konkretnej rezerwacji (bookedSeatId, bookingId, seatId, showId, status).

## Podział logiczny na warstwy (przykładowy):

Model: Klasy reprezentujące encje danych (np. User, Movie, Booking).

Serwisy: Logika biznesowa (np. UserService do rejestracji, BookingService do zarządzania rezerwacjami).

Kontrolery: Obsługa żądań HTTP, wystawianie REST API (np. MovieController, BookingController).

Dodatkowe komponenty: WebSocketHandler, DTO (Data Transfer Objects), Repozytoria (interfejsy do bazy danych).

# 8. Wykorzystane Technologie i Biblioteki (Przykłady) **?? TO ROWNIEZ D REWIZJI CALOSC ??**
Frontend: React.js, TailwindCSS, React Query, React Router, Headless UI, Lucide icons.

Backend: Java (np. Spring Boot), WebSocket.

Baza Danych: PostgreSQL lub MongoDB.

DevOps: Docker, GitHub Actions.

# 9. API i Modele Danych (Przykłady)
Przykładowe Endpointy:

GET /api/movies - Pobieranie listy filmów

GET /api/movies/{id} - Pobieranie szczegółów filmu

GET /api/theatres - Pobieranie listy kin

GET /api/theatres/{id}/shows - Pobieranie seansów dla danego kina

GET /api/shows/{id}/seats - Pobieranie dostępnych miejsc dla seansu

POST /api/bookings - Tworzenie nowej rezerwacji

PUT /api/bookings/{id}/payment - Finalizacja płatności za rezerwację

POST /api/auth/register - Rejestracja użytkownika

POST /api/auth/login - Logowanie użytkownika

Przykładowy Model Danych (Booking):

{
  "id": "uuid",
  "userId": "uuid",
  "showId": "uuid",
  "seatIds": ["uuid", "uuid"],
  "bookingTime": "timestamp",
  "totalAmount": "double",
  "status": "enum(PENDING, CONFIRMED, CANCELLED)"
}

# 10. Interfejs Użytkownika ?? TEZ DO REWIZJI ??
Główne widoki:

Ekran logowania i rejestracji: Formularze z walidacją danych.

Strona główna/Pulpit użytkownika: Przegląd aktualnego repertuaru, nadchodzących seansów.

Widok filmu: Szczegóły filmu, dostępne seanse, wybór kina i daty.

Widok seansu/wyboru miejsc: Interaktywny plan sali z możliwością wyboru miejsc.

Podsumowanie rezerwacji i płatność: Ekran podsumowania, formularz płatności.

Moje rezerwacje: Lista rezerwacji użytkownika, statusy, możliwość anulowania.

Panel administracyjny: Zarządzanie filmami, kinami, seansami, użytkownikami.

Elementy UX/UI:

Responsywność: Dostosowanie do różnych rozmiarów ekranów (desktop, tablet, mobilne).

Konsekwentna kolorystyka i nawigacja: Spójny wygląd i łatwa nawigacja.

Łatwość obsługi: Intuicyjne ścieżki użytkownika.

Tryb ciemny/jasny: Opcjonalny tryb wyświetlania.

# 11. Etapy Realizacji / Harmonogram (Przykładowy) ?? OD TAD WSZYSTKO NIZEJ TRZEBA POZMIENIAC ??
Faza 1: Planowanie (1 tydzień)

Określenie szczegółowych wymagań, wybór technologii.

Faza 2: Backend (2 tygodnie)

Budowa API, modeli danych, logiki biznesowej.

Faza 3: Frontend (2 tygodnie)

Implementacja interfejsu użytkownika, integracja z API.

Faza 4: Testy i Real-time (1 tydzień)

Implementacja WebSocket, testy jednostkowe i integracyjne.

Faza 5: Wdrożenie (1 tydzień)

Konfiguracja Docker, CI/CD, wdrożenie na serwerze.
# 12. Testowanie
Testy jednostkowe: Dla logiki biznesowej backendu i komponentów frontendowych.

Testy integracyjne: Dla API i interakcji między modułami.

Testy E2E (End-to-End): Symulacja ścieżek użytkownika (np. Cypress, Selenium).

Testy obciążeniowe: Sprawdzenie wydajności systemu pod obciążeniem (np. JMeter, k6).

# 13. Ryzyka i Środki Zaradcze
Ryzyko: Nadmierna liczba funkcji (Wysoki wpływ)

Zarządzanie: Zablokowanie wymagań po fazie planowania, priorytetyzacja funkcji.

Ryzyko: Błędy bezpieczeństwa (Wysoki wpływ)

Zarządzanie: Audyty kodu, wykorzystanie sprawdzonych bibliotek i frameworków, regularne testy bezpieczeństwa.

Ryzyko: Opóźnienia w projekcie (Średni wpływ)

Zarządzanie: Praca iteracyjna (Agile), regularne spotkania statusowe, elastyczne zarządzanie zakresem.

Ryzyko: Problemy z integracją płatności (Średni wpływ)

Zarządzanie: Wczesne rozpoczęcie integracji, szczegółowe testy, wybór sprawdzonego dostawcy płatności.

# 14. Kryteria Sukcesu
Projekt zostanie uznany za sukces, jeśli:

Wszystkie kluczowe funkcje działają zgodnie ze specyfikacją.

Pokrycie testami kodu wynosi > 80%.

Brak błędów krytycznych na produkcji.

Pozytywna opinia użytkowników (np. średnia ocena > 4.5 w ankietach).

System jest stabilny i wydajny.

# 15. Szacunkowe Nakłady Pracy
Całkowity szacowany czas pracy: około 160 godzin roboczych (przykładowo):

Analiza i projektowanie: 12h

Backend API (CRUD, JWT): 35h

Frontend UI (React): 30h

Uwierzytelnianie i sesje: 15h

WebSocket - realtime: 10h

Testy (unit + E2E): 15h

Docker/CI/Deployment: 10h

Dokumentacja techniczna: 8h

Bufor czasowy / błędy: 25h
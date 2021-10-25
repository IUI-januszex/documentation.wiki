# Cel systemu
Celem projektu jest stworzenie systemu wspomagjącego pracę firmy kurierskiej. Wliczając w to zarządzanie pracownikami, siecią magazynów, przepływem przesyłek i zmianą ich stanów. A także przypisywaniem przesyłek kurierom. System ma pozwolić także na rejestracje klientom i umożliwać im nadawanie przesłek on-line.


# Ogólne założenia
- jednolity opis błędów! (kod błędu (pomijając kod http), treść, czas wystąpienia, gdzie (jaki komponent)

# PakaMailNotification
- odbiera z kolejki JSONa z informacjami (typ powiadomienia, adres mailowy, id paczki etc...)
- generuje zawartość maila (HTML)
- wysyła mail

# PakaWarehouse
- przechowuje adresy magazynów
- 2 rodzaje magazynów:
    - "małe"- mają przypisane kody pocztowe, do nich trafiają nadawane przesyłki (przypisywane automatycznie), z nich trafiają do "dużych" lub do klientów jeśli znajdują się w zasięgu (podpowiadanie). Dane wejściowe do obliczeń: kod pocztowy.
    - "duże"- zbierają przesyłki z "małych", przechodzą przez nie przesyłki wysyłane dalej.
- konfigurowane z GUI (requesty idą przez API Gateway!)
- musi być zabezpieczone (token JWT, tylko admin), najlepiej token w headerze Authorization

# PakaUsers
- przechowuje klientów i pracowników
- klienci: indywidualni i biznesowi
- pracownicy: kurierzy i logistycy
- admin ma być!
- typy użytkowników: ADMIN, CLIENT_IND, CLIENT_BIZ, COURIER, LOGISTICIAN (nie musi być w bazie)
- generowanie PODPISANEGO! tokenu JWT, claims: userId, userRole (patrz wyżej)
- klienci biznesowi nie są aktywowani z automatu a indywidualni tak
- tylko admin dodaje pracowników
- komunikacja z frontem tylko przez API gateway!
- książeczka adresowa (może)
- musi być zabezpieczone (token JWT, tylko admin), najlepiej token w headerze Authorization

# PakaFlow
- zmiana stanów: (AT_SENDER, AT_COURIER, ASSIGNED_TO_COURIER, ASSIGNED_TO_WAREHOUSE, AT_WAREHOUSE, DELIVERED)
- obliczanie adresu docelowego i źródłowego
- opłacanie
- próby doręczenia (OSOBNO!)
- obserwowanie przesyłek, listy obserwowanych
- pokazywanie paczek do zwrotu
- przesuwanie terminu przybycia kuriera (potrzebny pin)

# Frontend
- okna modalne (boostrap)
- ogólny layout strony
- ngx-loading-bar
- informacje o użytkowniku z endpointa!
- ogólny exception handling (interface)
- 403 przekierowuje do strony logowania (z backurl)

# Luźnie myśli i pomysły
- zniżki dla stałych klientów

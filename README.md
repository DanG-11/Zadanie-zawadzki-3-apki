Uproszczony Dokument Wymagań – System NauSzkol

Cel systemu:

  Celem systemu EduTask jest umożliwienie uczniom i nauczycielom zarządzania zadaniami szkolnymi (np. prace domowe, projekty, terminy, 
  kartkówki). System składa się z trzech współpracujących aplikacji:
  
  API Webowe – centralny magazyn danych (Entity Framework, REST),
  
  Aplikacja mobilna – podgląd i edycja zadań z poziomu smartfona,
  
  Aplikacja desktopowa – podgląd i edycja zadań z poziomu komputera.
  
  Komunikacja odbywa się poprzez HTTP/HTTPS.

Typy użytkowników w systemie:

  Student – podstawowy użytkownik, realizuje zadania.
  
  Parent – rodzic, ma podgląd zadań swoich dzieci.
  
  Teacher – nauczyciel, tworzy i przypisuje zadania uczniom.
  
  ClassTutor – wychowawca, zarządza całą klasą i zadaniami uczniów.
  
  Admin – administrator, pełna kontrola nad systemem.

Zadania:

  Każde zadanie zawiera:
  
  ID
  
  Tytuł
  
  Opis
  
  Priorytet (Low/Medium/High)
  
  Termin oddania
  
  Status (ToDo / Doing / Done)
  
  Tag/przedmiot (np. Matematyka, Polski)
  
  Użytkownik ( właściciel)

Operacje na zadaniach:

  Dodawanie zadania
  
  Edycja zadania
  
  Usuwanie zadania
  
  Pobieranie listy zadań
  
  Filtrowanie:
  
  status
  
  przedmiot
  
  data
  
  priorytet

Wymagania dla API (Aplikacja webowa):

  Technologie:
  
    ASP.NET Core
    
    Entity Framework Core
    
    Baza danych (np. SQL Server / SQLite)
    
    REST API

Wymagania dla aplikacji mobilnej (MAUI):

  Technologie:

    .NET MAUI
    
    MVVM
    
    HttpClient + Data Binding

  Funkcje

    Logowanie użytkownika
    
    Lista zadań
    
    Filtry
    
    Szczegóły zadania
    
    Edycja zadania
    
    Oznaczanie jako wykonane
    
    Dodawanie nowego zadania

  Wymagania UI

    Prosty, czytelny interfejs
    
    Synchronizacja danych z aplikacją desktopową po otwarciu aplikacji

Wymagania dla aplikacji desktopowej (Windows Forms):

  Technologie:
  
    .NET 8 Windows Forms
    
    DataGridView lub inny obiekt interfejsu
    
    HttpClient
    
    Manualny lub automatyczny data binding

  Funkcje:
  
    Podgląd pełnej listy zadań w formie tabeli
    
    Sortowanie kolumnami
    
    Filtry
    
    Dodawanie / edycja (np. w osobnych oknach dialogowych lub tym samym oknie)

  Wymagania UI:

    Klasyczny layout desktopowy
    
    Tabela + panel filtrów
    
    Okno szczegółów zadania

Integracja między aplikacjami:

  API:
  
    Desktop i Mobile pobierają dane z API.
    
    Wszystkie zmiany wysyłane są do API.
    
    API aktualizuje bazę i zwraca zaktualizowany rekord.
  
  Synchronizacja:
  
    Mobile: odświeżanie przy wejściu do ekranu listy
    
    Desktop: odświeżanie co X sekund lub przyciskiem „Odśwież”
    
    API odpowiada zawierając aktualną wersję danych

Przypadki użycia:

  UC1 – Użytkownik dodaje zadanie:
  
    Użytkownik otwiera aplikację (mobile lub desktop).
    
    Po kliknięciu dodania zadania wyświetlany jest formularz „Dodaj zadanie”.
    
    Dane trafiają do API (POST /api/tasks).
    
    API zapisuje je.
    
    Aplikacje pobierają nową listę zadań.
    
  UC2 – Użytkownik zmienia status zadania

    Użytkownik klika „Zrobione”:

    Zmiana jest wyslana do API
    
    API zapisuje zmianę.
    
    Pozostałe aplikacje widzą aktualny status.
    
  UC3 – Użytkownik filtruje zadania:
  
    Desktop: filtrowanie po kolumnach.
    
    Mobile: dropdowny.

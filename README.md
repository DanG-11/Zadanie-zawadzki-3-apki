Poniżej znajdziesz uproszczony, ale poprawnie uporządkowany dokument wymagań dla trzech powiązanych projektów: API (magazyn danych), aplikacja mobilna (MAUI) oraz desktopowa (.NET Windows Forms). Projekt ma charakter „szkolnego Jira” – systemu do zarządzania zadaniami / nauką / projektami edukacyjnymi.

📄 Uproszczony Dokument Wymagań – System EduTask
1. Cel systemu

Celem systemu EduTask jest umożliwienie uczniom i nauczycielom zarządzania zadaniami szkolnymi (np. prace domowe, projekty, terminy, kartkówki). System składa się z trzech współpracujących aplikacji:

API Webowe – centralny magazyn danych (Entity Framework, REST),

Aplikacja mobilna – podgląd i edycja zadań z poziomu smartfona,

Aplikacja desktopowa – zaawansowane zarządzanie zadaniami (widoki tabelaryczne, drag&drop, grid view).

Komunikacja odbywa się poprzez HTTP/HTTPS – API jako jedyne źródło prawdy.

2. Architektura systemu
+--------------------------------------+
|              API (Web)               |
| ASP.NET Core + Entity Framework      |
| - Baza danych                        |
| - Logika biznesowa                   |
| - Endpoints REST                     |
+--------------------+-----------------+
                     |
     JSON / HTTPS    |
                     v
+-----------+                     +-----------+
|  Mobile   |                     | Desktop   |
|  MAUI     |                     | WinForms  |
| - Lista   |                     | - GridView|
| - Szczegóły|<---- DataBinding ->| - Edycja  |
| - Powiad. |                     | - Podgląd |
+-----------+                     +-----------+

3. Zakres funkcjonalny
3.1. Moduły wspólne (wszystkie aplikacje)
3.1.1. Zadania

Każde zadanie zawiera:

ID

Tytuł

Opis

Priorytet (Low/Medium/High)

Termin oddania

Status (ToDo / Doing / Done)

Tag/przedmiot (np. Matematyka, Polski)

Użytkownik ( właściciel)

3.1.2. Operacje na zadaniach

Dodawanie zadania

Edycja zadania

Usuwanie zadania

Pobieranie listy zadań

Filtrowanie:

status

przedmiot

data

priorytet

4. Wymagania dla API (Aplikacja webowa)
4.1. Technologie

ASP.NET Core 8+

Entity Framework Core

Baza danych SQL Server / SQLite

JSON REST API

4.2. Endpoints
Zadania

GET /api/tasks – lista zadań

GET /api/tasks/{id} – pojedyncze zadanie

POST /api/tasks – dodawanie

PUT /api/tasks/{id} – edycja

DELETE /api/tasks/{id} – usuwanie

Użytkownicy

POST /api/users/login

POST /api/users/register

GET /api/users/{id}/tasks

4.3. Wymagania niefunkcjonalne

JWT auth (opcjonalnie w uproszczonej wersji)

Walidacja danych

Obsługa CORS dla Mobile i Desktop

5. Wymagania dla aplikacji mobilnej (MAUI)
5.1. Technologie

.NET MAUI

MVVM

HttpClient + Data Binding

5.2. Funkcje

Logowanie użytkownika

Lista zadań (CollectionView)

Filtry (dropdown / chips)

Szczegóły zadania

Edycja zadania

Oznaczanie jako wykonane

Dodawanie nowego zadania

Powiadomienia lokalne o zbliżających się terminach

5.3. Wymagania UI

Prosty, czytelny interfejs

Motyw jasny/ciemny

Synchronizacja danych po otwarciu aplikacji

6. Wymagania dla aplikacji desktopowej (Windows Forms)
6.1. Technologie

.NET 8 Windows Forms

DataGridView

HttpClient

Manualny lub automatyczny data binding

6.2. Funkcje

Podgląd pełnej listy zadań w formie tabeli

Sortowanie kolumnami

Filtry (comboboxy + datepickery)

Dodawanie / edycja w osobnych oknach dialogowych

Drag&Drop zmiany statusu (opcjonalnie)

Import/Export CSV (opcjonalnie)

6.3. Wymagania UI

Klasyczny layout desktopowy

Tabela + panel filtrów

Okno szczegółów zadania

7. Integracja między aplikacjami
7.1. API = źródło prawdy

Desktop i Mobile pobierają dane tylko z API.

Wszystkie zmiany wysyłane są do API.

API aktualizuje bazę i zwraca zaktualizowany rekord.

7.2. Synchronizacja

Mobile: odświeżanie przy wejściu do ekranu listy + pull-to-refresh

Desktop: odświeżanie co X sekund lub przyciskiem „Odśwież”

API odpowiada w formacie JSON zawierającym:

aktualną wersję danych

datę ostatniej modyfikacji

8. Przypadki użycia
UC1 – Użytkownik dodaje zadanie

Użytkownik otwiera aplikację (mobile lub desktop).

Wyświetlany jest formularz „Dodaj zadanie”.

Dane trafiają do API (POST /api/tasks).

API zapisuje je EF Core.

Aplikacje pobierają nową listę zadań.

UC2 – Użytkownik zmienia status zadania

Użytkownik klika „Zrobione”.

PUT /api/tasks/{id}.

API zapisuje zmianę.

Pozostałe aplikacje widzą aktualny status.

UC3 – Użytkownik filtruje zadania

Desktop: filtrowanie po kolumnach.

Mobile: dropdowny + suwak daty.

API opcjonalnie może obsłużyć zapytanie z parametrami.

9. Dodatkowe rozszerzenia (opcjonalne)

Synchronizacja offline w aplikacji mobilnej (SQLite local cache)

Panel nauczycielski (przydzielanie zadań kilku uczniom)

System komentarzy pod zadaniami

Upload plików do zadań (API + dysk Azure / AWS / lokalny)

10. Typy użytkowników w systemie:

Student – podstawowy użytkownik, realizuje zadania.

Parent – rodzic, ma podgląd zadań swoich dzieci.

Teacher – nauczyciel, tworzy i przypisuje zadania uczniom.

ClassTutor – wychowawca, zarządza całą klasą i zadaniami uczniów.

Admin – administrator, pełna kontrola nad systemem.

Jeśli chcesz, mogę przygotować:
✅ pełny diagram ERD dla bazy EF
✅ schemat API OpenAPI/Swagger
✅ gotowy projekt startowy (API, MAUI, WinForms)
✅ szczegółową dokumentację „jak to spiąć”

Powiedz tylko, co ma być następne!

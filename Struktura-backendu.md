# App

Backend aplikacji oparty o architekturę warstwową, w której każda warstwa ma ściśle określoną odpowiedzialność.
Logika biznesowa jest całkowicie odseparowana od API i bazy danych.


## API

Warstwa komunikacji HTTP oparta o FastAPI.  
Odpowiada wyłącznie za interakcję ze światem zewnętrznym.

Zakres odpowiedzialności:
- przyjmowanie requestów HTTP
- walidacja formatu danych wejściowych (schemas)
- wywoływanie odpowiednich procedur biznesowych (services)
- mapowanie wyjątków domenowych na odpowiedzi HTTP

Warstwa API **nie zawiera logiki biznesowej** i **nie wykonuje operacji bazodanowych**.


### Routes

Endpointy HTTP pogrupowane tematycznie według obszarów domenowych (np. media, employees, sales).

Każdy endpoint:
- przyjmuje dane zgodne z określonym schema
- wywołuje jedną procedurę biznesową
- nie zawiera instrukcji warunkowych związanych z regułami biznesowymi


## Core

Warstwa infrastrukturalna aplikacji.

Zawiera:
- konfigurację aplikacji
- inicjalizację połączenia z bazą danych
- elementy wspólne dla całego backendu

Nie zawiera logiki domenowej ani zależności od FastAPI.


## Domain

Opisuje świat biznesowy aplikacji w sposób niezależny od technologii.

Zawiera:
- modele domenowe (byty systemu)
- enumy reprezentujące zamknięte zbiory stanów i typów
- wyjątki domenowe opisujące złamane reguły biznesowe

Warstwa domain:
- nie zna HTTP
- nie zna SQL
- nie zna frameworków

Jest źródłem prawdy o tym, **jak działa system**.

## Repositories

Warstwa dostępu do danych.

Odpowiada za:
- wykonywanie operacji SQL
- mapowanie danych z bazy na struktury aplikacyjne
- podstawowe operacje CRUD

Repositories:
- nie zawierają logiki biznesowej
- nie podejmują decyzji
- nie mapują wyjątków na HTTP


## Services

Warstwa logiki biznesowej – centrum systemu.

Zawiera:
- procedury biznesowe (np. AddMedia, SellCopy)
- sprawdzanie reguł domenowych
- koordynację operacji na wielu repozytoriach

Services:
- nie znają HTTP
- nie znają szczegółów implementacji SQL
- rzucają wyłącznie wyjątki domenowe

Ta warstwa decyduje **czy dana operacja jest dozwolona**.

# Database

Relacyjna baza danych (SQLite) przechowująca stan systemu.

Baza danych:
- nie zawiera logiki biznesowej
- nie posiada triggerów
- pełni wyłącznie rolę trwałego magazynu danych

Cała logika aplikacji znajduje się w warstwie services.

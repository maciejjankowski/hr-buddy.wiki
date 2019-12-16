### Schemat dokumentu

1. Wprowadzenie 
2. Krótki opis celu systemu. 
3. Słownik – definicja wszystkich technicznych i specyficznych terminów użytych w dokumencie. 
4. Ogólny opis systemu 
    1. Opis najważniejszych cech systemu 
5. [[Makiety]]
6. [[Dodatkowe ficzery]]

Ma być system do rekrutacji, postawiony pod konkretną domeną np: ”rekrutacja.codecool.com”.

- Wyświatlanie ofert pracy przez kandydata 
- Dodawanie ofert pracy przez pracodawców(ograniczone czasowo z konkretnymi technologiami do wyboru, widełki cenowe, numer referencyjny, opis(formatowane markdownem), tytuł) 
- aplikownie przez kandydata, możliwośc wprowadzenia CV jako plik oraz możliwość dopasowanie się do wymagań przez doprecyzowanie doświadczenia zawodowego( np: jeżeli wymaganiem jest react to można podać ile ma się doświadczenia w latach lub projektach lub konkretne informacje na temat projektów)  
- powiadomienia mailowe o ilości unopened CV na dane stanowiska 
- powiadomienia dla użytkownika o zamknięciu aplikowanej oferty lub obserwowanej  
- ptaszek do otrzymywanie innych ofert dla uzytkownika 
- System zadzącania ofertami przez pracodawcę  
    - lista aktywnych ofert łącznie z ilościa nowych aplikacji 
    - w widoku konkretnej oferty widzę ilość aplikacji, które są nie przejrzane oraz zaakceptowane (do interview)  
    - przy ustawianiu oferty możliwośc ustawienia wagi konkretnych wymagań -&gt; co przekłada się na sortowan aplikacji po największym doświadczeniu  
    - przy przeglądaniu aplikajci na konkretną ofertą widzę “dopasowanie” i na jakie stanowiska aplikował  
    - przy akceptowaniu aplikacji moę od razu umówic się na interview ( jakiś plugin do kalendarza) (wraz z listą zabookowanych terminów) możliwość dodania notatek do konkrentej apliakcji  

- System plamnowania spotkań  
    - widok dnia/tygodnia z zaplanowanymi kandydatami wraz z możliwoścą podglądu CV(po kliknięciu)/ notatek / danych kontaktowych / zdjęcie  
    - wysyłka maila/SMSa o spotkaniu możliwość otrzymywania potwierdzenia, że się przybędzie  

- System zarządzania CV przez pracodawcę 
    - możliwość przeglądania i wyszukiwania CV łącznie z informacją na jakie stanowisko była aplikowana i kiedy  
    - możliwość dodania notatek do konkrentej apliakcji  

- System zarządzania aplikacjiami przez aplikanta  
    - kto ma moje dane oraz możliwość wycofania aplikacji 
    - *wygenerowanie ładnego CV  
    - podgląd etapu rekrutacji na ofertę (czy zostało przejrzane, czy oferta jest aktualna(otwarta)) 

    1. O ile uda się już na tym etapie taki model sporządzić. Na początek ogólny model (lub brak modelu). 
    2. Grupy użytkowników i ich atrybuty (użytkownik, administrator) 

- Administrator(może wszystko) 
- Kandydat ( może aplikować i wypełniać własne dane, oglądać swoje aplikacje) 
- HRówna (akceptować aplikacje, zapraszać na interview, przeglądać baze aplikantów i ofert) 
- Starsza HRówna (dodawanie ofert, kasowanie kasowanie młodszych HRów oraz CV z bazy) 

    1. środowisko pracy systemu (system operacyjny, sprzęt), ogólny opis interfejsów- platform as a service (PaaS)  np: /Heroku, digital ocean - API do zarządzania bazą kandydatów(importowania/exportowania danych) , BEZPIECZNE( dostępne z konkretnego IP, szyfrowane SSH/SSL, rate limit,  - Django, React, PostgreSQL, ALVA do mockupów 

1. Wymagania funkcjonalne – możliwie pełny spis usług systemu, przy czym nie muszą one jeszcze być opisywane bardzo szczegółowo (szczegółowy opis dodamy później).Zwykle opis wymagań funkcjonalnych powinien zawierać następujące punkty: 
    1. Nazwa funkcjonalności 
    2. Opis – krótki opis funkcjonalności. 
    3. Wejście – definicja danych wejściowych i ich ewentualnych ograniczeń. 
    4. Wyjście – definicja zwracanych rezultatów. 
    5. Efekty uboczne – określenie dodatkowych czynności wykonywanych dla tej funkcjonalności, np. interakcji z innymi funkcjami. 
    6. można zawrzeć diagramy (przypadki) użycia. 

2. Wymagania niefunkcjonalne – w tej sekcji przede wszystkim należy wypisać ograniczenia wynikające z oczekiwań klienta co do technologii, w której ma to być realizowane. Część z nich już mogła pojawić się we wcześniejszym opisie. 
    1. Środowisko pracy systemu (system operacyjny), komunikacja z innymi elementami środowiska 
    2. Wykorzystywane technologie 
    3. Ograniczenia sprzętowe 
    4. Ograniczenia prawne, licencje RODO, powiadomienia mailowe itd 
    5. Inne … 
    6. Założenia dotyczące bezpieczeństwa, wydajności , wymagania pamięciowe, itp.    
## Widok startowy aplikacji:  

[![schemat](https://github.com/wfiispz/Auto-Client/blob/master/Prototypes/AutoClientMain.png)](https://raw.githubusercontent.com/wfiispz/Auto-Client/blob/master/Prototypes/AutoClientMain.png)

### Opis elementów:

- 1 - przycisk uruchamiający aplikacje;
- 2 - przycisk zatrzymujący aplikacje;
- 3 - przycisk wszystkie podstawowe ustawienia do ich wartości domyślnych;
- 4 - lokalizacja ostatniego wczytanego pliku z adresami monitorów (domyślnie startowy plik Monitor.dat znajdujący się w folderze z aplikacją);
- 5 - Przycisk pozwalający wczytać adresy monitorów i informacje autoryzacyjne z ostatnio otwartego pliku z monitorami;
- 6 - Przycisk służący otwarciu okna dialogowego Windows pozwalający otworzyć plik zawierający adresy monitorów z dowolnego pliku .dat lub .txt;
- 7 - Przycisk otwierający okno dialogowe Windows pozwalający zapisać wszystkie załadowane adresy monitorów do dowolnego pliku .dat lub .txt;
- 8 - Przycisk pozwalający na manualne dodanie nowego monitora.
- 9 - Przycisk czyszczący załadowane monitory.
- 10 - Widok wyświetlający adresy załadowanych monitorów - pozwala na manualną edycję w aplikacji;
- 11 - TrackBar pozwalający ustawić częstotliwość odświeżania zasobów monitorów - domyślną wartością jest 1 minuta, najmniejszą to 10 sekund, największą to 21600 sekund;
- 12 - Etykietka wyświetlająca wartość częstotliwości odświeżania zasobów monitora;
- 13 - TrackBar pozwalający ustawić ilość wyświetlanych najbardziej obciążonych maszyn;
- 14 - Etykietka wyświetlająca wartość ilości wyświetlanych najbardziej obciążonych maszyn;
- 15 - Etykietka wyświetlająca czas ostatniego wykonanego odświeżania zasobów monitorów w formacie "RRRR-MM-DD HH:MM:SS";
- 16 - Przycisk otwierający okno dialogowe Windows pozwalający zapisać najbardziej obciążone maszyny do dowolnego pliku .csv, .dat lub .txt;
- 17 - Widok wyświetlający dane najbardziej obciążonych maszyn;
- 18 - Przycisk otwierający okno dialogowe Windows pozwalający zapisać logi aplikacji do dowolnego pliku .txt;
- 19 - Przycisk kasujący wszystkie logi;
- 20 - Widok wyświetlający logi aplikacji;

## Widok aplikacji po uruchomieniu aplikacji:  
[![schemat](https://github.com/wfiispz/Auto-Client/blob/master/Prototypes/AutoClientApplicationRunning.png)](https://raw.githubusercontent.com/wfiispz/Auto-Client/blob/master/Prototypes/AutoClientApplicationRunning.png)

### Widok dodawania monitorów zawiera takie kolumny jak:
- Index - indeks informujący o kolejności załadowanego monitora;
- Monitor Address - zadeklarowany adres monitora - pole pozwalające na manualną edycję;
- User - nazwa użytkownika (http basic authentication) - pole pozwalające na manualną edycję;
- Password - hasło użytkownika (http basic authentication) - pole pozwalające na manualną edycję;
- Delete - przycisk pozwalający na skasowanie danego monitora;

### Widok top obciążonych maszyn zawiera podstawowe informacje takie jak:
- Index - indeks obrazujący kolejność najbardziej obciążonych maszyn;
- Host - host maszyny;
- Description - opis maszyny;
- Metric - metryka pomiaru;
- BiggestValue - najwyższa wartość z wszystkich pomiarów dla danej maszyny;
- MaxValue - maksymalna możliwa wartość pomiaru;
- Unit - jednostka pomiaru;
- ProcentageValue - wartość procentowa obciążenia;
- Date - data pomiaru;
- Id - id maszyny.

### Widok logów - zawiera podstawowe informacje takie jak:
- informacja o pustej ścieżce;
- informacja o pustym pliku z monitorami;
- informacja o uruchomieniu aplikacji;
- informacja o wczytaniu nowych zasobów;
- informacja o zatrzymaniu aplikacji;
- informacja o wczytaniu pliku wraz z jego ścieżką;
- informacja o dodaniu nowego monitora;
- informacja o skasowaniu monitora;
- informacja o skasowaniu wszystkich monitorów;

Wszystkie logi zawierają godzinę w formacie "HH:MM:SS"


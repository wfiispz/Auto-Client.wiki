## Skrypt pobierający dane

[![schemat](https://github.com/wfiispz/Auto-Client/blob/master/Prototypes/AutoClientApplication-GetDataAsyncMethod.png)](https://raw.githubusercontent.com/wfiispz/Auto-Client/blob/master/Prototypes/AutoClientApplication-GetDataAsyncMethod.png)

Asynchroniczna metoda wykorzystująca paczkę **RestSharp**(http://restsharp.org/) w celu wykonania requesta Restowego - GET. Odpowiedź odsyłana jest w typie JSON. Dlatego do deserializacji odpowiedzi wykorzystywany jest **RestSharp.Newtonsoft.Json**. Autoryzacja odbywa się poprzez **Basic Authorization** przekazanych jako parametry do metody, a następnie przekonwertowanych do **Base64**.

## Wykorzystane adresy webservices

- GET /resources/ (https://github.com/wfiispz/Monitor/wiki/Doc-2:-resources)
- GET /measurements/{guid} (https://github.com/wfiispz/Monitor/wiki/Doc-3:-measurements)
- GET measurements/{guid}/values (https://github.com/wfiispz/Monitor/wiki/Doc-3:-measurements)


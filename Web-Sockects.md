
- umożliwia utrzymywanie połączenia między klientem i serwerem
oraz przesyłanie danych w dwóch kierunkach jednocześnie

- przesyłanie danych bez nagłówków

- protokół WS lub WSS(secure)

## obiekt WebSocket

### właściwości

- readyState: 0 - łączenie, 1 -połączenie otwarte, 2 - zamykane połączenie,3 -zamknięte połączenie 

- url: adres serwera z którm się podłączyliśmy

- protocol:

- bufferedAmount - ilosć zbuforowanych danych

### metody

- send(data)

- close() - zamykanie połączenia

### zdarzenia 

- open

- message

- close

- error


## implementacja

- sprawdzenie wsparcia

        if(!window.WebSocket) return;

- tworzenie obiektu 

        var socket = new WebSocket("ws://serwer.pl")


## serwer

- można używać dowolnej implementacji serwera w java, php, python lub js

- wykorzystać mozna serwer NodeJs i moduł nodejs-websocket



## HTML5

### selektory

- stare metody

        document.getElementById()
        document.getElementByName()
        document.getElementByTagName()
        document.getElementByClassName()

- nowe metody

        document.querySelector() - zwraca tylko jeden element
        document.querySelectorAll() - pobiera wszystkie elementy
    
### pobieranie informacji o klasach

- stare metody

        element.className    

- nowe metody natywne

        element.classList.add()
        element.classList.remove()
        element.classList.toggle()
        element.classList.contains()


### dataset

przypisywanie atrybutów

        <div data-nazwa="23">

        element.dataset.nazwa //odczyt
        element.dataset.nazwa = "wartosc"  // zapis


       
### Geolokacja

        navigator.geolocation

        navigator.geolocation.getCurrentPosition()

        navigator.geolocation.watchPosition()

- parametry pozycji:

        coords, timestamp, latitude, longtitude, altitude, accuracy

- paramtery błędów

         code, message, PERMISSION_DENIED,...

- opcje:
  
        enableHighAcuuracy: true
        timeout: 5000
        maximumAge:0
        
     














        






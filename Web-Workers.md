- służą do wykonywania "ciężkiego kod" w aplikacji

- implementacja w osobnym pliku js

- przykładowy kod:

        var worker = new Worker("worker.js");
        worker.addEventListener("message", function(e){
           // wstaw dane e.data 
        }, false);

- odwołanie do workera
   
        worker.postMessage(dane_do_przetworzenia);

- implementacja worker.js

        self.addEventListener("message", function(){
            // przetworz dane e.data
            // odeslij dane z porwotem
            self.postMessage(dane)
        }, false);


- zatrzymanie workera

        worker.terminate()

- zatrzymanie workera w jego kodzie

        self.close();

- import skryptów w workerze

        importScripts("worker2.js"); // ścieżka relatywna do worker.js

- obsluga błędów

        worker.addEventListener("error", function(e){
          e.lineno
          e.filename
          e.message
        }, false);

- do czego worker ma dostęp

        navigator
        location (tylko read only)
        XMLHttpRequest
        setTimeout/setInterval
        Application Cache

- do czego element NIE MA dostępu

*nie maja dostepu do manipulowania drzewem DOM !!!*

        DOM
        window
        document
        parent


- SharedWorker

worker.port.addEventListener ...

worker.port.start(); /wystartowanie



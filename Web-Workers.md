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

Tworzenie aplikacji a trybie offline

- serwer odsyła plik cache,manifest zawierający pliki które potrzebuje klient bez dostępu serwera

## Manifest

plik nazwa.manifest

strona musi miec w tagu

        <html manifest="nazwa.manifest">


### cache manifest

sekcje:

NETWORK:

CACHE:

FALLBACK:

### obiekty

window.applicationCache

#### zdarzenia

checking

downloading

progress

cached

noupdate

updateready


### weryfikacja zdarzeń

window.onoffline

window.ononline


navigator.online


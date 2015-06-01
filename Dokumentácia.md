## O aplikácii
HC Sparta Praha a hokejisti je webová aplikácia na prechádzanie štatistík o hráčoch a výsledkoch daného tímu a ich následné filtrovanie podľa daných kritérii.
Konkrétne sa jedná o Maven web application HcSparta_web, ktorá má pridanú dependency na projekte ParsingHTML. Projekt teda pozostáva z dvoch maven projektov - jeden sa stará o backend (sťahovanie dát, parsovanie, ukladanie do DB, vyberanie z DB podľa daných kritérii) a druhý o frontend (spracovanie a generovanie do HTML).

## Spustenie
Webová aplikácia sa spúšťa spustením projektu HcSparta_web, ktorý volá inicializačnú metódu v druhom projekte ParsingHTML. Nie je teda nutné spúštať oba projekty jednotlivo a manuálne.
Pri každom spustení aplikácie sa zo stránok [hcsparta.cz](http://www.hcsparta.cz/) sťahujú údaje, ktoré sa následne parsujú a ukladajú do Embeded databázy. Preto je spustenie samotnej aplikácie v závislosti na použitom HW časovo náročnejšie a môže prekročiť aj dobu 5 minút.

## Využité knižnice
* javaee-web-api
* jstl
* slf4j
* commons
* derby
* jsoup
* spring


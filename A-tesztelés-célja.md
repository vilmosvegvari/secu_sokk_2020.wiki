##Cél
A tesztelés során elsősorban a modulok önálló helyes működése, valamint a támadó modell során meghatározott abuse case-ek külön-külön történő tesztelése a cél.
A készített program egészének helyességére statikus elemzési módszerek kerülnek felhasználásra.
## Kliens oldali tesztelés
A tesztelés ezen fázisában a tesztmérnök csak a kliens oldali eszközt használja. Eközben különböző helytelen bemeneteket próbál megadni és figyeli milyen viselkedés mutat ezekre a rendszer. A bemeneti adatok lehetnek például:
* Kilépési karaktereket tartalmazó szöveg
* különösen hosszú szövegek (buffer túlcsordulás tesztelésére)
* kód részek valamilyen fejlesztői nyelven, sql utasításokat tartalmazó szövegek
* Különböző módosított, érvénytelen vagy nem elfogadott fájlok és formátumok CAFF fájlok helyett (fejléc átírása, futtatható fájlok, teljesen más fájl formátum pl pdf, random byte ok)
A tesztelt hiba esetek közül a leggyakoribbak kézzel írt eset, valamint ezek Fuzzing módszerrel generált tesztesetekkel való kiegészítése.


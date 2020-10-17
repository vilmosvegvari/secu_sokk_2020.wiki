## Webserver:
* Minden meghatározott Use Case-hez
* Minden Abuse Case-hez.
* Minden Api elérési pontokhoz.
## Képkezelő:
* Teszt feltöltött fájlok formátumának felismerésére (fuzzing), engedélyezett (CAFF) megfelelő formátumának felismerésére, 
* CAFF fájlok CIFF fájlokra való felbontása (előnézet készítéséhez)
* Egy adott felhasználóhoz tartozó fájlok lekérdezése
* CAFF fájlhoz történő komment készítése\ módosítása
## Felhasználói adatkezelő
* Regisztrácio: teszt új, és létező profil megadásával
* Bejelentkezés: teszt létező és nem létező profilok megadásával
* Felhasználói adat módosítás: teszt létező és nem létező profilok megadásával
## Teljesítmény és Stressz Teszt
Mind regisztrációd, mint feltöltési feladatok nagy tömegben való együttes indítása könnyen tönkre tehet egy felkészületlen rendszert. Ennek tesztelésére ki kell próbálni az ezeket párhuzamos kezelését, avagy a rendszer kereteit kitapasztalva blokkolni kell ezek indítását mikor a teljesítmény határait közelítjük.

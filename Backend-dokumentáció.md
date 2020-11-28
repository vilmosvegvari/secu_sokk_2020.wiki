A szervert a SpringBoot keretrendszer segítségével Kotlin nyelven implementáltuk. *Nemtommi* segítségével mindenhonnan elérhetővé tettük, így a kliens a *insert url here* címen kommunikál vele http kérésekkel. A parser-t egy Docker image-be csomagoltuk és kitelepítettük a *insert server here*-re, így a szerver könnyedén el tudja végezni a caff fájlok átalakítását.

## Endpoints

A bejelentkezés és regisztrálás endpointokon kívűl mindegyikhez kell felhasználó azonosítás. Bejelentkezés után a kliens eltárol egy jwt tokent, amit az összes kérés fejlécébe beletesz. A kliens a következő endpoint-okat használja.

## Authentication
### Bejelentkezés
* Api: baseUrl/auth/login
* Http method: POST
* Request body: felhasználónév, jelszó
* Response body: azonosító token, token lejárati idő, felhasználó id, admin joggal rendelkezik-e
* Működése: A szerver felhasználónév és jelszó alapján azonosítja a felhasználót, majd ha sikeres az azonosítás, akkor generál egy jwt tokent. Ezt küldi el egy http response-ban a kliensnek a kapcsolódó információkkal.

### Regisztráció
* Api: baseUrl/auth/signup
* Http method: POST
* Request body: felhasználónév, jelszó
* Response body: azonosító token, token lejárati idő, felhasználó id, admin joggal rendelkezik-e
* Működése: A szerver ellenőrzi, hogy az adott felhasználónévvel valaki regisztrált-e már korábban. Amennyiben igen, akkor nem engedi regisztrálni az új felhasználót és hibával tér vissza. Ha nem, akkor elmenti titkosítva a jelszót és a felhasználó nevet, majd bejelentkezteti a felhasználót. A bejelentkezés eredményét küldi el a kliensek.


## Adminisztrátori endpointok
### Felhasználók listája
* Api: baseUrl/admin/list
* Http method: GET
* Response body: felhasználókból álló lista
* Működése: A szerver visszaad egy felhasználókból álló listát, amiben szerepel minden felhasználó. Minden felhasználóról az alábbi információk: azonosító, felhasználónév, van-e adminisztrátori szerepköre, törlésre került-e korábban.

### Felhasználó lekérése azonosító alapján
* Api: baseUrl/admin/user/{id}
* Http method: GET
* Response body: egy felhasználó
* Működése: Az url-ben tárolt azonosító alapján viszaadja a megfelelő felhasználót ha létezik.

### Felhasználó törlése
* Api: baseUrl/admin/delete/{id}
* Http method: DELETE
* Response body: a törölt felhasználó azonosítója
* Működése: Az url-ben tárolt azonosító alapján ha talál felhasználót az adatbázisban, akkor beállítja a töröl flag-et igazra.

### Jogosultság beállítása
* Api: baseUrl/auth/set-roles/{id}
* Http method: POST
* Request body: role lista
* Response body: http ok response
* Működése: Az url-ben kapott azonosító alapján talált felhasználót felruházza a request body-ban kapott jogosultságokkal.

## CAFF fájlkezelés
### Összes lekérése
* Api: baseUrl/api/caff/all
* Http method: GET
* Response body: CAFF lista
* Jogosultság: admin
* Működése: Visszaadja az összes caff fájlt a szerverről.

### Törlés
* Api: baseUrl/api/caff/delete/{id}
* Http method: DELETE
* Response body: http ok response vagy hibaüzenet
* Jogosultság: admin, user
* Működése: Kitöröl az url-ben kapott azonosító alapján egy caff fájlt, ha létezik. User jogosultsággal csak saját fájlt lehet töröl, admin jogosultsággal bármelyiket.

### Lekérés azonosító alapján
* Api: baseUrl/api/caff/details/{id}
* Http method: GET
* Response body: caff fájl részletekkel (azonosító, név, létrehozó, gif, letöltési link, képek száma, fájl mérete, tulajdonos neve, tag-ek listája, kommentek)
* Jogosultság: user
* Működése: Visszaad az url-ben kapott azonosító alapján egy caff fájlt, ha létezik.

### Komment hozzáfűzése
* Api: baseUrl/api/caff/details/{id}/comment
* Http method: POST
* Response body: komment szövege
* Jogosultság: user
* Működése: Hozzáfűzi a kommentet az url-ben kapott azonosított caff fájlhoz.

### Komment törlése
* Api: baseUrl/api/caff/details/{id}/comment/{commentId}
* Http method: DELETE
* Jogosultság: user
* Működése: A felhasználó törli az adott caff fájlhoz fűzött kommentet.

### Feltöltése
* Api: baseUrl/api/upload
* Http method: PUT
* Response body: {generált fájlnév, eredeti fájlnév, fájlméret, id}
* Jogosultság: user
* Működése: A feltöltött állományt elmenti a merevlemezre. Generál neki véletlenszerűen egy 20 karakter hosszú fájlnevet*, majd létrehoz egy adatbázisbejegyzést, amiben eltárolja az eredeti fájlnevet, a fájl méretét, a generált fájlnevet és állapotnak pedig `PROCESSING`-et állít be. Ezután elkezdődik a háttérben a .caff fájl feldolgozása. Meghívódik a natív parser program, és annak a kimenetétől függően frissül a feltöltött caffhoz tartozó adatbázis bejegyzés. Ha a program hiba nélkül lefutott (kimeneti kód 0), akkor helyes caff fájl lett feltöltve, legenerálódtak a szükséges fájlok (előnézeti kép, mozgókép, json) és feldolgozza a kép adatait tartalmazó .json fájlt, majd ezen adatok alapján frissíti az adatbázist, és átállítja a caff állapotát `OK`-ra. Ha a natív parser nem tudta feldolgozni a képet (kimeneti kód nem 0), akkor a fájl státuszát `BAD_FILE`-ra állítja az adatbázisban.

*Megjegyzés: A natív parser futtatása rendszerszintű hívást igényel, aminek egyik paramétere a feldolgozandó fájl neve. Annak érdekében, hogy az _Injection_ támadásokat kivédjük, egy random generált fájlnévvel mentjük el a feltöltött állományokat.


### CAFF letöltése
* Api: baseUrl/api/download/{id}
* Http method: GET
* Response body: Maga a feltöltött .caff fájl.
* Jogosultság: user
* Működése: Kikeresi az adatbázisból az adott id-vel rendelekező caff-ot, majd visszaadja a hozzá tartozó bináris caff fájlt a merevlemezről. A response header-hez hozzád egy `Content-disposition: attachment` flag-et, így jelezve a böngészőnek, hogy ez egy letöltendő állomány. Ha nem található ilyen id-vel caff, vagy a parser szerint hibás, akkor 404-es állapotkódot ad vissza.

### Előnézeti kép letöltés
* Api: baseUrl/api/download/thumbnail/{id}
* Http method: GET
* Response body: A generált előnézeti kép (PNG formátumban)
* Jogosultság: user
* Működése: Kikeresi az adatbázisból az adott id-vel rendelekező caff-ot, majd visszaadja a hozzá tartozó, már legenerált előnézeti képet a merevlemezről. Ha nem található ilyen id-vel caff, akkor 404-es állapotkóddal ad vissza. A response header-hez hozzád egy `Content-Type: image/png` flag-et, így jelezve a böngészőnek, hogy ez egy megjelenítendő kép. Ha nem található ilyen id-vel caff, vagy még a parser nem végzett/hibás caff állományt talált, akkor 404-es állapotkódot ad vissza.

### Generált mozgókép letöltése
* Api: baseUrl/api/download/{id}
* Http method: GET
* Response body: A generált mozgókép (GIF formátumban)
* Jogosultság: user
* Működése: Kikeresi az adatbázisból az adott id-vel rendelekező caff-ot, majd visszaadja a hozzá tartozó, már legenerált mozgóképet a merevlemezről. A response header-hez hozzád egy `Content-Type: image/gif` flag-et, így jelezve a böngészőnek, hogy ez egy megjelenítendő kép. Ha nem található ilyen id-vel caff, vagy még a parser nem végzett/hibás caff állományt talált, akkor 404-es állapotkódot ad vissza.



## Adatbázis táblák
### ![](https://github.com/vilmosvegvari/secu_sokk_2020/blob/master/database_tables.png)

Az enumok az alábbi értékeket vehetik fel:

TagType: TAG, CAPTION

Role: USER, ADMIN

Caff status: PROCESSING, OK, BAD_FILE
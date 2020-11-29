## Technológia

Az projekthez tartozó frontend elkészítéséhez Angular keretrendszert használtunk. A könnyebbség érdekében a felület elkészítéséhez Bootstrap 4-et használtunk, amivel könnyen lehet viszonylag jól kinéző oldalakat készíteni.

## Hibakezelés

A szerverben keletkező hibák/exceptionök egylátalán nem láthatóak a felületen. 1-1 egyértelmű visszajelzés van a felhasználónak, hogy valamit elrontott, de konkrét hibaüzenetekhez egyáltalán nem férhet hozzá. Ehelyett egyértelmű jelzések vannak a felhasználók számára:

![Sikeres feltöltés üzenete](https://i.imgur.com/VPNseFR.png)

Egy másik hiba lehet, ha nem jó caff fájlt töltött fel a felhasználó. Ilyenkor a feldolgozás után az alábbi látható: 

![Rossz fájl](https://i.imgur.com/FnEQ1XK.png)

A konzolra soha nem írunk semmit. Ezzel, hogy elrejtjük az esetlegesen felmerülő hibákat a felhasználó elől, ezzel megnehezítjük, hogy megismerje a konkrét implementációt vagy technológiát, amit használtunk. Konkrét implementációs vagy technológia ismeretekkel könnyen támadható lenne az oldal.

## Navigáció

A navigáció egy egyszerű navigációs menűvel lett megoldva.

![Navigációs bár](https://i.imgur.com/QlYuuDG.png)

Biztonsági megfontoltságokból bejelentkezés előtt a weboldalon semmihez nem lehet hozzáférni. Ha sikeres volt az autentikáció, csak akkor érhetőek el az oldalak, amúgy az autentikációs oldalra navigál minket a böngésző, még ha kézzel írnánk be a címeket.

A navigációs sáv jobb oldalán található egy kereső is, ha a /pictures címen vagyunk.

![keresősáv](https://i.imgur.com/hGudskY.png)

A kereső nem küld kéréseket a backend felé, ezért adatmanipulációra, sql injektálásra lehetősünk sincs. A keresés úgy lett megoldva, hogy memóriában eltároljuk az összes lekért képet és a kereső szó alapján szűrjük a találatokat.

## Autentikáció

**URL**: /auth

A bejelentkezés és regisztrációnál megadhatja a felhasználó az email címét és jelszavát egy egyszerű felületen. Biztonsági okokból a jelszó nem látszik a megadás után, ezzel megelőzhetjük, hogy a körülöttünk levő emberek megszerezhessék a jelszavunkat. 

![Bejelentkező felület](https://i.imgur.com/TM0kMq4.png)

Az úgynevezett "man in the middle" támadások ellen úgy védekezünk, hogy a jelszó már az elküldés pillanatában is hashelve van, így a jelszavunkat lehallgatás során sem tudják ellopni. 

Sikeres bejelentkezés után az alkalmazás átnavigál minket a /pictures oldalra. A szerver válaszában megkapjuk az alábbi válaszokat:

![Szerver válasza a autentikációra](https://i.imgur.com/pK82zod.png)

Ezeket az adatokat eltároljuk a böngészőnk lokális tárhelyére. Jól látható, hogy kapunk egy token-t. Ez a token úgynevezett accessToken, ami azonosít minket minden kérésnél a szerverhez. Enélkül semmit nem fogunk tudni csinálni az oldalon. Egy ilyen token-t generálni nem könnyű, mert felhasználókhoz szabott, ezért illetéktelen felhasználó nem fog tudni üzeneteket küldeni a szervernek.

Jól látható, hogy van egy lejárati dátumunk is, ez a token lejárati dátuma. Ha ez a dátum már elmúlt, akkor a token-t nem tudjuk lekérdezni és a felhasználót automatikusan kilépteti a rendszer.

A válaszban található egy isAdmin változó is. Erre azért van szükség, hogy a felület megjelenítse azokat az elemeket, amiket csak admin érhet el. Egy kicsit jártas felhasználó a lokális tárban akár át is irhatná ezt az értéket, de ezzel csak egy két nem működő gombhoz férhetne hozzá, hisz tudjuk a tokenből tudjuk, hogy a felhasználó tényleg admin-e.

## Adminfelület 

**URL**: /admin

Az adminnak van egy sajtá felülete, ahol az összes regisztrált felhasználót láthatja. Ha a fentebb említett módon a memóriában egy nem admin átírja adminra magát, akkor erre az oldalra ránavigálhat, de semmi nem fog betölteni és semmilyen műveletet nem fog tudni végrehajtani, mivel a token ellenőrzésen nem fog átmenni.

![Admin felület.](https://i.imgur.com/ox1iBjF.png)

Egyébként egy egyszerű táblázatban sorolja fel a felhasználókat. A deleted oszlop arra szolgál, hogy amikor töröl az adminisztrátor egy felhasználót, akkor a kommentjei és képei megmaradnak, csak nem tud többet bejelentkezni.

## Képek

A /picture Url-en tekinthetőek meg az oldalra feltöltött Caff-fájlok élőnézeti formában. Minden fájlhoz a fájlban szereplő első Ciff-et használjuk fel mint előnézeti kép a fájl előnézeti képeként. Ezen a képernyőn az előnézetekkel a következő műveletek hajthatóak végre:
* A fájl törlése (csak a fájl feltöltője vagy admin felhasználó számára)
* A fájl letöltése Caff-formátumban.
* A fájl megtekintése egy részletes nézetben, ezen opció a részletes nézet  címre navigálja át a felhasználót.

## Részletes nézet

A részletes nézetben a caff fájlt minden képe folyamatos ismétléssel jelenik meg, egy gif-hez hasonló módon. Ezen a felületen számos adat megtekinthető a fájlról amik az előnézeti képen nem látszódnak. Ezek közül a leglátványosabb egy komment szekció, melybe minden felhasználó szabadon tölthet fel szöveges megjegyzéseket melyet minden más felhasználó láthat. Egy felhasználó csak a saját megjegyzéseinek törlésére képes.


A rendszer több komponensből áll és összesen 11 interfészt nyújt a felhasználók számára:

![](https://i.imgur.com/kA5EQ3c.jpg)
* **Regisztráció**: A vásárlók ezen az interfészen keresztül tudnak regisztrálni a rendszerbe.
* **Bejelentkezés**: A vásárlók ezen az interfészen keresztül tudnak bejelentkezni a rendszerbe.
* **Felhasználói adat módosítása**: A vásárlók ezen az interfészen keresztül tudják módosítani személyes adataikat és jelszavukat. 
* **Felhasználói adat lekérdezése**: Ezen az interfészen keresztül lehet lekérni egy-egy felhasználó adatait
* **CAFF fálj feltöltés**: Ezen az interfészen keresztül lehet feltölteni CAFF fájlokat
* **CAFF fálj letöltés**: Ezen az interfészen keresztül lehet letölteni CAFF fájlokat
* **CAFF fálj keresés**: Ezen az interfészen keresztül lehet keresni CAFF fájlokat
* **CAFF fáljhoz megjegyzés küldése**: Ezen az interfészen keresztül lehet megjegyzéseket fűzni CAFF fájlokhoz
* **Megjegyzés törlése**: Ezen az interfészen keresztül lehet lekérni egy-egy felhasználó adatait
* **CAFF fálj törlés**: Ezen az interfészen keresztül lehet törölni CAFF fájlokat
* **CAFF fálj módosítás**: Ezen az interfészen keresztül lehet módosítani CAFF fájlokat

A felhasználói és személyes adatokat a felhasználói adatbázisban tároljuk. Az adatok kezeléséhez különálló logikai komponenst fogunk megvalósítani. A képek tárolása és kezelése ugyanilyen séma szerint lesz implementálva. A képek kezelésért felelős komponensnek szeperkörhöz köttötten kell döntenie az egyes tevékenységek engedélyezéséről vagy tiltásáról. Ehhez ismernie kell a felhasználók szerepköreit, amelyet az erre dedikált interfészen keresztül kérdezhet le. Mindkét logikai komponens naplózza az elvégzett tevékenységeket.

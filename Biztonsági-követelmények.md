## Biztonsági követelmények  (CIA, AAA)
A Funkcionális követelmények ismeretében nagy vonalakban fel tudjuk vázolni a rendszert és annak környezetét ahogy azt a mellékelt ábra mutatja. A szofvert vásárlók és adminisztrátorok használják, velük kerül interakcióba a rendszer. Mivel a tőlük érkező kéréseket, a viselkedésüket nem tudjuk kontrollálni, ezért a velük történő interakció bizalmi kérdéseket vet fel. Az ábrán ezt szaggatott piros vonallal jelezzük. A rendszerműködéséhez szükséges lesz a vásárlók és adminisztrátorok adatainak tárolására, valamint az egyes képeket. A tárolt adatok között kapcsolatot is kell létesítenünk: a vásárlókat össze kell tudnunk kötni képeikkel.

<p align="center">
[[images/biztonsagi_kovetelmenyek.png]]
</p>

A rendszer mint szoftvert, biztonsági követelményeit hat nagy kategóriába sorohatjuk: CIA és AAA. Az egyes kategóriákhoz az alábbi követelményeket határozhatjuk meg.
* Bizalmasság (confidentiality)
  * A vásárlók személyes adatait csak ők maguk illetve az adminisztrárotok ismerhetik meg. Az adminisztrátor számára biztosítani kell a megismerhetőséget, hiszen ő tud adatokat módosítani, törölni.
* Integritás (integrity)
  * A vásárlók csak saját személyes adataikat módosíthatják.
  * Csak vásárló hozhat létre képet.
  * Csak vásárló hozhat létre megjegyzést.
* Elérhetőség (availability)
  * A vásárlók bármikor tölthetnek fel képet.
  * A vásárlók bármikor tölthetnek le képet.
  * A vásárlók bármelyik képhez fűzhetnek megjegyzést.
  * Az adminisztrátorok kérésre bármikor módosíthatnak adatot.
* Autentikáció (authentication)
  * A vásárlók csak bejelentkezés után használhatják a rendszert.
  * Az adminisztrátorok csak bejelentkezés után módosíthatnak, törölhetnek adatot.
* Autorizáció (authorization)
  * A képek létrehozása, vásárlása, képekhez való megjegyzés fűzése és az adatmódosítás, adattörlés is szerepkörhöz kötött tevékenységek.
* Auditálás (auditing)
  * A felhasználók és adminisztrátorok tevékenységét naplózni kell.

A követelmények ismeretében meghatároztuk a megvalósítandó biztonsági célokat. Ezek az alábbiak:
* Biztonságos adattárolás
* Naplózás
* Szerepkör alapú hozzáférés-védelem
* Felhasználói fiókok menedzsmentje

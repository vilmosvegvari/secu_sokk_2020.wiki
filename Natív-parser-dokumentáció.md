## Technológia
A natív parser implementációját -a feladat kiírás szerint- C/C++ nyelven kellett megvalósítani. A komponens ekésítéséhez a C++17-es szabványt választottuk, egyrészt biztonsági megfontolásból, másrészt a korábbi verziókhoz képest nyújtott új funkcionalitása miatt. Az ilyen új funkciókra jó példa a [Filesystem](https://en.cppreference.com/w/cpp/filesystem) library, használatával beépített függvények segítségével tudunk a fájlrendszerrel műveleteket végrehajtani, így kisebb a hiba lehetőség.

A projekt buildelését a _CMake tool_ segítségével valósítottuk meg, így cross-platform futtathatóvá téve a programot.
A megvalósítás során felhasznált külső library-k:
* [ImageMagick](https://imagemagick.org/index.php) (Magick++) a kép generáláshoz
* [nlohmann/json](https://github.com/nlohmann/json) CAFF fájlokban található információk, a webes komponens számára értelmezhető formátumra konvertálásához
* [google/googletest](https://github.com/google/googletest) keretrendszer a tesztkörnyezethez
A ImageMagick könyvtárat a felhasználónak külön kell telepíteni, a többi függőséget a CMake menedzseli. 

A könnyebb felhasználás érdekében, a parser **Docker image** formájában is elérhető [link](https://github.com/vilmosvegvari/secu_sokk_2020/releases/tag/v0.1.4).

_Megjegyzés:_ A képek generálásához használt ImageMagick osztály, nagyszerű eszközkészlete mellett, több ismert hibát is tartalmaz ([ImageMagick Security Policy](https://imagemagick.org/script/security-policy.php)). Az általunk választott képformátumok generálásához nem találtunk jobb megoldást, így a _Security Policy_-ban található tanácsokat figyelembe véve, egy elkülönített Docker containerben tettük futtathatóvá a komponenst. Ezzel minimalizáltuka többi komponenshez való hozzáférést, így megnövelve a biztonságát.

## Program felépítés
(részei)

###Biztonsági megfontolások
ellenőrzések
flagek

## A teszteléshez használt fájlok
| Fájlnév | Leírás |
|--|--|
| 1.caff | A tárgy moodle oldalán megadott, teszteléshez használandó példafájlok közül, az egyik. |
| valid.caff | Egy normál CAFF fájl, helyes adatokkal, speciális karaktereket nélkül |
| big.caff | Minden számot tartalmazó helyen a lehető legnagyobb érték van jelen |
| bad_strings.caff | A caption végén nincs \n. A tagek után nincs \0, de van benne \n és tartalmaznak speciális karaktereket (pl. ♫☻•) |
| bad_length.caff | A header-ekben nem az adatnak megfelelő méret beállítva. Animációk száma nem egyezik a headerben lévővel |

## Googletest
A program főbb funkcióinak automatikus az ellenőrzéséhez, a [googletest](https://github.com/google/googletest) könytárat felhasználva, unit teszteket írtunk. A kiemelten fontosnak tartott, ellenőrizendő funkcióknak a következőket választottuk:

|Teszt neve| Működés |
|--|--|
| TestParseCIFF | A tárgy moodle oldalán megadott, teszteléshez használandó példafájlok közül, az `1.caff` nevű fájlt beolvassa, majd az első CIFF-et, ami megtalálható benne feldolgozza. Ezután ellenőrzi, hogy a helyes, elvárt értékeket olvasta-e ki (caption, tag-ek, méretek, első pixel értéke). |
| TestGenerateJSONFromCIFF| Beolvassa az `1.caff` fájlt, majd a legelső CIFF-et feldolgozza, és generál belőle egy JSON-t, amit a program futtatása során fájlba lehet írni. Végül ellenőrzi, hogy a kapott JSON objektum megegyezik-e az elvárttal. |
| TestParseCAFF| Beolvassa az `1.caff` fájlt és feldolgozza a teljes CAFF-ot. Ellenőrzi, hogy a helyes adatokat olvasta-e ki belőle (creator, date, animációk száma) |
| TestGeneratesFiles| Beolvassa az `1.caff` fájlt, és ellenőrzi, hogy a teljes feldolgozási folyamat végén létrejöttek-e a megfelelő fájlok, a megfelelő helyen (.png, .gif, .json) |
| TestBigFile| A `big.caff` fájlt beolvasva azt várjuk, hogy `BadFileFormatException` dobódjon, a hibaüzenet pedig információt tartalmazzon arról, hogy a fájlban lévő méretekkel van gond. |
| TestBadStringsFile| A `bad_strings.caff` fájlt beolvasva azt várjuk, hogy `BadFileFormatException` dobódjon, a hibaüzenet pedig információt tartalmazzon arról, hogy a fájlban lévő tag-ek formátumával van gond. |
| TestBadLengthFile| A `bad_length.caff` fájlt beolvasva azt várjuk, hogy `BadFileFormatException` dobódjon, a hibaüzenet pedig információt tartalmazzon arról, hogy a fájlban lévő mezők hosszával van gond. |

A teszteket a fejlesztés korai szakaszától használtuk, így garantálva, hogy az elvárt funkciók helyesen működjenek. A tesztek helyes lefutásának végeredménye:

![gtest](https://user-images.githubusercontent.com/44224289/100551846-a7aa6a00-3283-11eb-9157-ff5d3cfc6fef.PNG)

## Tesztelés

### CppCheck
A CLion fejlesztő környezetet használtuk, amiben beépülő [plugin](https://plugins.jetbrains.com/plugin/8143-cppcheck)-ként elérhető a [CppCheck](http://cppcheck.sourceforge.net/) nevű static analysis eszköz. Ez rámutatott a fejlesztés során felmerülő szintaktikai hibákra, bug-okra, helytelen kódhasználatra, így garantálva a megszületett kód minőségét.

### Valgrind

### AFL

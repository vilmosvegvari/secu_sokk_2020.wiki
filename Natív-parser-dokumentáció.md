## Technológia
A natív parser implementációját -a feladat kiírás szerint- C/C++ nyelven kellett megvalósítani. A komponens ekésítéséhez a C++17-es szabványt választottuk, egyrészt biztonsági megfontolásból, másrészt a korábbi verziókhoz képest nyújtott új funkcionalitása miatt. Az ilyen új funkciókra jó példa a [Filesystem](https://en.cppreference.com/w/cpp/filesystem) library, használatával beépített függvények segítségével tudunk a fájlrendszerrel műveleteket végrehajtani, így kisebb a hiba lehetőség.

A projekt buildelését a _CMake tool_ segítségével valósítottuk meg, így cross-platform futtathatóvá téve a programot.
A megvalósítás során felhasznált külső library-k:
* [ImageMagick](https://imagemagick.org/index.php) (Magick++) a kép generáláshoz
* [nlohmann/json](https://github.com/nlohmann/json) CAFF fájlokban található információk, a webes komponens számára értelmezhető formátumra konvertálásához
* [google/googletest](https://github.com/google/googletest) keretrendszer a tesztkörnyezethez
A ImageMagick könyvtárat a felhasználónak külön kell telepíteni, a többi függőséget a CMake menedzseli. 

A könnyebb felhasználás érdekében, a parser **Docker image** formájában is elérhető [link](https://github.com/vilmosvegvari/secu_sokk_2020/releases/tag/v0.1.4).

## Felépítés
(részei)

## Googletest
(unit tesztek)

## Tesztelés
(AFL, Valgrind)
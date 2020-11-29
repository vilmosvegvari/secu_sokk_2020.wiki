## Technológia
A natív parser implementációját -a feladat kiírás szerint- C/C++ nyelven kellett megvalósítani. A komponens ekésítéséhez a C++17-es szabványt választottuk, egyrészt biztonsági megfontolásból, másrészt a korábbi verziókhoz képest nyújtott új funkcionalitása miatt. Az ilyen új funkciókra jó példa a [Filesystem](https://en.cppreference.com/w/cpp/filesystem) library, használatával beépített függvények segítségével tudunk a fájlrendszerrel műveleteket végrehajtani, így kisebb a hiba lehetőség.

A projekt buildelését a _CMake tool_ segítségével valósítottuk meg, így cross-platform futtathatóvá téve a programot.
A megvalósítás során felhasznált külső library-k:
* [ImageMagick](https://imagemagick.org/index.php) (Magick++) a kép generáláshoz
* [nlohmann/json](https://github.com/nlohmann/json) CAFF fájlokban található információk, a webes komponens számára értelmezhető formátumra konvertálásához
* [google/googletest](https://github.com/google/googletest) keretrendszer a tesztkörnyezethez
A ImageMagick könyvtárat a felhasználónak külön kell telepíteni, a többi függőséget a CMake menedzseli.

A könnyebb felhasználás érdekében, a parser **Docker image** formájában is elérhető [link](https://github.com/vilmosvegvari/secu_sokk_2020/releases/tag/v0.1.4).

_Megjegyzés:_ A képek generálásához használt ImageMagick osztály, nagyszerű eszközkészlete mellett, több ismert hibát is tartalmaz ([ImageMagick Security Policy](https://imagemagick.org/script/security-policy.php)). Az általunk választott képformátumok generálásához nem találtunk jobb megoldást, így a _Security Policy_-ban található megfontolásokat figyelembe véve, egy elkülönített Docker containerben tettük futtathatóvá a komponenst. Ezzel minimalizáltuk a többi komponenshez való hozzáférést, így megnövelve a biztonságát.

## Program felépítés

### Program struktúrája
A project a parser könyvtárra és az azt tesztelő komponensre oszlik, ezek külön buildelhetőek és futtathatóak a megfelelő CMake parancsok segítségével.

A CAFF fájlok kezelését alapvetően a `CAFF` és `CIFF` osztály végzi, viszont a projektben való könnyebb használat érdekében a `main.cpp` file tartalmaz egy egyszerűbb argumentum parsoló komponenst.

Az így elkészült program argumentumként várja a bemeneti fájl elérési útját és az esetleges kimeneti elérési utat. Ennek a feldolgozását a C++ beépített `getopt` függvényével végzi el. Ezután példányosítja a kapott bemenetekkel a `CAFF` könyvtárat, majd meghívja a parsoláshoz szükséges függvényeit.

A `CAFF` interface-e két függvényt tartalmaz:
```cpp
void parseCaff();
void generateFiles();
```

A hibák kezelésére definiáltunk egy saját hiba osztályt `BadFileFormatException`, aminek a segítségével tudjuk jelezni ha egy file nem felel meg az elvárt feltételeknek.

A C++ nyelv nem tartalmaz _n byte_ hosszú integer-ek stream-ből való beolvasásására beépített megoldást, ezért a következő template segédfüggvényt hoztuk létre:
```cpp
template<class T = int64_t>
inline T readInt(std::istream &file) {
    T number;
    file.read(reinterpret_cast<char *>(&number), sizeof(T));
    if (file.fail()) {
        throw BadFileFormatException("Too short file!");
    }
    return number;
}
```

A CAFF/CIFF fájlok dokumentációja _"ASCII character"_-ként definiálja az egyes stringek tartalmát, ez viszont tartalmazhat nem _printable _ character-t. Hogy az ebből adódó hibákat elkerüljük, a következő segédfüggvénnyel eltávolítjuk ezeket a karaktereket a stringekből:
```cpp
inline std::string convertString2Printable(const std::string &str) {
    return std::regex_replace(str, std::regex("[^ -~]+"), "");
}
```
Az egyes mezők beolvasását, ahol a konkrét mező méret nincs, csak az egész blokk mérete van megadva, fájl végéig végezzük, és ez után ellenőrizzük hogy érvényes adatokat olvastunk-e be.

### Biztonsági megfontolások
A _Memory corruption exercise_ gyakorlaton elhangzottak szerint az execute-able elkészítése közben bekapcsoltuk a _GCC stack protection_  valamint a _Position independent code_ (-fPIC) feature-jét a CMake tool segítségével, így fordítás közben ezek a technológiák mindig alkalmazásra kerülnek.

```cmake
# protection
add_compile_options("-fstack-protector-strong")
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
```

A fájlok beolvasásánál, éltünk azzal a feltételezéssel, hogy az egyes ``length/size` értékek amik a blokkok méretét adják meg egy 8byte méretű integerben, ha nagyobb értéket tartalmaznak mint a parsolandó fájl mérete byte-ban, akkor a fájl nem lehet valid így hibát dobunk minden ilyen esetben.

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
A natív komponens behatóbb tesztelését, csak a második fázis után készítettük el, ugyanis számunkra nem volt egyértelmű a követelmények alapján hogy a fázis részét képzik. A tesztelést statikus és dinamikus eszközök segítségével is elvégeztük.

### CppCheck
A CLion fejlesztő környezetet használtuk, amiben beépülő [plugin](https://plugins.jetbrains.com/plugin/8143-cppcheck)-ként elérhető a [CppCheck](http://cppcheck.sourceforge.net/) nevű static analysis eszköz. Ez rámutatott a fejlesztés során felmerülő szintaktikai hibákra, bug-okra, helytelen kódhasználatra, így garantálva a megszületett kód minőségét.

### Valgrind
A komponens memória kezelésének ellenőrzését a [Valgrind](https://valgrind.org/) tool segítségével végeztük. A tesztelést a kiadott mintafájlokkal, valamint az általunk készített Unit tesztek futtatásával is elvégeztük, ehhez a WSL-ot használtuk.

A kiadott fájlokkal való tesztelés paraméterezése:
```
valgrind --leak-check=full \
         --show-leak-kinds=all \
         --track-origins=yes \
         --verbose \
         --log-file=valgrind-out.txt \
         $ProjectFileDir$/build/src/parser -f res/1.caff -o $ProjectFileDir$/out
```

Az így kapott kimenet egy része:
```
--6643-- Valgrind options:
--6643--    --leak-check=full
--6643--    --show-leak-kinds=all
--6643--    --track-origins=yes
--6643--    --verbose
--6643--    --log-file=valgrind-out.txt
--6643-- Contents of /proc/version:
--6643--   Linux version 4.19.128-microsoft-standard (oe-user@oe-host) (gcc version 8.2.0 (GCC)) #1 SMP Tue Jun 23 12:58:10 UTC 2020
--6643-- 
--6643-- Arch and hwcaps: AMD64, LittleEndian, amd64-cx16-lzcnt-rdtscp-sse3-ssse3-avx-avx2-bmi-f16c-rdrand
--6643-- Page sizes: currently 4096, max supported 4096

...

==6643== 6,440 bytes in 161 blocks are still reachable in loss record 103 of 104
==6643==    at 0x483B7F3: malloc (in /usr/lib/x86_64-linux-gnu/valgrind/vgpreload_memcheck-amd64-linux.so)
==6643==    by 0x49B3EAD: AcquireCoderCache (coder.c:170)
==6643==    by 0x49B3EAD: IsCoderTreeInstantiated (coder.c:484)
==6643==    by 0x49B3EAD: GetCoderInfo (coder.c:275)
==6643==    by 0x4B02D66: RegisterStaticModule (static.c:248)
==6643==    by 0x4A6F96A: GetMagickInfo (magick.c:640)
==6643==    by 0x4A609AA: SetImageInfo (image.c:2841)
==6643==    by 0x49D479A: WriteImages (constitute.c:1368)
==6643==    by 0x144EA3: void Magick::writeImages<__gnu_cxx::__normal_iterator<Magick::Image*, std::vector<Magick::Image, std::allocator<Magick::Image> > > >(__gnu_cxx::__normal_iterator<Magick::Image*, std::vector<Magick::Image, std::allocator<Magick::Image> > >, __gnu_cxx::__normal_iterator<Magick::Image*, std::vector<Magick::Image, std::allocator<Magick::Image> > >, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&, bool) (STL.h:2829)
==6643==    by 0x13FD26: CAFF::generateImage() (CAFF.cpp:178)
==6643==    by 0x13F38F: CAFF::generateFiles() (CAFF.cpp:143)
==6643==    by 0x11096E: main (main.cpp:34)

...

==6643== LEAK SUMMARY:
==6643==    definitely lost: 0 bytes in 0 blocks
==6643==    indirectly lost: 0 bytes in 0 blocks
==6643==      possibly lost: 0 bytes in 0 blocks
==6643==    still reachable: 34,692 bytes in 584 blocks
==6643==         suppressed: 0 bytes in 0 blocks
==6643== 
==6643== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

A Valgrind memory leak-et egyik esetben sem talált. Az ImageMagick osztályon belül talál **still reachable** memóriát, de ez a hivatalos leírás alapján nem jelent valós problémát [link](https://valgrind.org/docs/manual/faq.html#faq.deflost), valamint ez a library-n belül keletkezik, amit mi befolyásolni nem tudunk. 

### AFL
A kész modult az _AFL fuzzer_ tool segítségével teszteltük dinamikusan. A tesztelést az általunk generált CAFF formátumú fájlokkal végeztük, ugyanis a kiadott minta fájlok a teszteléshez nem megfelelő méretűek voltak (az AFL fuzzer maximum 16x16 pixeles képeket ajánl bemenetként).

A tesztelést 4 szálon végeztük 16 órán keresztül, ezalatt ~65 millió bemenetet próbált végig. Ez idő alatt egyetlen crash-t sem talált az elkészült programban.

![AFL_image](https://user-images.githubusercontent.com/37271364/100552570-61a3d500-3288-11eb-81ef-70cbb126c89c.png)
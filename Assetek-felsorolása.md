### Fizikai asset
- A webáruház üzemeltetéséhez szükség lesz **fizikai szerverre** (A látogatók számától függően akár több szerverre is szükség lehet a nagy érdeklődés kényelmes kiszolgálásához).
- A szerverekhez biztosítani kell internet kapcsolatot, ez egy internet szolgáltatónál történő szerződéskötést igényel, amely során az internetszolgáltató biztosít valamilyen hálózati elérést biztosító eszközt, pl. **modem**.

Ezeket a fizikai behatásoktól védeni kell, ilyen például:
- áramkimaradás
- elektromágneses zavarok
- rosszindulatú személyek fizikai hozzáférése (gép kikapcsolása, szerveren futó szoftverek módosítása, internetkábel kihúzása)
- hardverelemek meghibásodása
### Emberi asset
- **Vásárló**: Humán szempontból a vásárlókat kell kitüntetett figyelemmel biztosítani, hiszen ők az oldal felhasználói, az ő tevékenységeikre (feltöltés, letöltés) épül az oldal működése.
### Logikai asset
- **Felhasználók személyes adatai**: Azok az adatok amelyel a felhasználót azonosítani lehet, ilyen pl. teljes név, születési dátum, adatbázisban hozzárendelt azonosító kulcs, megvásárolt képek.
- **Autentikációs adatok**: A bejelentkezéshez szükséges információk, pl. hash-elt jelszó vagy a bejelentkezett felhasználóhoz tartozó session cookie.
- **Feltöltött képek**: A háttértáron tárolt fájlok elérési útvonala, az eredeti CAFF fájl és a generált előnézeti kép is.
- **Képekhez fűzött megjegyzések**: A vásárlók által a képekhez hozzáfűzött kommentek.
- **Napló adatok**: Minden felhasználó (vásárló és adminisztrátor) által végrehajtott tevékenység pl. kép keresés, kép feltöltés, belépés.
- **Belső logok**: A rendszer belső müködése során végzett tevékenyégeket rögzíti, pl. előnézeti kép generálás, szerver műveletek (újraindítás, lekapcsolás), crash-ek, szerveren futó szoftver módosítás.
- **Tranzakciók adatai**: A vásárló és a megvett (letöltött) kép(ek) adatai.
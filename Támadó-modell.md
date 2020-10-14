Abuse case-ek a **STRIDE** keretrendszer alapján:

**Megszemélyesítés (Spoofing)**
-   A vásárló átírja egy feltöltött képnek a nevét, pedig ezt csak egy adminisztrátor teheti meg.
-   Egy vásárló egy másik vásárló nevében ír kommentet.

**Hamisítás (Tampering)**
-   Egy rosszindulatú felhasználó átírja egy más felhasználó által készített komment tartalmát.

**Tevékenységek letagadása (Repudiation)**
-   Egy vásárló illetlen (ÁSZF-be ütköző) képet tölt fel, és az feltöltés nem jelenik meg a tevékenységnaplóban.
-   Egy felhasználó kommentet fűz egy képhez, és nem jelenik meg mint szerző.

**Információ szivárgás (Information disclosure)**
-   Egy rosszindulatú felhasználó kideríti, hogy a szerveren milyen elérési útvonalon találhatóak a nyers/előnézeti képek.
-   Felhasználók személyes adataihoz való hozzáférés fejlesztői figyelemetlenségből (jogosultságok nem megfelelő kiosztása)
-   Injection-alapú támadással egy támadó információkat deríthet ki a szerverről és a szerveren tárolt adatokról.
-   A letöltött fájl szerveren tárolt helye megjelenik az URL címben.

**Szolgáltatás-megtagadás (Denial of service)**
-   A szerver vagy az adatbázis leterhelése kérések folyamatos küldésével.
    
**Jogosultsági szint emelése (Elevation of privilege)**
- A szerver egy sérülékenységét kihasználva egy felhasználó adminisztrátori jogosultságokkal végezhet tevékenységeket.
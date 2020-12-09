# Feladatkiírás

A félév során egy open source alkalmazást kell elkészíteni csapatokban. A projekt célja a tanult módszerek alkalmazása a gyakorlatban, egy biztonságkritikus szoftver teljes tervezési, fejlesztési, és tesztelési folyamatának az elvégzése. Egy olyan online áruházat kell készíteni, amiben egyedi formátumú animált képeket lehet vásárolni. A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. A teljes rendszer kell, hogy tartalmazzon egy HTTP(S) protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó webes vagy mobil klienst.

Felhasznált formátumok:

* CAFF fájlformátum
    - tömörítés nélküli animációformátum
    - CIFF képek tárolására alkalmas
    - az animációhoz tartozó metaadatokat tárolja

* CIFF fájlformátum
    - tömörítés nélküli képformátum
    - pixel informácikat tartalmaz
    - a képhez tartozó metaadatokat tárolja

Követelmények:

* Funkcionalitás
    - felhasználóknak kell tudni regisztrálni és belépni
    - felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
    - felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
    - a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni

* Szerver oldali funkciókövetelmények
    - CAFF feldolgozási képesség
    - teljesítménymegfontolásokból C/C++ nyelven kell implementálni
    - feladat: a CAFF fájlból egy előnézet generálása a webshopban megjelenítéshez

* Kliens oldali követelmények
    - vagy egy webes vagy iOS vagy Android implementáció

# Az alkalmazás felépítése
A rendszer struktúrája
----------------------

-   Felhasználói fiók létrehozása: Ezen az interfészen keresztül
    regisztrálhat egy új felhasználó az alkalmazásba.

-   Bejelentkezés: A már regisztrált felhasználók ezen az interfészen
    keresztül tudnak bejelentkezni az alkalmazásba.

-   Felhasználói adatok lekérdezése: A felhasználók ezen az interfészen
    keresztül tudják a személyes adataikat lekérdezni.

-   Felhasználói adatok módosítása: A felhasználók ezen az interfészen
    keresztül tudják módosítani a saját adataikat és jelszavukat.

-   Felhasználói fiók törlése: A felhasználó ezen az interfészen
    keresztül törölheti a saját fiókját vagy egy adminisztrátor
    törölheti bárkiét.

-   Hirdetés létrehozása: Ezen az interfészen lehetséges új hirdetés
    létrehozása a felhasználók számára.

-   Hirdetés módosítása: Ezen az interfészen keresztül lehetséges egy
    hirdetés adatainak módosítása a létrehozó vagy egy adminisztrátor
    számára.

-   Hirdetések listázása: Ezen az interfészen keresztül lehetséges a
    feltöltött hirdetések listázása, keresése a többi felhasználónak

-   Hirdetés törlése: Ezen az interfészen keresztül lehetséges egy
    hirdetés törlése a létrehozója vagy egy adminisztrátor által.

-   Hirdetés megtekintése: A felhasználó ezen keresztül tekintheti meg
    egy konkrét hirdetés részletes adatait.

-   Hozzászólás: A felhasználó egy megjegyzést küld a hirdetéshez, mely
    utána látható a többi felhasználó által is.

-   CAFF fájl feltöltése: Egy hirdetés létrehozásakor ezen az
    interfészen lehetséges a CAFF fájlok feltöltése.

-   CAFF fájl letöltése: Ezen az interfészen keresztül lehet elérni a
    feltöltött CAFF fájlokat.

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/system_architecture.png)

# Adatbázis felépítése

![MicrosoftTeams-image (2)](https://user-images.githubusercontent.com/37455584/100551604-08d13e00-3282-11eb-91a1-1f68f061b362.png)

# Biztonsági funkciók

## Parser biztonsági funkciói

A Parser-nek a ```.caff``` fájl beolvasásán és feldolgozásán kívül a fájl validálása is a feladatai közzé tartozik.
Különböző ellenőrzéseket implementáltunk e célból:
* Egynél több ```CAFF_HEADER``` vagy ```CAFF_CREDITS``` vizsgálata a fájlban
* Nem megfelelő ```CAFF``` blokk azonosító felismerése
* ```CAFF_HEADER```-ben megadott animációk száma megegyezik-e a beolvasott animáció blokkok számával?
* ```CAFF_CREDITS```-ben megadott létrehozási dátum jól formált-e?
* ```CAFF``` magic kulcsszó vizsgálata
* multiline tag-ek vizsgálata a ```CIFF```-ben

Amennyiben a ```CAFF``` fájl validálása sikertelen, a parser kivételt dob. A parser forráskódjából egy ```.so``` "shared library"-t fordítunk, amit
a backend DllImport segítségével használ a fájlok feldolgozására.

## A backend biztonsági funkciói

### Felhasználó regisztrálása

Az oldal használatához szükség van egy felhasználóra, mivel minden végpont megköveteli az autentikációt, egyedüli kivétel maga a regisztrációs végpont. Ennek segítségével létrehozható egy új felhasználó a rendszerben, e-mail cím, jelszó és név megadása után. A jelszónak vannak minimális követelményei: minimum 8 karakter, legalább egy-egy kis- és nagybetű, illetve egy szám. Amíg ezek a követelmények nem teljesülnek, nem lehet regisztrálni.

A felhasználók kezelésére és tárolására a beépített ```ASP.NET Core Identity``` került felhasználásra, mely kész megoldást ad a jelszavak validálására, hashelésére és még sok másra, mely biztonsági szempontból is sokkal előnyösebb, mintha azokat nekünk kellett volna implementálni.

### Bejelentkezés és Autentikáció

Ahhoz hogy a végpontok hívásakor azonosítani lehessen a felhasználót, ```Bearer``` alapú autentikácót alkalmazunk. Minden kérés headerjében el kell küldeni egy ```JSON Web Token``` -t, melyet sikeres bejelentkezéskor állít ki a szerver a felhasználónak.

A bejelentkezési végpontokat és tokenek kiállítását számunkra az [IdentityServer4](https://identityserver4.readthedocs.io/en/latest/) biztosítja, mely egy ```OpenID Connect``` és ```OAuth 2.0``` kompatibilis keretrendszer. Ennek segítségével az alkalmazásunkhoz szabványos módon lehet csatlakozni, mely megkönnyíti más alkalmazások integrációját. Jelenleg ezen szabványok ```Password Grant``` módját használjuk (a szabvány támogat modernebb és biztonságosabb átirányítás alapú módokat, de mivel jelenleg csak a saját kliensünknek biztosítunk autentikációt, ez nem jelent nagy problémát).

Bejelentkezés során helyes felhasználónév és jelszó ellenében válaszként kapunk egy ```Access Token``` -t és ```Refresh Token``` -t. Elsőt használhatjuk az említett kérések headerjében a különböző erőforrások hozzáféréséhez. Ez a token jellemzően rövidebb érvényességű (esetünkben az alapértelmezett 1 óra), mely lejárta után már nem lehet használni. Annak érdekében, hogy a felhasználót ne kelljen újra belépésre kérni, és a belépési adatait se kelljen a kliensnek közvetlen tárolnia, a *Refresh Token* segítségével kérhet a háttérben egy friss *Access Token* -t. Ennek a tokennek az érvényessége jóval hosszabb (esetünkben az alapértelmezett 30 nap), így ezt a kliens eltárolhatja és később is felhasználhatja anélkül, hogy közvetlen tudnia kellene a felhasználó belépési adatait. Azonban fontos hogy ehhez a tokenhez mások ne jussanak hozzá, mert azzal hozzáférhetővé válik a felhasználó fiókja.

A felhasználók jelszavai ellen történő támadások védelme érdekében a rendszer 5 sikertelen bejelentkezési kísérlet esetén 5 percig nem enged újabb bejelentkezési kísérletet tenni (erről közvetlenül nem történik külön hibajelzés, csak az általános hiba). A kizárás lejárta után, újra lehetséges a bejelentkezés. Ezt a viselkedést is az *ASP&#46;NET Identity Core* és *IdentityServer4* közösen beépítetten adják, mely könnyen átkonfigurálható.

### Jelszó változtatás

Az alkalmazás felhasználóinak van lehetősége a jelszavukat megváltoztatni, azonban ehhez szükségük van az eredeti jelszavukra, illetve egy olyan új jelszóra, mely a korábban említett követelményeknek megfelel. Az eredeti jelszó megkövetelése segít a bejelentkezve hagyott felhasználók fiókjainak védelmében.

### Szerepkörök kezelése

Az alkalmazásunk jelenleg 2 különböző szerepkört különböztet meg: alapszintű felhasználók, illetve *Admin*-ok.

Új fiók létrehozásakor egy alapszintű felhasználót kapunk. Alapszintű jogokkal végezhetők főbb létrehozási műveleteket (új *CAFF* feltöltése, hozzászólás, ...), illetve azok módosítását is abban az esetben, ha az adott felhasználó által lettek létrehozva.

*Admin* jogú felhasználókkal is végezhetőek az alapszintű műveletek, illetve további, minden erőforrásra vonatkozó módosítási műveletek is (minden *CAFF* módósítása és törlése, hozzászólások törlése, ...). Az Adminoknak továbbá van joga létező felhasználókat magasabb szerepkörre emelni.

Egy *Admin* jogú felhasználó létrejön a szerver első indulásakor, melynek belépési adatait megadhatjuk a szerver konfigurációs fájljában. Később ennek a fióknak a segítségével létrehozhatunk több *Admin* jogú felhasználót is.

A szerveren egy kérés beérkezésekor annak eldöntésére, hogy milyen szintű felhasználó indította azt, a bejelentkezéskor kiállított *Access Token*-ben található ```role``` claim szolgál, mely tartalmazza a felhasználó szerepköreit (esetünkben csak egy definiált *Admin* szerepkör van, ennek hiánya jelenti az alap szintű felhasználót, de ennek további bővítése könnyen lehetséges).

### Adatbázis Soft Delete és Auditálás

Az adatbázis táblák definiálása során van lehetőség *soft delete* és *auditálási* mezők hozzáadására, melyek segítségével jobban lehet követni, hogy mely entitásokkal mikor mi történt, illetve az esetlegesen véletlenül törölt adatok helyreállításában is komoly segítséget nyújthat. Jelenleg ezt alkalmazzuk a főbb tábláinkon: *Users*, *CaffItems*, *Comments*, ...

### Azure Blob Storage

Az alkalmazás jellegéből kifolyóan aránylag sok nagyobb fájlal kell dolgoznia és kiszolgálnia. Ezek saját adatbázisban történő tárolása és kiszolgálása hosszútávon nem egy jól skálázható megoldás. Ennek megoldására az ```Azure Blob Storage``` -ot használjuk. Amikor egy felhasználó feltölt egy új fájlt az alkalmazásunkba, azt továbbküldjük az *Azure Blob Storage*-ba, ahol annak adunk egy egyedi nevet (*UUID.kiterjesztés* formában, melyet el is tárolunk). Amikor az adott fájlra szüksége van egy felhasználónak, annak csak az *Url*-jét adjuk vissza (melyet meg tudunk mondani anélkül, hogy kifelé külön kérést indítanánk) mely segítségével le tudja tölteni azt. Az alkalmazásunk kétféle fájltípust különböztet meg:

* **Előnézeti kép**: Elérésük publikus a link birtokában, mivel a kliens ezeket a képeket sokat használja és jeleníti meg.

* **CAFF fájl**: Ezek elérése már nem lehetséges publikusan, csak egy, a backend által kiállított, rövid ideig érvényes *Url*-en. A hozzáférés ilyen szintű korlátozását az *[Azure SAS](https://docs.microsoft.com/hu-hu/azure/storage/common/storage-sas-overview) (Shared Access Signatures)* tokenek teszik lehetővé számunkra.

### Azure Key Vault

Az elkészült alkalmazás üzemeltetésekor a különböző titkos értékek eljuttatása és nyilvántartása mindig egy fontos szempont. Ezek kezelésére az ```Azure Key Vault``` -ot alkalmazzuk, melyben minden titkot létrehozhatunk, majd az azokhoz történő hozzáférést pontosan szabályozhatjuk. Ezen értékek tárolása történt ennek segítségével:

* *Database Connection String*
* *JWT Signature Certificate*
* *Azure Blob Storage Key*

### Azure App service

Az alkalmazásunk jelenleg egy ```Azure App Service``` -ben fut, melyen keresztül azt bárki elérheti. Az *Azure Key Vault*-ban tárolt értékek így könnyen biztosíthatók számára, mivel adhatunk direkt az alkalmazásnak hozzáférést. Továbbá az alkalmazás biztonságosan elérhető egy teljes értékű *https* kapcsolaton keresztül, melynek a tanúsítványáról az *Azure* gondoskodik, de saját tanúsítvány importálására is van lehetőség, ha szükséges.

### Parser intergrálás

A backend a parser-rel unmanaged memórián keresztül kommunikál. A feltöltött ```.caff``` fájlt bináris tömb formájában átadja a parser ```.so```-jának
a ```parseToJson()``` függvényt használva. A függvény visszatérési értéke egy json string, ami a ```CAFF``` fájl információit tartalmaza 
(```HEADER``` meg ```CREDITS``` blokk mezői, stb.) és a paraméterben átadott ```data``` tömböt feltölti a preview kép pixeleivel. A backend ebből előállítja a preview képet és feltölti azt a webshop oldalára. A ```parseToJson()``` isError boolean flag-e azt a célt szolgálja, hogy jelezze ha feldolgozás során valami hiba történt. Ilyenkor a függvény visszatérési értéke a parser által küldött hiba üzenet, amit a backend képes feldolgozni és továbbítani a frontend-nek.

## A frontend biztonsági funkciói

### Felhasználók kezelése
A frontend egyik fő feladata a felhasználók által beírt adatok validálása, ezért a formokon a gombok mindaddig letiltva maradnak, ameddig a form minden mezője nem lesz valid. A mezőkön különböző validációkat alkalmaztunk: kötelező, email formátum, elvárt jelszó formátum, stb. Ezzel sikerült minimalizálni a _400 - Bad request_ válaszok előfordulását.

Az oldal használatához bejelentkezés szükséges. A felhasználók biztonságos azonosítása érdekében az [angular-oauth2-oidc](https://www.npmjs.com/package/angular-oauth2-oidc) csomagot használtuk. A csomag használatával könnyen kezelhetővé vált a felhasználók azonosítása, bejelentkezett állapot megállapítása és a bejelentkezés utáni tokenkezelés: ha van érvényes token, akkor a felhasználó be van jelentkezve, ez a token sokáig megtartja az érvényességét. Amennyiben a token lejárt, és van egy _refreshToken_, akkor automatikusan megpróbálja az oauth beléptetni a felhasználót.

Az oldalt használó felhasználók vagy általános felhasználók, vagy admin jogosultságú felhasználók. Az adminok elérnek olyan felületeket, amiket az általános felhasználók nem. Annak érdekében, hogy csak bejelentkezett felhasználók érjék el az oldalakat, illetve az oldalakat csak megfelelő jogosultsággal lehessen elérni, egy _route guard_ került implementálása. A route guard megvizsgálja, hogy be van-e jelentkezve a felhasználó, amennyiben nincs, úgy átirányít a bejelentkezés felületre. Ha be van jelentkezve és a bejelentkező felületre próbál navigálni a felhasználó, akkor átirányítjuk a _CAFF lista_ oldalra. Ha be van jelentkezve a felhasználó és az admin felületeket próbálja elérni, de nem admin jogosultságú, úgy egy _error_ oldalra irányítjuk. Végezetül, ha az előző esetek egyike se áll fenn, akkor engedjük az adott oldal elérését.

Különböző funkciók szintén jogosultsághoz vannak kötve, pl.: felhasználónak admin jogosultság beállítása, (_users_) menü megjelenítése, stb. Annak meghatározása, hogy az ezekhez tartozó felületi elemek megjelennek-e, az oauth2 felhasználásával történik. Az ouath2 biztosít a felhasználóról egy profilt, mely tartalmazza a felhasználó szerepkörét.

### CAFF fájlok kezelése

Részletes nézetben szerkesztés, törlés

Az oldalt használók vagy általános felhasználók, vagy admin jogosultságú felhasználók lehetnek, azonban a caff file-ok törlésére csak az admin jogosult, illetve minden felhasználó törölheti a saját feltöltéseit. Ugyanez igaz a kommentekre is. Ezt a feltöltő/commentelő és a bejelentkezett felhasználó email címének ellenőrzésével tartatja be a felület. A file-okat bárki letöltheti.

Feltöltés:

Új CAFF feltöltésekor a kitöltendő form mezői validálásra kerülnek, és a feltöltést indító gomb mindaddig le van tiltva, ameddig minden mező nincs kitöltve (ugyanis mindegyik kötelezően kitöltendő). A CAFF file feltöltésekor az input mező csak .CAFF kiterjesztésű file-okat fogad el.

# CI-CD

A kódbázisunk folyamatos teszteléséhez, ellenőrzéséhez és publikálásához Azure Pipeline-okat használunk.
Mindhárom fő komponensünkhöz (```Backend```, ```Frontend``` és ```Parser```) elkészítettünk egy-egy pipeline-t.
A pipeline-okban található egy ```Build``` job, ami a forráskódban lévő fordítási hibák kiszürésére szolgál és lefuttatja a teszteket.
Az összes pipeline-ba be van építve egy ```SonarCloud``` job is, ami a forráskódon statikus analizist végez. Ha ezen a két job-on sikeresen átmegy a pipeline akkor a kimenetüket feltelepíti
a release szerverekre.

* Parser pipeline: [![Build Status](https://dev.azure.com/bodnarkevin/Caffly/_apis/build/status/Parser?branchName=master)](https://dev.azure.com/bodnarkevin/Caffly/_build/latest?definitionId=24&branchName=master)
* Frontend pipeline: [![Build Status](https://dev.azure.com/bodnarkevin/Caffly/_apis/build/status/Frontend?branchName=master)](https://dev.azure.com/bodnarkevin/Caffly/_build/latest?definitionId=26&branchName=master)
* Backend pipeline: [![Build Status](https://dev.azure.com/bodnarkevin/Caffly/_apis/build/status/Backend?branchName=master)](https://dev.azure.com/bodnarkevin/Caffly/_build/latest?definitionId=25&branchName=master)

# Swagger
A backend publikál egy swagger oldalt, ahol a végpontjai vannak felsololva. A végpontokat lenyitva információt ad azoknak paramétereiről és a válaszainak struktúrájáról. Lehetőség van a swagger oldalon kipróbálni az api hívásokat, a frontend telepítése nélkül. Ez megkönnyíti a frontend független fejlesztését a backendtől.

[Swagger oldal](https://api-caffly.azurewebsites.net/swagger)

# Tesztelés

## A Parser tesztelése

### Valgrind
A Parser teszteléséhez Valgrind tool-t használunk. Az Azure pipeline is be van kötve a tool, hogy folyamatosan tudjuk ellenőrizni a parser-t memória debug és memóriaszivárgás szempontból.

![image](https://user-images.githubusercontent.com/49301621/100526864-5cce1b00-31cd-11eb-977a-57161e55daf9.png)

### AFL
A Valgrind teszten kívül az AFL tool-t használtuk fuzz-olásra.

* AFL kimenete ```1.caff``` fájl bemenetre:
![image](https://user-images.githubusercontent.com/49301621/100551081-e2f66a00-327e-11eb-9a6c-4dcadbee07c4.png)

* AFL kimenete mind a három tesztelésre kapott caff fájlra (párhuzamos végrehajtással)
![MicrosoftTeams-image (3)](https://user-images.githubusercontent.com/49301621/101653704-e688ae80-3a3f-11eb-90e7-608b4d8032be.png)

## A backend tesztelése

A backend serviceinek legfontosabb metódusaihoz unit teszteket írtunk. A tesztek kimenete az alábbi képernyőképen látható.
![image](https://user-images.githubusercontent.com/37455584/100537742-448ce900-322b-11eb-93cb-f3bd33eec7b4.png)

## A frontend tesztelése

A frontend tesztelésére az Angular beépített teszt keretrendszerét, a Jasmine-t használtuk. Az elkészült tesztek lefutását az alábbi ábrán tekinthetjük meg:
![image](https://user-images.githubusercontent.com/37455584/100526672-72424580-31cb-11eb-9a8f-603403565551.png)
A frontend fejlesztése közben a bug-ok, security-hotspotok és code-smellek elkerülése érdekében folyamatosan figyeltük a GitHub repository-nkhoz kapcsolt SonarCloud rendszer kimenetét, és javítottuk az esetleges hibákat. 
A frontend tesztelésére kisebb hangsúlyt fektettünk, mint a backend, illetve a CAFF Parser tesztelésére, ugyanis a logika legnagyobb részének implementációja ezekben a komponensekben található. 


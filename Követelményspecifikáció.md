Szerzők:

Bakai István Bálint

Bodnár Kevin

Gonda-Nagy Anetta

Kozák Ágota Boglárka

Peterle István Soma

BUDAPEST, 2020

Feladatkiírás
=============

Általános leírás
----------------

A félév során egy open source alkalmazást kell elkészíteni csapatokban.
Egy olyan online áruházat kell készíteni, amiben egyedi formátumú
animált képeket lehet vásárolni. A szoftvernek a CAFF formátumot kell
támogatnia. A teljes rendszer kell, hogy tartalmazzon egy HTTP(S)
protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó
webes vagy mobil klienst.

Felhasznált formátumok:
-----------------------

-   CAFF fájlformátum

    -   tömörítés nélküli animációformátum

    -   CIFF képek tárolására alkalmas

    -   az animációhoz tartozó metaadatokat tárolja

-   CIFF fájlformátum

    -   tömörítés nélküli képformátum

    -   pixel információkat tartalmaz

    -   a képhez tartozó metaadatokat tárolja

Követelmények:
--------------

-   Funkcionalitás

    -   felhasználóknak kell tudni regisztrálni és belépni

    -   felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni,
        keresni

    -   felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni

    -   a rendszerben legyen adminisztrátor felhasználó, aki tud
        adatokat módosítani, törölni

-   Szerver oldali funkciókövetelmények

    -   CAFF feldolgozási képesség

    -   teljesítménymegfontolásokból C/C++ nyelven kell implementálni

    -   feladat: a CAFF fájlból egy előnézet generálása a webshopban
        megjelenítéshez

-   Kliens oldali követelmények

    -   vagy egy webes vagy iOS vagy Android implementáció

A szerver oldal megvalósításhoz a C/C++ nyelven (a CAFF feldolgozáshoz)
kívül a .NET platformot és a C\# nyelvet, a kliensoldalhoz pedig az
Angular-t választottuk.

Követelmények
=============

Funkcionális követelmények
--------------------------

Mivel a rendszernek többféle felhasználója (felhasználók,
adminisztrátorok) lesz, több felhasználási szcenárióra kell
felkészíteni. A legfontosabbakat az 1.ábra foglalja össze.

-   A felhasználók számára elérhető a hirdetés feladása, megvétele
    (letöltése), keresése és hozzászólás egy létező hirdetéshez.

-   Az adminisztrátorok feladata az adatok módosítása és törlése.

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/usecase1.png)

Biztonsági követelmények és célok
---------------------------------

A funkcionális követelmények ismeretében nagy vonalakban fel tudjuk
vázolni a rendszert és annak környezetét. Az online áruházat
felhasználók és adminisztrátorok használhatják. Működése során velük
kerülhet interakcióba a rendszer. Mivel a viselkedésüket nem tudjuk
szabályozni, ezért a velük történő interakció bizalmi kérdéseket vet
fel. Az ábrán ezt szaggatott piros vonallal jelezzük. A rendszer
működéséhez szükség lesz a felhasználók és adminisztrátorok adatainak
tárolására, valamint CAFF fájlok tárolására. A tárolt adatok között
kapcsolatot is kell létesíteni, össze kell tudni kötni, hogy melyik
felhasználó töltötte fel az adott CAFF fájlt.

Az online áruházat, mint szoftvert, a biztonsági követelményeit hat nagy
kategóriába sorolhatjuk: CIA és AAA. Az egyes kategóriákhoz alábbi
követelményeket határozhatjuk meg.

-   Bizalmasság (confidentiality)

    -   A felhasználók személyes adatait csak ők maguk, illetve az
        adminisztrátorok ismerhetik meg. AZ adminisztrátorok számára
        biztosítani kell a hozzáférést, mivel néhány hivatalos
        dokumentum összeállításához (pl. számla) szükség lehet rájuk.

    -   A felhasználók csak a saját maguk által feltöltött CAFF fájlt
        tudják szerkeszteni.

    -   AZ adminisztrátorok minden felhasználó CAFF fájlját tudják
        szerkeszteni. Egy online áruháznál szükség van arra, hogy
        lehessen kezelni az esetleges hamis hirdetéseket.

-   Integritás (integrity)

    -   A felhasználók csak a saját személyes adatait, illetve az
        általuk feltöltött hirdetéseket (CAFF fájlok) módosíthatják.

    -   Csak az adminisztrátorok jogosultak az összes hirdetés (CAFF
        fájl) módosításához.

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/dataflow_basic.png)

-   Elérhetőség (availability)

    -   Az adminisztrátorok bármikor törölhetnek hirdetéseket (CAFF
        fájlok).

-   Autentikáció (authentication)

    -   A felhasználók csak bejelentkezés után tudnak letölteni,
        feltölteni és hozzászólni egy hirdetéshez.

-   Autorizáció (authorization)

    -   A hirdetések menedzselése kötött tevékenység.

-   Auditálás (auditing)

    -   A felhasználói tevékenységeket naplózni kell.

A követelmények ismeretében meghatározhatjuk a megvalósítandó biztonsági
célokat. Ilyen cél például a biztonságos adattárolás, a naplózás, a
szerepkör alapú hozzáférés-védelem, valamint a felhasználói fiókok
menedzsmentje.

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/usecase2.png)

Threat assesment
----------------

Az *assetek* azonosításához iteratívan elemeztük a rendszer *use
case*-eit, figyelembe véve a biztonsági követelményeket. A veszélyek
megállapításához STRIDE keretrendszert használtuk fel.

### Assetek megállapítása

A Threat, Risk, Vulnerability Analysis során háromfajta *assetet*
különítünk el:

-   Fizikai assetek (pl. Hardver elemek)

-   Emberi assetek (felhasználók és operátorok)

-   Logikai assetek (adatok és információk tárolása és feldolgozása)

A rendszer ***felhasználói*** négyfajta use case-ben jelennek meg:
fájlok feltöltése, letöltése, keresése, megjegyzés hozzáfűzése. A
biztonsági követelmények kielégítéséhez felmerülő use case-ek:
bejelentkezés, regisztráció, hirdetés törlése, személyes adat vagy
hirdetés módosítása. A felhasználókhoz kapcsolódó use-case-eket a
következő ábra foglalja össze.

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/usecase_user.png)

Az ***adminisztrátorok*** számára biztosítanunk kell a következő
funkciókat:

-   A felhasználók személyes adatainak módosítása

-   Felhasználói fiókok törlése

-   Hirdetések törlése

-   Hirdetések adatainak módosítása

Mindezeken kívül az adminisztrátoroknak a rendszer használatához be kell
jelentkezniük. Az adminisztrátorok use-case-eit a következő ábra
foglalja össze:

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/usecase_admin.png)

Ezek alapján az emberi assetek a következők:

-   Felhasználó

-   Adminisztrátor

A rendszer üzemeltetéséhez szükséges fizikai assetek:

-   Szerverek, fizikai gépek, amin a szoftvereket futtathatjuk (Erre
    felhőszolgáltatást fogunk igénybe venni)

-   A távoli elérést biztosító hálózati eszközök (Felhőszolgáltatás)

A rendszer üzemeltetéséhez szükséges logikai assetek:

-   A távoli elérés biztosításához az alkalmazás felületét egy
    böngészőben jelenítjük meg

-   Autentikációt megvalósító komponens (a bejelentkezéshez)

-   Adatbázis (a felhasználói adatok, erre felhőszolgáltatást fogunk
    igénybe venni)

-   Adatbázis (a file-ok tárolására, erre felhőszolgáltatást fogunk
    igénybe venni)

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/dataflow_detailed.png)

### Támadó modell kidolgozása

A támadó modell kidolgozásához számba vettük az egyes *assetek*
potenciális gyengeségeit és a veszélyforrásokat. A veszélyforrások
rendszerezéséhez a STRIDE keretrendszert alkalmaztuk, melynek elemei a
következők:

-   Megszemélyesítés (*spoofing*)

-   Hamisítás (*tampering*)

-   Tevékenységek letagadása (*repudiation*)

-   Információ szivárgás (*information disclosure*)

-   Szolgáltatásmegtagadás (*denial of service*)

-   Jogosultsági szint emelése (*elevation of privilege*)

A támadó modell kidolgozásához először a rendszer *abuse case*-eit
(támadási szcenárióit) soroljuk fel:

####  Megszemélyesítés

-   A felhasználó, megpróbálja adminisztrátornak kiadni magát pl.
    Kitörölni más felhasználó hirdetését, módosítani személyes adatait.

-   Egy nem regisztrált felhasználó regisztrált felhasználónak adja ki
    magát és hirdetést hozz létre másnak a nevében.

-   Olyan megszemélyesítés is elképzelhető amikor a támadok egy
    valamelyik rendszer komponenst személyesítik meg. Például, ha az
    autentikációt külön fizikai szerveren valósítjuk meg, akkor hálózati
    kéréseket kell egymásnak küldenie a webszervernek és az
    autentikációs szervernek. Ha a támadok hozzáférnek a hálózathoz,
    akkor megszemélyesítik az egyik komponenst.

#### Hamisítás

-   Implementációs sérülékenységek kihasználásával megváltoztathatják a
    támadók a komponensek viselkedését.

-   A támadok jogtalanul megváltoztathatják az adatbázisban tárolt egyes
    felhasználók szerepköreit vagy hozzájuk tartozó hirdetéseket is
    hamisíthatják.

#### Tevékenységek letagadása

-   Megvesznek egy hirdetésben árult terméket anélkül, hogy az
    naplózásra kerülne, így kikerülik a fizetést.

-   A támadók törölni tudnak hirdetést, amit nem lehet visszaállítani
    mert nem volt rendesen naplózva.

#### Információ szivárgás

-   A támadók olyan bemeneteket adhatnak a rendszernek, amik memória
    szivárgást idézhetnek elő. Ha hozzáférnek a keletkező "core dump"
    bináris fájlhoz, akkor abból érzékeny információkat gyűjthetnek ki
    például a felhasználókhoz tartozó személyes adatokat.

#### Szolgáltatásmegtagadás

-   A támadók, ha hozzá férnek a hálózathoz, amit a komponensek
    használnak a kommunikációhoz akkor az egyes szerverek ellen
    indíthatnak egy *Ping of Death* támadást vagy SYN flooding-ot is
    alkalmazhatnak. Ezzel teljesen letudják terhelni a szervert.

#### Jogosultsági szint emelése

-   A felhasználóknak a jogosultsági szintjét felemelik a támadok az
    adminisztrátorok jogosultsági szintjére.

Szükséges biztonsági funkcionalitások
-------------------------------------

A szükséges biztonsági funkcionalitások listáját a biztonsági
követelmények és abuse case-ek elemzése alapján fogjuk felvenni.

Először is, a webshop használatához autentikációt kell megvalósítanunk.
A tervezett rendszerrel böngészőn keresztül léphetnek interakcióba a
felhasználók, ezért az autentikáció jelszó alapú lesz.

A rendszerhez hozzáférő személyekhez kétféle szerepkört tudunk
meghatározni: felhasználó és adminisztrátor. A személyekhez különböző
szerepkörök tartoznak, ezért először ellenőrizni kell, hogy jogosult-e a
személy egyes tevékenységekre. Ehhez egy szerep alapú autorizációs
mechanizmusra lesz szükségünk.

A felhasználók személyes adatait és autentikációhoz szükséges jelszót
védenünk kell szivárgás és illetéktelen hozzáférés ellen. A személyes
adatokat titkosítanunk kell tárolás és átvitel során, a jelszavakat
hasheléssel és sózással biztonságosan kell tárolnunk. A jelszó
megadásához egy jelszó policy-t adunk meg. A jelszónak legalább 8
karakter hosszúságúnak kell lennie, és tartalmaznia kell legalább egy
nagybetűt, kisbetűt és számot.

Architektúra tervek
===================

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

A rendszer viselkedése
----------------------

A rendszer viselkedésének tervezéséhez szekvencia diagramokat készítünk.

-   Regisztráció

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/regisztracio.png)

-   Bejelentkezés

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/bejelentkezes.png)

-   Kérés feldolgozható-e? (bejelentkezett felhasználó indította-e a kérést)

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/request.png)

A diagramok átláthatóságának érdekében a továbbiakban feltételezzük,
hogy a felhasználótól a webszerverhez érkező kérések után a webszerver
ellenőrzi, hogy bejelentkezett felhasználó küldte-e a kérést (ez
látható a fenti diagramon), így a továbbiakban ezt nem jelöljük. A
felhasználó által indított kéréseket a webszerver felé jelöljük, mert
fontosak a szekvencia diagramok érthetőségének szempontjából.

-   Felhasználói adatok lekérdezése

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/felhasznaloiadatok_lekerdezes.png)

-   Felhasználói adatok módosítása

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/felhasznaloiadatok_modositas.png)

-   Felhasználói fiók törlése

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/fioktorles2.png)

-   Hirdetés létrehozása

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/hirdetes_letrehozasa.png)

-   Hirdetés módosítása, törlése

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/hirdetes_modositas_es_torles.png)

-   Hirdetések listázása

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/hirdetes_listazas.png)

-   Hirdetés megtekintése

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/hirdetes_megtekintes.png)

-   Hirdetéshez megjegyzés fűzése

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/hirdetes_hozzaszolas.png)

-   CAFF fájl feltöltése

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/caff_fel.png)

-   CAFF fájl letöltése

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/caff_le.png)

-   Kijelentkezés

![Image](https://raw.githubusercontent.com/bodnarkevin/turningoffon-itsec-2020/master/docs/images/kijelentkezes_reszletes.png)

Tesztelési terv
===============

Funkcionalitás
--------------

Funkcionális követelmények ellenőrzésére unit teszteket fogunk írni,
amely során minél nagyobb kód lefedettségre fogunk törekedni.

Egyes funkciók implementálása után manuális tesztelést végez a csapat.

Biztonság
---------

Biztonsági követelmények teljesülésének ellenőrzésére statikus és
dinamikus vizsgálatot fogunk végezni. Statikus kód analízísre review-n
kívül, használni fogjuk a SonarCloud-ot, mely képes erőforrás
szivárgást, logikai hibákat, biztonsági sérülékenységeket ellenőrizni. A
natív komponens esetében dinamikus ellenőrzésre használni fogjuk a
Valgrind-ot, illetve AFL-t fuzzolásra.

Frontend oldalon követni fogjuk a keretrendszer (Angular) által ajánlott
"security guideline"-okat.
([[https://angular.io/guide/security]{.ul}](https://angular.io/guide/security)),
backenden pedig a .NET-es Microsoft secure coding guideline-okat
([[https://docs.microsoft.com/en-us/dotnet/standard/security/secure-coding-guidelines]{.ul}](https://docs.microsoft.com/en-us/dotnet/standard/security/secure-coding-guidelines)).

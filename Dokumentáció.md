# Natív parser
A hatékony adatfeldolgozás érdekében a CAFF fájlok feldolgozásáért felelős komponenst C++ nyelven készítettük el. Mivel a C++ nem menedzselt nyelv, ezért kiemelt figyelmet fordítottunk a memóriakezelésre. Ahol lehetett kerültük a dinamikus tárhelyfoglalást, továbbá pointerek helyett referenciákat alkalmazatunk. Annak érdekében, hogy az dinamikusan változó fájlméretekre felkészítsük a komponenst, C tömbök helyett a C++ nyelvben bevezetett `std::vector`-okat használtuk használtuk. A `CAFF` szabvány elég pontosan meghatározza, hogy az egyes értékek hány bájtot foglalnak, éppen ezért a C++ 11 óta elérhető fix hosszúságú `int8_t`, `int16_t` és `int64_t` típusokat használtuk annak megfelelően, hogy 1, 2 vagy 8 bájtos értékeket kell tárolni. Mindezek mellett természetesen többféle módon is tesztük a komponenst, a hibamentes futás garantálása érdekében.

## Google Test
Unit és integration tesztek írásához a `Google Test` keretrendszert használtuk, melyet `git submodule`-ként tettünk elérhetővé a reponkban.   
4 osztályhozt készültek tesztek, melyek a következők: 
- `CAFF`, 
- `CIFF`, 
- `ParseUtils`,
- `DateValidator`.

A `CAFF` és a `CIFF` osztályok esetében, mivel a publikus interfészük főleg a `byte` tömbként megadott `CAFF` és `CIFF` fájlok feldolgozására korlátozódik, ezért csak integrációs tesztek készültek, melyek során a mintaként kapott `CIFF` és `CAFF` fájlokon történik a tesztelés.

|![image](https://user-images.githubusercontent.com/43246998/205458056-86a3a3b1-bdf7-4310-8370-1ee44745aef8.png)|
|:--:|
|`CAFF` tesztek futtatása|

|![image](https://user-images.githubusercontent.com/43246998/205458233-d7c26a26-d569-48aa-832c-2e79aac08f06.png)|
|:--:|
|`CIFF` tesztek futtatása|

A `ParseUtils` osztály tesztjeiben főleg azon van a hangsúly, hogy a kapott endianess-nek megfelelően történik a bájtok beolvasása.

|![image](https://user-images.githubusercontent.com/43246998/205458310-b6d131a5-47ac-4785-b9ba-40c38b199de0.png)|
|:--:|
|`ParseUtils` tesztek futtatása|

Végezetül pedig a `DateValidator` esetén különböző, problémás és helyes dátumok tesztelése hajtódik végre. Nem fogadjuk el például a jövőbeli dátumokat, mint a `CAFF` fájl keletkezési ideje. De mivel a szabvány szerint a `CAFF` a `GIF` alternatívája lett volna, ezért az is invalid dátumnak számít, ha sokkal a `GIF` megjelenése előtti dátumot adnak meg. (Jelen esetben 1980 előttit.) Arra is figyeltünk temészetesen, hogy szökőév esetén a február 29 napos, és, hogy bizonyos hónapok csak 30 napból állnak. A további szélsőséges esetek validációját az `std::get_time` metódusra bíztuk.

|![image](https://user-images.githubusercontent.com/43246998/205458371-8f6c1de8-69e8-4246-8021-47b4eb557870.png)|
|:--:|
|`DateValidator` tesztek futtatása|

## Sonarlint
Statikus kódelemzőnek a kiváló IDE támogatással rendelkező `SonarLint` plugint haszáltuk, mint a többi komponensnél is. A fejlesztés során igyekezetünk az összes figyelmeztetést a javasoltak szerint kijavítani, de volt pár, melynek nem éreztük szükségét, ilyen volt a specifikus exception-ök használata az `std::runtime_exception` helyett. Mivel ennek a komponensnek a komplexitása nem túl nagy, ezért nem éreztük szükségét a specifikus exception osztályok használatának. A másik `SonarLint` javaslat, amit figyelmen kívül hagytunk, az a `reinterpret_cast` használatának kerülése volt. Ennek egyszerű oka volt, ugyanis a helyette javasolt `std::bit_cast` csak C++ 20-tól érhető el, és a mi alkalmazásunk a C++ 14-es verziójára épül.
|![image](https://user-images.githubusercontent.com/43246998/205458683-c8291dfa-b800-4cf1-9f69-93692887a149.png)|
|:--:|
|`SonarLint` futtatása (a fentebb említett javaslatok kivételével)|

## AFL és Valgrind
A komponens dinamikus teszteléséhez az `AFL` fuzzert használtuk, és az esetleges crashek vizsgálatához pedig a `CLion` beépített `Valgrind` pluginjét. Az `AFL` eszköz nagyon hasznosnak bizonyult, hiszen több kisebb hibát is sikerült a segítségével detektálni. Egyedül a kis `CAFF` fájl generálását kellett megoldani, hogy a fuzzying hatékonyabb legyen, több esetet le tudjon fedni. Utóbbi érdekében nem csak 1 szálon futtatuk az `AFL`-t, az alapértelmezett master mellé, további slave folyamatokat is indítottunk. A master determinisztikus ellenőrzése mellett, így random eseteket is ki tudtunk próbálni.
| ![image](https://user-images.githubusercontent.com/43246998/205459067-5e93e0d2-639b-47ca-91fa-9f6b8811716d.png) | ![image](https://user-images.githubusercontent.com/43246998/205459076-3c041468-00ef-4f68-b6f5-0bc7a17df4c8.png) |
|--|--|
|![image](https://user-images.githubusercontent.com/43246998/205459092-e03cc145-4fff-4e4c-9d66-da2a4c801b12.png)|![image](https://user-images.githubusercontent.com/43246998/205459102-d39aa788-9432-44a0-97e9-ea747dbd3f72.png)|
|![image](https://user-images.githubusercontent.com/43246998/205459115-b9e96f5e-2da8-403f-b621-947d9499d7f7.png)|![image](https://user-images.githubusercontent.com/43246998/205459120-8b406d9a-fc9c-4726-b516-1f968a7de8a7.png)|
|![image](https://user-images.githubusercontent.com/43246998/205459125-3e2050e0-a696-44db-9018-46bd74418e9a.png)||
|AFL master és slave folyamatok eredménye||

# Backend

## Statikus kód analízis
A Visual Studio beépítetten is elég sok ellenőrzés végez a kódon, és a főbb codesmell-eket és hibákat könnyen felderíti. Ezenfelül a ReSharper segítségével javítottunk még hibákat a kódban. Végül pedig SonarQube-al elemeztük a kódot. A SonarQube semmilyen hibát és vulnerability-t nem talált, csak Code Smell-eket, amelyek nagyrészét ki is javítottuk.
|![image](https://user-images.githubusercontent.com/51616091/205464948-4228e64a-ce7b-47cd-b47c-c78545c9ca44.png)|
|:--:|
|`SonarQube` futtatása |

## Integrációs tesztelés
Az Backendhez írtunk integrációs teszteket is, amelyek az endpointokat tesztelik különböző bemenetekkel, hangsúlyt fektetve az autorizáció és az autentikáció helyességére. A teszteket egy külön projektbe szerveztük `BackendTest` néven. Keretrendszernek az xUnit-ot használtuk.
|![image](https://user-images.githubusercontent.com/51616091/205509931-de0e14dd-7ea8-4d15-a556-947a1a815f8b.png)|
|:--:|
|Kód lefedettség|

|![image](https://user-images.githubusercontent.com/51616091/205510341-2ce859ab-80c9-4195-a545-39ac5357b4b4.png)|
|:--:|
|Tesztek lefutása|

## Autentikáció - Autorizáció

A Backenden az összes endpoint 2 kivételével (login/register) csak autentikált felhasználók számára érhető el. Az autentikációhóz JWT tokent használunk. Megfelelő email cím és jelszó megadásával a login endpoint visszaad a felhasználónak egy tokent, amely segítségével 30 percig hozzáférhet az endpointokhoz. Vannak endpointok, amelyek pedig csak Admin szerepkörrel rendelkező felhasználóknak érhetőek el.

## Auditálás

A fontosabb tevékenységeket naplózza a rendszer és adatbázisba menti, így bármikor visszanézhető, ha szükséges.

## API

Az endpointok információit Swagger segítségével publikáljuk.


# Frontend
Az Android alkalmazás elkészítése során a backend-en megvalósított funkciókat használtuk, ezeken felül semmilyen komoly logikát nem valósítottunk meg frontend oldalon, így végeredményben arra jutottunk, hogy a funkcionalitást legfőképpen csak a backend esetén érdemes tesztelni.

Ami felmerült a frontend tesztelésének kapcsán, hogy a biztonság ellenőrzése végett azt tesztelhetnénk, hogy csak azon felhasználók tudják használni az alkalmazás funkcióit, akik sikeresen beléptek, még nem regisztrált felhasználók nem tudnak belépni. Azonban végül ezt a tesztet pont a biztonság érdekében nem írtuk meg, hiszen ebben az esetben egy regisztrált felhasználó e-mail címét és a hozzá tartozó jelszót bele kellene írnunk a funkció teszteléséhez, amihez így könnyen hozzáférhet bárki az Android alkalmazásból generált APK fájlt visszafejtve.

Végeredményben tehát hosszas egyeztetés során arra jutottunk, hogy a frontend tesztelésére nincs szükség, amennyiben a natív parser és a backend tesztelésre kerül. 

## Statikus kód analízis
Statikus analízist a frontend írása közben is használtunk a kódminőség javítása érdekében. Az Android Studio beépített ellenőrzőjét és a `SonarLint` plugint használtuk. Ezek az eszközök hasznosak voltak az általános kódminőség növelésére (nem használt importok, változók jelzése), Kotlin nyelvi sajátosságainak betartatására (ne maradjanak redundáns pontosvesszők), a Kotlin coroutine-ok helyes használatára (liveData, ViewModelScope és LifecycleScope, Dispatchers) és az Android specifikus fájlok (layoutok, Manifest) ellenőrzésére.

## Automatikus API kliens generálás

A backend által generált swagger leírás alapján, az OpenAPITools segítéségével generáljuk le az android alkalmazásban a modelleket és az API hívásokhoz szükséges kódot.
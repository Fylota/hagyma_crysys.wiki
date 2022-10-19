## Követelmények

A funkcionális követelmények felhasználásával meghatároztuk a rendszer egyes szereplőinek lehetséges tevékenységeit. A felhasználói szcenáriókat use case diagram formájában dokumentáltuk.

### Funkcionális követelmények
A rendzser funkcionális követelményei az alábbiak:

* felhasználóknak kell tudni regisztrálni és belépni
* felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
* felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
* a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni

A fenti követelmények alapján az 1.ábrával dokumentáltuk a felhasználói szcenáriókat:

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Use_Case.svg">
</p>
<p align = "center">
1. ábra - Use case diagram
</p>

### Szerver oldali funkciókövetelmények
* Szervernek fel kell tudnia dolgozni CAFF formátumú fájlokat
* A CAFF fájl feldolgozó komponenst teljesítménymegfontolásokból C/C++ nyelven kell implementálni
* A szervernek tudnia kell előnézetet generálni CAFF fájlból a webshopban megjelenítéshez

### Kliens oldali követelmények
* A klienst vagy egy webes vagy iOS vagy Android platformon kell implementálni

### Biztonsági követelmények és célok

A funkcionális követelmények ismeretében nagy vonalakban felvázoltuk a rendszert és annak környezetét, amely az alábbi ábrán látható:

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/System_design.png">
</p>
<p align = "center">
2. ábra - Rendszer terv (System design)
</p>

* Bizalmasság (confidentiality)

  * A felhasználók személyes adatait csak ők maguk és az adminisztrátorok ismerhetik meg és módosíthatják, illetve törölhetik a felhasználót. 
  * A felhasználók csak a saját nevükben tölthetnek fel CAFF fájlokat és csak az általuk feltöltötteket törölhetik. 
  * A felhasználók minden a webshopba feltöltött képhez fűzhetnek megjegyzéseket és azok között mind kereshetnek. A megjegyzéseket minden regisztrált felhasználó láthatja. 
  * Az adminisztrátorok minden fájlt és megjegyzést törölhetnek. 

* Integritás (integrity)

  * A felhasználók csak a saját személyes adataikat módosíthatják. 
  * A felhasználók csak a saját feltöltött CAFF fájljaikat törölhetik. 
  * Adatokat módosítani és törölni csak az adminisztrátor tud. 

* Elérhetőség (availability)

  * A bejelentkezett felhasználó számára bármikor elérhető az online áruház. 
  * A felhasználók bármikor regisztrálhatnak. 

* Autentikáció (authentication)

  * A felhasználók csak bejelentkezve használhatják az online áruházat. 
  * A felhasználói fiókot a felhasználó regisztrációval hozhatja létre. 

* Autorizáció (authorization)

  * Adatokat módosítani és törölni csak az adminisztrátor tud. 
  * Fájlokat keresni, letölteni és feltölteni csak bejelentkezett felhasználók tudnak. 

* Auditálás (auditing)

  * A felhasználók tevékenységét naplózni kell. 

### Threat assesment

A threat assessment folyamata alatt két tevékenységet végeztünk el: megállapítottuk az asseteket a rendszer use case-e alapján figyelembe véve a biztonsági követelményeket, illetve azonosítottunk potenciális veszélyeket a STRIDE keretrendszer segítségével.

#### Assetek megállapítása

Egyesével iteratívan elemeztük az egyes use-case-eket, hogy megállapítsuk a rendszer assetjeit. Threat, Risk, Vulnerability Analysis során az alábbi asseteket állapítottuk meg:

* fizikai assetek: szerver 
* emberi assetek: felhasználók és adminisztrátorok 
* logikai assetek: CAFF fájlok, felhasználók személyes adatai, fájlokhoz fűzött megjegyzések 

Alapvetően fentebb az 1. ábra dokumentálja a felhasználók fejhasználási szcenárióit, viszont biztonsági követelmények kielégítése érdekében ki kell egészíteni a uce-case diagrammot. Az új diagrammot a 3. ábra mutatja. A regisztráción kívül az összes szcenárióhoz megköveteltük, hogy a aktor (legyen az sima felhasználó vagy admin) legyen bejelentkezve a rendszerbe. 
<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Sec_Use_Case.svg">
</p>
<p align = "center">
3. ábra - Biztonsági use case diagram (Security use case diagram)
</p>

A fenti diagrammon is látható, hogy az első aktor a felhasználó. A felhasználóknak regisztrálniuk kell tudni, mert később minden tevékenységhez be kell jelentkezni, ezért hogy a regisztrációs adatokat (de nem csak azokat)  letároljuk egy adatábzisra van szükség. Mivel az összes többi tevékenység bejelentkezéshez kötött, ezért  szükség van egy authentikációs komponensre, melynek a bejelentkeztetéshez szüksége van felhasználói adatokra, amelyek az előbb említett adatbázisban vannak eltárolva. A felhasználó részére biztosítani kell, hogy CAFF fájlokat tudjon keresni, feltölteni, letölteni és hozzájuk megjegyzéseket fűzni, ehhez szükség van arra hogy a CAFF fájlokat is eltároljuk, tehát szükség van még egy adatbázisra, amelyben a CAFF fájlokat tároljuk. A CAFF fájlok eléréséhez hozzáférés szükséges, hogy biztosítsuk, hogy csak a rá jogosultak érjék el a CAFF fájlokat, bevezettünk egy hozzáférésvédelmi komponenst. Alapvetően csak regisztrált felhasználóknak csak korlátolt hozzáférése van egy-egy CAFF fájlhoz. Egy fájlhoz egy felhasználónak akkor van korlátlan hozzáférése, ha ő a tulajdonosa vagy ha a felhasználó egy admin. A felhasználóknak egy CAFF fájl letöltéséhez először azt ki kell fizetniük, a fizetés lebonyolítához egy fizetés kezelő komponenst használunk. Miután a felhasználó fizetett a CAFF fájlért, a hozzáférés védelmi komponens engedélyezi a fájl letöltését. Amikor a felhasználó feltölt egy CAFF fájlt, azt először a rendszer feldolgozza (például előnézetet generál belőle), így szükség van egy CAFF feldolgozóra is. Az asseteket összefoglaló adatfolyam diagrammot a 4. ábra mutatja. 

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Data_flow_chart.svg">
</p>
<p align = "center">
4. ábra - Adatfolyam ábra (Data flow chart)
</p>

Az adminok a rendszer másik aktorjai, nekünk is megvan minden lehetőségük, amik egy fejhasználónak, de ők még tudnak adatot törölni és adatot módosítani is. Alapvetően nekik is pontosan ugyan ott van a rendszerbe a belépési pontjuk, mint a felhasználóknak, ezért az ő adatfolyam adatfolyam diagramjuk többnyire ugyan úgy néz ki, mint a felhasználók esetében. Az adatolyam diagrammot az 5. ábra mutatja.

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Data_flow_chart_with_Admin.svg">
</p>
<p align = "center">
5. ábra - Adatfolyam ábra az adminisztrátorral (Data flow chart with admin)
</p>

#### Támadó modell kidolgozása
STRIDE keretrendszer használata 

* Megszemélyesítés (spoofing) 
* Hamisítás (tampering) 
* Tevékenységek letagadása (repudiation) 
* Információ szivárgás (information disclosure) 
* Szolgáltatás-megtagadás (denial of service) 
* Jogosultsági szint emelése (elevation of privilege) 

#### Támadási szcenáriók (Abuse cases) 

* Felhasználó megpróbálja másik felhasználó személyes adatait megtekinteni. 
* Felhasználó megpróbálja másik felhasználó személyes adatait módosítani. 
* Felhasználó próbálja más felhasználók által feltöltött CAFF képeket törölni. 
* Felhasználó próbálja más felhasználók által írt megjegyzéseket módosítani, törölni. 
* Felhasználó más nevében próbál CAFF fájlt feltölteni. 
* Felhasználó megpróbál admin jogosultságot adni magának. 
* Felhasználó megpróbálja törölni a naplózott tevékenységeit. 

### Szükséges biztonsági funkcionalitások 

* Szerep alapú autorizációs mechanizmus 
* Tevékenységek naplózása, kiemelt figyelemmel az adminisztrátorra, mivel tevékenységük nincs korlátozva. 
* Személyes adatok titkosítása 
* Jelszavak biztonságos tárolása 
* Jelszó policy a felhasználói fiókokhoz 



## Architektúra tervek

### A rendszer struktúrája
<p align = "center">
<img name = "component_diagram" src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Component_diagram.svg">
</p>
<p align = "center">
6. ábra - Komponens diagram (Component diagram)
</p>

A rendszer strutúrája a [6. ábrán](#component_diagram) látható. A felhasználók számmára 11 interfész érhető el:
- `Regisztráció`: Ezen keresztül tudnak a rendszer felhasználói saját fiókot létrehozni maugnak.
- `Bejelenetkezés`: A felhasználók és az admin ezen az interfészen keresztül tud bejelentkezni a rendszerbe.
- `Személyes adat módosítása`: Ezen az interfészen keresztül van lehetősége a felhasználóknak módosítani a saját adataikat, és az admin pedig ezen keresztül tudja módosítani az összes felhasználó adatát.
- `Személyes adat tötlése`: Ezen az interfészen keresztül van lehetősége az adminnak törölni a felhasználókat.
- `Személyes adatok lekérdezése`: A rendszer felhasználói ezen keresztül érhetik el a saját tárolt adataikat.
- `CAFF fájl vásárlása`: A felhasználók ezen keresztül tudnak vásárlást kezdeményezni a rendszeren belül, mely sikeres kimenetle után elérhetővé válik számukra az az adott CAFF fájl.
- `CAFF fájl letöltése`: Ez az interfész biztosítja a rendszer használóinak a megvásárolt tartalmak letöltését.
- `CAFF fájl feltöltése`: A felhasználók ezen keresztül tudják feltölteni a saját CAFF fájljaikat, melyeket a többi felhasználó megvásárolhat.
- `CAFF fájl keresés`: Ezen az interfészen keresztül tudják a felhasználók elérni a rendszer által tárolt CAFF fájlokat.
- `CAFF fájl törlése`: A CAFF fájlok tulajdonosai, vagy az admin felhasználó ezen keresztül tudnak törtlést kezdeményezni.
- `Kommentek kezelése`: Ez az interfész felel a feltöltött CAFF fájlok kommentelésének biztosításáért. A felhasználók írhatnak kommenteket az egyes fájlokhoz, és módosíthatják vagy törölhetik a saját kommentjeiket.

Mind a `CAFF fájlkezelő`, mind a `Fizetés kezelő` logikai komponens esetében szükség van az aktuális felhasználó szerepkörének, és azonosítójának lekérdezésére. Az ehhez szükséges interfészt a `Felhasználói adatkezelőnek` kell biztosítania. Továbbá a `CAFF fájlkezelőnek` szüksége van egy olyan interfészre, mely keresztül validálhatja, és feldolgozhatja a felhasználó által feltöltött/lekért CAFF fájlokat. Ezt az interfészt a `CAFF feldolgozó` logikai komponens valósítja meg. A [7. ábrán](#sec_component_diagram) UMLSec segítségével meg lett határozva, hogy a rendszernek milyen biztosnági követelményeknek kell megfelelnie. Biztonsági szempontból kritikus komponenseknek minősülnek a `Felhasználói adatbázis`, a `Napló` és a `CAFF adatbázis`. Kommentekben pedig látható, hogy milyen erőforrások védelmét kell biztosítania a velük kommunikáló komponenseknek.

<p align = "center">
<img name = "sec_component_diagram" src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Sec_component_diagram.svg">
</p>
<p align = "center">
7. ábra - Biztonsági komponens diagram (Security component diagram)
</p>

### A rendszer viselkedése
<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_register/Register.svg">
</p>
<p align = "center">
8. ábra - Regisztrálás
</p>

***

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_login/LogIn.svg">
</p>
<p align = "center">
9. ábra - Bejelentkezés
</p>

***

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_download/Download.svg">
</p>
<p align = "center">
10. ábra - CAFF fájl letöltése
</p>

***

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_buy/Buy.svg">
</p>
<p align = "center">
11. ábra - Vásárlás/Fizetés
</p>

***

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_upload/Upload.svg">
</p>
<p align = "center">
12. ábra - CAFF fájl feltöltése
</p>

***

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_viewData/ViewData.svg">
</p>
<p align = "center">
13. ábra - CAFF adatainak megtekintése
</p>

***

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_delete/Delete.svg">
</p>
<p align = "center">
14. ábra - CAFF fájl törlése
</p>

***

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_admin_delete/AdminDelete.svg">
</p>
<p align = "center">
15. ábra - CAFF adat törlése az adminisztrátor által
</p>

***

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_admin_modify/AdminModify.svg">
</p>
<p align = "center">
16. ábra - Adatok módosítása az adminisztrátor által
</p>

## Technológiák
- backend oldal: .NET C#, C++ (CAFF parser)
- kliens oldal: mobil - Android

## Tesztelési terv

### Célok (objective)
Főbb céljaink a tesztelés során a következők:
* Funkciók helyes működésének biztosítása 
* Biztonság biztosítása 
* UI tesztelése 

### Funkcionális tesztelés
* Keresés a képek között
* Kommentek írása
* Regisztráció működése
* Fájlfeltöltés/letöltés
* Fizetés végrehajtásának működése
* CAFF fájlok feldolgozásának működése

### Biztonsági tesztelés
* Felhasználói jogosultságok tesztelése (ki töltheti le az adott képet, ki törölheti stb.)
* Adminisztrátori jogosultságok tesztelése
* Natív CAFF parser dinamikus tesztelése
* Coding standard kiválasztva
   - C# esetén a Visual Studio beépített coding standard-jét alkalmazzuk
   - Android esetén az Android Studio beépített coding standard-jét alkalmazzuk
   - C++ esetén a Microsoft-os coding standard-t alkalmazzuk
* Coding standard betartásához statikus elemző
   - A használt fejlesztői környezetek figyelni fognak erre (Visual Studio, Android Studio, CLion)

### Módszerek
1. Statikus analízis: 
   * Sonar Lint integrálva IDE-be. Ezzel valós idejű visszajelzést kapunk a kódminőségről. Egyszerre több különböző coding standard betartását segítik elő Sonar Lint szabályai: cert, misra, cwe, sans, owasp stb.
   * Code review: 
      - Manuális code review GitHub-on pull request során. 
2. Natív CAFF parser dinamikus tesztelése:
   * Unit tesztek CIFF parsolására
   * Integration tesztek CAFF fájlok parsolására.
3. Dinamikus analízis:
   * Fuzzing
4. Native memory analysis:
   * Valgrind


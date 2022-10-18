Az első fázis során a tervezésen van a hangsúly. Ebben a részben a rendszer architektúraterveit kell elkészíteni. A beadáskor az SDL folyamat requirements és design fázisaihoz tartozó dokumentumokat, valamint egy tesztelési tervet kell leadni. Ezeket az anyagokat a projekt wiki oldalán kell elkészíteni. (A beadás a wiki git commit.)

- [gyak doksi](https://edu.vik.bme.hu/pluginfile.php/350378/mod_resource/content/1/01-SecureCoding-gyak.pdf)
- [crysys](https://www.crysys.hu/education/VIHIMA06)
- [diagram szerkesztő](https://app.diagrams.net/)

## Követelmények

A funkcionális követelmények felhasználásával meghatároztuk a rendszer egyes szereplőinek lehetséges tevékenységeit. A felhasználói szcenáriókat use case diagram formájában dokumentáltuk.

### Funkcionális követelmények
A rendzser funkcionális követelményei az alábbiak:

* felhasználóknak kell tudni regisztrálni és belépni
* felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
* felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
* a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni

A fenti követelmények alapján az alábbi use case diagrammal dokumentáltuk a felhasználói szcenáriókat:

[[https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Use_Case.svg]]

### Szerver oldali funkciókövetelmények
* Szervernek fel kell tudnia dolgozni CAFF formátumú fájlokat
* A CAFF fájl feldolgozó komponenst teljesítménymegfontolásokból C/C++ nyelven kell implementálni
* A szervernek tudnia kell előnézetet generálni CAFF fájlból a webshopban megjelenítéshez

### Kliens oldali követelmények
* A klienst vagy egy webes vagy iOS vagy Android platformon kell implementálni

### Biztonsági követelmények és célok

A funkcionális követelmények ismeretében nagy vonalakban felvázoltuk a rendszert és annak környezetét, amely az alábbi ábrán látható:

[[https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/System_design.png]]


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

[[https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Sec_Use_Case.svg]]


### Threat assesment

A threat assessment folyamata alatt két tevékenységet végeztünk el: megállapítottuk az asseteket a rendszer use case-e alapján figyelembe véve a biztonsági követelményeket, illetve azonosítottunk potenciális veszélyeket a STRIDE keretrendszer segítségével.

#### Assetek megállapítása

* fizikai assetek: szerver 
* emberi assetek: felhasználók és adminisztrátorok 
* logikai assetek: CAFF fájlok, felhasználók személyes adatai, fájlokhoz fűzött megjegyzések 

[[https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Data_flow_chart.svg]]
[[https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Data_flow_chart_with_Admin.svg]]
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
![Component diagram](https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Component_diagram.svg)
![Component diagram with UMLSec extension](https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Sec_component_diagram.svg)
### A rendszer viselkedése

## Technológiák
- backend oldal: .NET C#
- kliens oldal: mobil - Android

## Tesztelési terv

### Célok (objective)
Főbb céljaink a tesztelés során a következők:
* Funkciók helyes működésének biztosítása 
* Biztonság biztosítása 
* UI tesztelése 

### Scope
A tesztelés scope-ját a tesztelendő rész határozza meg
* Componenet/Unit
* Integration
* System

### Funkcionális tesztelés
* Keresés a képek között
* Kommentek írása
* Regisztráció működése
* Féjlfeltöltés/letöltés
* Fizetés végrehajtásának működése
* CAFF fájlok feldolgozásának működése

### Biztonsági tesztelés
* Felhasználói jogosultságok tesztelése (ki töltheti le az adott képet, ki törölheti stb.)
* Adminisztrátori jogosultságok tesztelése
* Natív CAFF parser dinamikus tesztelése
* Coding standard kiválasztva
* Coding standard betartásához statikus elemző

### Módszerek
1. Statikus analízis: 
   * Sonar Lint integrálva IDE-be. Ezzel valós idejű visszajelzést kapunk a kódminőségről. 
   * Code review: 
      - Manuális code review GitHub-on pull request esetén. 
2. Dinamikus analízis:
   * Fuzzing
3. Native memory analysis:
   * Valgrind

[Fundamentals of testing Android apps  |  Android Developers](https://developer.android.com/training/testing/fundamentals)


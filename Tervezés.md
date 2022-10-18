## Követelmények

A funkcionális követelmények felhasználásával meghatároztuk a rendszer egyes szereplőinek lehetséges tevékenységeit. A felhasználói szcenáriókat use case diagram formájában dokumentáltuk.

### Funkcionális követelmények
A rendzser funkcionális követelményei az alábbiak:

* felhasználóknak kell tudni regisztrálni és belépni
* felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
* felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
* a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni

A fenti követelmények alapján az alábbi use case diagrammal dokumentáltuk a felhasználói szcenáriókat:

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Use_Case.svg">
</p>
<p align = "center">
Fig.1 - Use case diagram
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
Fig.2 - System design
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

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Sec_Use_Case.svg">
</p>
<p align = "center">
Fig.3 - Security use case diagram
</p>

### Threat assesment

A threat assessment folyamata alatt két tevékenységet végeztünk el: megállapítottuk az asseteket a rendszer use case-e alapján figyelembe véve a biztonsági követelményeket, illetve azonosítottunk potenciális veszélyeket a STRIDE keretrendszer segítségével.

#### Assetek megállapítása

* fizikai assetek: szerver 
* emberi assetek: felhasználók és adminisztrátorok 
* logikai assetek: CAFF fájlok, felhasználók személyes adatai, fájlokhoz fűzött megjegyzések 

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Data_flow_chart.svg">
</p>
<p align = "center">
Fig.4 - Data flow chart
</p>

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Data_flow_chart_with_Admin.svg">
</p>
<p align = "center">
Fig.5 - Data flow chart with admin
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
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Component_diagram.svg">
</p>
<p align = "center">
Fig.6 - Component diagram
</p>

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Sec_component_diagram.svg">
</p>
<p align = "center">
Fig.7 - Security component diagram
</p>

### A rendszer viselkedése
<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_register/Register.svg">
</p>
<p align = "center">
Fig.8 - Sequence diagram
</p>

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_login/LogIn.svg">
</p>
<p align = "center">
Fig.9 - Sequence diagram
</p>

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_download/Download.svg">
</p>
<p align = "center">
Fig.10 - Sequence diagram
</p>

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_buy/Buy.svg">
</p>
<p align = "center">
Fig.11 - Sequence diagram
</p>

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_upload/Upload.svg">
</p>
<p align = "center">
Fig.12 - Sequence diagram
</p>

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_viewData/ViewData.svg">
</p>
<p align = "center">
Fig.13 - Sequence diagram
</p>

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_delete/Delete.svg">
</p>
<p align = "center">
Fig.14 - Sequence diagram
</p>

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_admin_delete/AdminDelete.svg">
</p>
<p align = "center">
Fig.15 - Sequence diagram
</p>

<p align = "center">
<img src = "https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/sequence_admin_modify/AdminModify.svg">
</p>
<p align = "center">
Fig.16 - Sequence diagram
</p>

## Technológiák
- backend oldal: .NET C#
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


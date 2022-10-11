Az első fázis során a tervezésen van a hangsúly. Ebben a részben a rendszer architektúraterveit kell elkészíteni. A beadáskor az SDL folyamat requirements és design fázisaihoz tartozó dokumentumokat, valamint egy tesztelési tervet kell leadni. Ezeket az anyagokat a projekt wiki oldalán kell elkészíteni. (A beadás a wiki git commit.)

- [gyak doksi](https://edu.vik.bme.hu/pluginfile.php/350378/mod_resource/content/1/01-SecureCoding-gyak.pdf)
- [crysys](https://www.crysys.hu/education/VIHIMA06)
- [diagram szerkesztő](https://app.diagrams.net/)

## Követelmények
### Funkcionális követelmények
* felhasználóknak kell tudni regisztrálni és belépni
* felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
* felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
* a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni

[[https://github.com/Fylota/hagyma_crysys/blob/main/Pictures/Use_Case.svg]]

### Szerver oldali funkciókövetelmények
* Szervernek fel kell tudnia dolgozni CAFF formátumú fájlokat
* A CAFF fájl feldolgozó komponenst teljesítménymegfontolásokból C/C++ nyelven kell implementálni
* A szervernek tudnia kell előnézetet generálni CAFF fájlból a webshopban megjelenítéshez

### Kliens oldali követelmények
* A klienst vagy egy webes vagy iOS vagy Android platformon kell implementálni

### Biztonsági követelmények és célok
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
## Assetek megállapítása

## Architektúra
- strukt
- vis

## Technológiák
- backend oldal: .NET C#
- kliens oldal: mobil - Android

## Tesztelési terv

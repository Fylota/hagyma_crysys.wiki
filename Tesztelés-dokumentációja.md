# Natív parser

# Backend

# Frontend
Az Android alkalmazás elkészítése során a backend-en megvalósított funkciókat használtuk, ezeken felül semmilyen komoly logikát nem valósítottunk meg frontend oldalon, így végeredményben arra jutottunk, hogy a funkcionalitást legfőképpen csak a backend esetén érdemes tesztelni.

Ami felmerült a frontend tesztelésének kapcsán, hogy a biztonság ellenőrzése végett azt tesztelhetnénk, hogy csak azon felhasználók tudják használni az alkalmazás funkcióit, akik sikeresen beléptek, még nem regisztrált felhasználók nem tudnak belépni. Azonban végül ezt a tesztet pont a biztonság érdekében nem írtuk meg, hiszen ebben az esetben egy regisztrált felhasználó e-mail címét és a hozzá tartozó jelszót bele kellene írnunk a funkció teszteléséhez, amihez így könnyen hozzáférhet bárki az Android alkalmazásból generált APK fájlt visszafejtve.

Végeredményben tehát hosszas egyeztetés során arra jutottunk, hogy a frontend tesztelésére nincs szükség, amennyiben a natív parser és a backend tesztelésre kerül. 
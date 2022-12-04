# Dokumentáció

Egy olyan online áruházat készítettünk, amiben egyedi formátumú animált képeket lehet böngészni. A szoftver a CAFF (CrySyS Animated File Format) formátumot támogatja. A teljes rendszer tartalmaz egy HTTP(S) protokollon elérhető távoli backend szolgáltatást, valamint az ahhoz tartozó webes klienst.

## Autentikáció és autorizáció

Az autentikáció és autorizáció megvalósítására az [ASP.NET Core Identity](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity?view=aspnetcore-7.0&tabs=visual-studio) keretrendszert használtuk. A bejelentkezési, regisztrációs és minden egyéb felhasználókezeléssel kapcsolatos oldalt a [Scaffold Identity](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/scaffold-identity?view=aspnetcore-6.0&tabs=visual-studio) sablonból generáltuk.

A használt keretrendszer megvalósít minden felhasználókezeléssel kapcsolatos biztonsági követelményt.

### Autorizáció kikényszerítése

Ha egy műveletre az adott felhasználó nem jogosult, akkor a felhasználói felületen ki sem rendereljük az adott akcióhoz a gombot.

![image](https://user-images.githubusercontent.com/33226948/205487433-8d4afae1-62c2-4170-a5e9-712a57ae2ac9.png)

Viszont, hogy ne lehessen ügyesen szerkesztett HTTP kérésekkel kijátszani a rendszert, minden műveletet szerver oldalon is ellenőrzünk:

![image](https://user-images.githubusercontent.com/33226948/205487565-c2318b1a-53fd-4fc2-b4f0-faf43aba8e80.png)


# Alkalmazás felépítése

Az alkalmazás egy kétrégetű monolit full stack alkalmazás. 

## Kliens oldal dokumentációja

### Felhasználói felület

Az alkalmazást elindítva az alábbi nyitóoldal fogad minket:
![image](https://user-images.githubusercontent.com/61094345/204385192-2d8d4de2-ce8c-4ac2-8254-5d57e1eda141.png)

A képen látható Home homb erre a nyitóoldalra navigál vissza. Ezen kívül van egy CaffShop, egy Upload, egy Adminisztrációs és egy Profil gomb. Először nézzük az Upload-ot:

#### Upload

Az Upload fülön tudunk képeket feltölteni az áruházba. 

![image](https://user-images.githubusercontent.com/61094345/204615283-abc598f6-25c7-4319-81a6-0b1057498eb5.png)

Kiválasztunk egy caff fájlt a számítógépünkről adunk neki egy nevet és a **Submit** -ra kattintva megtörténik a feltöltés, ez egy kis időt vehet igénybe, a fájl konvertálás pár másodperces művelet. Mikor ez befejeződött, a feltöltött képünk megjelenik a képernyőn:

![image](https://user-images.githubusercontent.com/61094345/204616017-8156affd-6c00-43b4-a2eb-b1753d26a28a.png)

#### CaffShop

A CaffShop 

A CaffShop fülre kattintva az alábbi nézet fogad: 

![image](https://user-images.githubusercontent.com/61094345/204616575-3ce757fe-a8cf-473f-b109-7de33ffc6346.png)

Baloldalon található egy szűrő, itt név, Creator szerint lehet keresni, illetve a Caff létrehozási dátuma szerint is van lehetőség szűrni. A képek alatt további adatként megjelenik a létrehozó neve és a létrehozás dátuma is. Ezek az adatok a Caff fájl metaadatából származnak. 
Kattintsunk rá egy képre: 

![image](https://user-images.githubusercontent.com/61094345/204617974-33ec486e-f9fd-4204-a9d1-91af54ec095c.png)

Az alkalmazás ára látható a kép alatt, erre kattintva letöltjük Caff formátumban az adott képet. Jelenleg minden kép $0-ba kerül, ez egy ingyenes Caff webáruház. Mint a képen is látható, kommentek írására is van lehetőség. Mivel a saját felhasználómmal töltöttem fel ezt a képet, a Delete Caff gomb is megjelenik, ha nem a sajátom lenne a kép, akkor nem lenne itt ez a gomb és nem lenne lehetőségem a kép törlésére. Csak az admin és a kép feltöltője tud caff-ot törölni az áruházból. Kommenteket is akkor tudunk törölni/módosítani, ha az a sajátunk, illetve ha adminok vagyunk. A képen látható ceruza ikonra kattintva tehetjük ezt meg.  

#### Adminisztráció

Ez a funkció csak az admin felhasználók számára elérhető.

![image](https://user-images.githubusercontent.com/61094345/204618434-2cadce0d-bcbe-4423-9491-a622f38597af.png)

Mint a képen is látható, itt kezelhetőek az egyes felhasználók, tudunk adni nekik magasabb jogosultságot illetve tudunk törölni is felhasználókat. Jelenleg admin és user jogosultságok léteznek, az ezek közötti különbséget korábban már részleteztük. 

#### Profil

A profilunk szerkesztésére is van lehetőség:

![image](https://user-images.githubusercontent.com/61094345/204619023-d71d888a-4140-45ed-9641-0037bb526e1a.png)

Itt tudunk felhasználónevet, jelszót és emailt módosítani. Email módosításához megerősítő linket küldönk az emailcímre 

#### Regisztráció

Amennyiben nem vagyunk bejelentkezve, felül egy Registration fül is megjelenik, erre kattintva az alábbi form jelenik meg: 

![image](https://user-images.githubusercontent.com/61094345/204619698-edc92d35-9f55-41e1-8ac5-584096efe6cb.png)

Itt az adatok megadása után az emailcímre küldött megerősítő linket el kell fogadni, és ez után lehetőségünk van az újonnan létrehozott felhasználóval bejelentkezni. 

## Szerver oldal dokumentációja (Adattárolási réteg)

### Entity Framework Core

Az adatokat egy Microsoft SQL Server-be mentjük el az Entity FrameWork Core ORM (object-relational mapper) keretrendszer segítségével. A táblákat a Code-First megközelítéssel csináltuk meg. Itt az EF Core létrehozza az adatbázist és a táblákat migráció segítségével az entitás osztályokban megadott konvenciók és konfigurációk alapján. Az adatelérést egy model-en keresztül érjük, ez nálunk a CaffDbContext, ami leszármazik az EFCore DbContext osztályából. A CaffDbContext automatikusan biztosítja a felsőbb rétegek számára, hogy az entitásainkat létrehozzuk, módosítsuk, lekérjük illetve töröljük.

### Entitások

4 darab entitást hoztunk létre az adatbázis generálásához.

- Caff: Ez tartalmazza egy darab CAFF fájl tulajdonságait, mint például: Creator, CreatorDate, NumberOfFrames (CaffParser-ből adjuk meg ezeket) és a teljes bináris caff fájlt a letöltéshez. Egy Caff-nak lehet bármennyi Image példánya.
- Image: Ez tartalmazza egy Ciff részlet tulajdonságait, mint például: Duration, Caption, Width, Height (CaffParser-ből adjuk meg ezeket) és egy Preview mezőt, ami a Ciff képet egy jpg formátumban tárolja el a webshop megjelenítéshez.
- Comment: Egy Caff alá írt komment dolgait tartalmazza, mint például: Text (a komment szövege), CreationDate (mikor lett létrehozva a komment), UserId (ki írta a kommentet) és CaffId (felhasználó melyik Caff alá kommentelt).
- User: Egy felhasználó tulajdonságait tartalmazza. Alapvetően az IdentityUser tulajdonságait örökli (például: UserName, Password, email stb.). Mi hozzáadtunk egy CustomName mezőt, illetve egy felhasználónak lehet bármennyi Caff példánya és kommentje.

Minden entitás példányt egy Id elsődleges kulcs segítségével azonosítunk.

### Adatbázis-diagram

![kép](https://user-images.githubusercontent.com/61698307/205072260-5be904f4-28e2-4c22-8a84-81d45b785ee4.png)

### Üzleti logika

Az ICaffFacade interfészen keresztül érhető el a szerver oldal üzleti logikája a webes rétegből. A bemenő és kimenő paramétereknél Domain objektumokat használunk. Ez azért fontos, hogy csak a megfelelő adatok menjenek fel a kérésnél az entitásokból. Az interfész a következő funkcionalitásokat tartalmazza:

- PagedSearch: A megadott oldal és keresési paraméterek alapján visszaad egy oldalnyi Caff-ot. Egy oldalon max 4 darab Caff férhet el.
- GetPreview: Visszadja a lekért caff-nak az első megjeleníthető képét.
- GetImage: Visszaadja a lekért képet.
- BuyCaff: Megveszi a felhasználó a lekért Caff-ot, tehát visszaadja az adott bináris caff-ot.
- UploadCaff: Feltölti a paraméterben kapott Caff-ot. A feltöltön Caff-on futtatjuk a parser-t, amiből megkapjuk a Caff adatokat. Ezeket elmentjük egy az egyben az adatbázisba, kivétel a képek, amiken még futtatunk egy konvertálót, ami visszaadja megjeleníthető formátumban és ezt mentjük el.
- WriteComment: Elmentjük a kapott kommentet az adatbázisba.
- ModifyComment: Módosítjuk a kapott azonosítójú kommentet az adatbázisban.
- DeleteComment: Töröljük a kapott azonosítójú kommentet.
- GetComments: Visszaadjuk a lekért Caff-nak az összes kommentjét.
- GetCommentById: Visszaadja a lekért kommentet.
- DeleteUser: Törli a kapott azonosítójú felhasználót.

Ha nincs az adatbázisban a lekért entitás, akkor mindig EntityNotFound hibát dobunk, amit a webes réteg helyesen lekezel.

### Naplózás

A különböző felhasználói és adminisztrátori tevékenységek naplózásra kerülnek. A következő képen látható egy bejegyzés CAFF feltöltéséről.

![upload_log](https://user-images.githubusercontent.com/61622415/205315597-c7865b95-1f08-4413-8def-5361ea125640.PNG)

Az alábbi képen látható bejegyzésben látható egy felhasználó törlése.

![delete_user_log](https://user-images.githubusercontent.com/61622415/205315907-d0321caa-d1f0-458e-b05a-9069e18076fc.PNG)

Továbbá hasonlóan naplózásra kerül a kommentek létrehozása, szerkesztése, törlése, a felhasználói bejelentkezés, CAFF letöltése stb.

## Parser dokumentációja
A kapott CAFF formátumot parsolni kellett, mivel ez nem egy általános típusként használható formátum. A kapott formátum egy számunkra is használható formátumba alakítását egy C++-ban írt alkalmazás segítségével végezzük. A programnak ezt a részét azért más nyelven írtuk, mert itt fontos volt, hogy minél hatékonyabban/gyorsabban történjen a Parsolás, mivel nagyobb fájlok feldolgozásáról van szó, és a C++ kód egészen biztosan gyorsabban végzi el a feladatot, a többszörös fájlba írás/olvasás műveletek és a nyelvek közti akadályok megoldása ellenére is. Az erről való meggyőződés érdekében készült egy _HappParserPy_-is, ami a projektben is megtalálható. Ez lényegében ugyanazt a feladatot végzi el, mint a C++ kód, csak pythonban megírva. Jóval könnyebb volt megírni pythonban, így ezt a kódot _tervként_ használtuk. Az volt a tapasztalat, hogy a C++ valóban jóval gyorsabban végzi el a műveletet. A c# kódba való integrálást úgy valósítottuk meg, hogy a C++ programból készítettünk egy .exe fájlt, amit a CliWrapper külső könyvtár segítségével futtatunk, ez a parsolás eredményét fájlba kiírja, ezt pedig mi visszaolvassuk. 

A parser C++ kód ellenőrzi azt, hogy a kapott Caff megfelelő formátumban van-e, mad létrehoz egy **manifest** a kapott bemenet alapján, ami az alábbi formátumú: 
```
Creator: Test Creator  
Creation date: 2020.7.2 14:50 
Number of frames: 2  
frame_0  
        Duration: 1000  
        Caption: Beautiful scenery  
        Tags: landscape; sunset; mountains;  
        Size (width*height): 1000*667  
frame_1  
        Duration: 1000  
        Caption: Beautiful scenery  
        Tags: landscape; sunset; mountains;   
        Size (width*height): 1000*667`  
```

Illetve létrehoz frame_0, frame_1 .... fájlokat, annak függvényében, hogy mennyi CIFF fájlt tartalmaz a Caff. Ezekben a fájlokban pedig a nyers Ciff szerepel. A Ciff-et a C# kódban később JPG-re alakítjuk át, ez itt már meglehetősen egyszerű, SkiaSharp könyvtár segítségével pixelről-pixelre felépítünk egy Bitmap-et (a Ciff RGB bitjei alapján), amit egy könyvtárbeli függvénnyel JPG-re alakítunk. 

# Tesztelés

## Unit és integrációs tesztelés
A fejlesztés során számos tesztet implementáltunk, hogy ellenőrizzük a szoftver helyes működését. A megvalósított unit tesztek elsősorban az adatbázis műveleteket ellenőrzik, ehhez az Entity Framework Core In-Memory, Coverlet, valamint az XUnit csomagokat használtuk. Az integrációs tesztelés során a Facade - ez valósítja meg az összeköttetést a frontend és a backend között - függvényeit teszteltük azok teljes mélységében, így például azt a funkciót is ellenőriztük, amikor a parser segítségével egy Caff fájlt feltöltünk. Az integrációs teszteléshez is az előbb említett könyvtárakat használtuk. A tesztelés során az alábbi kódlefedettség született:
 
![cov1](https://user-images.githubusercontent.com/61805419/205508563-aa17647e-e26a-42b4-870a-48943ac47668.png)
 
![cov2](https://user-images.githubusercontent.com/61805419/205508617-e167f2ef-cf1b-4f77-84f2-a9e3b8cfe43b.png)
 
A statisztikák jól mutatják, hogy a kód lényegi részét lefedik a tesztek, csupán a minta felhasználó hozzáadása nincs tesztelve, de ez nem szükséges, hiszen az csak a prototípus miatt van benne, a production kódból eltávolításra kerülne.

## Statikus tesztelés

A projekten futtattunk statikus ellenőrző eszközöket. Először csak a VisualStudio-ba épített eszközöket futtattuk, majd a projekt végén futtattunk egy Sonarqube analízist is. Ennek az eredménye:
![image](https://user-images.githubusercontent.com/33226948/205051755-6d30b699-8cb7-4276-bbaa-efeb80e6164b.png)

Az analízis által kimutatott 2 biztonsági hiba egy külső jquery csomagból jön. Ezt DoS sérülékenységnek jelölte meg tévesen, hiszen az adott kódrészlet a kliens böngészőben fut, tehát nem lehet vele leterhelni a szervert.
![image](https://user-images.githubusercontent.com/33226948/205052962-ff683d77-a99f-4400-92a3-f10c353b302d.png)

A másik hiba egy keretrendszer által generált kódrészletből jön:
![image](https://user-images.githubusercontent.com/33226948/205053196-5b377fe8-dd55-42c1-929a-7b912d69b922.png)

Utána néztünk a problémának. A statikus Error page esetén ez jól van így.

A Sonarqube által talált bugok az alkalmazás mellé csomagolt külső javascript és css könyvtárakból jöttek: jquery, bootstrap. Ezeket nem javítottuk

## Dinamikus tesztelés

Az alkalmazást manuálisan és automatizáltan is teszteltük.

### Manuális tesztelés

A fő funkciókat manuálisan teszteltük. 

Kidolgoztunk forgatókönyveket, hogy milyen utakat kell bejárni és letesztelni.

1. Go to page -> click to upload

    Elvárt eredmény:
    Átirányít a login oldalra.

1. Go to page -> login -> upload CAFF

    Elvárt eredmény:
    Átirányít a feltöltött CAFF részletes nézetére.

1. Go to page -> login -> click CaffShop -> test: paging, searching -> test click on CAFF

    Elvárt eredmény:
    Átirányít a kattintott CAFF részletes nézetére.

A részletes nézeten:

- Komment írás, szerkesztés, törlés
- Komment írás, kijelentkezés
- Bejelentkezés másik felhasználóval -> nem tudja szerkeszteni az előző felhasználó kommentjeit
- Komment írás, kijelentkezés
- Bejelentkezés adminnal -> tudja törölni mindkét user kommentjeit

Ezeken kívül teszteltük a CAFF törlését, e-mail módosítását és user törlését. Minden funkció esetén a jogosultságok megfelelően voltak beállítva.

#### Egyedi CAFF-ok

Készítettünk egy CAFF encodert, ami segítségével elő tudtunk állítani egyéb helyes és hibás CAFF-okat is. A programunk sikeresen fel tudta dolgozni a helyes CAFF-okat, a helytelenek esetén pedig átirányított egy hiba oldalra, és a CAFF nem került be adatbázisba.

Kipróbáltuk az alkalmazást olyan saját CAFF-okon, amikben például a MAGIC érték helytelen volt, valamelyik content_length/header_length helytelen volt. Ezek esetén mindig egy általános hibaoldalra irányított az alkalmazás.

Nem volt célunk helytelen CAFF-ok helyreállításnak megkísérlése, ezért a hibaoldalra irányítás számunkra egy elvárt és helyes viselkedés.

Mivel a CAFF szabvány lazán definiált, ezért lehetnek olyan CAFF-ok ami a mi értelmezésünk szerint helytelenek, de a szabvány szerint nem egyértelmű. Ezeket az alkalmazásunk biztosan nem fogja tudni feldolgozni, de ez az elvárt viselkedés. Ilyen például a byte order az számokat kódoló mezők esetén.

### Fuzzing

A C++ kód (parser logikája) dinamikus tesztelésére fuzzolást használtunk. 
Fuzzolásra az afl-fuzzer nevű dinamikus tesztelő tool-t használtuk, 4 cikluson keresztül. Mivel a fuzzernek bemenet limitje volt, és a nagyjából 4 mb-os CAFF túl nagy volt ahhoz, hogy ezt használjuk fuzzolásra, ezért az alábbi 10x10 pixeles képpel futtatuk a fuzzert:

![Screenshot from 2022-12-04 19-39-46](https://user-images.githubusercontent.com/61094345/205509201-a17a7135-75e6-4119-a2ce-9d7b3e7eed74.png)


Ezt a dokumentációban is említett python encoder segítségével alakítottuk CAFF formátumba.  

Ez már kellően kicsi volt, pár 10 perc alatt le is futott a fuzzer.

A futtatás eredménye az alábbi képen látható:

![fuzz](https://user-images.githubusercontent.com/61622415/205507353-f8c9917c-9476-47c9-8789-cbb2d54e3122.PNG)

A crashek közül utánanéztünk néhány okának, alapvetően a parserünk úgy működik, hogy hibát dob és _1-el tér vissza_ amennyiben a bemeneti CAFF validációja elbukik. Ennek több oka is lehet, ezeket külön-külön nem kezeltük le a parserben, mert nem volt célja a házifeladatnak, hogy megmondja, **miért nem jó a CAFF**, nem is igértünk ilyen funkciót a specifikációban, nagy lett volna az _overheadja_ egy ilyen funkcionalításnak, de mindenképpen egy esetleges továbblépési lehetősége a házi feladatnak. A hibás lefutást később a C# backendjében egységesen és helyesen lekezeljük. A fuzzer további eredményeit is elemeztük, és arra jutottunk, hogy nem szükséges a C++ kód módisítása. 

### Automatikus tesztelés

tbd


### Validáció és Verifikáció

A tesztelés során az elkészült programot és annak funkcionalításait összehasonlítottuk a specifikációban meghatározottakkal is, a fejlesztés folyamán nagyban támazkodtunk erre a dokumentumra. Minden itt leírt funkció megvalósult, kiemelten figyeltünk az itt felsorolt **biztonsági funkcionalitások** megvalósítására is. ezekre részletesebben nem térünk ki a dokumentációban, lásd. [specifikációt](https://github.com/Matyi98/Szamitogep-biztonsag-VIHIMA06/wiki/HF-Tervezes) ennek kapcsán. 

Manuális tesztelés során, ahogy fentebb is leírtuk, az alkalmazás összes funkcióját kipróbáltuk. Manuális tesztelés során tapasztaltunk 1-2 helyen hosszabb betöltési időt, ezek javítására több optimalizációt is végeztünk a kódban így jelen pillanatban sikerült elérni egy jó működési sebességet. Optimalizáció során ciklusokat alakítottunk át, az adatbázis műveletekkel kapcsolatos függvényeket gyorsítottuk fel, beépítettünk egy lehetőséget a kép felbontás állítására (1-100 közötti érték megadásával), illetve például egy tuple osztályt használó függvény "inline"-osításával is érezhető gyorsulást értünk el. Szemléletes példa, hogy először egy Caff fájl feltöltése bő fél percig tartott, az optimalizációnak köszönhetően ez pár másodpercre csökkent. 


# Összefoglaló
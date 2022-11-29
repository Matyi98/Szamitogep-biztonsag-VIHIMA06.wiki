# Dokumentáció

Egy olyan online áruházat készítettünk, amiben egyedi formátumú animált képeket lehet böngészni. A szoftver a CAFF (CrySyS Animated File Format) formátumot támogatja. A teljes rendszer tartalmaz egy HTTP(S) protokollon elérhető távoli backend szolgáltatást, valamint az ahhoz tartozó webes klienst.


# Alkalmazás felépítése

## Arcitektúra

## Kliens oldal dokumentációja

### Felhasználói felület

Az alkalmazást elindítva az alábbi nyitóoldal fogad minket:
![image](https://user-images.githubusercontent.com/61094345/204385192-2d8d4de2-ce8c-4ac2-8254-5d57e1eda141.png)

A képen látható Home homb erre a nyitóoldalra navigál vissza.  

A CaffShop 

## Szerver oldal dokumentációja

### Adattárolási réteg

## Parser dokumentációja
A kapott CAFF formátumot parsolni kellett, mivel ez nem egy általános típusként használható formátum. A kapott formátum egy számunkra is használható formátumba alakítását egy C++-ban írt alkalmazás segítségével végezzük. A programnak ezt a részét azért más nyelven írtuk, mert itt fontos volt, hogy minél hatékonyabban/gyorsabban történjen a Parsolás, mivel nagyobb fájlok feldolgozásáról van szó, és a C++ kód egészen biztosan gyorsabban végzi el a feladatot, a többszörös fájlba írás/olvasás műveletek és a nyelvek közti akadályok megoldása ellenére is. A c# kódba való integrálást úgy valósítottuk meg, hogy a C++ programból készítettünk egy .exe fájlt, amit a CliWrapper külső könyvtár segítségével futtatunk, ez a parsolás eredményét fájlba kiírja, ezt pedig mi visszaolvassuk. 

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

## Statikus tesztelés

## Dinamikus tesztelés

## Rendszer integrációs tesztelés

## Összefoglaló
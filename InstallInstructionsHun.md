# GrantMaster telepítési útmutató (vázlat)

## Telepítés Windows-ra

1. Java telepítése. Legalább Java SE Runtime Environment 8u45 verzióra lesz szükség. Innen lehet letölteni: [http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) Ha van újabb verzió, akkor azt érdemes választani. Ajánlott változat:
 * Ha 32 bites Windowsod van: Windows x86 Offline: jre-8u45-windows-i586.exe
 * Ha 64 bites Windowsod van: Windows x64: jre-8u45-windows-x64.exe

 OpenJDK alatt a programot nem teszteltem. Lehet, hogy már van a számítógépeden Java. Ezt például így lehet megnézni:

 1. Futtatás, majd írd be, hogy "cmd", enter.
 2. Ez megnyit egy parancssort, ahova a "java -version" parancsot kell beírni.
 3. Ha a verziószám kisebb, mint 1.8.0_45, akkor fel kell telepíteni az újabb verziót a fentiek szerint, vagy frissíteni kell a meglévő Java-t.

2. Töltsd le a `grantmaster-0.xx.jar` és a `grantmaster-starter-0.xx.bat` fájlt innen: https://github.com/gaborfeher/grantmaster/releases/tag/v0.14-beta (ez a legújabb használatra javasolt verzió)

3. Hozz létre egy könyvtárat a programnak, pl. c:\grantmaster

4. Helyezd ide a két letöltött fájlt.

5. Ha most csak egy újabb verziót töltöttél le, akkor töröld ki az esetleges korábbi verziókat. (Az összes `.jar` és `.bat` végű fájlt, kivéve azt, amit most odamásoltál. Az egyéb fájlok maradhatnak.)

6. A GrantMaster a `grantmaster-starter-0.xx.bat` fájlra dupplakattintva elindítható. Opcionálisan, létrehozhatsz egy új parancsikont az asztalon: jobbklikk a `.bat` végű fájlra, aztán Küldés -> Asztal. Mielőtt ezt megteszed, érdemes  kitörölni a korábbi verziók parancsikonját.

## Telepítés Linux-ra

1. Ugyanazt a .jar fájlt kell letölteni, mint Windows-ra.
2. Érdemes egy külön saját könyvtárba helyezni a felhasználó neve alatt, pl. /home/userjoe/grantmaster. A választott könyvtárnak írhatónak kell lennie a futtató felhasználó által.
3. A Windows-hoz hasonlóan egy legalább 8u45 verziójú Oracle Java futtatókörnyezettel kell futtatni a GrantMaster jar fájlt. A letöltési link ugyanaz, mint Windows esetén, csak a megfelelő Linuxos telepítőt kell választani. Sok Linux disztribúció OpenJDK-val van előtelepítve. Azzal sajnos nem teszteletem a GrantMaster-t, ezért érdemes letölteni a Oracle Javát a fenti linkről. Az OpenJDK-t nem kell uninstallálni, csak az a fontos, hogy a letöltött új JRE-vel futtassuk a GrantMaster-t.
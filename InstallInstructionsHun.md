GrantMaster telepítési útmutató (vázlat)

Telepítés Windows-ra:

1. Java telepítése. Legalább Java SE Runtime Environment 8u45 verzióra lesz szükség. Innen lehet letölteni: [http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) Ha van újabb verzió, akkor azt érdemes választani. Ajánlott változat:
* Ha 32 bites Windowsod van: Windows x86 Offline: jre-8u45-windows-i586.exe
* Ha 64 bites Windowsod van: Windows x64: jre-8u45-windows-x64.exe

OpenJDK alatt a programot nem teszteltem.

2. Töltsd le a .jar fájlt innen: https://github.com/gaborfeher/grantmaster/releases/tag/v0.9-beta

3. Hozz létre egy könyvtárat a programnak, pl. c:\grantmaster

4. Helyezd ide a letöltött grantmaster-xx.jar fájlt. (Azért érdemes külön könyvtárban tartani, mert használat közben létre fog jönni néhány naplófájl, amik zavaróak lehetnek az asztalon.)

5. Ha most csak egy újabb verziót töltöttél le, akkor töröld ki az esetleges korábbi verziókat. (Az összes .jar fájlt, kivéve azt, amit most odamásoltál. Az egyéb fájlok maradhatnak.)

6. A GrantMaster a .jar fájlra dupplakattintva elindítható. Opcionálisan, létrehozhatsz egy új parancsikont az asztalon: jobbklikk a .jar fájlra, Küldés, Parancsikon. Mielőtt ezt megteszed, érdemes lehet kitörölni a korábbi verziók parancsikonját.
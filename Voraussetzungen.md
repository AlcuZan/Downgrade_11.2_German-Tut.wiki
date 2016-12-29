Wir werden zunächst die NFIRM des **Ziel-Systems** auf die Version 10.7 bringen, anschließend folgt der Downgrade auf 9.2. Hierfür wird benötigt:
* **Zwei** 3DS-Systeme:
 * **Das Ziel-System**: Der "frische", unbehandelte und formatierte 3DS auf der Firmware 11.2, der gedowngradet werden soll
 * **Das Start-System**: Ein zweiter 3DS auf dem bereits A9LH nach dem Tutorial von liomajor installiert ist und dessen **SysNAND** auf Version 11.2 ist (optimale Voraussetzung, Anmerkung folgt)

> **Anmerkung**: Laut Plailect soll das ganze auch mit einem 3DS der CFW, aber kein A9LH hat funktionieren, wenn man dort die Schritte im EmuNAND durchführt. Dies hat beim Ersteller dieses Tutorials **NICHT** funktioniert, aber ihr könnt das natürlich gerne ausprobieren!

 * **Beide** Geräte müssen über eine funktionierende Internet-Verbindung verfügen!

> **Alle Schritte dieses Tutorials müssen im SysNAND durchgeführt werden, daher muss der SysNAND des Start-Systems auf 11.2 geupdatet werden! Das Ziel-System muss ebenfalls auf 11.2 sein!** Nach liomajor konfiguriert ihr Luma3DS so, dass es in den EmuNAND bootet, ihr müsst euch während **dieses** Guides aber im SysNAND befinden! Beim Ersteller dieses Tutorials hat das Durchführen der Schritte im EmuNAND **NICHT** funktioniert, daher dieser Hinweis! Falls eure NNID auf dem **Start-System** im EmuNAND vorhanden ist, im SysNAND aber nicht, so könnt ihr mittels Decrypt9 euren EmuNAND einfach über euren SysNAND drüber flashen! 

* Ein kompatibles [DSiWare-Spiel](https://3ds.guide/dsiware-list), das **legal** aus dem eShop erworben wurde und auf dem **Start-System im SysNAND** installiert wurde (Empfehlung: Jagged Alliance, 5€)
 * Eine illegale CIA-Version wird **nicht** funktionieren!
* eine **legale** Version des Spiels **Steel Diver: Sub Wars** aus dem eShop, das im **im SysNAND des Start-Systems** installiert wurde. 
 * das Spiel ist gratis im eShop erhältlich, eine illegale CIA-Version wird **nicht** funktionieren
 * **ES DÜRFEN KEINE UPDATES FÜR DAS SPIEL INSTALLIERT WERDEN!**
* Folgende Programme und Dateien zum **Downgrade der NFIRM auf 10.7**:
 * Ein Programm zum Herunterladen von Torrents
 * [Die passende `.zip`-Datei der DSiWare injection je nach Region](https://3ds.guide/dsiware-downgrade-(app-injection-and-second-3ds)) (Unter dem Punkt **The sudokuhax injection .zip corresponding to your region** für EUR Geräte die 2. Datei wählen) 
 * [GodMode9](https://github.com/d0k3/GodMode9/releases/download/v0.9.2/GodMode9-20161226-172816.zip)
 * [3DSident](https://github.com/joel16/3DSident/releases/download/0.7/3DSident.0.7.zip)
 * [TinyFormat](https://github.com/javimadgit/TinyFormat/releases/download/v1.0.0/TinyFormat_v1.0.0.zip)
 * [dgTool](https://github.com/Plailect/dgTool/releases/download/v2.0.0/boot.nds)
 * [Das HBL Starter Kit](http://smealum.github.io/ninjhax2/starter.zip)
 * [Die NFIRM `.zip`](https://3ds.guide/dsiware-downgrade-(app-injection-and-second-3ds)) mit der **passenden** Version des **Ziel-Systems** (unter **The NFIRM .zip corresponding to the device and version of the target 3DS** unten entweder **New 3DS 11.2.0** falls das **Ziel-System** ein New 3DS ist oder **Old 3DS 11.2.0** falls das **Ziel-System** ein Old 3DS ist auswählen)
 * [steelhax](https://vegaroxas.github.io/files/steelhax-installer.zip)
* Des Weiteren diese Programme und Dateien zum **Downgrade auf 9.2**:
 * [sysDowngrader](https://github.com/Plailect/sysDowngrader/releases/download/2.0.2/sysDowngrader_2_0_2.zip)
 * [nimSM](https://github.com/Plailect/nimSM/releases/download/1.0.0/nimSM_1_0_0.zip)
 * [Das **passende** Downgrade Pack](https://3ds.guide/9.2.0-downgrade) (unter **the 9.2.0 downgrade pack .zip file for your device and region** die entsprechende Datei für Gerät und Region für das **Ziel-System** wählen) 
**WER HIER DIE FALSCHE VERSION WÄHLT WIRD !!GARANTIERT!! BRICKEN!**

Habt ihr all diese Dinge besorgt, kann es losgehen! 


# A. Vorbereitungen
**Anmerkung**
> Alle Schritte, bei denen man Dateien auf die SD Card packen soll, kann man auch direkt am Anfang machen. Dadurch muss man nicht ständig die SD Card(s) entnehmen und wieder einlegen. Da dies aber eine 1:1 Übersetzung ist, werden die Schritte so wie im Original Tutorial dargestellt.

1. Entnehmt die SD Card aus dem **Ziel-System**, entpackt `starter.zip` und kopiert den gesamten Inhalt in den Hauptordner der SD Card des **Ziel-Systems**, dann steckt die SD Card zurück in das **Ziel-System**
2. Entnehmt die SD Card aus dem **Start-System** und steckt sie in euren PC. Auf der SD Card des **Start-Systems** sollte schon ein Ordner namens `files9` vorhanden sein. Falls nicht, erstellt ihn.
3. Entpackt die GodMode9 `.zip`, kopiert `GodMode9.bin`  in den Ordner `/luma/payloads` auf der SD Card des **Start-Systems** und benennt die Datei um in `up_GodMode9.bin`
4. Entpackt die DSiWare injection `.zip`(im Fall von EUR `DSiWare_eur_exidiahax_injection.zip`) und kopiert die `.app` Datei (im Fall von EUR `exidia.app`) und den Ordner `savedata` (also den gesamten Inhalt des `.zip` Archivs) in den Hauptordner der SD Card des **Start-Systems**. Dies sind Dateien die das Spiel Legends of Exidia und einen Spielstand enthalten, mit denen später der Exploit durchgeführt wird.


**Die Schritte 5-8 sind optional, falls ihr noch kein Backup eures aktuellen SysNANDs vom Start-System habt. Habt ihr eins, macht mit Schritt 8 weiter. Bedenkt, dass beim System-Transfer alles aus dem SysNAND gelöscht wird. Falls ihr also keinen EmuNAND auf eurem Start-System benutzt, macht unbedingt ein Backup um eure Spiele und Spielstände nicht zu verlieren!**

5. Entnehmt die SD Card aus dem PC und steckt sie wieder in das **Start-System**
6. Haltet beim Starten die `Start` Taste gedrückt um Decrypt9 zu starten. Dann geht in die SysNAND Options, dann SysNAND Backup/Restore, dann NAND backup (min size) um das Backup zu erstellen
7. Wartet bis es fertig ist und drückt dann `Select` im Hauptmenü um die SD Card zu unmounten, dann steckt die SD Card in euren Computer
8. Kopiert `NANDmin.bin` and `NANDmin.bin.sha` vom Ordner `/files9/` auf der SD Card an einen sicheren Ort
 * Am besten Backups an mehreren Orte kopieren
 * Dieses Backup kann euch retten wenn irgendetwas schief geht 
 * Euer Backup sollte der jeweiligen Größe auf [dieser](https://3ds.guide/nand-size) Seite entsprechen; wenn es größer ist ist das okay, wenn es kleiner ist solltet ihr es löschen und ein neues machen!

8. Packt beide SD Cards in euren Computer
9. **Macht Backups von sämtlichen Dateien der beiden SD Cards in verschiedenen Ordnern. Benennt die Ordner entsprechend damit ihr wisst welcher zu welcher SD Card gehört!**
10. Legt beide SD Cards wieder in ihre jeweiligen 3DS ein
11. Falls ihr die Schritte 4-7 gemacht habt, drückt `Start` zum Neustarten des Geräts

# B. Das Austauschen des Spiels und des Spielstands
> In diesem Schritt wird euer DSiWare Spiel (z.B. Jagged Alliance) durch das Spiel Legends of Exidia ersetzt und mit einem Exploit Spielstand versehen. Die Schritte in diesem Abschnitt werden alle auf dem **Start-System** durchgeführt.

1. Begebt euch in `GodMode9` indem ihr beim Starten von `Luma3DS` die `Steuerkreuz Hoch` Taste gedrückt haltet (also wenn der rote Bildschirm mit "you can (not) unbrick" erscheint)
2. Drückt A um in den Ordner `SDCARD` zu gelangen, dann sucht nach der `.app` Datei und kopiert sie mit Druck auf Y
3. Drückt B um ins Hauptmenü zurückzukehren und geht dann in den Ordner `SYSNAND TWLN -> title -> 00030004 -> 8-stellige ID -> content`
 * Die 8-stellige ID entspricht der von der [DSiWare List Seite](https://3ds.guide/dsiware-list) (wenn ihr wie empfohlen mit Jagged Alliance arbeitet ist es `4B4A4750`)
4. Drückt A auf der `.app` Datei und wählt "Inject data @offset" aus, dann drückt erneut A um das offset `00000000` auszuwählen
5. Drückt A um SysNAND beschreiben zu können, dann gebt die angegebene Tastenkombination ein um zu bestätigen
6. Drückt B um ins Hauptmenü zurückzukehren, dann geht in den Ordner` SYSNAND TWLN -> title -> 00030004 -> 8-stellige ID -> data`
7. Drückt diesmal A auf `public.sav` und wählt "Mount as FAT image"
 * Falls ihr diese Option nicht seht, benutzt ihr die falsche GodMode9 Version
8. Kehrt ins Hauptmenü zurück und navigiert in den Ordner `SD Card -> savedata`
9. Kopiert den gesamten Inhalt des Ordners indem ihr die L Taste gedrückt haltet, mit dem Steuerkreuz bis ganz nach unten scrollt und anschließend Y drückt
10. Kehrt ins Hauptmenü zurück und geht in den Ordner `FAT Image`
11. Der Ordner sollte leer sein - ansonsten löscht alles mit der X Taste - drückt dann Y um eine Kopie des Inhalts von `savedata` in den Ordner `FAT IMAGE` zu kopieren, wählt dabei "Copy path(s)"
12. Drückt A um `FAT IMAGE` beschreiben zu können, dann gebt die angegebene Tastenkombination ein um zu bestätigen
13. Drückt die `Start` Taste um das Gerät neuzustarten
14. Startet euer DSiWare Spiel (z.B. Jagged Alliance)
 * Hier sollte nun das Spiel Legends of Exidia starten
 * Bestätigt den Anfang mit `Start` und drückt auf Weiter um dann den ersten Spielstand zu starten
 * Wenn ein Fehler angezeigt wird der mit `boot.nds` zu tun hat oder ihr einen Whitescreen bekommt, **dann war der Exploit erfolgreich und ihr könnt bei steelhax weitermachen**
 * Wenn ein Fehler über korrupte Speicherstände angezeigt wird, stellt sicher dass ihr in Schritt 9 **den Inhalt** des `savedata` Ordner kopiert habt, und nicht den Ordner `savedata` selbst
 * Wenn ihr beim Starten des Spiels einen Blackscreen bekommt und sich der 3DS abschaltet, wart ihr sehr wahrscheinlich im EmuNAND statt im SysNAND oder habt versucht das ganze mit einer gecrackten CIA Datei durchzuführen (wie schon gesagt, das funktioniert **NICHT**!)       

# C. steelhax
> Nun installieren wir steelhax, ein HBL Exploit mit dem wir zunächst auf dem **Start-System** und später dann auf dem **Ziel-System** auf den HBL zugreifen können

1. Steckt die SD Card des **Start-Systems** in euren PC und kopiert den Ordner `steelhax-installer` aus der steelhax `.zip` in den Ordner `/3ds/` auf der SD Card, steckt die SD Card dann zurück in das **Start-System** 
2. Stellt sicher, dass **Steel Diver: Sub Wars** keine Updates installiert hat!
 * Geht in die Systemeinstellungen -> Datenverwaltung -> Nintendo 3DS -> Zusatzdaten (oder Zusätzliche Inhalte; Downloadable Content im Englischen)
 * Falls dort Zusatzdaten zu **Steel Diver: Sub Wars** existieren weil ihr das Spiel versehentlich geupdatet habt, löscht diese
 * Verlasst anschließend die Systemeinstellungen     
3. Startet **Steel Diver: Sub Wars**
 * Updatet das Spiel **NICHT**!
4. Drückt A zum Fortfahren, dann erstellt oder wählt einen Mii aus
5. Nach Erstellen oder Auswählen des Mii verlasst ihr das Spiel wieder
6. Geht in den Homebrew Launcher
 * da ihr A9LH installiert habt, könnt ihr dies z.B. über die hblauncher_loader.cia machen (einfachster Weg), es funktioniert aber auch jeder andere Entry-Point, der sonst auch auf 11.2 funktioniert
7. Öffnet den **steelhax-installer**
8. Drückt A zum Bestätigen, dann A um die Version von **Steel Diver: Sub Wars** zu bestätigen, dann wählt die korrekte Version des **Start-Systems** aus (achtet auf **old** und **new** in der Systemversion!) und bestätigt wiederum mit A
9. Verlasst den **steelhax-installer** mit `Start`, dann verlasst den Homebrew Launcher mit `Start` und X
 * Hier könnte eine Fehlermeldung auftreten, drückt einfach A zum Bestätigen
10. Startet das Spiel **Steel Diver: Sub Wars** um zu testen ob der Exploit funktioniert
 * Updatet das Spiel **NICHT**!
 * **Der Exploit funktioniert, wenn durch Starten des Spiels der HBL geöffnet wird!**
 * Falls der HBL nicht startet und ihr eine Fehlermeldung über korrupte Speicherdaten bekommt, **drückt nicht OK zum Löschen, verlasst das Spiel einfach über den Home Knopf und führt Schritt 6-10 erneut durch! Dies kann u.U. viele Versuche benötigen!**
 * Wenn ihr doch aus Versehen auf OK drückt, müsst ihr den Mii im Spiel neu erstellen/auswählen und dann die Schritte 6-10 erneut ausführen
11. Sobald ihr über **Steel Diver: Sub Wars** in den HBL gelangt seid, startet erneut den `steelhax-installer`
12. Drückt A zum Bestätigen, dann A um die Version von **Steel Diver: Sub Wars** zu bestätigen, **wählt diesmal die korrekte Version des **Ziel-Systems** aus und bestätigt wiederum mit A (achtet auch hier wieder auf **old** und **new** in der Systemversion!)
13. Schaltet das **Start-System** aus 

# D. System Transfer
1. Stellt erneut sicher, dass ihr für alle Daten beider SD Cards Backups erstellt habt
2. Wenn beide SD Cards in den jeweiligen 3DS sind kann der System Transfer beginnen
3. Falls das **Ziel-System** eine Nintendo Network ID hat, muss diese entfernt werden indem das System formatiert wird
 * Geht dazu in die Systemeinstellungen -> Allgemeine Einstellungen -> Formatieren 
 * Wenn keine NNID auf dem Gerät vorhanden ist könnt ihr weitermachen. Falls ihr euch nicht sicher seid ob auf dem Gerät eine NNID vorhanden ist, formatiert es einfach
4. Lest euch folgendes genau durch, diese Dinge müssen beim System Transfer beachtet werden:
 * Quellsystem = **Start-System** auf dem A9LH installiert ist
 * Zielsystem = **Ziel-System** das gedowngradet werden soll
 * **Wenn gefragt wird ob DSiWare Titel verschoben werden sollen, bestätigt dies!**
 * Wenn gefragt wird ob die SD Card des **Start-Systems** gelöscht werden soll, verneint dies wenn möglich
 * Sorgt für eine konstante Stromversorgung beider Geräte während des Transfers
 * **Nur wichtig für Transfers zwischen old 3DS/2DS und New 3DS**: Wenn ihr beim Transfer gefragt werdet mit welcher Option ihr den Transfer durchführen wollt, wählt **NICHT** die Option 2, da dann der Speicherstand der DSiWare nicht mit übertragen wird! Wählt die Option 3 wenn ihr mit einem PC arbeiten wollt (geht schneller und wird empfohlen - ihr solltet sowieso eine Möglichkeit haben eure (micro) SD Card(s) mit dem PC zu verbinden, sonst könntet ihr dieses Tutorial gar nicht durchführen, richtig?), ansonsten wählt die Option 1
5. Folgt [diesem](http://www.nintendo.de/Hilfe/New-Nintendo-3DS-New-Nintendo-3DS-XL/Datenubertragung-zwischen-Systemen/Schrittweise-Anleitung-fur-den-Datentransfer-zwischen-Systemen/Schrittweise-Anleitung-fur-den-Datentransfer-zwischen-Systemen-956502.html) Link um den System-Transfer durchzuführen. Beachtet dabei die Punkte aus Schritt 4!

# E. (Optional) Wiederherstellen des **Start-Systems** 

Möchtet ihr den SysNAND des **Start-Systems** nach dem Transfer weiterverwenden - der EmuNAND, sofern vorhanden, blieb während dieses Tutorials komplett unberührt! - tut Folgendes:
1. Schließt die Einrichtung des Geräts ab
2. Tut eins der folgenden Dinge:
 * Wartet 7 Tage, dann führt den System Transfer erneut durch, diesmal in die andere Richtung (bedenkt dass ihr keinen System Transfer in die Richtung New 3DS -> Old 3DS/2DS durchführen könnt!)
 * Wendet euch an den Nintendo Support und sagt, dass ihr keinen Zugriff mehr auf das Gerät habt auf dem eure NNID gespeichert ist und sagt ihnen ihr würdet diese gerne vom Gerät löschen lassen. Danach könnt ihr die NNID dann wieder ganz normal auf dem **Start-System** registrieren
 * Optional: Ihr könnt die NNID auch einfach ganz vom **Start-System** entfernen, wenn sie auf dem **Ziel-System** verbleiben soll 
3. Startet das Gerät neu und haltet `Start` gedrückt um Decrypt9 zu starten
4. Stellt euer NAND Backup über SysNAND Backup/Restore wieder her

# F. Backup der NFIRM des **Ziel-Systems**
> Für den Rest des Tutorials benötigen wir das **Start-System** nicht mehr! Alle restlichen Schritte werden auf dem **Ziel-System** durchgeführt

1. Verbindet die SD Card mit dem PC und kopiert die dgTool `boot.nds` in das Hauptverzeichnis der SD Card
2. Erstellt den Ordner `dgTool` auf der SD Card, falls es ihn noch nicht gibt
3. Entpackt die `NFIRM.zip` und kopiert ihren Inhalt in den Ordner `dgTool` auf der SD Card
4. Entfernt die SD Card aus dem PC und steckt sie wieder in den 3DS, danach schaltet das Gerät ein
5. Startet dgTool, indem ihr das DSiWare Spiel (z.B. Jagged Alliance) startet und führt den Speicherstand aus (alles wie in Schritt 14 von B.!)
6. In dgTool wählt ihr "Dump f0f1" aus um die NFIRM des Geräts zu dumpen
 * das kann recht lange dauern, 30 Minuten und mehr! Fasst während des Vorgangs nicht an und lasst das Gerät einfach arbeiten!
7. Verlasst dgTool (möglicherweise müsst ihr `Power` gedrückt halten um das Gerät abzuschalten
8. Verbindet die SD Card mit dem Computer und speichert das eben erstellte Backup an einem sicheren Ort (es sollte im Ordner dgTool zu finden sein), danach legt die SD Card wieder in den 3DS ein

# G. Flashen der NFIRM des **Ziel-Systems** 
**Downgradet NIEMALS dgTool ein Gerät auf dem bereits A9LH installiert ist, sonst werdet ihr GARANTIERT BRICKEN!**
> Nun folgt der eigentliche Downgrade auf 10.7. Beachtet, dass hier die NFIRM gedowngradet wird, nicht die Firmware selbst - daher wird nach dem Downgrade in den Systemeinstellungen immer noch 11.2 zu sehen sein, nicht wundern!

1. Startet dgTool, indem ihr das DSiWare Spiel (z.B. Jagged Alliance) startet und den Speicherstand ausführt
2. Wählt diesmal "Downgrade FIRM to 10.4" und bestätigt
3. Verlasst dgTool (möglicherweise müsst ihr `Power` gedrückt halten um das Gerät abzuschalten
4. Startet das Gerät neu

# H. Exploit Bestätigung
1. Verbindet die SD Card mit eurem PC und kopiert den Inhalt der 3DSident `.zip` in den 3ds Ordner auf der SD Card
2. Legt die SD Card wieder in den 3DS ein und begebt euch in den HBL (z.B. über **Steel Diver: Sub Wars**, es geht auch jeder andere Entry Point)
3. Im HBL startet 3DSident und überprüft ob Folgendes dort steht:
 * Kernel Version: 2.50-11
 * FIRM Version: 2.50-11
 * **Falls eins oder beides nicht stimmt solltet ihr von vorn beginnen!**

Nun könnt ihr zum nächsten Schritt übergehen - dem Downgrade auf Version 9.2. 
# A. Vorbereitungen
1. Entnehmt die SD Card aus dem **Start-System** und steckt sie in euren PC. Auf der SD Card des **Start-Systems** sollte schon ein Ordner namens `files9` vorhanden sein. Falls nicht, erstellt ihn.
2. Entpackt die GodMode9 `.zip`, kopiert `GodMode9.bin`  in den Ordner `/luma/payloads` auf der SD Card des **Start-Systems** und benennt die Datei um in `up_GodMode9.bin`
3. Entpackt die DSiWare injection `.zip`(im Fall von EUR `DSiWare_eur_exidiahax_injection.zip`) und kopiert die `.app` Datei (im Fall von EUR `exidia.app`) und den Ordner `savedata` (also den gesamten Inhalt des `.zip` Archivs) in den Hauptordner der SD Card des **Start-Systems**. Dies sind Dateien die das Spiel Legends of Exidia und einen Spielstand enthalten, mit denen später der Exploit durchgeführt wird.

**Die Schritte 4-7 sind optional, falls ihr noch kein Backup eures aktuellen SysNANDs vom Start-System habt. Habt ihr eins, macht mit Schritt 8 weiter. Bedenkt, dass beim System-Transfer alles aus dem SysNAND gelöscht wird. Falls ihr also keinen EmuNAND auf eurem Start-System benutzt, macht unbedingt ein Backup um eure Spiele und Spielstände nicht zu verlieren!**

4. Entnehmt die SD Card aus dem PC und steckt sie wieder in das **Start-System**
5. Haltet beim Starten die `Start` Taste gedrückt um Decrypt9 zu starten. Dann geht in die SysNAND Options, dann SysNAND Backup/Restore, dann NAND backup (min size) um das Backup zu erstellen
6. Wartet bis es fertig ist und drückt dann `Select` im Hauptmenü um die SD Card zu unmounten, dann steckt die SD Card in euren Computer
7. Kopiert `NANDmin.bin` and `NANDmin.bin.sha` vom Ordner `/files9/` auf der SD Card an einen sicheren Ort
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
13. Drückt die Start Taste um das Gerät neuzustarten
14. Startet euer DSiWare Spiel (z.B. Jagged Alliance)
 * Hier sollte nun das Spiel Legends of Exidia starten
 * Bestätigt den Anfang mit Start und drückt auf Weiter um dann den ersten Spielstand zu starten
 * Wenn ein Fehler angezeigt wird der mit `boot.nds` zu tun hat oder ihr einen Whitescreen bekommt, **dann war der Exploit erfolgreich und ihr könnt bei steelhax weitermachen**
 * Wenn ein Fehler über korrupte Speicherstände angezeigt wird, stellt sicher dass ihr in Schritt 9 **den Inhalt** des `savedata` Ordner kopiert habt, und nicht den Ordner `savedata` selbst
 * Wenn ihr beim Starten des Spiels einen Blackscreen bekommt und sich der 3DS abschaltet, wart ihr sehr wahrscheinlich im EmuNAND statt im SysNAND oder habt versucht das ganze mit einer gecrackten CIA Datei durchzuführen (wie schon gesagt, das funktioniert **NICHT**!)       

# C. steelhax
> Nun installieren wir steelhax, ein HBL Exploit mittels dessen wir später auf dem **Ziel-System** auf den HBL zugreifen können

1.
 
# D. System Transfer

# E. (Optional) Wiederherstellen des **Start-Systems** 

# F. Backup der NFIRM des **Ziel-Systems**

# G. Flashen der NFIRM des **Ziel-Systems** 

# H. Exploit Bestätigung
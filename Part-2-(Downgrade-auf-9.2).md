# Vorbereitungen
1. Verbindet die SD Card mit dem PC, entpackt die sysDowngrader `.zip` und die nimSM `.zip` und kopiert beides in den Ordner `3ds` auf der SD Card
2. Falls auf der SD Card ein Ordner namens `updates` vorhanden ist, löscht ihn
3. Kopiert den Ordner `updates` aus dem 9.2.0 downgrade `.zip` in das Hauptverzeichnis der SD Card
4. Steckt die SD Card wieder in den 3DS
# Downgrading
1. Begebt euch in den HBL und startet nimSM
2. Drückt Y um das Backup zu machen und es zu leeren
 * Dies wird einen Softbrick beim Downgraden verhindern
 * Ein Softbrick ist wenn das System einen Fehler beim Booten anzeigt und kann nur über das Recoverymenü gefixt werden
3. Wartet bis der Vorgang abgeschlossen ist
 * Wenn ein Freeze während svchax auftritt, schaltet das Gerät ab (`POWER` gedrückt halten) und versucht es erneut (kann viele Versuche benötigen)
4. Drückt `START` zum Neustarten und begebt euch wieder in den HBL
5. Startet sysDowngrader
6. Drückt Y um auf 9.2.0 zu downgraden, es werden jetzt die Dateien im Ordner `updates` installiert
 * Wenn ein Freeze während svchax auftritt, schaltet das Gerät ab (`POWER` gedrückt halten) und versucht es erneut (kann viele Versuche benötigen)
7. **WARTET AB**. Drückt nichts, auch nicht wenn es so aussieht als würde nichts passieren
8. Wenn es so aussieht als würde nichts passieren und das nach 30 Sekunden immer noch der Fall ist, könnt ihr das Gerät abschalten und es erneut versuchen
9. Falls vor der Installation ein Fehler auftritt, schaltet das Gerät ab und versucht es erneut
10. Falls während der Installation ein Fehler auftritt, wurde ein partieller Downgrade durchgeführt (was hier zu tun ist folgt später, eigentlich sollte nichts schief gehen, beim Ersteller dieses Tutorials hat es bei mehreren Geräten immer auf Anhieb funktioniert!)
11. Falls während "Rebooting in 10 seconds" ein Freeze auftritt (also wenn es länger als 10 Sekunden dauert), könnt ihr das Gerät einfach mittels `POWER` ausschalten
12. Verbindet die SD Card mit eurem PC und entfernt die `extdata` Dateien vom Home Menü (also löscht den Ordner `Nintendo 3DS/(32 Character ID)/(32 Character ID)/extdata/00000000/00000098`
 * Die 32 Character ID ist eine willkürliche Ansammlung von Zahlen und Buchstaben und bei jedem anders 
13. Packt die SD Card wieder in den 3DS und startet ihn

Damit seid ihr fertig! Euer Gerät ist nun auf Firmware 9.2 und ihr könnt A9LH installieren :) 

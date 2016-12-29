# Vorbereitungen
1. Verbindet die SD Card mit dem PC, entpackt die sysDowngrader `.zip` und die nimSM `.zip` und kopiert beides in den Ordner `3ds` auf der SD Card
2. Falls auf der SD Card ein Ordner namens `updates` vorhanden ist, löscht ihn
3. Kopiert den Ordner `updates` aus dem 9.2.0 downgrade `.zip` in das Hauptverzeichnis der SD Card
4. Steckt die SD Card wieder in den 3DS
# Downgrading

    Get the Homebrew Launcher
    Launch nimSM
    Press (Y) to backup and zero out the nim savegame
        This will prevent any “soft bricks” when downgrading the system
        A “soft brick” is when the system displays an error screen on boot and can only fixed by booting updating to latest version with Recovery Mode (hold A + R + L + Up on boot)
    Wait for it to successfully back up and zero out the nim savegame
        If it freezes while attempting svchax, power off your 3DS by holding the power button and try again (this can take many tries)
    Press (Start) to reboot
    Open sysDowngrader
    Press (Y) to downgrade to 9.2.0
        If it freezes while attempting svchax, power off your 3DS by holding the power button and try again (this can take many tries)
    Wait; do not touch anything even if it appears to freeze
    If, after around 30 seconds, it is still frozen, it is safe to power off and try again
    If you get an error before installation, power off your 3DS by holding the power button and try again (this can take many tries)
    If you get an error in the middle of installation, follow the instructions in the beginning for partial downgrades
    If you freeze on the “Rebooting in 10 seconds” line for longer than 10 seconds, it is safe to power off your 3DS by holding the power button
    Clear Home Menu’s extdata by navigating to the following folder on your SD card: /Nintendo 3DS/(32 Character ID)/(32 Character ID)/extdata/00000000/
        EUR Region: Delete 00000098
        JPN Region: Delete 00000082
        USA Region: Delete 0000008f
        KOR Region: Delete 000000A9
        TWN Region: Delete 000000B1
    Reinsert your SD card into your 3DS and boot
    If you still get a black screen after downgrading and deleting the folder, follow this troubleshooting guide

# Welcome to the BackupConsoleSQL wiki!

(c) by c-m-g  Meier Thomas 2025

## Microsoft SQL Express DB Sicherung – Automatisch

SQL Express automatische Batch Datensicherung um 5, 18, 24 Uhr jeden Tag 3 mal ausgeführt.

![shell sqlbackup exe](https://github.com/user-attachments/assets/e7924c5b-9310-40c4-a939-1b59a708c1e7)


ACHTUNG:  NET Framework 9 wird benötigt – Vorher installieren 
Dazu benötigt man ein XML File - C:\xmlbackupsql

<root>
    <id1>Server=E00021\SQLEXPRESSEROWA;Database=emc;User Id=sa;Password=MNgbOI5cznEPJPhnEb2D;</id1>
    <id2>C:\Backups\emc_</id2>
</root>


Id1 muss der derzeitigen Server=HOSTNAME / eingetragen werden.
Id2  Datensicherungspfad.

Ordner muss in C:\xmlbackupsql\xmlbackupsql.xml stehen.

Backup Ordner ist C:\Backups

<img width="751" height="56" alt="image" src="https://github.com/user-attachments/assets/e62ec28d-e47b-40a7-853e-826a2534b16d" />

EXE Datei

Die EXE Datei kann unter C:\publish abgelegt werden.

<img width="406" height="408" alt="image" src="https://github.com/user-attachments/assets/97dd6172-6de4-4bb3-b0d2-8acffe3b94dd" />

Regedit Eintrag
Computer\HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
Hier muss manuell der Eintrag ergänzt werden.
NEU  Zeichenfolge
Name:  sqlbackup
Wert:  C:\ publish\sqlkopieren.exe /minimized

Bei W11 hier eintragen!
shell:common startup         EXE Verknüpfung …. ablegen

So wenn alles angelegt wurde muss der Rechner neu gestartet werden.
SQL Express automatische Batch Datensicherung um 5, 18, 24 Uhr jeden Tag 3 mal ausgeführt.

Hinweis: Die letzten 10 *.bak werden automatisch gelöscht.



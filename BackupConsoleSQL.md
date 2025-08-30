# Welcome to the BackupConsoleSQL wiki!

(c) by c-m-g  Meier Thomas 2025

## Microsoft SQL Express DB Sicherung – Automatisch

Um die SQL Express Datenbank zu sichern jeden Tag um 5 Uhr muss eine EXE File gestartet sein.

<img width="945" height="548" alt="image" src="https://github.com/user-attachments/assets/efc6c862-e080-4276-ad83-e3a23fd9ed1f" />

ACHTUNG:  NET Framework 9 wird benötigt – Vorher installieren 
Dazu benötigt man ein XML File - C:\xmlbackupsql

<root>
    <id1>Server=E00021\SQLEXPRESSEROWA;Database=emc;User Id=sa;Password=MNgbOI5cznEPJPhnEb2D;</id1>
    <id2>C:\Backups\emc.bak</id2>
</root>

Id2 funktioniert derzeit so nicht.
Id1 muss der derzeitigen Server=HOSTNAME / eingetragen werden.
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
Jeden Tag um 5:00:00 Uhr wird eine Automatisches Backup erstellt.

Hinweis: Die letzten 10 *.bak werden automatisch gelöscht.



![grafik](https://github.com/edgarwas/EKHN/assets/167617138/204c3399-3a90-4788-9831-c1df5d916a0a)

Für jeden Benutzer ist ein Verzeichnis für seine Querys und für seine Ausgaben vorhanden.
Unterhalb des Hauptverzeichnisses. 



**Die Ausgaben:**

In der Regel werden hier Benutzerbezogen alle Ausgaben aus den Druckprogrammen gespeichert.
Dadurch wird sichergestellt, das kein Benutzer dem anderen seine Ausgaben überschreibt.

**Die Definitionen = angelegte Querys**

Hier sind die ind. Querys in Unterverzeichnissen pro Benutzer abgelegt.

Die erzeugten Excel Dateien werden auch in den ind. Verzeichnissen gespeichert.

// ************** ### so sieht der Ausgabe Befehl aus *******************************************************************************
   Append_Output channel 1   (psDataPath(phoWorkspace(ghoApplication))+ "\Query output\" + sNetzUser + " Output"+'\KontoKG.csv') 
// ******************************************************************************************************************************





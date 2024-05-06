
### Procedure onConstrain

In diesem Blogpost möchte ich Ihnen die Procedure OnConstrain vorstellen, die in DataFlex verwendet wird, um die Datensätze zu filtern, die von einem Data Dictionary Object (DDO) gefunden werden können. Die Procedure OnConstrain ist ein Ereignis, das ausgelöst wird, wenn die Nachricht Rebuild_Constraints an ein DDO gesendet wird. In der Procedure OnConstrain können Sie verschiedene Constrain-Befehle verwenden, um Bedingungen für die Felder des DDOs zu definieren.

Die Procedure OnConstrain hat vier Parameter **(das Bsp. bezieht sich auch einen Report)**: nStart, nStop, sStart und sStop. Diese Parameter sind Variablen, die den Anfangs- und Endwert für einen numerischen oder einen Zeichenkettenbereich angeben. Die Parameter werden mit den Get-Befehlen aus den entsprechenden Eigenschaften des DDOs abgerufen. Zum Beispiel wird der Parameter nStart mit dem Befehl Get pnStartRJ To nStart aus der Eigenschaft pnStartRJ des DDOs abgerufen.

Die Procedure OnConstrain verwendet eine Case-Anweisung, um verschiedene Fälle für die Parameter zu behandeln. Zum Beispiel wird im ersten Fall geprüft, ob sowohl nStart als auch nStop ungleich Null sind. Wenn das der Fall ist, wird ein Constrain-Befehl ausgeführt, der das Feld Konto.Rj zwischen nStart und nStop einschränkt. Das bedeutet, dass nur Datensätze gefunden werden können, deren Konto.Rj-Wert innerhalb dieses Bereichs liegt.

Die anderen Fälle behandeln ähnliche Situationen für die anderen Parameter und Felder. Wenn nur einer der Parameter ungleich Null ist, wird ein Constrain-Befehl mit einem Vergleichsoperator (GE für größer oder gleich, LE für kleiner oder gleich) verwendet. Wenn beide Parameter gleich Null oder leer sind, wird kein Constrain-Befehl ausgeführt.

Die Procedure OnConstrain endet mit dem Befehl End_Procedure. Dieser Befehl schließt die Definition der Procedure ab und gibt die Kontrolle an das aufrufende Programm zurück.

Die Procedure OnConstrain ist eine nützliche Möglichkeit, um die Datensätze zu filtern, die von einem DDO gefunden werden können. Sie können die Procedure OnConstrain anpassen, um Ihre eigenen Bedingungen und Felder zu definieren. Sie können auch die Eigenschaft pbInheritConstraints des DDOs auf false setzen, um zu verhindern, dass die Constraints von den übergeordneten DDOs geerbt werden.

Ich hoffe, dieser Blogpost hat Ihnen geholfen, die Procedure OnConstrain besser zu verstehen. Wenn Sie Fragen oder Anregungen haben, hinterlassen Sie bitte einen Kommentar.

Dieses Beispiel sieht in Teilen so aus:

      If (sConstKto = "J") Begin
          Constrain KONTO.RJ eq Steuern.RJ 
          Constrain Konto.Aufl_mm eq "J"
      End
      If (sConstKto = "AJ") Begin  // aktuelles Jahr
          Constrain KONTO.RJ eq Steuern.RJ 
      End

![Filter](https://github.com/edgarwas/SPK/assets/167617138/76d3c6cd-9dd5-4d5e-a495-74b18f1ec1cc)


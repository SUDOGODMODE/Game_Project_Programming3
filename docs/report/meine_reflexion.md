# Selbstreflexion zu «Schiffe versenken»

Max Rufener · Programming 3

## Was ich aus dem Projekt mitnehme

An einem Klick ins Zielfeld lässt sich der Aufbau des ganzen Spiels erklären.
Das Fenster schickt die Koordinate an den Server. Der Spielkern prüft das
Zugrecht und entscheidet, ob der Schuss trifft. Erst nach der Antwort
aktualisiert das Fenster das Brett. So kann ich die Spielregeln unabhängig
von Netzwerk und Oberfläche testen. Ein Schuss ausser der Reihe eignet sich
dafür besonders gut: Der Spieler erhält eine Fehlermeldung, und beim Gegner
ändert sich nichts.

## Geteilter Spielzustand

Für mich ist die Reihenfolge bei zwei fast gleichzeitigen Anfragen der
wichtigste Punkt. Wenn beide Threads das Zugrecht prüfen könnten, bevor
einer den Zustand ändert, könnten sie mit demselben alten Stand
weiterarbeiten. Deshalb hält der Server dieselbe Sperre beim Prüfen,
Ändern und Verteilen des Zustands. Dadurch kann ein langsamer Client den
Versand verzögern. Für zwei Spieler bleibt dieser Aufbau überschaubar.

Auch am Fenster gibt es eine klare Grenze. Der Empfangsthread legt
Nachrichten in eine Queue. Das Tk-Fenster holt sie im Hauptthread ab und
zeichnet den bestätigten Stand. Ausserdem verschickt der Server nur die
Daten, die der jeweilige Empfänger sehen darf. Ein Zuschauer erhält deshalb
die Schüsse und den Punktestand. Die Positionen der Schiffe bleiben auf
dem Server beziehungsweise beim jeweiligen Besitzer.

## Was ich beim nächsten Mal früher prüfen würde

Ich würde früh eine vollständige Partie als wiederholbaren Test anlegen
und daneben einzelne Fehlerfälle prüfen. Für die Revanche sind drei
Beobachtungen wichtig: Nach der ersten Zusage bleibt das Endbrett stehen,
nach der zweiten werden die Bretter geleert, und der Punktestand bleibt
erhalten. Solche Erwartungen würde ich gleich zusammen mit den
Nachrichtenbeispielen aufschreiben. Dann lässt sich auch nach einer
Änderung an der Oberfläche schnell prüfen, ob die Spielregeln noch gelten.

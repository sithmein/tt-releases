# Der clickTT-Spielplangenerator („Meinl-Generator“)

Bedienungsanleitung, Stand Dezember 2026 (Version 2.1.2)

> [!IMPORTANT]
> Es ist nicht garantiert, dass der Generator absolut fehlerfrei ist. Die erstellten Spielpläne sollten also am Ende
> noch einmal überprüft werden.

> [!NOTE]
> Einige Einstellungen und Angaben sind nicht in allen Landesverbänden verfügbar. Bei Angaben, die nur für bestimmte
> Verbände gelten, stehen diese in Klammern.

## Inhalt

- [Installation und Start](#installation-und-start)
- [Bedienung](#bedienung)
- [Anzeigen während der Planung](#anzeigen-während-der-planung)
- [Schwere Verstöße](#schwere-verstöße)
- [Leichte Verstöße](#leichte-verstöße)
- [Auswertung des Spielplans](#auswertung-des-spielplans)
- [Beenden der Generierung](#beenden-der-generierung)
- [Spielplan abspeichern](#spielplan-abspeichern)
- [Erweiterte Einstellungen](#erweiterte-einstellungen)
- [Spezialfall Jugendligen im BTTV](#spezialfall-jugendligen-im-bttv)
- [Hinweise](#hinweise)

## Installation und Start

Der Generator wird als ZIP-Datei mit eigener Java-Laufzeitumgebung veröffentlicht, eine Java-Installation ist also nicht mehr
nötig. Die ZIP-Datei für das eigene Betriebssystem (Windows, macOS, Linux) unter
[Releases](https://github.com/sithmein/tt-releases/releases) herunterladen, entpacken und starten:

- Windows: `Spielplangenerator.bat`
- macOS: `Spielplangenerator.app`
- Linux: `Spielplangenerator.sh`

Alternativ gibt es eine Jar-Datei, die ein installiertes Java 25 oder neuer braucht (Start mit Doppelklick oder
`java -jar <Datei>.jar`).

### Terminwünsche herunterladen

Die Terminwünsche der Liga werden in clickTT unter „Werkzeuge“ heruntergeladen („Terminmeldung für
Meinl-Generator (xml)“). Am besten mit Rechtsklick und „Link/Datei speichern unter“: bei einem normalen Linksklick
verweigern einige Browser den Download oder zerstören die Datei.

![Download der Terminwünsche in clickTT](images/download-clicktt.png)

## Bedienung

Der Generator wurde für eine einfache Bedienung bei gleichzeitig maximaler Funktionalitätsausnutzung entwickelt.

Beim Start muss zuerst der **Landesverband** ausgewählt werden. Damit werden Voreinstellungen gesetzt und Funktionen
aktiviert oder deaktiviert.

![Auswahl des Landesverbands](images/verband-auswaehlen.png)

Im Anschluss müssen die aus clickTT heruntergeladenen **Terminwünsche geladen** werden („Terminwünsche aus Datei
laden…“). Sind die Terminwünsche inkonsistent, werden Warnungsfenster angezeigt. Kann ein Spiel an keinem Tag
stattfinden, nennt die Fehlermeldung für jeden Heimspieltag den Grund (z. B. ein spielfreier Tag oder ein Wochentag
trotz des Wunsches, nicht unter der Woche zu spielen).

Beim Laden einer neuen Liga werden alle Einstellungen (Gewichte, erweiterte Einstellungen, Optionen vor dem Start) auf
die Vorgaben des Verbands und der Datei zurückgesetzt. Mit dem Haken **„aktuelle Einstellungen beibehalten“** im
Dateiauswahldialog werden stattdessen die Einstellungen der bisher geladenen Liga übernommen, z. B. um mehrere Ligen
mit denselben angepassten Gewichten zu planen.

> [!TIP]
> Unter macOS werden im Dateiauswahldialog keine Dateien auf dem „Desktop“ angezeigt. Die Terminwünsche müssen deswegen
> in einen anderen Ordner heruntergeladen werden.

![Laden der Terminwünsche](images/terminwuensche-laden.png)

<img src="images/optionen-start.png" align="right" alt="Optionen vor dem Start">

Vor dem Start lässt sich einstellen,

- ob nur Hin-, nur Rückspiele oder eine komplette Saison geplant werden soll,
- ob eine **Doppelrunde** geplant werden soll (jede Mannschaft spielt zweimal pro Runde gegen die gleiche Mannschaft),
- ob die **hohe Optimierung** aktiviert werden soll (hilft oft bei problematischen Terminwünschen, verlängert aber die
  Laufzeit),
- ob bereits vorhandene Spieltermine aus anderen Ligen ignoriert werden sollen (nur BTTV).

Der Knopf „Generierung starten“ startet den Generator.

<br clear="right">

## Anzeigen während der Planung

Während der Generator arbeitet, werden Informationen über den Status des Generators und den aktuell besten Spielplan im
Hauptfenster angezeigt.

![Hauptfenster während der Generierung](images/hauptfenster-laufend.png)

**Links** sind zu sehen:

- die Anzahl der bereits erzeugten Spielpläne und die Geschwindigkeit des Generators,
- die **Strafpunkte** des aktuell besten Plans (je weniger, desto besser!),
- die Laufzeit,
- auf Wunsch („Verlauf der Strafpunkte“) ein Diagramm, wie sich die Strafpunkte des besten Plans im Lauf der Zeit
  entwickelt haben.

**Rechts** sind Detailinformationen über die Verstöße gegen Terminwünsche und andere Bedingungen des aktuell besten
Plans zu sehen. Es wird jeweils die Summe der einzelnen Verstöße angezeigt.

- Ein Spielplan mit **schweren Verstößen** ist für den Spielbetrieb ungeeignet.
- Ein Spielplan mit **leichten Verstößen** kann verwendet werden, berücksichtigt aber nicht alle Terminwünsche der
  Vereine.

## Schwere Verstöße

<img src="images/schwere-verletzungen.png" align="right" alt="Anzeige der schweren Verletzungen">

- **Zu viele Spiele an einem Tag**: Eine Mannschaft muss mehr als einmal an einem Tag spielen und hat dies nicht
  explizit gewünscht (in Heim- oder Auswärtskoppeln).

- **Fehlende Pflichtspiele** (HTTV, DTTB, BaTTV): Eine oder mehrere Mannschaften haben kein Spiel an einem
  Pflichtspieltag bzw. zu wenige Spiele in einem Monat. Bei ungerader Mannschaftszahl kann maximal eine Mannschaft kein
  Spiel haben.

- **Ungleiche Spielzahl Vor-/Rückrunde**: Eine Mannschaft hat in der Vorrunde mehr oder weniger Spiele als in der
  Rückrunde.

- **Gegner zweimal pro Runde**: Zwei Mannschaften spielen mehr als einmal pro Runde gegeneinander (bzw. mehr als
  zweimal, wenn eine Doppelrunde geplant wird).

- **Zu viele gleichzeitige Heimspiele** (BTTV, HTTV, BaTTV): Die Mannschaften eines Vereins haben mehr Heimspiele zur
  selben Zeit, als in der Halle durchgeführt werden können.

- **Fehlende Heimkoppelspiele** (BTTV, DTTB, TTVWH): Ein unbedingter Heimkoppelspielwunsch ist nicht erfüllt.
  Reichen die Heimspiele einer Mannschaft nicht für alle ihre unbedingten Heimkoppeltage, wird schon beim Laden
  gewarnt; die nicht erfüllbaren Heimkoppeln erscheinen in der Auswertung, zählen aber nicht als Verstoß.

- **Zusammen/im Wechsel mit nicht erfüllt** (HTTV, BaTTV): Ein Wunsch „zusammen mit“ oder „im Wechsel mit“ einer anderen
  Mannschaft ist nicht erfüllt.

<br clear="right">

## Leichte Verstöße

<img src="images/leichte-verletzungen.png" align="right" alt="Anzeige der leichten Verletzungen">

- **Unerwünschte Doppelspieltage** (Sa+So, TTVWH): Eine Mannschaft spielt an einem Wochenende Samstag und Sonntag.

- **Verwendete Ausweichspieltage**: Eine Mannschaft hat ein Spiel an einem ihrer Ausweichspieltage.

- **Nicht erfüllte Auswärtskoppelwünsche** (BTTV, DTTB, TTVWH): Ein Auswärtskoppelspielwunsch einer Mannschaft ist nicht
  erfüllt.

- **Unausgeglichene Heimspielanzahl**: Eine Mannschaft spielt in der Hinrunde öfter zu Hause (oder auswärts) als in der
  Rückrunde.

- **Fehlende optionale Heimkoppelspiele** (BTTV, DTTB, TTVWH): Ein optionaler Heimkoppelspielwunsch ist nicht erfüllt
  worden.

- **Hin- und Rückspiel zu eng beisammen**: Zwischen dem Hin- und Rückrundenspiel zweier Mannschaften liegen weniger als
  die Länge der Halbserie.

- **Schwestermannschaft spielt gleichzeitig** (BTTV): Zwei Mannschaften eines Vereins in derselben Liga
  spielen am gleichen Tag (bei drei Mannschaften eines Vereins ist ein Spiel der ersten und dritten am selben Tag
  erlaubt).

- **Dicht gedrängte Spiele**: Zwischen zwei Spielen einer Mannschaft liegen weniger als die eingestellten Tage
  (Standard: 5).

- **Zu lange Spielpausen**: Zwischen zwei Spielen einer Mannschaft liegen mehr als die eingestellten Tage (Standard:
  14).

- **Keine Heim-/Auswärtsabwechslung**: Eine Mannschaft spielt nicht abwechselnd zu Hause und auswärts (dieser Wert kann
  nie auf 0 sinken).

- **Kein kompletter letzter Spieltag**: Mehr als eine Mannschaft ist bereits einen Spieltag früher fertig.

- **Gerechtigkeitsstrafe**: Je niedriger der Wert, desto ausgeglichener ist der Spielplan für alle Mannschaften.

<br clear="right">

### Spannende Spiele nicht am Ende (HTTV, BaTTV)

Spiele von etwa gleich guten Mannschaften sollen jeweils am Ende der Runde stattfinden. Dazu müssen die Mannschaften in
den erweiterten Einstellungen (Abschnitt „Vermutete Teamstärken“) nach ihrer Spielstärke sortiert werden. In der
Auswertung des Spielplans (Reiter „Text“, Standardformat) steht dann hinter jeder Mannschaft ihre Position in eckigen
Klammern.

![Leichte Verletzungen mit „Spannende Spiele nicht am Ende“](images/leichte-verletzungen-battv.png)

![Sortieren der Mannschaften nach Spielstärke](images/einstellungen-teamstaerken.png)

![Positionen der Mannschaften im Spielplan](images/spielplan-positionen.png)

## Auswertung des Spielplans

Bereits während der Generierung lässt sich der aktuell beste Spielplan mit „Spielplan anzeigen…“ in einem eigenen
Fenster ansehen. Es zeigt nicht nur den Plan, sondern zu jedem Verstoß, wo er entsteht und warum.

![Auswertung des Spielplans, Reiter „Zeitlich“](images/bericht-zeitlich.png)

**Kopfzeile:** Name der Liga, Strafpunkte, Anzahl der schweren (rot) und leichten (gelb) Verstöße und die Uhrzeit, zu
der der angezeigte Plan gefunden wurde („Stand“).

- Mit **„automatisch aktualisieren“** (Standard) zeigt das Fenster immer den neuesten besten Plan des laufenden
  Generators an.
- Ohne diesen Haken bleibt der angezeigte Plan stehen, z. B. um ihn in Ruhe durchzusehen. Ein Hinweisbalken meldet
  dann, wenn ein besserer Plan vorliegt, und „Jetzt anzeigen“ holt ihn.
- Wird die Generierung neu gestartet, ist das Fenster leer, bis der erste Plan des neuen Laufs vorliegt.
- Wird nur die Vorrunde oder nur die Rückrunde geplant, zeigt das Fenster nur die Spiele dieser Saisonhälfte und
  die Verstöße an diesen Spielen und Tagen; Verstöße für ein Team insgesamt oder für die ganze Liga entfallen dann.

**Links** stehen alle Mannschaften mit der Anzahl ihrer schweren und leichten Verstöße. Ein Klick auf eine Mannschaft
wählt sie in den Reitern aus, „Liga gesamt“ zeigt wieder alles.

**Rechts** gibt es vier Reiter:

- **Zeitlich:** alle Spiele nach Datum, mit Heim- und Gastmannschaft. Die Verstöße eines Spiels stehen als farbige
  Marken dahinter (rot = schwer, gelb = leicht, mit Mannschaft und Art des Verstoßes). Eine violett markierte
  Anfangszeit bedeutet, dass sich die beiden Spiele einer Auswärtskoppel zeitlich überschneiden (siehe
  [Spielplan abspeichern](#spielplan-abspeichern)). Mit „Nur gewähltes Team“ und „nur
  Spiele mit Verstößen“ lässt sich die Liste eingrenzen. Fehlt einer Mannschaft an einem Pflichtspieltag ein Spiel,
  erscheint dieser Tag als eigene Zeile. Verstöße ohne Bezug zu einem einzelnen Spiel (z. B. Spielzahl,
  fehlende Heimkoppelspiele, Gerechtigkeitsstrafe) nennt ein Hinweisbalken über der Liste; ein Klick darauf öffnet den Reiter
  „Verstöße“.
- **Nach Team:** jede Mannschaft mit ihren Spielen (Heim/Gast, Gegner) und ihren Strafpunkten.
- **Verstöße:** alle Verstöße einzeln, schwere zuerst, gegliedert nach „An Spielen“, „An einem Tag ohne Spiel“, „Für
  das Team insgesamt“ und „Für die ganze Liga“. Über „Regel“ lässt sich eine Art von Verstoß auswählen.
- **Text:** der Spielplan als Text in den Formaten Standardformat, CSV, Benson, XML oder nach Mannschaften sortiert;
  „In Zwischenablage kopieren“ übernimmt ihn z. B. in eine E-Mail.

**Unten** stehen die Einzelheiten zur ausgewählten Zeile: alle Verstöße des Spiels bzw. der gewählte Verstoß, jeweils
mit Erklärung (z. B. „21 Tage Pause zum vorherigen Spiel (höchstens 14 gewünscht)“), Strafpunkten und den beteiligten
Spielen. Ein Klick auf ein Spiel zeigt es im Reiter „Zeitlich“ und hebt die beteiligten Spiele hervor.

![Reiter „Nach Team“](images/bericht-team.png)

![Reiter „Verstöße“](images/bericht-verstoesse.png)

![Reiter „Text“](images/bericht-text.png)

## Beenden der Generierung

<img src="images/generierung-beenden.png" align="right" alt="Knopf „Generierung beenden“">

Der Generator beendet sich nicht von alleine, sondern muss vom Benutzer gestoppt werden („Generierung beenden“).

Der Generator kann beliebig oft neu gestartet werden, die zuletzt erzeugten Spielpläne werden dabei allerdings
verworfen.

<br clear="right">

## Spielplan abspeichern

Der fertige Spielplan wird mit „Spielplan in Datei speichern…“ abgespeichert. Zum Import in clickTT das
**Benson-Format** verwenden (im Dialog bereits vorausgewählt, als Dateiname wird der Name der Terminwünsche ohne
Endung vorgeschlagen) und die Datei anschließend in clickTT unter „Werkzeuge“ importieren.

Der Generator plant Auswärtskoppeln nur auf passende Tage, die Anfangszeiten übernimmt er aus den Terminwünschen.
Überschneiden sich dabei die Anfangszeiten der beiden Spiele einer Auswärtskoppel, listet ein Hinweis beim Speichern
diese Spiele auf. Ihre Anfangszeiten müssen nach dem Import in clickTT von Hand angepasst werden.

![Speichern im Benson-Format](images/speichern-dialog.png)

![Import in clickTT](images/clicktt-import.png)

## Erweiterte Einstellungen

Über die „erweiterten Einstellungen“ lassen sich viele Aspekte der Generierung feiner einstellen. Sie sind in
verschiedene Abschnitte unterteilt; welche Einstellungen verfügbar sind, hängt vom Landesverband ab.

### Gewichtungen

![Abschnitt „Gewichtungen“](images/einstellungen-gewichtungen.png)

Durch Verschieben der Regler lässt sich das Verhältnis der einzelnen Bedingungen anpassen: je weiter ein Regler nach
rechts gezogen wird, desto höher ist das Gewicht dieser Bedingung im Verhältnis zu den anderen. Ganz links (0) wird die
Bedingung nicht mehr berücksichtigt und auch nicht mehr als Verstoß angezeigt. Änderungen wirken sofort, auch während
der Generierung. Welche Zeilen erscheinen, hängt vom Verband ab (in Klammern angegeben); die Verstöße selbst sind oben im
Abschnitt über die leichten Verstöße beschrieben.

- **Unerwünschte Doppelspieltage** (DTTB, TTVWH): Gewicht für Spiele einer Mannschaft an zwei aufeinanderfolgenden
  Tagen, wenn sie das nicht wünscht.

- **Verwendung von alternativen Heimspieltagen** (HTTV, BaTTV, DTTB): Gewicht für Heimspiele an einem
  Ausweichspieltag der Mannschaft.

- **Nicht erfüllte Auswärtskoppelwünsche** (BTTV, DTTB, TTVWH): Gewicht für nicht erfüllte Auswärtskoppelwünsche.
  - **Spezialbehandlung für Auswärtskoppelspiele**: Bei Auswärtskoppeln am selben Tag kommen für beide Spiele nur noch
    Tage in Frage, an denen beide Heimmannschaften zu Hause und die Gastmannschaft auswärts spielen kann. Das erhöht die
    Chance, dass die Koppelpaarung erfüllt wird, schränkt den Plan aber ein. Die Einstellung lässt sich nur ändern, solange der
    Generator nicht läuft, und wirkt ab dem nächsten Start.

- **Ungleiche Heimspielanzahl**: Gewicht für eine unterschiedliche Zahl von Heimspielen einer Mannschaft in Hin- und
  Rückrunde. Ein Heimspiel Unterschied ist immer erlaubt (z. B. 5:4).
  - **Maximaler Unterschied**: Bis zu diesem Unterschied wächst die Strafe langsam (mit dem Quadrat des
    Unterschieds), darüber ist sie sehr hoch. Bei 2 ist z. B. 6:4 noch vertretbar, 7:3 nicht mehr; bei 0 oder 1
    gilt schon 6:4 als zu viel.

- **Optionale Heimkoppelspiele** (BTTV, DTTB, TTVWH): Gewicht für nicht erfüllte optionale Heimkoppelwünsche.

- **Schwestermannschaft spielt gleichzeitig** (BTTV): Gewicht für Spiele zweier Mannschaften eines Vereins in derselben
  Liga am selben Tag.

- **Hin- und Rückspiel zu eng beisammen**: Gewicht für Hin- und Rückspiel zweier Mannschaften, die zu kurz
  hintereinander stattfinden.

- **Dicht gedrängte Spiele**: Gewicht für zu kurze Abstände zwischen zwei Spielen einer Mannschaft. Was „zu kurz“
  ist, wird unter [Spielabstände](#spielabstände) eingestellt (Mindesttage oder ein Wochenende zwischen zwei Spielen).

- **Zu lange Spielpausen**: Gewicht für zu lange Pausen zwischen zwei Spielen einer Mannschaft. Die Höchstzahl an Tagen
  wird unter [Spielabstände](#spielabstände) eingestellt.

- **Keine Heim-/Auswärtsspielabwechslung**: Gewicht für aufeinanderfolgende Heim- bzw. Auswärtsspiele einer Mannschaft;
  je länger die Folge, desto höher die Strafe.
  - **Maximal aufeinanderfolgende gleiche Spiele**: Längere Folgen werden sehr hoch bestraft. Bei 2 sind z. B.
    `…HAAH…` oder `…AHHA…` noch vertretbar, `…HAAAH…` oder `…AHHHA…` nicht mehr.

- **Kein kompletter letzter Spieltag**: Gewicht für Mannschaften, die am letzten Spieltag einer Runde nicht mehr
  spielen.

- **Nichterfüllung von zusammen/im Wechsel mit ist leichter Verstoß** (HTTV, BaTTV): Ist der Haken gesetzt, zählt ein
  nicht erfüllter Wunsch „zusammen mit“ oder „im Wechsel mit“ nur als leichter statt als schwerer Verstoß und wird
  damit weniger stark berücksichtigt.

- **Spannende Spiele nicht am Ende der Runde** (HTTV, BaTTV): Gewicht dafür, dass das letzte Spiel einer Mannschaft in einer
  Runde nicht gegen eine etwa gleich starke Mannschaft stattfindet (siehe
  [Spannende Spiele nicht am Ende](#spannende-spiele-nicht-am-ende-httv-battv)).

- **Gerechtigkeitsstrafe**: Gewicht dafür, wie ungleich die Strafpunkte auf die Mannschaften verteilt sind (die
  Standardabweichung der Strafpunkte der einzelnen Mannschaften). Je höher, desto eher verteilt der Generator die
  Verstöße gleichmäßig, statt einzelne Mannschaften stark zu benachteiligen.

### Spielabstände

![Abschnitt „Spielabstände“](images/einstellungen-spielabstaende.png)

- Koppelspiele lassen sich verbieten, auch wenn in den Terminwünschen entsprechende Angaben gemacht wurden.
- **Wochenende zwischen zwei Spielen**: Ist der Haken gesetzt, gelten zwei Spiele einer Mannschaft in derselben
  Kalenderwoche als „dicht gedrängt“; sonst zählt die Zahl der Tage dazwischen.
- **Mindesttage zwischen zwei Spielen**: Liegen weniger Tage zwischen zwei Spielen einer Mannschaft, gelten sie als
  „dicht gedrängt“ (nur ohne den Haken bei „Wochenende zwischen zwei Spielen“).
- **Maximaltage zwischen zwei Spielen**: Längere Pausen zählen als „zu lange Spielpausen“.
- **Minimale Pause zwischen Heim- und Auswärtsspiel**: wird diese Pause zwischen zwei Spielen einer Mannschaft
  unterschritten, zählen die Spiele als „zu viele Spiele an einem Tag“.

### Daten

![Abschnitt „Daten“](images/einstellungen-daten.png)

Beginn und Ende der einzelnen Runden lassen sich manuell verändern. Das ist in kleinen Ligen vorteilhaft, um den Plan
kompakter zu machen.

> [!NOTE]
> Diese Einstellung wird nirgends dauerhaft gespeichert, die Originaldaten aus clickTT werden nicht verändert!

### 60km-Regel

![Abschnitt „60km Regel“](images/einstellungen-60km.png)

Findet die „60km-Regel“ in der Liga Anwendung und kann aufgrund der Vereinsangaben kein gültiger Plan erzeugt werden,
lassen sich einzelne Angaben außer Kraft setzen.

- Das Fenster zeigt eine Liste aller von der 60km-Regel betroffenen Spiele.
- Durch Setzen des Hakens wird der Vereinswunsch bei der Planung ignoriert, und das Spiel kann auch unter der Woche
  stattfinden.
- Welche Tage als „Wochenende“ zählen, kann ebenfalls hier eingestellt werden.

### Minimalspiele

Für jeden Monat bzw. Zweimonatsblock lässt sich eine Mindestanzahl an Spielen pro Mannschaft festlegen.

> [!WARNING]
> Hat eine Mannschaft für den Monat zu wenige Spieltage (heim und/oder auswärts) gemeldet, kann kein gültiger Spielplan
> erzeugt werden.

Die Terminwünsche werden durch diese Einstellung nicht verändert.

![Minimalspiele pro Monat](images/einstellungen-minimalspiele-monat.png)

![Minimalspiele pro Zweimonatsblock](images/einstellungen-minimalspiele-zweimonat.png)

## Spezialfall Jugendligen im BTTV

In den Jugendligen in Bayern werden Vor- und Rückrunde komplett separat geplant. Deswegen kann entweder ein
Hinrunden- oder ein Rückrundenspielplan erstellt werden; der Generator erkennt das anhand der Eingabedatei automatisch.

![Jugend: nur Vorrunde](images/jugend-vorrunde.png) ![Jugend: nur Rückrunde](images/jugend-rueckrunde.png)

Bei wenigen Mannschaften kann eine Doppelrunde geplant werden. Der Generator verwendet dann intern eine Kurzsaison
(September bis Dezember bzw. Januar bis April) und plant darin eine Hin- und eine Rückrunde.

![Jugend: Doppelrunde](images/jugend-doppelrunde.png)

Die Saisonmitte ist mit 15.10. bzw. 15.03. voreingestellt und kann in den erweiterten Einstellungen (Abschnitt „Daten“)
angepasst werden.

![Saisonmitte in den erweiterten Einstellungen](images/jugend-saisonmitte.png)

## Hinweise

Es ist nicht garantiert, dass der Generator den bestmöglichen Spielplan findet! Die erzeugten Spielpläne sind aber in der Regel deutlich besser als „per Hand“ erstellte.

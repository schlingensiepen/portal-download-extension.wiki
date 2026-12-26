# Portal-Download: Benutzerhandbuch

Dieses Handbuch beschreibt Version 1.1.0 der Browser-Erweiterung. English: [[User Manual|User-Manual]].

**Inhalt**

1. [Warum es das gibt](#1-warum-es-das-gibt)
2. [Was sie tut](#2-was-sie-tut)
3. [Installieren](#3-installieren)
4. [Erste Schritte](#4-erste-schritte)
5. [Im Alltag](#5-im-alltag)
6. [Dokumente in einem Portal finden und herunterladen](#6-dokumente-in-einem-portal-finden-und-herunterladen)
7. [Ein Portal, bei dem es hakt](#7-ein-portal-bei-dem-es-hakt)
8. [Datenschutz in Kürze](#8-datenschutz-in-kürze)
9. [Mithelfen](#9-mithelfen)
10. [Fehlersuche und Fragen](#10-fehlersuche-und-fragen)

[Mitmachen](#mitmachen)

## 1. Warum es das gibt

Der Autor sagt es so:

> Rechnungen, Bescheide und Abrechnungen kommen bei vielen Unternehmen nicht mehr per Post oder E-Mail, sondern liegen nur noch in einem Portal, aus dem ich sie mir selbst holen muss. Das ist eine absolute Unart. Jedes Unternehmen hat sein eigenes Portal, ein einheitliches Verfahren gibt es nicht, und der einzige Grund, den ich mir dafür vorstellen kann, ist die Einbildung, so ließe sich die Zustellung beweisen. Mich nervt das gewaltig. portal-download löst das Problem nicht, es macht es für mich nur erträglicher, und zufrieden bin ich damit nicht. Die [GitHub-Diskussionen](https://github.com/schlingensiepen/portal-download-extension/discussions) sind offen und werden gelesen: Tragt dort bitte Erfahrungen, Wünsche, Verbesserungsvorschläge und Bugs ein.

## 2. Was sie tut

![Das Seitenpanel mit vier Vorgängen, von „2 Tage überfällig“ bis „fällig in 18 Tagen“, neben der Rechnungsseite eines erfundenen Stadtwerke-Portals](images/screenshot-1-de.png)

Die Erweiterung zeigt Deine fälligen Portal-Downloads in einer Liste im Seitenpanel des Browsers. Das Portal öffnet sich daneben in einem normalen Tab.

- Du siehst, welches Portal dran ist, das dringendste zuerst.
- Du kopierst die Zugangsdaten mit einem Klick.
- Die Erweiterung findet die Dokumente in der Portalseite und lädt sie nacheinander herunter.
- Du schließt den Lauf ab: Er hat geklappt oder nicht. Daraus ergibt sich die nächste Fälligkeit.

Sie meldet Dich nie an und tippt nie für Dich; in der Portalseite klickt sie nur die Download-Knöpfe, die Du angehakt hast. Sie arbeitet nur, wenn Du klickst.

Drei Wörter kommen immer wieder vor:

- Ein **Vorgang** ist ein Portal mit seinen Zugangsdaten und seinem Rhythmus.
- Ein **Backend** ist eine Quelle von Vorgängen. Es gibt zwei Arten:
  - den **lokalen Speicher**: Die Vorgänge liegen nur in diesem Browser, verschlüsselt. Du brauchst keinen Server.
  - einen **Portal-Download-Dienst**: Ein kleiner Kreis von Menschen teilt sich eine Liste von Vorgängen. Jemand aus dem Kreis betreibt den Dienst.
- Ein **Lauf** ist ein Besuch in einem Portal, den Du als geklappt oder nicht geklappt abschließt.

Du kannst den lokalen Speicher nutzen, einen oder mehrere Dienste, oder beides zugleich.

Das Panel gibt es auf Deutsch, Englisch, Französisch, Spanisch, Portugiesisch (Brasilien und Portugal) und Chinesisch (vereinfacht und traditionell).

## 3. Installieren

Die Erweiterung ist für Chrome und Edge ab Version 121 und für Firefox ab Version 140. Für Safari gibt es sie nicht.

### Firefox

Installiere sie von ihrer Seite auf addons.mozilla.org: <https://addons.mozilla.org/firefox/addon/0ddcaa2ae78346fdb5cc/>. Klicke dort auf *Zu Firefox hinzufügen*.

Willst Du eine neuere Version ausprobieren, bevor sie auf addons.mozilla.org ist, kann Firefox sie nur für die laufende Sitzung laden:

1. Lade `portal-download-<version>.zip` aus einem [Release](https://github.com/schlingensiepen/portal-download-extension/releases) herunter und entpacke die Datei.
2. Öffne `about:debugging#/runtime/this-firefox`.
3. Klicke auf *Temporäres Add-on laden…* und wähle die Datei `manifest.json` im entpackten Ordner.

Firefox entfernt ein temporäres Add-on beim Neustart wieder. Ist die Version von addons.mozilla.org installiert, ist sie so lange ausgeschaltet, kommt nach dem Neustart zurück und behält ihre Daten. Wenn nicht, ist der lokale Speicher des temporären Add-ons nach dem Neustart vielleicht weg. Halte Deine Vorgänge auf einem Dienst, oder exportiere sie vorher (siehe [Vorgänge sichern und umziehen](#vorgänge-sichern-und-umziehen)).

Ein Release kann auch eine signierte Datei `portal-download-<version>.xpi` enthalten. So installierst Du sie: herunterladen, `about:addons` öffnen und im Zahnrad-Menü *Add-on aus Datei installieren…* wählen.

### Chrome und Edge

**Warum nicht aus dem Edge-Add-ons-Store?** Bei Microsoft kann man sich als neuer Entwickler gerade nicht registrieren. *Get started* für das Edge-Programm führt zurück auf die Startseite des Partner Centers, das Anmeldeformular erscheint nie. Viele Entwickler melden dasselbe ([#901](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/901), [#905](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/905), [#907](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/907), [#908](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/908), [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/6062521/microsoft-edge-program-get-started-redirects-to-pa)); Microsoft hat die Meldungen ohne Lösung geschlossen und verweist auf seinen Partner-Center-Support. Sobald die Registrierung geht, kommt die Erweiterung auch dorthin.

Lade die Erweiterung aus der ZIP-Datei eines [Release](https://github.com/schlingensiepen/portal-download-extension/releases):

1. Lade `portal-download-<version>.zip` herunter.
2. Entpacke die Datei in einen Ordner, der bleibt. Der Browser lädt die Erweiterung bei jedem Start aus diesem Ordner.
3. Öffne `chrome://extensions` (Edge: `edge://extensions`).
4. Schalte den *Entwicklermodus* ein.
5. Klicke auf *Entpackte Erweiterung laden* und wähle den Ordner.

Der Browser erinnert ab und zu daran, dass eine Entwickler-Erweiterung aktiv ist. Er nennt vielleicht auch zwei Manifest-Schlüssel, die er nicht kennt; sie sind für Firefox. Beides ist harmlos.

### Aus dem Quelltext

Der Browser kann den Quelltext-Ordner laden, wie er ist. Es muss vorher nichts gebaut werden.

1. Hol Dir den Quelltext von der [Projektseite](https://github.com/schlingensiepen/portal-download-extension): Klicke auf *Code*, dann auf *Download ZIP*, und entpacke die Datei; oder klone das Repository mit git.
2. **Firefox:** Öffne `about:debugging#/runtime/this-firefox`, klicke auf *Temporäres Add-on laden…* und wähle die Datei `manifest.json` im obersten Ordner des Quelltexts (wo auch `README.md` liegt). Firefox entfernt es beim Neustart wieder.
3. **Chrome und Edge:** Öffne `chrome://extensions` (Edge: `edge://extensions`), schalte den *Entwicklermodus* ein, klicke auf *Entpackte Erweiterung laden* und wähle den Ordner. Der Ordner muss bleiben, wo er ist.

### Der Knopf in der Symbolleiste

Der Knopf in der Symbolleiste öffnet das Seitenpanel (Firefox: die Seitenleiste). In Chrome und Edge heftest Du ihn zuerst an: Klicke auf das Puzzleteil in der Symbolleiste, dann auf die Stecknadel neben *Portal-Download*. In Firefox steckt er zuerst im Menü *Erweiterungen*: Klicke auf das Puzzleteil, dann auf das Zahnrad neben *Portal-Download* und *An Symbolleiste anheften*.

### Berechtigungen, nach denen der Browser später fragt

Um manche Berechtigungen bittet die Erweiterung erst, wenn sie gebraucht werden:

- **Zugriff auf eine Adresse.** Der Browser fragt, wenn Du einen Dienst hinzufügst oder ein Portal zum ersten Mal durchsuchst. Der Zugriff gilt nur für diese Adresse.
- **Downloads.** Der Browser fragt, wenn Du zum ersten Mal auf *Herunterladen starten* klickst. Lehnst Du ab, markiert die Erweiterung nur.

Der Browser nennt eine Berechtigung vielleicht *Browserverlauf lesen* oder ähnlich. Das ist sein allgemeiner Text. Solange das Panel offen ist, folgt die Erweiterung nur der Adresse und dem Titel des Tabs, den Du gerade ansiehst, im Arbeitsspeicher. Sie speichert und sendet beides nicht.

### Aktualisieren

- **Firefox, von addons.mozilla.org:** Firefox aktualisiert die Erweiterung selbst.
- **Firefox, aus der `.xpi`-Datei:** Aktualisiert Firefox sie nicht, installiere die neuere Datei auf dem gleichen Weg.
- **Firefox, temporär geladen:** Lade die neuere ZIP-Datei auf dem gleichen Weg, nach jedem Neustart wieder.
- **Chrome und Edge:** Lade die neue ZIP-Datei herunter. Ersetze den Inhalt des Ordners damit. Klicke dann unter `chrome://extensions` auf den Neu-laden-Pfeil auf der Karte der Erweiterung.

Deine Backends und Vorgänge bleiben.

Erweiterung und Dienst müssen dieselbe Version der Schnittstelle sprechen. Weichen die Versionen einmal ab, sagt das Panel es; dann braucht die Erweiterung oder der Dienst ein Update. Siehe [Abschnitt 10](#10-fehlersuche-und-fragen).

### Entfernen

1. Für jeden Dienst: Wähle ihn im Backend-Menü, klicke auf **⚙**, dann auf *Dienst entfernen*. Das widerruft auch den Zugang der Erweiterung auf diesem Dienst.
2. Exportiere die Vorgänge des lokalen Speichers, wenn Du sie behalten willst.
3. Entferne die Erweiterung auf der Erweiterungsseite des Browsers.

Wer die Erweiterung entfernt, löscht alles, was sie in diesem Browser gespeichert hat. Hast Du Schritt 1 ausgelassen, widerrufe das Gerät in der Web-App des Dienstes unter **Meine Geräte**.

## 4. Erste Schritte

### Das Panel im Überblick

| Wo | Was |
|---|---|
| Oben links | **Das Backend-Menü.** *Alle* zeigt die Vorgänge aller Backends in einer Liste. Wählst Du ein Backend, siehst Du nur dessen Vorgänge. |
| Oben, **+** | *Dienst oder lokalen Speicher hinzufügen*. |
| Oben, **⚙** | *Gewähltes Backend verwalten*. Wähle zuerst ein Backend; unter *Alle* ist der Knopf ausgegraut. |
| Mitte | Die Liste der Vorgänge, das dringendste zuerst. Unter *Alle* nennt jeder Vorgang sein Backend. |
| Fuß | *Projektseite*, *Feedback*, die Version und das Sprachmenü. Sein erster Eintrag ist *Wie der Browser*. |

### Weg 1: Vorgänge in diesem Browser halten (ohne Server)

1. Klicke auf den Knopf in der Symbolleiste. Das Panel sagt *Noch kein Backend*.
2. Klicke auf *Dienst oder lokalen Speicher hinzufügen* oder oben auf **+**.
3. Gib unter *Vorgänge in diesem Browser halten* eine Passphrase mit mindestens zehn Zeichen ein, zweimal.
4. Klicke auf *Lokalen Speicher anlegen*. Das Backend-Menü zeigt jetzt *Dieser Browser*.

Zur Passphrase:

- **Eine vergessene Passphrase lässt sich nicht wiederherstellen.** Die Vorgänge dieses Browsers sind dann verloren, außer Du hast sie exportiert. Exportiere sie ab und zu.
- Die Erweiterung fragt nach jedem Browserstart einmal nach der Passphrase.
- Die **Passphrase** schützt den Speicher. Ein **Passwort** schützt eine exportierte Datei. Das sind zwei verschiedene Dinge.

Unter **⚙** von *Dieser Browser* findest Du *Vorgänge exportieren*, *Datei einlesen*, *Passphrase ändern*, *Jetzt sperren* und *Lokalen Speicher löschen*.

### Weg 2: einen Dienst hinzufügen

Wer einen Portal-Download-Dienst betreibt, gibt Dir einen Einladungslink.

Wie man einen Dienst aufsetzt, Personen einlädt und ihn sichert, beschreibt das [Handbuch des Dienstes](https://github.com/schlingensiepen/portal-download/blob/main/docs/handbuch.md). Dort steht auch, dass alle Personen eines Dienstes dieselben Vorgänge und Zugangsdaten sehen.

1. **Sorge zuerst dafür, dass Dein Computer dem Zertifikat des Dienstes vertraut.** Folge der Anleitung zu Zertifikaten im [Handbuch des Dienstes](https://github.com/schlingensiepen/portal-download/blob/main/docs/handbuch.md#3-das-zertifikat-einrichten). Chrome und Edge zählen ein Zertifikat nicht, das nur auf einer Warnseite angenommen wurde. Weißt Du nicht, wie das geht, frag die Person, die den Dienst betreibt; sie gibt Dir die Zertifikatsdatei und die Schritte.
2. Öffne den Einladungslink in einem Tab. Die Seite *Einladung annehmen* erscheint. Lass sie, wie sie ist; Du musst dort nichts annehmen.
3. Klicke im Panel auf **+**, dann auf *Einladung aus dem aktuellen Tab übernehmen*.
4. Der Browser fragt, ob die Erweiterung auf die Adresse des Dienstes zugreifen darf. Erlaube es.

Das Backend-Menü zeigt jetzt den Dienst, und die Liste zeigt seine Vorgänge.

- Nutzt Du schon die Web-App des Dienstes, öffne dort **Meine Geräte** und klicke statt Schritt 2 auf **Zur Erweiterung hinzufügen**. Dieser Link gilt einmal, innerhalb einer Stunde.
- Die Erweiterung bekommt einen eigenen Zugang. Er steht im Dienst bei Deinen Geräten und lässt sich dort widerrufen.
- **Auf einem Dienst liegen die Zugangsdaten im Klartext, sichtbar für alle, die ihn nutzen.**
- Unter **⚙** eines Dienstes findest Du *Web-App öffnen*. Personen, Geräte, Agenten und das volle Backup eines Dienstes werden dort verwaltet.

### Dein erster Vorgang

1. **Wähle ein Backend** im Backend-Menü, zum Beispiel *Dieser Browser*.
2. **Öffne die Anmeldeseite des Portals** in einem Tab.
3. **Klicke auf *Aktuelle Seite als Vorgang eintragen*.** Das Formular *Neuer Vorgang* öffnet sich. Titel und Adresse kommen aus dem Tab.
4. **Fülle das Formular aus** und klicke auf *Anlegen*:

   | Feld | Bedeutung |
   |---|---|
   | *Titel* | Der Name in der Liste. |
   | *Einstiegsseite (URL)* | Die Adresse des Portals. |
   | *Alle wie viele Wochen?* | Wie oft der Download fällig ist. Vier Wochen, wenn Du nichts änderst. |
   | *Nach Fehlschlag, Tage* | Wann es nach einem gescheiterten Lauf wieder versucht wird. Zwei Tage, wenn Du nichts änderst. |
   | *Benutzername*, *Passwort* | Die Zugangsdaten des Portals. |
   | *Anleitung* | Eine Notiz für Dich: was wohin abgelegt wird. |

Der Vorgang ist heute fällig und steht in der Liste.

*Aktuelle Seite als Vorgang eintragen* ist unter *Alle* ausgegraut. Wähle zuerst ein Backend.

### Vorgänge sichern und umziehen

Vorgänge reisen als ZIP-Datei: vom lokalen Speicher zu einem Dienst, zwischen zwei Diensten oder in einen anderen Browser. Wähle ein Backend und klicke dann auf **⚙**.

**Vorgänge exportieren**

- **Mit Passwort:** Gib ein Passwort für die Datei ein und klicke auf *Verschlüsselt herunterladen*. Die Datei ist mit AES-256 verschlüsselt.
- **Ohne Passwort:** Klicke auf *Ohne Passwort herunterladen*. Auf dem Knopf steht dann *Zugangsdaten im Klartext – wirklich?*. Klicke innerhalb von vier Sekunden ein zweites Mal; sonst wird nichts geschrieben.

Die Datei heißt `portal-download-jobs-<Datum>.zip`. Der Browser speichert sie dort, wo er Downloads speichert. Sie enthält alle Vorgänge mit ihren Zugangsdaten, ihren Verlauf und die gelöschten Vorgänge. **Ohne Passwort stehen die Zugangsdaten darin im Klartext.**

Das Passwort hat 8 bis 200 Zeichen: Buchstaben A bis Z und a bis z, Ziffern, Satzzeichen und Leerzeichen. Umlaute und andere Nicht-ASCII-Zeichen sind nicht erlaubt, auch kein Leerzeichen am Anfang oder Ende.

**Datei einlesen**

1. Wähle unter *Datei einlesen* eine Datei aus dieser Erweiterung oder aus einem Portal-Download-Dienst. Gib ihr Passwort ein, falls sie eines hat.
2. Klicke auf *Zeigen, was sich ändern würde*. Noch wird nichts geändert.
3. Die Vorschau zeigt drei Gruppen: *Übernommen, weil neu*, *Übernommen, weil gleich* und *Entscheide bitte*.
4. Wähle bei den Vorgängen der dritten Gruppe je Feld zwischen *Hier* und *In der Datei*. Gewählt ist schon die neuere Seite, bei der Fälligkeit die nähere.
5. Klicke auf *Einlesen*.

Kein Lauf geht verloren. Einlesen kopiert. Um Vorgänge umzuziehen, lies sie im anderen Backend ein und lösche sie dann dort, wo sie waren. Liest Du später eine Datei ein, die einen hier gelöschten Vorgang noch enthält, sagt die Vorschau *Hier gelöscht am …* und lässt ihn weg, außer Du wählst *zurückholen*.

## 5. Im Alltag

### Die Liste der fälligen Vorgänge

Klicke auf den Knopf in der Symbolleiste. Die Liste zeigt Deine Vorgänge, das dringendste zuerst. Jeder Vorgang sagt, wann er fällig ist, zum Beispiel *heute fällig*, *morgen fällig*, *fällig in 5 Tagen* oder *3 Tage überfällig*.

Hast Du einen lokalen Speicher, zeigt das Panel nach einem Browserstart zuerst die Karte *Gesperrt*. Gib die Passphrase ein und klicke auf *Entsperren*.

### Ein Portal öffnen

1. **Klicke auf den Vorgang** in der Liste.
2. **Klicke auf *Portal in neuem Tab öffnen*.** Das Panel bleibt neben dem Portal.

### Die Zugangsdaten kopieren

Klicke neben dem Benutzernamen auf *Kopieren* und füge ihn im Portal ein. Mach dasselbe mit dem Passwort. *Anzeigen* zeigt das Passwort; *Verbergen* verbirgt es wieder.

Du meldest Dich selbst an, von Hand. Die Erweiterung tut das nie.

### Herunterladen

Lade herunter, weswegen Du gekommen bist. Die Erweiterung kann die Dokumente für Dich finden und herunterladen: siehe [Abschnitt 6](#6-dokumente-in-einem-portal-finden-und-herunterladen). Du kannst auch von Hand herunterladen.

### Einen Lauf abschließen

1. Schreib zuerst eine Notiz, wenn Du magst (*Notiz (optional)*).
2. Klicke auf *Hat geklappt* oder *Hat nicht geklappt*.
3. Der Knopf fragt *Wirklich?*. Klicke innerhalb von vier Sekunden noch einmal.

Das Panel sagt dann *Erledigt – wieder fällig am …*. Nach *Hat geklappt* ist das heute plus die Wochen des Vorgangs. Nach *Hat nicht geklappt* ist es heute plus die Tage nach einem Fehlschlag. *Weiter zum nächsten* führt zurück zur Liste.

Das Herunterladen von Dokumenten schließt keinen Lauf ab. Das tust immer Du selbst.

### Einen Vorgang ändern oder löschen

*Bearbeiten* und *Löschen* unter einem Vorgang ändern oder entfernen ihn. *Bearbeiten* hat auch die *Nächste Fälligkeit*: Dort verschiebst Du einen Termin. *Löschen* zeigt dann *Wirklich?*; klicke innerhalb von vier Sekunden noch einmal.

## 6. Dokumente in einem Portal finden und herunterladen

Sobald Du im Portal angemeldet bist, kann die Erweiterung die Dokumente in der Seite finden und für Dich herunterladen.

### Schritt für Schritt

1. **Melde Dich im Portal an** und öffne die Seite mit den Dokumenten, zum Beispiel die Liste der Rechnungen.
2. **Klicke auf *Dokumente auf dieser Seite finden*.** Der Knopf steht in einem geöffneten Vorgang, unter *Portal in neuem Tab öffnen*; von dort gehen die Dateien in den Ordner des Vorgangs. Er steht auch in der Liste der Vorgänge, für eine Seite, die zu keinem Vorgang gehört. Beim ersten Mal für ein Portal fragt der Browser, ob die Erweiterung auf diese Website zugreifen darf. Lehnst Du ab, wird nichts durchsucht.
3. **Sieh Dir die Liste an.** Das Panel listet alles auf, was nach einem Dokument aussieht, mit einer Nummer. Ein Klick auf einen Namen scrollt dorthin.

   ![Die Karte „Dokumente auf dieser Seite“ im Panel: 7 gefunden, der Knopf „Herunterladen starten (7 angehakt)“, darunter die angehakten Dokumente mit ihren Nummern und dem Knopf „Nur dieses laden“](images/docs-found-de.png)

   Was angehakt ist, ist in der Seite gelb markiert und trägt dort dieselbe Nummer. Nur die angehakten Dokumente sind markiert.

   ![Die Rechnungsseite eines erfundenen Portals: sieben Rechnungslinks, jeder gelb umrahmt und mit einer Nummer von 1 bis 7](images/page-highlighted-de.png)

4. **Wähle aus.** Angehakt sind die Dokumente, die neu und sicher Downloads sind. Nimm den Haken weg, wo es kein Dokument ist, und hake an, was Du außerdem haben willst. *Alle anhaken* hakt jedes sichere an, auch die schon früher geladenen, und lässt die zweifelhaften in Ruhe. *Keine* nimmt alle Haken weg.
5. **Klicke auf *Herunterladen starten*,** oder auf *Nur dieses laden* neben einem einzelnen Dokument. Beim ersten Mal fragt der Browser nach der Berechtigung zum Herunterladen. Die Erweiterung arbeitet die Liste dann ab, ein Dokument nach dem anderen, mit anderthalb Sekunden Pause nach jedem, und zeigt neben jedem, was geschehen ist. *Anhalten* beendet es sofort; ein laufender Download wird vielleicht noch fertig. Auch das Verlassen dieser Ansicht hält es an.
6. **Weitere Seiten:** Verteilt das Portal seine Dokumente auf mehrere Seiten, öffne die nächste Seite und klicke auf *Neu suchen*.

*Markierung entfernen* nimmt die gelben Marken von der Seite. Das Schließen des Panels tut dasselbe und beendet die Downloads.

Schließe danach den Lauf wie immer mit *Hat geklappt* oder *Hat nicht geklappt* ab.

**Durchsucht werden nur https-Seiten.** Die einzige Ausnahme ist eine `http://`-Seite auf diesem Computer (`localhost` und `127.0.0.1`). Dasselbe gilt für das Zuschauen in Abschnitt 7.

### Was gefunden wird

Das Panel nennt zu jedem Eintrag die Art und den Grund, etwa *Link, vermutlich eine Datei · Adresse*.

| Art im Panel | Was es ist | Angehakt? |
|---|---|---|
| *Datei* | Ein Link, den die Seite zum Herunterladen markiert oder dem sie einen Dokumenttyp gibt, oder ein Link, dessen Adresse auf einen Dateinamen endet: PDF, Word, Excel, OpenDocument, RTF, CSV, TXT, XML, ZIP, TIFF, JPEG, PNG, EML, MSG, P7M oder XPS. | Ja. |
| *Link, vermutlich eine Datei*, Grund *Adresse* | Ein Link ohne Dateiendung, dessen Adresse nach einem Download aussieht, etwa `…/documentDownload?documentId=…`. Ein Link, der auf `/downloads` endet, gilt als Menü und wird nicht gefunden. | Ja. |
| *Link, vermutlich eine Datei* oder *Knopf*, Grund *Wörter oder Symbol* | Ein Link, Knopf oder Symbol, dessen Worte oder Symbol *Download* sagen, in einer der Sprachen des Panels. | Ja. |
| dasselbe | Einer, der nur *PDF*, *DOC*, *XLS*, *ZIP* oder *Export* sagt. | Nein. |

### Was nicht angehakt ist

Manche Einträge stehen ohne Haken in der Liste, mit einem Hinweis:

- **Dokumente, die aus diesem Vorgang schon geladen wurden**, mit Datum: *Geladen am …*. Hake eines an, um es noch einmal zu laden.
- **Zweifelhafte:** *Nicht angehakt: vielleicht kein Download. Hake es an, wenn doch.* Ein Eintrag ist zweifelhaft, wenn eines davon zutrifft:
  - Der Knopf sendet ein Formular ab.
  - Seine Worte nennen auch eine Handlung, etwa *Als PDF speichern*, *Senden* oder *Jetzt bezahlen*.
  - Der Pfad seiner Adresse enthält das Wort `archive`, `share`, `send`, `pay` oder `sign`.
  - Er zeigt das Symbol einer Handlung, etwa einen Papierkorb, einen Stift oder eine Diskette.
  - Er sagt nur *PDF*, *DOC*, *XLS*, *ZIP* oder *Export*.
- **Eine Adresse, die zweimal vorkommt:** *Zweimal gefunden; nur einmal angehakt.*

Eine *Datei* ist immer angehakt, außer sie wurde schon geladen oder zweimal gefunden.

### Was nie angeboten wird

Elemente, deren Worte eine zerstörende Handlung nennen (löschen, entfernen, abmelden, kündigen, widerrufen, abbestellen und Ähnliches), werden nie angeboten. Ebenso Links, deren Adresspfad eine solche Handlung nennt (delete, cancel, logout, upload, submit und Ähnliches). Das Panel sagt, wie viele es ausgelassen hat. Ein Link direkt zu einer Datei wird angeboten, egal was seine Adresse sagt.

### Wo die Dateien landen

Im Ordner `Portal-Download/<Titel des Vorgangs>` in dem Ordner, in den Dein Browser Downloads speichert (meist *Downloads*). Für eine Seite ohne Vorgang im Ordner `Portal-Download/<Website>`. Das Panel nennt den Ordner über der Liste.

- **`<Titel des Vorgangs>`** ist der Titel des Vorgangs, passend gemacht für einen Ordnernamen. Die Zeichen `< > : " / \ | ? *` werden zu einem Leerzeichen, mehrere Leerzeichen zu einem, Punkte und Leerzeichen am Anfang und Ende fallen weg, und der Name wird auf 60 Zeichen gekürzt. Bleibt nichts übrig, heißt der Ordner `Portal`.
- **Zwei Vorgänge mit demselben Titel** teilen sich einen Ordner. Was geladen wurde, merkt sich die Erweiterung trotzdem für jeden Vorgang getrennt.
- **`<Website>`** ist der Name der Website, wie er in der Adresse steht, mit `www.`, wenn die Adresse es hat, und ohne Port: `Portal-Download/www.example.com`.
- **Der Dateiname** kommt vom Portal: der Name, den es der Datei gibt, sonst das Ende der Adresse. Ein Name ohne Endung bekommt eine aus dem Typ der Datei, etwa `.pdf`, wenn der Typ ein bekannter Dokumenttyp ist.
- **Gleiche Namen:** Nichts wird überschrieben. Gibt es schon eine Datei mit dem Namen, hängt der Browser an den Namen der neuen eine Nummer an.

In Chrome und Edge landen alle Dokumente in diesem Ordner. Firefox weicht ab; siehe unten.

### Was sich die Erweiterung merkt

Sie merkt sich, welche Dokumente geladen wurden, je Vorgang, oder je Website für Seiten ohne Vorgang. Das liegt nur in diesem Browser, als Prüfsummen, die keine Adresse und kein Dokument nennen. *Vergessen, welche Dokumente geladen wurden* am Ende der Liste löscht das für den Vorgang. Der Knopf erscheint nur, wenn die Liste ein schon geladenes Dokument enthält.

### Links und Knöpfe

- **Links** werden mit der Download-Funktion des Browsers und Deinen Anmelde-Cookies des Portals heruntergeladen.
- **Knöpfe** werden in der Seite geklickt, so wie Du es tun würdest. Der erste Download aus dem Portal, der darauf folgt, zählt als dieses Dokument. Öffnet der Knopf einen neuen Tab, zählt ein Download aus diesem Tab; sonst lädt die Erweiterung die Adresse des Tabs herunter und schließt den Tab.

### Unterschiede in Firefox

Firefox lässt eine Erweiterung Ordner und Namen nur bei einem Download wählen, den die Erweiterung selbst startet, und nimmt den Namen dann nur aus der Adresse. Darum weicht Firefox ab:

- **Knöpfe:** Das Dokument landet direkt im Download-Ordner, nicht im Unterordner *Portal-Download*, unter dem Namen, den Firefox ihm gibt.
- **Links, deren Adresse auf einen Dateinamen endet,** etwa `…/rechnung-maerz.pdf`: in den Unterordner, unter diesem Namen.
- **Links ohne Dateinamen in der Adresse,** etwa `…/documentDownload?documentId=…` oder `download.php?id=…`, auf der Website des Portals: Die Erweiterung holt das Dokument selbst, mit Deinen normalen Anmelde-Cookies des Portals, und speichert es im Unterordner unter dem Namen, den das Portal vergibt. Vergibt das Portal keinen Namen, dient das Ende der Adresse.
- **Klappt das nicht,** lädt Firefox den Link herunter. Das geschieht, wenn das Portal die Anfrage der Erweiterung ablehnt, das Portal sie auf eine andere Website umleitet oder die Datei größer als 200 MB ist. Es geschieht auch, wenn der Link selbst auf eine andere Website zeigt. Die Datei heißt dann nach dem Ende ihrer Adresse. Steht dort keine Dateiendung, landet sie direkt im Download-Ordner, unter einem Namen wie `documentDownload`, ohne Endung. Gib ihr die Endung selbst: Ist es ein PDF, benenne sie in `documentDownload.pdf` um.
- **In einem Container-Tab** werden Links nicht heruntergeladen. Das Panel sagt, warum. Knöpfe werden in der Seite geklickt und funktionieren wie sonst; nur ein Knopf, der das Dokument in einem neuen Tab öffnet, ohne es herunterzuladen, scheitert mit derselben Meldung. Öffne das Portal in einem normalen Tab.
- **In einem privaten Fenster** speichert Firefox Links privat, benannt nach dem Ende ihrer Adresse. Die Erweiterung holt sie dort nicht selbst. Knöpfe funktionieren wie sonst.

Das Panel sagt es über der Liste kurz so: *Links landen in der Regel in … in Deinem Download-Ordner, Dokumente von Knöpfen direkt in Deinem Download-Ordner.*

### Private Fenster in Chrome und Edge

In einem privaten Fenster (Inkognito, InPrivate) läuft die Erweiterung nur, wenn Du auf ihrer Detailseite (unter `chrome://extensions`, *Details*) *Im Inkognitomodus zulassen* (Edge: *Im InPrivate-Modus zulassen*) eingeschaltet hast. Dort werden Links nicht heruntergeladen, und das Panel sagt, warum. Knöpfe werden in der Seite geklickt und funktionieren wie sonst; nur ein Knopf, der das Dokument in einem neuen Tab öffnet, ohne es herunterzuladen, scheitert mit derselben Meldung. Öffne das Portal in einem normalen Fenster.

## 7. Ein Portal, bei dem es hakt

Jedes Portal ist anders gebaut. Manchmal übersieht die Erweiterung ein Dokument, hakt etwas an, das kein Dokument ist, oder ein Download scheitert. Sag uns das bitte. Die Regeln dafür, was als Dokument zählt, werden nur mit echten Portalen besser.

Die Erweiterung kann die Einzelheiten für Dich aufschreiben. Sie schaut Dir zu, wie Du ein Dokument herunterlädst, und macht aus dem, was sie gesehen hat, einen Text. Nichts wird gesendet. Du liest den Text, und Du entscheidest, ob Du ihn veröffentlichst.

### Das Zuschauen, Schritt für Schritt

1. **Öffne die Portalseite mit dem Dokument.** Klicke im Panel auf *Fehlt etwas oder stimmt etwas nicht? Zeig mir, wie du herunterlädst*. Der Knopf steht unter *Dokumente auf dieser Seite finden* (in einem geöffneten Vorgang, in der Liste der Vorgänge und auf der Willkommenskarte) und am Ende einer Liste gefundener Dokumente, auch wenn die Suche nichts gefunden hat.

2. **Lies die Karte *Rückmeldung zu diesem Portal* und klicke dann auf *Zuschauen beginnen*.**

   ![Die Karte „Rückmeldung zu diesem Portal“: Sie erklärt, was beobachtet und was notiert wird, mit den Knöpfen „Zuschauen beginnen“ und „Abbrechen“](images/watch-ask-de.png)

   Der Browser fragt nach dem Zugriff auf die Website und nach der Berechtigung für Downloads, wenn er sie noch nicht hat. Beides ist nötig. Die Berechtigung für Downloads bleibt danach; Du kannst sie in den Erweiterungs-Einstellungen des Browsers entfernen.

3. **Lade ein Dokument in der Seite herunter, so wie Du es sonst auch tust.** Ist Dein Knopf der, den die Erweiterung übersehen hat, klick ihn trotzdem: Genau diesen Klick müssen wir sehen. Klicke unterwegs nur, was nötig ist, denn der Text behält nur die letzten fünf Klicks. Das Panel zählt mit: *Notierte Klicks: 3*.

   Das Zuschauen endet:
   - beim ersten Download,
   - nach zwei Minuten,
   - wenn Du auf *Beenden und Text zeigen* klickst,
   - oder wenn der Tab geschlossen wird.

   Verlässt Du die Ansicht oder schließt Du das Panel, endet es auch, und die Notizen sind weg.

   Zeigt das Portal das Dokument nur in einem Tab an und wird nichts heruntergeladen, klicke auf *Beenden und Text zeigen*, sobald es angezeigt wird. Auch dieser Text ist es wert, geschickt zu werden.

4. **Lies den Text.** Er ist auf Englisch, egal welche Sprache das Panel hat.

   ![Die Karte nach dem Zuschauen: „Ein Download hat begonnen; das Zuschauen ist beendet.“, der Haken „Das Portal nennen“, der Text in einem Feld und die Knöpfe „Text kopieren“, „Rückmeldeformular öffnen“ und „Zurück“](images/watch-text-de.png)

   - Nimm den Haken bei *Das Portal nennen* weg, wenn der Name der Website nicht im Text stehen soll. Tu das zuerst, denn der Haken erzeugt den Text neu.
   - Lies dann zu jedem Klick die Worte in Anführungszeichen. Sie sind das, was auf dem Link oder Knopf steht, und können Dich oder Deinen Vertrag nennen.
   - Lösche im Feld, was persönlich ist: Aus einem Knopf mit `"Rechnung für Anna Meier"` wird `"Rechnung für"`.

5. **Klicke auf *Text kopieren*, dann auf *Rückmeldeformular öffnen*.** Das Formular öffnet sich auf GitHub. Füge den Text in das Feld *The text from the panel (optional)* ein, nicht in *What the panel said*. Fülle die anderen Felder so aus, wie die Tabelle unten sagt. Nichts wird gesendet, bevor Du es veröffentlichst.

### Was beobachtet wird und was im Text steht

- **Beobachtet** werden der Tab, der beim Start aktiv war, mit jedem Teil seiner Seite einschließlich eingebetteter Teile (Frames), und die Seiten, die er lädt. Außerdem ein Tab, der innerhalb von fünf Sekunden nach einem Klick aus ihm geöffnet wird; in Chrome auch einer, den Du in diesem Moment selbst öffnest.
- **Notiert** werden nur Deine eigenen Klicks, nichts, was Du tippst.
- **Zu jedem Klick** sagt der Text: welche Art Element es war (ein Link, ein Knopf oder ein anderes Element), seine Worte, einige Ja-Nein-Merkmale wie „öffnet einen neuen Tab“ und was die Suche daraus gemacht hat. Danach, was folgte: eine neue Seite, ein neuer Tab und ein Download, nur mit Art und Größe, etwa *a PDF of 240 KB*.
- **Sonst wird nichts übernommen** vom Element oder vom Download: nicht seine Adresse, sein Dateiname, seine id, seine Klassennamen oder sein Skripttext. Nie der Inhalt eines Textfelds, eines Passwortfelds oder eines mehrzeiligen Textfelds, und kein Eintrag, den Du aus einer Liste gewählt hast.

Die Worte sind das, was auf dem Link oder Knopf steht. Dort kann ein Dateiname oder ein Name stehen, wenn das Portal einen auf den Link schreibt. In den Worten:

| Was dort steht | Was der Text zeigt |
|---|---|
| jede Ziffernfolge | `#` |
| eine E-Mail-Adresse | `[e-mail]` |
| eine Adresse, etwa `https://…` oder `www.…` | `[address]` |
| ein langer Code aus Buchstaben und Ziffern gemischt, 20 Zeichen oder mehr | `[long]` |
| ein Dateiname, etwa `rechnung_2024.pdf` | er bleibt, mit `#` statt seiner Ziffern: `rechnung_#.pdf` |
| ein Name, etwa *Anna Meier* | er bleibt: Die Erweiterung kann ihn nicht erkennen, darum lies den Text und lösche ihn |

Die Worte werden auf 80 Zeichen gekürzt. Die Notizen liegen nur im Arbeitsspeicher des Panels. Nichts wird irgendwohin gesendet.

### Das Rückmeldeformular

Das Formular heißt **Feedback on a portal** und ist auf Englisch: <https://github.com/schlingensiepen/portal-download-extension/issues/new?template=portal-feedback.yml>

Zum Veröffentlichen brauchst Du ein GitHub-Konto, und was Du veröffentlichst, ist öffentlich. Schreib nichts hinein, was Dich erkennbar macht: keinen Namen, keine Kunden- oder Rechnungsnummern, keine Adressen mit Sitzungsparametern (lange Adressen mit `?…=…` hinter dem Seitennamen), keine Screenshots mit persönlichen Daten.

| Feld | Was hineingehört |
|---|---|
| *Portal* | Nur der Name der Website, etwa `www.example.com`. Das Feld hat nichts mit dem Haken *Das Portal nennen* im Panel zu tun: Soll das Portal privat bleiben, nimm den Haken weg und lass dieses Feld leer. |
| *What happened* | Einer oder mehrere der Einträge unten. Dieses Feld muss ausgefüllt sein. |
| *The element* | Was auf dem Link oder Knopf steht oder welches Symbol er zeigt; ob es ein Link, ein Knopf oder etwas in einem Menü ist; ob er einen neuen Tab geöffnet hat. Einfache Worte genügen. Schreib „see below“, wenn Du den Text aus dem Panel eingefügt hast. |
| *The text from the panel (optional)* | Der Text, den die Erweiterung gemacht hat. Lass es leer, wenn Du keinen hast. |
| *What the panel said* | Die Meldung neben dem Dokument, etwa *Nicht geladen: der Klick hat keinen Download gestartet*, oder die Zeile, die sagt, wie viele ausgelassen wurden. |
| *Extension version and browser* | Etwa `1.1.0, Firefox 147`. Dieses Feld muss ausgefüllt sein. Die erste Zeile des Textes aus dem Panel nennt beides, nach *Observed with Portal-Download*. |

Die Einträge von *What happened*:

| Eintrag | Wähle ihn, wenn |
|---|---|
| *A document was not found* | in der Liste im Panel ein Dokument fehlt, das in der Seite steht. |
| *Something was offered that is no document* | in der Liste ein Link oder Knopf steht, der nichts herunterlädt. |
| *A document was offered unticked or hidden, but is a document* | bei einem Dokument *Nicht angehakt: vielleicht kein Download. Hake es an, wenn doch.* stand, oder es unter den ausgelassenen war. |
| *The download failed or brought a web page* | das Panel daneben *Nicht geladen:* gesagt hat. |
| *The file landed in the wrong folder* | die Datei gespeichert wurde, aber nicht dort, wo dieses Handbuch es sagt. |
| *Something else* | keiner der anderen passt. |

**Wo die Versionen stehen.** Die Version der Erweiterung steht am Fuß des Panels. Die Version des Browsers: In Firefox öffne das Menü, dann *Hilfe*, dann *Über Firefox*. In Chrome öffne `chrome://version`, oder das Menü, dann *Hilfe*, dann *Über Google Chrome*.

### Ohne den Text aus dem Panel

Manchmal kann die Erweiterung den Text nicht schreiben:

- **Die Seite lässt sich nicht beobachten.** Das Panel sagt dann *Diese Seite lässt sich nicht beobachten: Die Erweiterung kommt nicht hinein (eine Seite des Browsers selbst oder eine Website ohne Zugriff).*
- **Auch von Hand lässt sich nichts herunterladen,** also gibt es keinen Download zum Zuschauen. Kannst Du das, was herunterladen sollte, trotzdem anklicken, dann beginne das Zuschauen, klicke es an und klicke danach auf *Beenden und Text zeigen*: Dieser Text ist es wert, geschickt zu werden.

In beiden Fällen, oder wenn Du lieber nicht beobachtet werden willst, öffne das [Formular](https://github.com/schlingensiepen/portal-download-extension/issues/new?template=portal-feedback.yml) selbst und fülle es von Hand aus. Beschreibe unter *The element* mit eigenen Worten, was Du anklickst und was dann geschieht: zum Beispiel „ein grauer Knopf mit PDF-Symbol in jeder Zeile; ein Klick öffnet ein kleines Fenster mit der Rechnung, und nichts wird gespeichert“. Lass *The text from the panel (optional)* leer. Passt unter *What happened* nichts, wähle *Something else*.

Alles, was nicht ein einzelnes Portal betrifft, gehört in die [Diskussionen](https://github.com/schlingensiepen/portal-download-extension/discussions).

## 8. Datenschutz in Kürze

- Die Erweiterung erhebt keine Daten. Es gibt keine Analyse, keine Telemetrie, keine Werbung und keine Server des Autors.
- Alles bleibt in Deinem Browser oder geht an einen Portal-Download-Dienst, den Du selbst betreibst oder die Menschen, denen Du ihn anvertraust. Der Autor erhält nichts davon.
- Mit lokalem Speicher sind Deine Vorgänge, ihre Zugangsdaten und die Zugangstoken Deiner Dienste mit Deiner Passphrase verschlüsselt. Unverschlüsselt sind nur Deine Sprachwahl und die Prüfsummen der geladenen Dokumente; sie nennen keine Adresse und kein Dokument. Ohne lokalen Speicher liegen die Zugangstoken Deiner Dienste unverschlüsselt im Speicher des Browsers, so wie ein Browser seine Cookies aufbewahrt.
- Auf einem Dienst liegen die Portal-Zugangsdaten im Klartext. Jede Person des Kreises sieht sie. Wenn Du das nicht möchtest, behalte Deine Vorgänge im lokalen Speicher.
- Die Erweiterung liest eine Portalseite nur, wenn Du auf *Dokumente auf dieser Seite finden* oder auf *Zuschauen beginnen* klickst, und klickt Knöpfe darin nur, wenn Du auf *Herunterladen starten* klickst. Seiteninhalt, Dokumente und Cookies gehen nirgendwo anders hin.
- In Firefox holt die Erweiterung manche Dokumente selbst (siehe Abschnitt 6). Diese Anfrage geht nur an das Portal, mit den Cookies, die Dein Browser dem Portal in einem normalen Tab sendet. Die Erweiterung liest sie nicht.
- Benutzername oder Passwort kommen nur auf Klick auf *Kopieren* in die Zwischenablage.
- Der Rückmeldetext aus dem Zuschauen wird nicht gesendet. Du entscheidest, ob Du ihn kopierst und veröffentlichst.
- Wer die Erweiterung entfernt, löscht alles, was sie in diesem Browser gespeichert hat.

Der volle Text, auf Englisch und Deutsch: [PRIVACY.md](https://github.com/schlingensiepen/portal-download-extension/blob/main/PRIVACY.md).

## 9. Mithelfen

Die Erweiterung ist nicht fertig, und der Autor ist noch nicht zufrieden mit ihr. Du kannst auf drei Wegen helfen:

- **Diskussionen.** Erfahrungen, Wünsche, Verbesserungsvorschläge und Bugs gehören in die [GitHub-Diskussionen](https://github.com/schlingensiepen/portal-download-extension/discussions). Sie sind offen und werden gelesen. Der Link *Feedback* am Fuß des Panels führt dorthin.
- **Rückmeldung zu einem Portal.** Übersieht die Erweiterung ein Dokument, bietet sie etwas an, das kein Dokument ist, oder scheitert ein Download, nimm das Formular [Feedback on a portal](https://github.com/schlingensiepen/portal-download-extension/issues/new?template=portal-feedback.yml). Das Zuschauen schreibt die Einzelheiten für Dich auf: siehe [Abschnitt 7](#7-ein-portal-bei-dem-es-hakt). Jedes Portal ist anders gebaut. Die Regeln dafür, was als Dokument zählt, werden nur mit Meldungen aus echten Portalen besser, und jede Meldung verbessert sie für alle, die dieses Portal oder ein ähnlich gebautes nutzen.
- **Übersetzungen.** Die Übersetzungen außer Englisch und Deutsch sind maschinell entstanden. Korrekturen sind willkommen. Jede Sprache hat ein eigenes Issue zur Durchsicht in der [Issue-Liste](https://github.com/schlingensiepen/portal-download-extension/issues).

Zum Veröffentlichen auf GitHub brauchst Du ein GitHub-Konto, und was Du veröffentlichst, ist öffentlich.

## 10. Fehlersuche und Fragen

### Das Panel und der Speicher

**Ich finde den Knopf in der Symbolleiste nicht.**
Chrome und Edge: Klicke auf das Puzzleteil in der Symbolleiste, dann auf die Stecknadel neben *Portal-Download*. Firefox: Klicke auf das Puzzleteil, dann auf das Zahnrad neben *Portal-Download* und *An Symbolleiste anheften*.

**Das Panel sagt *Gesperrt*.**
Der lokale Speicher ist nach jedem Browserstart gesperrt. Gib die Passphrase ein und klicke auf *Entsperren*.

**„Die Passphrase ist falsch.“**
Tippe sie noch einmal. Hast Du sie wirklich vergessen: Sie lässt sich nicht wiederherstellen. Die Karte zum Entsperren bietet *Passphrase vergessen?* und dort *Speicher und Dienste löschen*. Das löscht den lokalen Speicher mit seinen Vorgängen und die Tokens der Dienste in diesem Browser. Deine Zugänge bleiben auf den Diensten aber gültig. Widerrufe sie in der Web-App jedes Dienstes unter **Meine Geräte** und füge die Dienste dann mit neuen Links wieder hinzu. Hast Du die Vorgänge vorher exportiert, lies diese Datei wieder ein.

**„Die Passphrase braucht mindestens 10 Zeichen.“ / „Die beiden Passphrasen sind verschieden.“**
Wähle eine längere Passphrase, oder tippe zweimal dieselbe.

**„Die Passphrase passt, aber der Speicher lässt sich nicht lesen; er ist beschädigt.“**
Lösche den Speicher unter *Passphrase vergessen?*, lege einen neuen lokalen Speicher an, lies Deinen letzten Export der Vorgänge ein und füge Deine Dienste mit neuen Einladungslinks wieder hinzu.

**„Der Speicher wird gerade in einem anderen Fenster geändert. Versuche es gleich noch einmal.“**
Warte einen Moment und versuche es noch einmal.

**⚙ oder *Aktuelle Seite als Vorgang eintragen* ist ausgegraut.**
Im Backend-Menü ist *Alle* gewählt. Wähle zuerst ein Backend.

**„Der Browser hat das Kopieren nicht erlaubt.“**
Der Browser hat das Schreiben in die Zwischenablage abgelehnt. Klicke auf *Anzeigen* und kopiere die Zugangsdaten von Hand.

**Ein Vorgang zeigt keine Zugangsdaten.**
Das Panel sagt, warum: *Keine Zugangsdaten hinterlegt.* heißt, der Vorgang hat keine; trage sie mit *Bearbeiten* ein. *Dieses Backend zeigt diesem Gerät keine Zugangsdaten.* heißt, der Dienst zeigt sie diesem Gerät nicht.

**Der Browser sagt, die Erweiterung könne den „Browserverlauf lesen“.**
Das ist der allgemeine Text des Browsers für eine Berechtigung. Die Erweiterung folgt nur der Adresse und dem Titel des Tabs, den Du gerade ansiehst, solange das Panel offen ist, im Arbeitsspeicher. Sie liest keinen Verlauf.

**Kann ich die Sprache ändern?**
Ja, mit dem Sprachmenü am Fuß des Panels. Das lädt das Panel neu. Hast Du etwas eingetippt, fragt das Panel vorher, weil es verloren ginge. Meldungen, die von einem Dienst kommen, sind auf Englisch.

### Dienste

**„Der Dienst ist nicht erreichbar.“**
Läuft der Dienst? Vertraut Dein Computer seinem Zertifikat? Chrome und Edge brauchen die Zertifizierungsstelle des Dienstes als vertrauenswürdige Stammzertifizierungsstelle. Siehe die Anleitung zu Zertifikaten im [Handbuch des Dienstes](https://github.com/schlingensiepen/portal-download/blob/main/docs/handbuch.md#3-das-zertifikat-einrichten).

**„Der aktuelle Tab zeigt keinen Einladungslink eines Portal-Download-Dienstes.“**
Öffne den Einladungslink in einem Tab und lass diesen Tab angezeigt, während Du auf *Einladung aus dem aktuellen Tab übernehmen* klickst.

**„Ohne die Erlaubnis erreicht die Erweiterung den Dienst nicht.“**
Du hast die Frage des Browsers abgelehnt. Klicke noch einmal auf *Einladung aus dem aktuellen Tab übernehmen* und erlaube es.

**„Der Zugang dieser Erweiterung gilt nicht mehr.“ / „Der Zugang dieser Erweiterung zum Dienst wurde widerrufen oder die Person deaktiviert.“**
Entferne den Dienst unter **⚙** und füge ihn mit einem neuen Link wieder hinzu.

**Das Panel sagt, der Dienst spreche eine andere Version der Schnittstelle.**
Erweiterung und Dienst müssen dieselbe Version sprechen. Das Panel nennt beide Versionen. Du siehst die Vorgänge dieses Dienstes weiter, kannst sie aber nicht ändern, keine Läufe abschließen und keine Dateien einlesen. Aktualisiere die ältere Seite.

### Dokumente finden

**„Öffne zuerst die Portalseite im aktiven Tab.“**
Der aktive Tab zeigt keine Webseite, sondern zum Beispiel eine Seite des Browsers selbst. Wechsle zum Tab mit dem Portal.

**„Diese Seite ist nicht über https erreichbar. Die Erweiterung durchsucht nur https-Seiten und http-Seiten auf diesem Computer.“**
Die Seite hat eine `http://`-Adresse. Seiten auf diesem Computer sind die unter `localhost` und `127.0.0.1`. Dasselbe gilt für das Zuschauen.

**„Ohne Zugriff auf diese Seite kann die Erweiterung sie nicht durchsuchen.“**
Du hast die Frage des Browsers abgelehnt. Klicke noch einmal auf *Dokumente auf dieser Seite finden* und erlaube es.

**„Ohne die Berechtigung zum Herunterladen kann die Erweiterung nur markieren.“**
Du hast die Berechtigung für Downloads abgelehnt. Klicke noch einmal auf *Herunterladen starten* und erlaube es.

**„Nichts gefunden, das nach einem Dokument aussieht.“**
Prüfe, ob Du auf der Seite mit den Dokumenten und angemeldet bist. Sind die Dokumente da und die Erweiterung sieht sie nicht, zeig ihr bitte, wie Du herunterlädst: siehe [Abschnitt 7](#7-ein-portal-bei-dem-es-hakt).

**„… weitere ausgelassen, weil ihre Beschriftung oder Adresse eine Handlung nennt, etwa löschen, abmelden oder hochladen.“**
Das ist Absicht. Solche Elemente werden nie angeboten. Ist eines davon doch ein Dokument, sag es uns mit dem Rückmeldeformular.

**Ein Dokument steht in der Liste, ist aber nicht angehakt und in der Seite nicht markiert.**
Nur die angehakten Dokumente sind markiert. Siehe [Was nicht angehakt ist](#was-nicht-angehakt-ist). Hake es selbst an, wenn es ein Dokument ist, das Du haben willst.

### Herunterladen

Neben einem Dokument sagt das Panel *Wartet.* (es ist noch nicht an der Reihe), *Lädt …* oder *Gespeichert als …* mit dem Dateinamen.

Bei einem gescheiterten Download steht *Nicht geladen:* und dann einer dieser Gründe. Das Dokument bleibt angehakt, damit *Herunterladen starten* es noch einmal versucht.

| Grund nach *Nicht geladen:* | Bedeutung | Was tun |
|---|---|---|
| *der Klick hat keinen Download gestartet* | Der Knopf hat innerhalb von 20 Sekunden nichts getan, was der Browser als Download zählt. Manche Portale blockieren automatische Klicks oder öffnen ein Pop-up, das der Browser blockiert. Chrome fragt vielleicht auch einmal, ob die Website mehrere Dateien herunterladen darf. | Von Hand herunterladen. |
| *er hat einen Tab ohne Dokument geöffnet* | Der Knopf hat einen Tab geöffnet, aber es kam kein Dokument daraus. Der Tab bleibt offen. | Den Tab ansehen; von Hand herunterladen. |
| *statt eines Dokuments kam eine Webseite zurück, vielleicht weil die Anmeldung abgelaufen ist; sie wurde gelöscht* | Das Portal hat eine Seite geschickt, keine Datei. Meist ist die Anmeldung abgelaufen. | Neu anmelden, neu suchen. |
| *die Seite ist zu einer anderen Adresse gewechselt; der Rest ist angehalten* | Der Klick hat die Seite verlassen oder neu geladen. | Zurück zur Seite mit den Dokumenten gehen und neu suchen. |
| *das Element ist nicht mehr in der Seite; neu suchen* | Die Seite hat sich seit der Suche geändert. | Auf *Neu suchen* klicken. |
| *der Tab ist ein Container-Tab: Firefox lässt die Erweiterung Links nur mit den normalen Cookies herunterladen; öffne das Portal in einem normalen Tab* | Nur Firefox. In einem Container-Tab kennt Dich das Portal über andere Cookies als die, die die Erweiterung nutzen darf. | Das Portal in einem normalen Tab öffnen, dort anmelden, neu suchen. |
| *das ist ein privates Fenster: Chrome würde Links mit den Cookies Deines normalen Fensters herunterladen; öffne das Portal in einem normalen Fenster* | Nur Chrome und Edge. Der Download brächte die Anmeldung des privaten Fensters nicht mit. | Das Portal in einem normalen Fenster öffnen, dort anmelden, neu suchen. |
| *angehalten; der Browser lädt diesen Download vielleicht noch zu Ende* | Du hast auf *Anhalten* geklickt oder diese Ansicht verlassen. | Für den Rest neu starten. |
| *nach fünf Minuten noch nicht fertig* | Ein sehr großer oder hängender Download. | In die Downloads des Browsers sehen. |
| andere Worte, etwa *NETWORK_FAILED* oder *interrupted* | Der eigene Grund des Browsers. | Später noch einmal versuchen, oder von Hand. |

**In Firefox liegen manche Dateien im Download-Ordner, nicht in *Portal-Download*.**
Das ist eine Grenze von Firefox bei Dokumenten von Knöpfen und bei manchen Links. Siehe [Unterschiede in Firefox](#unterschiede-in-firefox).

**In Firefox hat eine Datei keine Endung, etwa `documentDownload`.**
Firefox hat sie nach dem Ende ihrer Adresse benannt. Gib ihr die Endung selbst: Ist es ein PDF, benenne sie in `documentDownload.pdf` um.

**Die Erweiterung bietet ein Dokument wieder an, das ich schon habe.**
Sie merkt sich Downloads je Vorgang, nur in diesem Browser. In einem anderen Browser oder nach *Vergessen, welche Dokumente geladen wurden* kennt sie sie nicht.

**Kommt eine Meldung bei einem Portal immer wieder,** nimm bitte das Rückmeldeformular: siehe [Abschnitt 7](#7-ein-portal-bei-dem-es-hakt).

### Das Zuschauen

**„Ohne Zugriff auf diese Seite und auf die Downloads kann nichts beobachtet werden.“**
Beide Berechtigungen sind nötig. Klicke noch einmal auf *Zuschauen beginnen* und erlaube sie.

**„Diese Seite lässt sich nicht beobachten: Die Erweiterung kommt nicht hinein (eine Seite des Browsers selbst oder eine Website ohne Zugriff).“**
Der Browser lässt die Erweiterung nicht in diese Seite. Beginne noch einmal auf der Portalseite selbst. Hilft das nicht, fülle das Rückmeldeformular von Hand aus: siehe [Ohne den Text aus dem Panel](#ohne-den-text-aus-dem-panel).

**„Kein Download innerhalb von zwei Minuten; das Zuschauen ist beendet.“**
Das Zuschauen endet nach zwei Minuten. Der Text wird trotzdem gezeigt. Wenn es hilft, beginne noch einmal und klicke nur, was nötig ist.

**Meine Notizen sind weg.**
Verlässt Du die Ansicht oder schließt Du das Panel, während sie zuschaut, sind die Notizen weg. Beginne noch einmal.

**Der Text ist auf Englisch, mein Panel aber nicht.**
Das ist Absicht. Der Text ist immer auf Englisch.

### Andere Browser

**Safari.** Für Safari gibt es die Erweiterung nicht. Firefox und Chrome laufen auf Apple-Geräten.

**Edge.** Bei Edge Add-ons gibt es noch keinen Eintrag, weil die Registrierung bei Microsoft gerade nicht geht (siehe [Chrome und Edge](#chrome-und-edge)). Edge lädt die ZIP-Datei aus den Releases wie Chrome.

## Mitmachen

Portal-Download löst das Problem der Portale nicht; es macht es nur erträglicher. Besser wird es, wenn die, die es nutzen, sagen, was geschieht:

- Trag Erfahrungen, Wünsche, Verbesserungsvorschläge und Bugs in die [Diskussionen](https://github.com/schlingensiepen/portal-download-extension/discussions) ein.
- Melde ein Portal, bei dem es hakt, mit dem [Rückmeldeformular](https://github.com/schlingensiepen/portal-download-extension/issues/new?template=portal-feedback.yml). Meldungen aus echten Portalen verbessern die Regeln für alle.
- Korrigiere eine Übersetzung im Issue Deiner Sprache in der [Issue-Liste](https://github.com/schlingensiepen/portal-download-extension/issues).

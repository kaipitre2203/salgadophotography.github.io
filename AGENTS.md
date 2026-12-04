# AGENTS.md — Salgado Photography

Diese verbindlichen Projektregeln gelten für sämtliche KI-Agenten und automatisierten Änderungen im gesamten Repository. Lies sie vor jeder Aufgabe. Abweichungen erfordern eine ausdrückliche, auf die konkrete Änderung bezogene Zustimmung des Website-Eigentümers. Für ausdrücklich beauftragte Website-Änderungen gilt die dauerhafte Veröffentlichungsfreigabe gemäss Abschnitt 7; sie erweitert nicht den Auftragsumfang.

## 1. Auftragsumfang

- Ändere ausschliesslich das, was der Eigentümer ausdrücklich verlangt. Halte den Diff so klein wie möglich.
- Keine eigenständigen Verbesserungen, Umstrukturierungen, Refactorings, Textkorrekturen, neuen Funktionen, Abhängigkeiten oder Änderungen an anderen Dateien.
- Wenn eine notwendige Änderung ausserhalb des Auftrags liegt, erkläre sie und hole vorher Zustimmung ein. Melde vorgefundene Fehler separat, statt sie ungefragt zu beheben.
- Bewahre vorhandene Arbeit und Änderungen anderer Personen. Ändere diese Regeln nicht ohne ausdrücklichen Auftrag.

## 2. Design und Inhalte schützen

- Der bestehende Stand ist die visuelle und inhaltliche Referenz. Behalte Farben, Schriftarten, Typografie, Abstände, Navigation, Animationen, Bildanordnung, Texte und responsive Gestaltung bei, ausser die konkrete Änderung wurde ausdrücklich beauftragt.
- Die Website ist eine statische HTML/CSS/JavaScript-Website. Zentrale Dateien sind index.html, gallery.html, about.html, contact.html, assets/css/styles.css, assets/js/site-data.js und assets/js/main.js.
- Bewahre insbesondere den dunklen Hintergrund (#0a0a0a), die Textfarbe (#f4f1eb), Arial/Helvetica, die bestehende Startseite, die fünf Kategorien People, Landscape, Water, Street und Wildlife in ihrer bestehenden Reihenfolge sowie die besondere Eröffnungskomposition der People-Galerie.
- Bestehende Fotografien, Dateiinhalte, Reihenfolgen, Titelbilder, Vorschaubilder, Seitenverhältnisse, Ausschnitte, object-fit/object-position und separate Desktop-/Mobil-Hero-Einstellungen dürfen nicht ohne ausdrückliche Zustimmung verändert werden. Keine Retusche, Farbänderung, Filter, Neu-Kompression, Ersetzung oder Löschung bestehender Fotografien ohne Zustimmung.
- Generiere niemals künstliche Bilder (einschliesslich KI-generierter Bilder, generativer Erweiterungen und künstlicher Platzhalter). Verwende ausschliesslich echte, vom Eigentümer bereitgestellte oder ausdrücklich zur Verwendung freigegebene Fotografien.

## 3. Neue Fotografien

- Optimiere ausschliesslich neu hinzugefügte und freigegebene Fotografien für die Website. Bewahre Originalkomposition, Seitenverhältnis, Ausrichtung, Farben und Bildqualität; nicht zuschneiden oder hochskalieren ohne Zustimmung.
- Orientiere dich an den vorhandenen WebP-Dateien unter assets/images/ und an den responsiven Varianten src640, src1100 und src1800 (üblicherweise 640, 1100 und bis zu 1800 Pixel Breite, bei kleineren Originalen entsprechend begrenzt).
- Prüfe tatsächliche Pixelmasse und Dateigrössen vergleichbarer vorhandener Dateien vor der Optimierung. Nutze eine vergleichbare visuelle Qualität und Dateigrösse für dieselbe Auflösung und Bildart; keine willkürliche feste KB-Grenze. Dokumentiere Abweichungen. Originale nicht überschreiben.
- Folge vorhandenen Dateinamen- und Verzeichnis-Konventionen. Trage neue Bilder gezielt in assets/js/site-data.js ein; korrekte Pfade, tatsächliche Abmessungen, Orientierung, zutreffende Alt-Texte und konsistente srcset-Angaben sicherstellen. Keine bestehende Bildvariante ungefragt korrigieren.

## 4. Galerien und responsive Darstellung

- Vermeide unbeabsichtigte Leerstellen, leere Bildcontainer, fehlende Bilder und doppelte Fotografien innerhalb einer Galerie. Prüfe Quelldateinamen, Pfade, Bildinhalte und die tatsächliche Darstellung. Bewusste Wiederverwendung als Hero oder Kategorie-Cover ist keine Galerie-Duplikation.
- Behalte die kuratierte Bildreihenfolge, natürliche Bildproportionen und die People-Eröffnungskomposition bei. Normale Abstände und bewusst gestaltete Freiflächen sind keine Fehler. Verschiebe oder beschneide keine vorhandenen Bilder eigenständig, um Lücken zu beseitigen.
- Bewahre die bestehenden Breakpoints bei 760 px und 1100 px sowie die reguläre Galerieanordnung mit drei, zwei und einer Spalte. Prüfe Desktop, Tablet und Smartphone, einschliesslich Hoch-/Querformat, Navigation, responsive Bilder, Lightbox (Klick, Touch, Tastatur, Schliessen) und Überläufe.
- Fehlende Dateien müssen behoben oder gemeldet werden; das bestehende automatische Ausblenden fehlerhafter Bilder ist kein Ersatz für eine Prüfung.

## 5. Geschützte Konfiguration

- Ändere niemals eigenständig CNAME, die Domain salgadophotography.ch, DNS, GitHub-Pages-/Hosting-Konfiguration, Deployment-Workflows, Weiterleitungen oder andere Domain-/Veröffentlichungseinstellungen.
- Ändere niemals eigenständig Kontaktdaten (E-Mail, Telefonnummer, Social-Media-Profile, Kontaktlinks), insbesondere in assets/js/site-data.js und contact.html. Nur ein ausdrücklich darauf bezogener Auftrag erlaubt eine solche Änderung.

## 6. Verbindliche Prüfung

- Prüfe vor der Bearbeitung den Ausgangszustand und den konkreten Auftrag; nach der Bearbeitung den vollständigen Diff auf unbeabsichtigte Änderungen, geschützte Dateien und unberührte Inhalte.
- Bei Website-Änderungen: prüfe HTML/CSS/JavaScript auf Fehler, interne Links, Bildpfade und Varianten, Browser-Konsole und Netzwerkfehler. Teste lokal oder in einer nicht öffentlich bereitgestellten Vorschau bei repräsentativen Breiten (z. B. 390, 768, 1024 und 1440 px) und an den bestehenden Breakpoints. Vergleiche betroffene und angrenzende Seiten visuell mit dem Ausgangszustand.
- Nutze vorhandene Tests, sofern verfügbar. Prüfe bei Galerieänderungen Bildanzahl, Reihenfolge, Duplikate, sichtbare Lücken und Lightbox-Indizes. Prüfe, ob alle Bilder geladen werden.
- Bei reinen Dokumentationsänderungen genügt die Kontrolle der Datei und des Diffs, sofern kein Website-Code geändert wird.
- Gib an, welche Prüfungen tatsächlich durchgeführt wurden, welche nicht möglich waren und welche Fehler noch offen sind. Behaupte niemals einen bestandenen Test ohne Ausführung.

## 7. Freigabe und Veröffentlichung

- Bereite Änderungen auf einem separaten, nicht für die Live-Website genutzten Arbeitsbranch vor. Prüfe vor jeder Veröffentlichung die Deployment-Konfiguration; wenn eine sichere Vorschau nicht gewährleistet ist, arbeite lokal.
- Der Eigentümer hat am 4. Dezember 2026 eine dauerhafte Freigabe zur Veröffentlichung ausdrücklich beauftragter Website-Änderungen erteilt. Nach Prüfung darf der Agent diese Änderungen selbstständig in main übernehmen und das GitHub-Pages-Deployment auslösen bzw. bestätigen, ohne erneut um Zustimmung zu bitten.
- Diese Freigabe erlaubt keine eigenmächtigen Änderungen, keine Änderungen ausserhalb des konkreten Auftrags und keine Umgehung der übrigen Projektregeln. Bei unklarem oder wesentlich erweitertem Umfang ist vor der Umsetzung eine ausdrückliche Zustimmung erforderlich.
- Prüfe den vollständigen Diff vor der Übernahme, veröffentliche ausschliesslich den geprüften beauftragten Stand und kontrolliere den Deployment-Status. Berichte anschliessend über Änderungen, Prüfungen und verbleibende Einschränkungen.
- Eine ausdrücklich verlangte Vorschau ohne Veröffentlichung, ein Widerruf der Freigabe oder eine andere konkrete Einschränkung hat Vorrang.

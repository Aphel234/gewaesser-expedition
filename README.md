# Expedition Weltgewässer · 2.0.0

Erkunde in sieben Etappen 59 Gewässer. Tippe auf die passende Nummer, schreibe Namen oder wähle aus vier Antworten. Mit „Gemischt“ wechselst du zwischen diesen Aufgaben. „Fehler“ wiederholt offene Aufgaben im gewählten Lernbereich. Spieler brauchen kein Konto. Die App enthält keine Werbung, Käufe, Analysedienste oder extern geladenen Ressourcen.

## Vor dem Wechsel sichern

1. Öffne die bisherige Datei am bisherigen Speicherort mit demselben Browser und Profil. Prüfe, ob deine Punkte angezeigt werden. Wenn dort 0 EP stehen, obwohl du schon gespielt hast, behalte die alte Datei und prüfe Browser, Profil und Dateipfad.
2. Tippe auf „Spielstand exportieren“. Bewahre die JSON-Datei getrennt vom Spiel auf. Lade persönliche Spielstände niemals ins öffentliche Repository hoch.
3. Installiere zuerst die Web-App und öffne sie über das neue Symbol. Alternativ öffne Expedition-Offline.html in einem Browser mit JavaScript. Eine Dateivorschau genügt unter Umständen nicht.
4. Sichere einen eventuell bestehenden Zielstand separat. Wähle „Spielstand importieren“, öffne die JSON-Datei, kontrolliere EP und Lernstand und bestätige. Ein Import ersetzt den Zielstand. Die aktuelle Runde beginnt neu.
5. Prüfe Punkte und Abzeichen nach erneutem Öffnen. Behalte das Original und erstelle regelmäßig neue Exporte.

Die App speichert nach jeder Antwort lokal unter `gewaesser-expedition-v1`. Sie liest das ursprüngliche JSON-Format mit `format` gleich `gewaesser-expedition`, Version 1, und den vollständigen rohen Spielstand. Rang, Schiffe und Abzeichen ergeben sich aus EP, Serienrekord, Gewässerdaten und Prüfungsergebnis. Es gibt keine automatische Synchronisierung. Datei, Website und Home-Bildschirm können getrennte Speicher haben. Andere Seiten derselben Webadresse können auf denselben lokalen Speicher zugreifen. Beim Löschen von Websitedaten oder im privaten Modus kann der Stand verloren gehen.

## iPad

Öffne die veröffentlichte HTTPS-Adresse in Safari. Wähle „Teilen“ und gegebenenfalls „Mehr“, dann „Zum Home-Bildschirm“. Aktiviere „Als Web-App öffnen“, falls angeboten, und tippe auf „Hinzufügen“. Öffne das Symbol online und warte auf „✓ Offline bereit“. Teste einen Neustart im Flugmodus. Die Karte lässt sich mit zwei Fingern oder + und − zoomen und mit einem Finger verschieben. Kleine Nummern vergrößern sich bei der ersten Berührung.

## Lernregeln

Ohne Tipp gibt es für die exakte Schreibweise 100 EP, für einen kleinen Fehler 80 und für zwei 50. Ein Buchstabendreher zählt als ein Fehler. Reine Abweichungen der Großschreibung bringen 80 EP. Ein anderer bekannter Gewässername gibt 0 EP. Richtiges Finden bringt 50 EP, Auswahl 25 EP, falsche Antworten und Auflösen 0 EP. Jede fünfte perfekte Antwort einer Serie bringt 100 zusätzliche EP. Tipps halbieren wie bisher die Grundpunkte, abgerundet. Nur fehlerfreies Finden und Schreiben ohne Tipp zählen gemeinsam als sicher gelernt. Nach 59 sicheren Gewässern öffnet sich die Schreibprüfung.

## Veröffentlichung auf GitHub Pages

1. Erstelle ein öffentliches Repository namens `gewaesser-expedition`. Entpacke das Paket und lade den Inhalt in das Hauptverzeichnis des Branches `main`. Die Datei `index.html` muss direkt auf der obersten Ebene liegen. Ein Build ist nicht erforderlich.
2. Wähle in Settings → Pages → Build and deployment → Deploy from a branch den Branch `main` und `/ (root)`. Speichere die Auswahl.
3. Warte auf die erfolgreiche Bereitstellung. Öffne den unter Pages angezeigten Link in einem neuen Browserprofil. Prüfe Start, Karte, Offline-Status und den Neustart ohne Netz.

Bei Änderungen die Versionsnummer in sw.js und im Seitenfuß erhöhen. Alle geänderten Dateien gemeinsam veröffentlichen. Nach dem Update die Runde abschließen und die App neu laden. Adresse und Speicherschlüssel beibehalten. Der Service Worker erneuert nur seine eigenen versionsbezogenen Caches.

## Kartenquelle

Die alte Rasterkarte war ohne prüfbaren Lizenznachweis eingebettet und ist im Paket nicht enthalten. Die neue Karte verwendet [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) im Maßstab 1:50 Millionen, Ebenen Land, Lakes und Rivers + Lake Centerlines, Public Domain. Die Nummern und Namen stammen aus der Vorlage. Die neue Projektion verwendet eigene Positionen für die Beschriftung. Bei versetzten Nummern markiert das Ende der Linie die geografische Position. Die Karte dient dem Lernen und ist für die Navigation ungeeignet.

[GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [Apple iPad](https://support.apple.com/de-de/guide/ipad/ipad8f1f7a29/ipados) · [Testbericht](Testbericht.md)

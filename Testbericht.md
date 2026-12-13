# Expedition Weltgewässer · Testbericht 2.0.0

Geprüft am 13. Dezember 2026 mit Playwright und Headless Chromium 131. Lokaler HTTP-Server auf der Loopback-Adresse unter /gewaesser-expedition/ sowie HTML-Dateien direkt im Browser. Die Tests verwendeten künstliche Spielstände. Der persönliche Spielstand wurde weder ausgelesen noch verändert.

| Bereich | Tatsächlich geprüft | Ergebnis |
| --- | --- | --- |
| Finden, Schreiben, Auswahl | Simulierte Berührung, Eingabe, Prüfung, richtige Lösung im Feedback beim Schreiben | 50, 100 und 25 EP |
| Gemischt | Runde mit 59 Aufgaben, alle drei Aufgabentypen vertreten | Bestanden |
| Schreibweise | Nil, Nli, Rhain, Rhaan, Donau statt Rhein, nIL, Unicode-Akzent bei Paraná | 100, 80, 80, 50, 0, 80, 100 EP |
| Fehler und Tipp | Falsche Auswahl aus Altstand wiederholt, Teilpunkte im Schreiben, richtige Schreibantwort mit Tipp | Fehler entfernt, Teilfehler vorgemerkt, Tipp gab 50 EP ohne sichere Wertung |
| Serie | Fünf richtige Kartenantworten ab null | 250 plus 100 Bonus-EP |
| Expedition | Alle sieben Etappen über die interne Antwortfunktion, je Gewässer Finden und Schreiben, anschließend Prüfung | 118 Aufgaben, 11.150 EP vor der Prüfung |
| Prüfung und Belohnungen | 59 weitere perfekte Schreibantworten, Schiffswechsel und Rang geprüft | 18.250 EP, Admiral, Admiralsflotte, acht freigeschaltete Abzeichen |
| Karte | 59 Marker mit den berechneten Bildschirmpositionen verglichen, Kartenübersicht visuell geprüft, 20 Flusspunkte an Natural-Earth-Verläufe gesetzt | Zuordnung im Browser bestanden. Keine unabhängige fachliche Einzelprüfung aller 59 Positionen |
| Import und Export | Export aus der gelieferten HTML-Datei, Import im Web, Neuladen, Export nach Prüfung, Import in neue und alte Offline-Datei | Zustandsdaten gleich, auch Rohformat akzeptiert |
| Fehlersicherheit | Abbruch, leeres Objekt, falsche Version, negative EP, ID 60, beschädigter Speicher, fremde Änderung während der Sitzung | Automatisches Überschreiben verhindert |
| Touch und Layout | Simuliertes Tippen, Zwei-Finger-Zoom, Wischen, Zoomtaste, 768 × 1024, 1024 × 768 und 390 × 844 | Zoom und Verschiebung messbar, keine horizontale Seitenüberbreite in geprüfter Ansicht |
| PWA | Manifest, beide PNG-Symbole, Service Worker, Chromium-Installierbarkeitsprüfung, erneuter Aufruf mit deaktiviertem Netz | Keine gemeldeten Installationshindernisse, Karte geladen und Prüfungsstand erhalten |
| Update | Cache-Version im lokalen Test von 2.0.0 auf 2.0.1 geändert, Worker aktualisiert, alten Versionscache entfernt, neu geladen | Vollständiger Zustand unverändert. Auslieferungsstand wieder 2.0.0 |

## Offene Prüfungen

Keine Installation auf einem echten iPad, kein Safari-Gerätetest, kein Langzeittest bei Speicherknappheit und kein Test mit einem persönlichen Spielstand. Autokorrektur, automatische Großschreibung, Vervollständigung und Rechtschreibprüfung sind per HTML deaktiviert. Das tatsächliche Verhalten der iPad-Tastatur bleibt zu prüfen. Die automatisierten Komplettdurchläufe ersetzen keinen manuellen Durchgang aller Aufgaben.

Vor Freigabe auf der öffentlichen Adresse in einem frischen Safari-Profil starten. Über das Home-Symbol öffnen, JSON importieren, Hoch- und Querformat mit eingeblendeter Tastatur prüfen, App schließen und im Flugmodus erneut öffnen. Anschließend EP und offene Fehler vergleichen. Die öffentliche GitHub-Pages-Adresse war nicht Teil des lokalen Testlaufs.

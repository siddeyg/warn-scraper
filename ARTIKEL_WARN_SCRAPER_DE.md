# WARN Scraper: Digitale Transparenz bei Massenentlassungen in den USA

## Ein Open-Source-Werkzeug für Datenjournalismus und Arbeitsmarktforschung

---

## Einleitung

In einer Zeit zunehmender wirtschaftlicher Unsicherheit und struktureller Veränderungen auf dem Arbeitsmarkt ist der Zugang zu verlässlichen Daten über Betriebsschließungen und Massenentlassungen wichtiger denn je. Das WARN Scraper-Projekt, entwickelt und betreut von Big Local News an der Stanford University und dem Data Desk der Los Angeles Times, schafft genau diese Transparenz. Es handelt sich um ein Open-Source-Werkzeug, das Kündigungsmeldungen nach dem Worker Adjustment and Retraining Notification Act aus über 39 US-Bundesstaaten systematisch erfasst, standardisiert und für Journalisten, Forscher und die Öffentlichkeit zugänglich macht.

Dieser Artikel beleuchtet die technischen, journalistischen und gesellschaftlichen Dimensionen dieses bemerkenswerten Projekts, das zeigt, wie Open-Source-Software und Datenjournalismus zusammenwirken können, um wichtige gesellschaftliche Informationen transparent zu machen.

## Der WARN Act: Rechtlicher Hintergrund

Der Worker Adjustment and Retraining Notification Act wurde 1988 in den Vereinigten Staaten verabschiedet und verpflichtet Arbeitgeber mit mindestens 100 Beschäftigten, 60 Tage im Voraus über geplante Betriebsschließungen oder Massenentlassungen zu informieren. Diese Meldepflicht gilt, wenn mindestens 50 Arbeitnehmer betroffen sind.

Ziel des Gesetzes ist es, betroffenen Arbeitnehmern, ihren Familien und Gemeinden ausreichend Zeit zu geben, sich auf den Verlust von Arbeitsplätzen vorzubereiten. Die WARN-Meldungen enthalten wichtige Informationen wie:

- Name und Adresse des betroffenen Unternehmens
- Datum der geplanten Schließung oder Entlassung
- Anzahl der betroffenen Beschäftigten
- Art der Maßnahme (temporär oder permanent)
- Betroffene Standorte und Regionen

Diese Informationen werden von den einzelnen Bundesstaaten gesammelt und auf den Websites der jeweiligen Arbeitsministerien oder Wirtschaftsförderungsämter veröffentlicht. Hier beginnt jedoch das Problem: Es gibt keine zentrale, bundesweite Datenbank, und jeder Staat veröffentlicht die Daten in unterschiedlichen Formaten und Strukturen.

## Die Herausforderung: Datenfragmentierung in 50 Bundesstaaten

Die Vereinigten Staaten sind ein föderaler Staat, in dem die einzelnen Bundesstaaten erhebliche Autonomie bei der Verwaltung und Veröffentlichung von Informationen haben. Dies führt zu einer enormen Heterogenität bei WARN-Daten:

**Format-Vielfalt**: Einige Staaten veröffentlichen die Daten als HTML-Tabellen auf ihren Websites, andere als PDF-Dokumente, Excel-Dateien, CSV-Dateien oder sogar als Google Sheets. Manche Staaten nutzen Content-Management-Systeme, andere setzen auf statische Webseiten.

**Strukturelle Unterschiede**: Die Datenfelder variieren stark. Während einige Staaten detaillierte Informationen über Branchencodes (NAICS), Postleitzahlen und genaue Adressen bereitstellen, beschränken sich andere auf Mindestangaben wie Firmennamen und ungefähre Zeiträume.

**Aktualisierungsfrequenzen**: Manche Bundesstaaten aktualisieren ihre Daten täglich, andere wöchentlich oder monatlich. Einige pflegen historische Archive, andere löschen alte Einträge nach kurzer Zeit.

**Technische Hürden**: Websites mit JavaScript-basierten Inhalten, CAPTCHA-Systeme, häufig wechselnde URLs und instabile Serverinfrastrukturen erschweren die automatisierte Datenerfassung zusätzlich.

Für Journalisten, die über wirtschaftliche Entwicklungen berichten, oder Forscher, die Arbeitsmarkttrends analysieren möchten, bedeutet diese Fragmentierung einen immensen manuellen Aufwand. Genau hier setzt WARN Scraper an.

## Die Lösung: WARN Scraper

WARN Scraper ist ein in Python entwickeltes Kommandozeilen-Werkzeug und eine Programmbibliothek, die diese heterogenen Datenquellen automatisiert erfasst, verarbeitet und in ein einheitliches CSV-Format überführt. Das Projekt steht unter der Apache 2.0-Lizenz und ist frei verfügbar auf GitHub.

### Technische Architektur

Die Architektur des Projekts folgt einem modularen Plugin-Ansatz:

**Modulare State-Scraper**: Für jeden der 39+ unterstützten Bundesstaaten existiert ein eigenständiges Python-Modul in `warn/scrapers/`. Jedes Modul implementiert eine standardisierte `scrape()`-Funktion, die den spezifischen Anforderungen des jeweiligen Staates gerecht wird.

**Caching-System**: Um die Belastung der staatlichen Server zu minimieren und die Entwicklung zu beschleunigen, verfügt WARN Scraper über ein intelligentes Caching-System. Heruntergeladene Rohdaten werden lokal gespeichert und nur bei Bedarf aktualisiert.

**Gemeinsame Utilities**: Die Datei `warn/utils.py` stellt wiederverwendbare Funktionen für HTTP-Anfragen, PDF-Parsing, Excel-Verarbeitung und CSV-Export bereit. Dies fördert Code-Wiederverwendung und reduziert Redundanz.

**Plattform-Abstraktion**: Einige Bundesstaaten nutzen identische Content-Management-Systeme. Für diese Fälle existiert eine Abstraktionsschicht (z.B. `warn/platforms/job_center/`), die das gleiche Scraping-Muster für mehrere Staaten wiederverwendet.

**CLI und API**: WARN Scraper kann sowohl als Kommandozeilen-Tool (`warn-scraper AK CA`) als auch als Python-Bibliothek (`from warn.scrapers import ca; ca.scrape()`) verwendet werden.

### Technologie-Stack

Das Projekt nutzt ein robustes Set von Python-Bibliotheken:

- **Click**: Für die Kommandozeilenschnittstelle
- **Requests** und **Tenacity**: HTTP-Anfragen mit automatischen Wiederholungen bei Fehlern
- **BeautifulSoup4**: HTML-Parsing
- **PDFPlumber**: Textextraktion aus PDF-Dokumenten
- **openpyxl** und **xlrd**: Verarbeitung von Excel-Dateien
- **Selenium**: Browser-Automatisierung für JavaScript-intensive Websites
- **Pytest**: Umfassende Testsuite mit über 95% Code-Coverage

### Datenfluss

Der Arbeitsablauf eines Scraper-Durchlaufs ist klar strukturiert:

1. **Initialisierung**: Der Benutzer führt `warn-scraper AK` aus, um die Daten für Alaska zu erfassen.
2. **Orchestrierung**: Der Runner lädt dynamisch das entsprechende Scraper-Modul (`warn/scrapers/ak.py`).
3. **Download**: Der Scraper prüft den Cache. Falls die Daten nicht vorhanden oder veraltet sind, werden sie von der Quelle heruntergeladen.
4. **Parsing**: Die Rohdaten (HTML, PDF, Excel) werden geparst und relevante Informationen extrahiert.
5. **Normalisierung**: Die extrahierten Daten werden in ein standardisiertes Dictionary-Format gebracht.
6. **Export**: Die Funktion `write_dict_rows_to_csv()` schreibt die Daten in eine CSV-Datei unter `~/.warn-scraper/exports/ak.csv`.

Das Ergebnis ist eine konsistente CSV-Datei mit Feldern wie `company`, `city`, `state`, `notice_date`, `effective_date` und `employees`, unabhängig davon, ob die Quelldaten aus einer HTML-Tabelle, einem PDF oder einer Excel-Datei stammten.

## Anwendungsfälle und journalistische Bedeutung

WARN Scraper ermöglicht eine Vielzahl von Analysen und Berichterstattungen:

### Lokale Berichterstattung

Lokale Nachrichtenredaktionen können automatisierte Benachrichtigungen einrichten, um sofort über neue WARN-Meldungen in ihrer Region informiert zu werden. Dies ermöglicht zeitnahe Berichte über bevorstehende Entlassungen und gibt betroffenen Gemeinschaften die Möglichkeit, frühzeitig zu reagieren.

### Trend-Analysen

Durch die Aggregation von WARN-Daten über mehrere Monate oder Jahre hinweg können Journalisten und Forscher Trends identifizieren:
- Welche Branchen sind besonders von Entlassungen betroffen?
- Gibt es regionale Muster oder Cluster von Betriebsschließungen?
- Wie entwickelt sich die Gesamtzahl der betroffenen Arbeitnehmer im Zeitverlauf?

### Investigative Recherchen

WARN Scraper ermöglicht die Verknüpfung von Entlassungsdaten mit anderen Datensätzen:
- Korrelation mit Unternehmensgewinnen oder Aktienrückkäufen
- Zusammenhang mit politischen Entscheidungen oder Handelsabkommen
- Analyse der Auswirkungen von Pandemien, Wirtschaftskrisen oder technologischem Wandel

### Öffentliche Rechenschaftspflicht

Die Automatisierung macht diese wichtigen Informationen zugänglicher und fördert die Transparenz. Unternehmen wissen, dass ihre WARN-Meldungen systematisch erfasst und analysiert werden können, was einen gewissen Druck zur Einhaltung sozialer Verantwortung erzeugt.

## Entwicklung und Community

WARN Scraper wird aktiv von Serdar Tumgoren, einem Dozenten an der Stanford University, und Ben Welsh, einem preisgekrönten Datenjournalisten der Los Angeles Times, betreut. Das Projekt ist jedoch auf Community-Beiträge angewiesen.

### Open-Source-Entwicklung

Die Entwicklung erfolgt vollständig transparent auf GitHub. Pull Requests von externen Entwicklern werden regelmäßig eingereicht, geprüft und integriert. Die Projektdokumentation ist umfassend und enthält:

- Detaillierte API-Dokumentation auf ReadTheDocs
- Beitragsleitfaden (`CONTRIBUTING.rst`)
- Beispiel-Scraper als Vorlagen für neue Bundesstaaten
- Umfangreiche Testsuite zur Qualitätssicherung

### Code-Qualität und CI/CD

Das Projekt setzt hohe Maßstäbe an Code-Qualität:

- **Pre-commit Hooks**: Automatische Code-Formatierung mit black, Import-Sortierung mit isort, Linting mit flake8 und Typ-Prüfung mit mypy
- **Continuous Integration**: GitHub Actions führt bei jedem Push Tests, Linting und Dokumentations-Builds durch
- **Automatisierte Releases**: Neue Versionen werden automatisch auf PyPI (Python Package Index) veröffentlicht

### Erweiterbarkeit

Ein besonderer Vorteil der modularen Architektur ist die Erweiterbarkeit. Wenn ein neuer Bundesstaat hinzugefügt werden soll, muss lediglich:

1. Ein neues Python-Modul in `warn/scrapers/` erstellt werden
2. Eine `scrape()`-Funktion implementiert werden, die den spezifischen Anforderungen des Staates entspricht
3. Tests geschrieben werden
4. Dokumentation hinzugefügt werden

Die bestehenden Utilities und Patterns können dabei wiederverwendet werden. Dies senkt die Eintrittsbarriere für neue Beitragende erheblich.

## Herausforderungen und Lösungsstrategien

Die Entwicklung und Wartung von WARN Scraper ist nicht ohne Herausforderungen:

### Instabile Datenquellen

Staatliche Websites ändern sich häufig ohne Vorankündigung. URLs werden umstrukturiert, HTML-Strukturen ändern sich, und manchmal werden ganze Content-Management-Systeme ausgetauscht. Das WARN Scraper-Team begegnet diesem Problem durch:

- **Robuste Fehlerbehandlung**: Scraper fangen Fehler ab und loggen diese detailliert
- **Regelmäßige Tests**: Automatisierte Tests prüfen die Funktionsfähigkeit der Scraper
- **Community-Monitoring**: Nutzer melden Probleme über GitHub Issues
- **Schnelle Patches**: Das Team reagiert in der Regel innerhalb weniger Tage auf gemeldete Probleme

### JavaScript-Heavy Websites

Einige Bundesstaaten nutzen moderne JavaScript-Frameworks, bei denen Inhalte erst im Browser gerendert werden. Für diese Fälle setzt WARN Scraper auf Selenium, eine Browser-Automatisierungsbibliothek, die einen echten Browser (Chrome/Chromium) steuert. Alternativ kann der optionale Zyte-Proxy-Service genutzt werden, der JavaScript-Rendering als Service anbietet.

### PDF-Parsing

PDFs sind ein besonders problematisches Format, da sie für die menschliche Lesbarkeit und nicht für maschinelle Verarbeitung optimiert sind. Manche PDFs sind gescannte Bilder ohne Textebene, andere enthalten komplexe Tabellenlayouts. WARN Scraper nutzt PDFPlumber, eine leistungsfähige Bibliothek, die in den meisten Fällen zuverlässige Ergebnisse liefert. Bei besonders schwierigen PDFs sind manuelle Nacharbeiten oder alternative Parsing-Strategien erforderlich.

## Auswirkungen auf Datenjournalismus

WARN Scraper ist ein Paradebeispiel für die Transformation des Journalismus durch Open-Source-Software und Datenanalyse.

### Demokratisierung von Daten

Früher war der Zugang zu aggregierten WARN-Daten großen Medienorganisationen mit dedizierten Datenteams vorbehalten. WARN Scraper macht diese Daten für kleine Lokalzeitungen, freie Journalisten und Non-Profit-Organisationen zugänglich. Ein Journalist in einer ländlichen Gemeinde kann nun mit einem einzigen Befehl aktuelle Entlassungsdaten für seinen Bundesstaat abrufen.

### Reproduzierbarkeit

Datenjournalistische Projekte stehen oft in der Kritik, ihre Methoden nicht transparent zu machen. WARN Scraper ist vollständig Open Source. Jeder kann nachvollziehen, wie die Daten erfasst, verarbeitet und normalisiert werden. Dies erhöht die Glaubwürdigkeit und ermöglicht es anderen, auf dieser Arbeit aufzubauen.

### Zeitersparnis

Manuelle Datenerfassung von 39 Bundesstaaten würde Tage oder Wochen in Anspruch nehmen. WARN Scraper reduziert dies auf Minuten. Dies gibt Journalisten mehr Zeit für die eigentliche Analyse und Berichterstattung.

### Standardisierung

Die Normalisierung der Daten in ein einheitliches CSV-Format ermöglicht bundesstaatenübergreifende Vergleiche und Analysen, die sonst kaum möglich wären.

## Internationale Perspektive und Transferpotential

Obwohl WARN Scraper sich auf die USA fokussiert, hat das Projekt Modellcharakter für ähnliche Initiativen weltweit:

### Europäische Union

In der EU gibt es verschiedene nationale Regelungen zu Massenentlassungen (z.B. die EU-Massenentlassungsrichtlinie 98/59/EG), aber keine zentrale Datenbank. Ein "WARN Scraper für Europa" könnte Entlassungsdaten aus den 27 Mitgliedsstaaten aggregieren.

### Deutschland

In Deutschland gibt es die Anzeigepflicht nach § 17 Kündigungsschutzgesetz. Die Bundesagentur für Arbeit erhält Informationen über geplante Massenentlassungen, veröffentlicht diese jedoch nicht systematisch. Ein ähnliches Open-Source-Projekt könnte hier für mehr Transparenz sorgen.

### Transferierbare Prinzipien

Die technischen Patterns von WARN Scraper (modulare Architektur, Caching, Standardisierung) lassen sich auf viele andere Datenjournalismus-Projekte übertragen:

- Erfassung von Bauanträgen aus kommunalen Websites
- Aggregation von Umweltdaten aus regionalen Behörden
- Monitoring von öffentlichen Auftragsvergaben

## Zukunftsperspektiven

Das WARN Scraper-Projekt entwickelt sich kontinuierlich weiter. Mögliche zukünftige Entwicklungen umfassen:

### Erweiterte Datenerfassung

Derzeit werden 39+ Bundesstaaten unterstützt. Das Ziel ist die Abdeckung aller 50 Staaten und US-Territorien. Auch die Einbeziehung historischer Daten, soweit verfügbar, würde Längsschnittanalysen ermöglichen.

### API-Service

Eine gehostete API könnte es Nutzern ermöglichen, auf aktuelle und historische WARN-Daten zuzugreifen, ohne selbst Scraper laufen zu lassen. Dies würde die Zugänglichkeit weiter erhöhen.

### Automatisierte Benachrichtigungen

Ein Benachrichtigungssystem könnte Nutzer automatisch über neue WARN-Meldungen in ihren Interessensgebieten informieren (z.B. per E-Mail oder Slack).

### Maschinelles Lernen

Natural Language Processing könnte eingesetzt werden, um aus den Freitextfeldern zusätzliche Informationen zu extrahieren (z.B. Entlassungsgründe, betroffene Abteilungen).

### Datenvisualisierung

Interaktive Dashboards und Karten könnten die Daten für die Öffentlichkeit noch zugänglicher machen.

## Fazit

WARN Scraper ist mehr als nur ein technisches Werkzeug. Es ist ein Beispiel dafür, wie Open-Source-Software, Datenjournalismus und zivilgesellschaftliches Engagement zusammenwirken können, um wichtige Informationen transparent und zugänglich zu machen.

In einer Zeit, in der Arbeitsplätze durch Automatisierung, Globalisierung und wirtschaftliche Krisen bedroht sind, ist die systematische Erfassung und Analyse von Entlassungsdaten von enormer gesellschaftlicher Bedeutung. WARN Scraper ermöglicht es Journalisten, Forschern und der Öffentlichkeit, fundierte Entscheidungen zu treffen, Unternehmen zur Verantwortung zu ziehen und betroffene Gemeinschaften zu unterstützen.

Das Projekt zeigt auch, wie universitäre Forschung (Stanford University) und praktischer Journalismus (LA Times) fruchtbar zusammenarbeiten können. Die modulare, erweiterbare Architektur und die umfassende Dokumentation machen es zu einem Lehrbeispiel für gute Software-Entwicklungspraxis im Bereich Open Data.

Für Datenjournalisten in Deutschland und Europa bietet WARN Scraper sowohl Inspiration als auch eine technische Blaupause. Die Prinzipien der Datenerfassung, Standardisierung und Open-Source-Entwicklung lassen sich auf viele andere Bereiche übertragen. In einer Zeit, in der Transparenz und datengestützte Berichterstattung wichtiger denn je sind, zeigt WARN Scraper einen Weg, wie dies praktisch umgesetzt werden kann.

Die Kombination aus technischer Exzellenz, journalistischem Anspruch und gesellschaftlichem Nutzen macht WARN Scraper zu einem herausragenden Beispiel für moderne, digitale Öffentlichkeitsarbeit. Es verdient mehr Aufmerksamkeit – nicht nur in den USA, sondern weltweit.

---

**Über das Projekt**
- **GitHub**: https://github.com/biglocalnews/warn-scraper
- **Dokumentation**: https://warn-scraper.readthedocs.io
- **Lizenz**: Apache 2.0 (frei und offen)
- **Maintainer**: Serdar Tumgoren (Stanford University), Ben Welsh (LA Times)

**Kontakt für Interessierte**
Das Projekt freut sich über Beiträge jeder Art: Code-Beiträge, Fehlerberichte, Dokumentationsverbesserungen oder einfach nur die Nutzung und Verbreitung des Tools. Alle Informationen finden sich im GitHub-Repository.

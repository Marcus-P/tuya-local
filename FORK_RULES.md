# Verbindliche Regeln für die Arbeit im Fork

Diese Regeln gelten für alle Arbeiten im Fork. Sie ergänzen die Vorgaben des
jeweiligen Ursprungsprojekts (Upstream). Sie begründen keine Verpflichtungen
für dessen Verantwortliche. Über die Aufnahme eines Beitrags entscheidet Upstream.

## Zusammenarbeit und Bestandsschutz

- Lies die einschlägigen Upstream-Vorgaben vollständig. Beachte Architektur,
  Programmierstil, Namenskonventionen, Testverfahren und bisherige Entscheidungen.
  Bestehende Upstream-Regeldateien dürfen weder verändert noch ersetzt werden.
- Erhalte sämtliche bestehenden Funktionen, Schnittstellen und unterstützten
  Anwendungsfälle. Prüfe auch das Verhalten ohne die neue Erweiterung.
  Bei einer Regression bleibt die Änderung bis zur Klärung getrennt.
- Wähle die kleinste nachvollziehbare Änderung, die das Ziel zuverlässig erreicht.
  Nutze vorhandene Erweiterungspunkte. Trenne neue Funktionen von Umstrukturierungen,
  Formatierungen und unabhängigen Fehlerkorrekturen.
- Beschreibe Verbesserungsvorschläge sachlich und respektvoll. Belege das Problem,
  erläutere Nutzen, Nachteile und Alternativen. Akzeptiere eine Ablehnung und
  führe eine abweichende Lösung bei Bedarf ausschließlich im Fork weiter.

## Branches und Beiträge

- Halte den Hauptbranch möglichst deckungsgleich mit dem geprüften Upstream-Stand.
  Entwickle eigene Anpassungen auf getrennten Arbeitsbranches. Halte rein lokale
  Anpassungen und upstreamfähige Änderungen auch in der Commit-Historie getrennt.
- Erstelle einen Beitragsbranch direkt vom vorgesehenen Upstream-Basisstand.
  Übernimm ausschließlich die dafür vorgesehenen fachlichen Commits.
  Merge keinen Fork-Regelbranch in einen Beitragsbranch.
- **FORK_RULES.md und AGENTS.override.md sind ausschließlich für den Fork bestimmt.**
  Sie dürfen in keinem für Upstream vorgesehenen Commit oder Pull Request enthalten
  sein. Auch ein späterer Löschcommit genügt nicht. Prüfe vor jedem Einreichen
  sowohl die einzelnen Commits als auch den Gesamtdiff gegen den aktuellen Zielbranch.
  Bei vermischter Historie erstelle einen sauberen Beitragsbranch neu.
- Begrenze jeden Beitrag auf ein klar abgegrenztes Anliegen. Beschreibe Anlass,
  Änderung, Auswirkungen und tatsächlich ausgeführte Prüfungen knapp nach der
  Upstream-Vorlage. Reiche nur Änderungen ein, die du selbst erklären kannst.
  Verlange von Upstream keine Übernahme interner Abläufe oder Werkzeuge.

## Rechte und Datenschutz

- Prüfe vor jeder Übernahme Herkunft, Urheberrecht, Lizenzbedingungen sowie
  Namens- und Markenrechte für Code, Daten, Texte und Medien jeweils gesondert.
  Bewahre Lizenzen, Urhebervermerke und erforderliche Quellenangaben. Lass Material
  mit ungeklärten Nutzungsrechten weg. Vermeide den Eindruck offizieller Unterstützung.
- Verarbeite nur notwendige Daten. Verwende für Entwicklung und Tests ausschließlich
  generische oder synthetische Beispiele. Persönliche Konfigurationen, interne
  Adressen, Geräte- und Entitätskennungen, Zuordnungen, Zugangsdaten, Schlüssel,
  Originalprotokolle, Diagnosen und Sicherungen bleiben auf dem eigenen System.
  Sie gehören weder in Git noch in Issues, Testdaten, Cloud-Protokolle oder CI-Artefakte.
- Behandle Sicherheitsbefunde vertraulich. Beachte die Meldewege des Projekts.
  Hole vor einer externen Weitergabe die ausdrückliche Zustimmung des Fork-Inhabers ein.

## Änderungen bewerten und übernehmen

1. Halte Ausgangsstand und vorgesehenen Zielstand anhand von Commit oder Tag fest.
   Prüfe Herkunft, Versionshinweise und tatsächliche Änderungen. Berücksichtige
   Sicherheitsmeldungen, Abhängigkeiten, Berechtigungen, Workflows und Migrationen.
2. Vergleiche Handlungsoptionen nach Nutzen, Eintrittswahrscheinlichkeit,
   Schadensausmaß, Wartungsaufwand und Umkehrbarkeit. Benenne Voraussetzungen,
   Gegenmaßnahmen und Restrisiken. Begründe die Entscheidung.
3. Prüfe Funktionserhalt und Kompatibilität der eigenen Erweiterungen isoliert.
   Führe vorgeschriebene Prüfungen durch. Nutze zuerst gezielte lokale Tests,
   bündele CI-Läufe und vermeide unnötige GitHub Actions, Downloads und Wiederholungen.
4. Übernimm geprüfte Änderungen kontrolliert. Bevorzuge einen Fast-Forward für den
   Hauptbranch. Kläre Abweichungen vor einer Zusammenführung. Halte Übernahme in
   den Fork und produktive Installation getrennt. Keine ungeprüften automatischen
   Produktivupdates. Sichere vor dem Einsatz einen praktikablen Rückweg.

## Nachvollziehbare Ergebnisse

- **Fakten** mit Quelle und geprüftem Stand belegen.
- **Vermutungen** als solche kennzeichnen und angeben, wie sie überprüft werden können.
- **Testergebnisse** mit Umfang, Umgebung, Ergebnis und Warnungen dokumentieren.
  Übersprungene, blockierte oder abgebrochene Prüfungen gelten nicht als bestanden.
- **Empfehlungen** begründen und offene Fragen, Prüfgrenzen und Restrisiken benennen.

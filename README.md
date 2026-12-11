# Lesefuchs

Eine kleine Lern-App für wissenschaftliche Paper: Paper ablegen, Lernfragen bekommen, Antworten prüfen, mit einem Lesefuchs, der sich nur nach deiner Leistung richtet. Läuft im Browser, speichert alles nur auf deinem Gerät.

## Benutzen
Öffne die Adresse der Seite in Chrome (Mac). Mit Chrome-Menü, "Speichern und teilen", "Seite als App installieren" bekommst du ein eigenes Fenster und ein Icon im Dock.

## Datenschutz
- Alle Daten (Paper, Texte, Fortschritt) liegen nur im Browser auf deinem Gerät. Auf GitHub liegt nur der Programmcode der Seite, keine Nutzerdaten und keine Schlüssel.
- Ohne KI geht gar nichts ins Internet, außer optional die Suche nach Paper-Angaben (OpenAlex, Crossref).
- Mit KI wird der Paper-Text an die Claude API von Anthropic gesendet, mit deinem eigenen Schlüssel. Nutze das nur für Texte, die du so verarbeiten darfst.
- Der Schlüssel bleibt in deinem Browser und ist nicht Teil von Backups.

## Erste Schritte
1. Paper anlegen: PDF hochladen, Zotero-Export (BibTeX, CSL JSON, RIS) importieren, DOI eingeben oder von Hand anlegen.
2. Fragen erstellen. "Ohne KI": Fundstellen zu Fragestellung, Stichprobe, Methode, Auswertung, Ergebnis, Schlussfolgerung und Limitationen, dazu Lückentexte und Abkürzungen. Du bewertest dich selbst. "Mit KI": Fragen mit wörtlichem Beleg, Gegenprüfung und Bewertung deiner Antworten (Schlüssel nötig).
3. Unter Verknüpfungen einen Backup-Ordner wählen (Chrome). Am besten einen Ordner, den Time Machine oder iCloud Drive sichert.

## Eigenen Claude-Schlüssel anlegen (optional)
1. console.anthropic.com, Konto anlegen, Guthaben aufladen.
2. Unter "API Keys" einen Schlüssel erstellen und unter Limits ein niedriges Monatslimit setzen.
3. In der App unter Verknüpfungen eintragen, speichern, "Verbindung testen".
Die API wird getrennt von einem Claude-Chat-Abo abgerechnet.

## Hinweise
- Die Daten sind pro Browser und Gerät getrennt. Wer die Seite mitnutzt, startet mit einer leeren App.
- Löschst du die Browserdaten, sind die Daten im Browser weg. Das Backup holt sie zurück (Verknüpfungen, "Backup einlesen").
- Die Fragen der KI sind geprüft, aber nicht fehlerfrei. Prüfe wichtige Antworten im Paper.

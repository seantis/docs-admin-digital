---
title: Neuerungen
description: Aktuelle Änderungen und neue Funktionen von admin.digital
---

# Neuerungen

!!! tip "Komplettes Changelog"
    Entwickler:innen können hier das komplette technische Changelog nachlesen: [CHANGES.md auf GitHub](https://github.com/OneGov/onegov-cloud/blob/master/CHANGES.md)

---

## 2026.71
*Veröffentlicht am 23.12.2026*

### Neuerungen

#### Feriennet
- Formularfelder mit Formcode in den Feriennet-Einstellungen konfigurierbar

### Behobene Fehler

#### Allgemein
- Zugriffsrechte für neuere Rollen wie «Supporter» vereinheitlicht
- Fehlende Bedienelemente beim Bearbeiten von Veranstaltungen in eingebetteten Ansichten behoben
- Automatisches Ausfüllen durch den Browser löst den Spamschutz in Formularen nicht mehr versehentlich aus
- Umgang mit leeren Links bei Sitzungen korrigiert

---

## 2026.70
*Veröffentlicht am 22.12.2026*

### Neuerungen

#### Allgemein
- Kleinerer Link zu den Öffnungszeiten, neu mit Symbol
- Angepasster Inhaltstitel bei politischen Geschäften

#### Agency
- Porträtbilder für Personen möglich

#### ElectionDay
- Neuer Suchfilter im Archiv

#### Swissvotes
- Webanalyse von Matomo auf Plausible umgestellt

### Behobene Fehler

#### Allgemein
- Korrigierte Anzeige der Kontaktinformationen in der Seitenleiste
- Verbesserte Darstellung der Filterformulare
- Aktualisierte Preisschemas für Horw   

#### ElectionDay
- Fehlende Kennungen für Auslandschweizer Stimmberechtigte (TG, BS) ergänzt, inklusive Warnung bei nicht erfassten Kennungen
- Korrigierter eCH-Import der Vornamen von Kandidierenden (betraf BS)

---

## 2026.69
*Veröffentlicht am 17.12.2026*

### Neuerungen

#### Allgemein
- Änderungen an Veranstaltungen werden neu im Änderungsprotokoll erfasst
- Filter-Links in den meisten öffentlichen Ansichten durch ein Filterformular ersetzt

#### Feriennet
- Filter-Links durch ein Filterformular ersetzt

### Behobene Fehler

#### Allgemein
- Unveröffentlichte Inhalte waren für Mitglieder teilweise zugänglich
- Monats- und Wochentagsnamen in der Datumsauswahl wurden auf Englisch angezeigt

#### PAS
- Beim Bearbeiten von Anwesenheiten konnte die Buchung versehentlich einer anderen Person zugewiesen werden
- Ausrichtung der Checkboxen für Parlamentsmitglieder in allen Formularen korrigiert
- Sammelbearbeitung von Plenumssitzungen breiter dargestellt
- Sammelbearbeitung von Kommissionen nach Nachname sortiert

---

## 2026.68
*Veröffentlicht am 11.12.2026*

### Behobene Fehler

#### ElectionDay
- Verständliche Fehlermeldung statt Absturz bei fehlerhaften Kandidierendendaten im Import von verbundenen Wahlen

---

## 2026.67
*Veröffentlicht am 10.12.2026*

### Neuerungen

#### Allgemein
- Bilder im Hochformat für Personen und Parlamentsmitglieder möglich, Seitenverhältnis bleibt erhalten
- Neue parlamentarische Rollen hinzugefügt
- Kurzprotokoll bei politischen Geschäften formatierbar und neu im Hauptbereich statt in der Seitenleiste
- Robusterer Umgang mit sehr komplexen Suchanfragen

### Behobene Fehler

#### Allgemein
- Zugriffsrechte beim Ticket-Verlauf verschärft
- Kopieren und Einfügen von News, Themen und Newslettern zuverlässiger gemacht
- Kopieren von Links und iFrames deaktiviert, da das Einfügen nicht richtig funktionierte

#### ElectionDay
- Absturz beim Import von Abstimmungen (eCH-0252) behoben, wenn diese unter einem neuen Datum erneut geliefert werden

#### PAS
- Ausrichtung der Checkboxen für Parlamentsmitglieder im Formular für Plenumssitzungen korrigiert
- Einträge im PDF «Total Alle Parteien» nach Kommission gruppiert
- Kommissionsmitgliedschaft am Sitzungsdatum wird neu auch bei Buchungen durch Admins geprüft

---

## 2026.66
*Veröffentlicht am 04.12.2026*

### Neuerungen

#### Allgemein
- Hinweistext zur Datensparsamkeit in den Einstellungen ergänzt
- Hinweis für Admins beim Login, wenn keine Regelung zur Datensparsamkeit hinterlegt ist
- Mehrere Dateien gleichzeitig bei Ticket-Notizen und im Ticket-Chat hochladbar

#### PAS
- Sortierbare Spalten in der Übersicht der Anwesenheiten
- Auswahl der Plenumsmitglieder in fünf Spalten, sortiert nach Nachname
- Excel-Export der Anwesenheiten für Kommissionspräsidien
- Verständlichere Beschriftung der Checkbox zum Abschluss einer Kommission
- Wirkungslose Checkbox «Abschluss» bei der Sammelbearbeitung von Plenumssitzungen entfernt
- Nachträgliche Erfassung von Stunden für Mitglieder durch Kommissionspräsidien, auch für Mitglieder, die im laufenden Abrechnungslauf ausgetreten sind (mit Austrittsdatum gekennzeichnet)
- Erfassung von Stellvertretungen des Präsidiums mit Präsidiumsansatz für Plenumssitzungen, Aktenstudium und Sitzungen interkantonaler Kommissionen (durch Admins)

### Behobene Fehler

#### Allgemein
- Doppelte URL in Filter-Links entfernt
- Fehler beim Aktualisieren von Rechnungspositionen in einigen Reservations-Tickets behoben
- Fehlerhafter Gerätefilter bei der Abfrage von Exivo-Geräten behoben

#### PAS
- Sammel-PDF der Anwesenheiten nach Nachname sortiert

---

## 2026.65
*Veröffentlicht am 02.12.2026*

### Neuerungen

#### Allgemein
- Verzeichnisse: Link vom Eintrag zurück zum Verzeichnis hinzugefügt
- Verzeichnisse: Kontaktangaben für das gesamte Verzeichnis erfassbar
- Verzeichnisse: Fotoalbum hinzugefügt
- Dormakaba-Anbindung auf neue Schnittstelle (resivo) umgestellt. Die Integration muss neu konfiguriert und die Komponenten neu verknüpft werden. Bestehende Daten werden nicht automatisch übernommen.
- Reservationen: neue Einstellung, mit der Kunden bei nicht teilbaren Zeitfenstern ihre Ankunfts- und Abreisezeit angeben können (das Zeitfenster bleibt für andere gesperrt)
- Anzeige des Ressourcentitels auf dem Ticket

#### PAS
- Warnung bei nicht vorhandener Personalnummer
- Abschluss-E-Mails für ausgewählte Admins in den PAS-Einstellungen deaktivierbar

### Behobene Fehler

#### Allgemein
- Verzeichnisse: korrigierte Darstellung im Akkordeon-Modus
- Formulare: fehlende Übersetzung von Fehlermeldungen beim Hochladen mehrerer Dateien ergänzt
- Formulare: korrigierte Anzeige von Auswahlfeldern
- Verbessertes Erstellen und Bearbeiten von Verfügbarkeitszeiträumen
- Chat entfernt

#### Feriennet
- Gelöschte Benutzer werden nun auch aus bestehenden Sitzungen abgemeldet
- Private Angaben der Organisatoren (Notfallkontakt, Bankkonto, Begünstigte) aus der Angebotssuche entfernt
- Gruppeneinladungen gelten nur noch für die zugehörige Durchführung
- Helfereinsätze im Warenkorb folgen denselben Regeln wie die öffentliche Helferliste (z. B. keine Anmeldung nach Anmeldeschluss)
- Private Inhalte für Organisatoren auch über die Schnittstelle (API) ausgeblendet
- Zugriff von Organisatoren auf Tickets und Zahlungen eingeschränkt; Ticketdetails nur noch für Admins sichtbar

#### PAS
- Telefonnummern der Parlamentarier werden nun aus KUB importiert
- Synchronisation an Änderung in KUB angepasst

---

## 2026.64
*Veröffentlicht am 26.11.2026*

### Neuerungen
#### Allgemein
- Suche innerhalb einzelner Verzeichnisse für alle Organisationen verfügbar (bisher nur Winterthur)
- Weitere Preismodelle für Reservationen hinzugefügt
- Reservationssperren werden im iCal-Abonnement der Belegung angezeigt

### Behobene Fehler
#### Allgemein
- Stabilität verbessert, wenn mehrere Preismodelle gleichzeitig aktiv sind
- Möglicher Absturz bei internen Reservationen über «Finde deinen Platz» behoben
- Fehlerhafte Verarbeitung von Sperrungen mit einem Kontingent grösser als 1 behoben

#### Feriennet
- Fehler bei der Empfängeradresse der QR-Rechnung wird schon beim Speichern der Einstellungen angezeigt, nicht erst beim Erstellen der Rechnung

---

## 2026.63
*Veröffentlicht am 23.11.2026*
### Neuerungen
#### ElectionDay
- Verständlichere Fehlermeldung, wenn eine Zeile in einer CSV-Datei zu wenige Werte enthält

### Behobene Fehler
#### Allgemein
- Fehler beim Annehmen von Reservationen behoben

---

## 2026.62
*Veröffentlicht am 19.11.2026*
### Neuerungen
#### Feriennet
- Admins können das Teilen von Kontaktdaten neu ganz deaktivieren
- Option zum Teilen von Kontaktdaten im Benutzerprofil weiter nach oben verschoben
- Texte zum Teilen von Kontaktdaten überarbeitet

---

## 2026.61
*Veröffentlicht am 19.11.2026*
### Neuerungen
#### Allgemein
- Neue Form für die Bilder von Parlamentsmitgliedern

#### Feriennet
- Die Nutzungsbedingungen müssen neu einmal pro Zeitraum akzeptiert werden

### Behobene Fehler
#### Feriennet
- QR-Rechnungen enthalten neu eine strukturierte Empfängeradresse (Strasse, PLZ, Ort), damit Banken sie nach den aktuellen Vorgaben nicht mehr ablehnen. Das gilt auch für das Übersetzerverzeichnis.

---

## 2026.60
*Veröffentlicht am 18.11.2026*
### Neuerungen
#### Allgemein
- Änderungsprotokoll (Audit Trail) neu auch für Benutzer verfügbar

#### Winterthur
- Weiterleitungs-URL als Parameter für Verzeichnisse hinzugefügt

---

## 2026.59
*Veröffentlicht am 13.11.2026*
### Neuerungen
#### Feriennet
- Bedarfsbeschreibungen werden neu in der Helferansicht der Angebote angezeigt

### Behobene Fehler
#### Allgemein
- Button «Export» umbenannt

#### Winterthur
- Filter bei Verzeichnissen und Veranstaltungen an den Seitenanfang verschoben

---

## 2026.58
*Veröffentlicht am 09.11.2026*

### Neuerungen
#### PAS
- Erfassung mehrerer Aktenstudien gleichzeitig ermöglicht

### Behobene Fehler
#### Allgemein
- Deaktivierte Benutzer können sich während einer laufenden Zwei-Faktor-Anmeldung nicht mehr einloggen
- Nach dem Zurücksetzen des Passworts werden alle aktiven Sitzungen abgemeldet
- Fehlgeschlagene Datei-Uploads über die API werden zuverlässig rückgängig gemacht
- Korrekte Anzeige der Belegungsfelder bei blockierenden Ressourcen in der Belegungsansicht

#### Agency
- Personen-Export wird nicht mehr öffentlich zwischengespeichert

---

## 2026.57
*Veröffentlicht am 04.11.2026*

### Neuerungen

#### Feriennet
- Erklärung in der Zuteilung, wer als Organisator gilt (relevant für Kinder von Organisatoren)

### Behobene Fehler

#### Allgemein
- Die Formulardefinition ist bei Verzeichnissen wieder ein Pflichtfeld
- Suchmaschinen folgen den Filterlinks bei Veranstaltungen und Verzeichnissen nicht mehr
- Mit mTAN geschützte Einträge sind nicht mehr in öffentlichen Exporten von Verzeichnissen enthalten

#### Feriennet
- Beim Zurücksetzen der Abrechnung werden die Rechnungspositionen gelöscht; dies ist nur möglich, solange keine Position bezahlt wurde

---

## 2026.56
*Veröffentlicht am 02.11.2026*

### Neuerungen

#### Allgemein
- Belegungen werden gelb dargestellt, sobald ein Teil davon reserviert ist
- Verfügbarkeitszeiträume können an einem bestimmten Datum verlängert werden
- Angepasstes Datumsformat im Export

#### PAS
- Alle Einzel-PDFs der Parlamentsmitglieder können gesammelt als ein PDF heruntergeladen werden
- Zusätzliches PDF für jede Sammelerfassung von Anwesenheiten
- Anzeige, wer eine Anwesenheit erfasst hat
- Beim Abschluss einer Kommission werden die Anwesenheiten für alle Mitglieder abgeschlossen
- Angepasste Spalte im Export

### Behobene Fehler

#### Allgemein
- PDFs wurden in seltenen Fällen unlesbar, wenn Karten konfiguriert waren
- Fehler im Export bei Veranstaltungen ohne URL behoben

#### ElectionDay
- Fehler bei mehreren Wahlen mit derselben SortGeschaeft-ID behoben

#### PAS
- Anwesenheiten ohne Dauer werden nicht mehr im PDF aufgeführt
- Kommissionspräsidien können Anwesenheiten vor dem Abschluss wieder bearbeiten

---

## 2026.55
*Veröffentlicht am 28.10.2026*

### Neuerungen

#### Allgemein
- Alle konfigurierten Schlagwörter von Veranstaltungen werden in der API angezeigt
- Importierte Veranstaltungen können neu bearbeitet werden
- Interne Reservationen möglich, ohne dass dafür Verfügbarkeiten eingerichtet werden müssen; bereits reservierte Zeiträume bleiben blockiert

#### Feriennet
- Blockierte und abgelehnte Durchführungen werden in der Buchungsansicht neu zusammengefasst

### Behobene Fehler

#### Allgemein
- Fehler beim Import von Veranstaltungen ohne Terminangaben aus Minasa behoben
- Seltener Fehler bei Zugriffen mit mTAN behoben
- Korrektur von Veranstaltungs-Schlagwörtern wird auch auf vergangene Termine angewendet
- Fehlermeldung beim Öffnen von Exporten in Excel verhindert

---

## 2026.54
*Veröffentlicht am 26.10.2026*

### Neuerungen
#### Winterthur
- Filter für Veranstaltungstermine werden neu in der Seitenleiste angezeigt

### Behobene Fehler
#### Allgemein
- Fehlerhafte Zugriffsberechtigungen bei Ansichten im RIS korrigiert

---

## 2026.53
*Veröffentlicht am 23.10.2026*

### Neuerungen
#### Allgemein
- Filtern nach Quellen und Orten ohne Angabe über die API möglich
- Einzelnes Datei-Upload-Feld in Verzeichnissen kann neu in ein Feld für mehrere Dateien umgewandelt werden
- Änderungsprotokoll zeigt Textänderungen neu wortgenau an
- Checkbox zum Ein- und Ausblenden von Personenfotos pro Seite hinzugefügt
- RIS: Adresse angepasst und Links aktiviert
- RIS: Bezeichnung der Mitglieder angepasst
- RIS: Kommissionsmitglieder können neu bearbeitet werden

### Behobene Fehler
#### Allgemein
- Fehler beim Verschieben von Personen behoben, die bereits entfernt wurden
- Liste der verknüpften Personen wird bei veraltetem Stand automatisch neu geladen
- Absturz beim Erstellen von Ticket-PDFs mit sehr langen Zusammenfassungen behoben

#### Onboarding
- Absturz beim Absenden eines leeren Gemeindenamens behoben

#### Winterthur
- Absturz bei nicht erreichbarer Baustellen-Schnittstelle behoben

---

## 2026.50
*Veröffentlicht am 12.10.2026*

### Neuerungen

#### Allgemein
- Bilder-Zuschnitt (Cropper) bei einigen Bild-Uploads hinzugefügt
- Verbesserte Diff-Ansicht im Audit-Trail
- Preismodell für die Horwerhalle hinzugefügt
- Einstellungen zur Datenaufbewahrung für den Audit-Trail hinzugefügt
- Beginn der Kommissionsmitgliedschaft ist neu optional
- Zeitgesteuerte Veröffentlichung von politischen Geschäften
- Neue Rolle hinzugefügt
- Neuer Status «Eingereicht» für politische Geschäfte
- Neues Textfeld bei politischen Geschäften
- Zugriff auf politische Geschäfte kann eingeschränkt werden
- Neue Einstellung für die Anzahl Einträge pro Seite in der API

### Behobene Fehler

#### Allgemein
- Bestätigung bei der Stornierung einer Anmeldung hinzugefügt
- Ungültige Eingaben bei der Bestätigung von Reservationen führen neu zurück zum Formular, damit sie korrigiert werden können
- Erhöhter Schutz der Widgets vor eingeschleustem Code
- Vollständige Neuindizierung der Suche stabilisiert
- Zugriff auf die mTAN-Einrichtung ist nur noch während der Aktivierung möglich
- mTAN-Einrichtung kann nicht mehr aus einem unvollständigen Login übernommen werden

#### PAS
- Import deckt neu auch interkantonale Kommissionen ab
- Fehler bei Sitzungen mit Dauer null behoben
- Korrektur eines Fehlers bei den Zulagen in der «Kontrollliste XLSX»
- Korrektur der Prüfung der Anspruchsberechtigung anhand des Sitzungsdatums
- Doppelte Parlamentarier in der Mehrfachauswahl entfernt
- Negative Zahlen sind nicht mehr erlaubt
- Scrollen in Zahlenfeldern deaktiviert

---

## 2026.48
*Veröffentlicht am 25.09.2026*

### Neuerungen
#### Allgemein
- API: Paginierte Endpunkte liefern jetzt die Gesamtanzahl der Einträge und Seiten
- Bestätigungs-E-Mail bei Reservationen enthält jetzt einen Link zum Abonnieren des Kalenders (ICS)
- Reservationen: Dauerhafter Link zu einer eingeschränkten Zusammenfassung (ohne Login), optional mit Bürger-Login
- Neue Bezeichnungen für Mitglieder von Kommissionen und politischen Gruppen

### Behobene Fehler
#### Allgemein
- Ungültige und falsche API-Schlüssel werden korrekt abgefangen
- Datei-Uploads über die JSON-API funktionieren wieder korrekt
- Anzeigenamen werden beim Abgleich robuster erkannt (überflüssige Leerzeichen werden ignoriert)
- Pflichtfelder, die nur Leerzeichen enthalten, werden korrekt als leer erkannt
- Fehler bei Unterorganisationen behoben
- Mitglieder von politischen Gruppen werden alphabetisch sortiert
- Beschriftung von Kommissionen in der Seitenleiste korrigiert

#### PAS
- Ansicht zum Massenhinzufügen von Kommissionsanwesenheiten eingeschränkt

*Nicht aufgeführt (für User nicht relevant): Cache-Report-Tool (Core), Test-Fix (Verzeichnisse), Performance-Optimierung bei Veranstaltungs-Tags, Reduktion der Log-Einträge im PAS-Import.*

---

## 2026.47
*Veröffentlicht am 17.09.2026*

### Neuerungen
#### Allgemein
- Audit-Trail hinzugefügt

#### User
- Inline-Benutzersuche hinzugefügt

### Behobene Fehler
#### Allgemein
- Einfügen von Themen in iFrame-Themen behoben
- Wildcard-CSP-Domains für iFrame-URLs erlaubt
- Verwaiste Rechnungspositionen werden nicht mehr erzeugt bzw. automatisch bereinigt

#### Feriennet
- Fehler bei Freiwilligen behoben

---

## 2026.46
*Veröffentlicht am 15.09.2026*

### Behobene Fehler
#### Allgemein
- Diverse Design-Fehler behoben
- Fehlendes Icon beim Nachrichten-Button behoben
- Schriftgrösse von "Zahlung zurückerstatten"- und "Rechnung anzeigen"-Button angeglichen

---

## 2026.45
*Veröffentlicht am 11.09.2026*

### Neuerungen
#### Allgemein
- Performance beim Laden von Veranstaltungen und Verzeichniseinträgen verbessert
- Bearbeitungsmodus für Empfänger-Formular bei Ressourcen hinzugefügt
- Formulare können neu auch über die API eingereicht werden
- PDF-Anhänge bei Reservationsbestätigungen hinzugefügt
- Mehrere externe Gruppen pro Rolle möglich

#### Feriennet
- Performance beim Laden von Angeboten verbessert

### Behobene Fehler
#### Allgemein
- Fehler beim Löschen vergangener Anmeldefenster mit bereits akzeptierten Anmeldungen behoben
- Fehlerhafte Speicherung von Benutzer-Tags behoben
- Darstellung von Versandzeiten (HH:MM) korrigiert

#### Feriennet
- Fehler beim Löschen von Benutzern mit getätigten Zahlungen behoben
- Warnung beim Absenden eines leeren Freiwilligen-Warenkorbs hinzugefügt
- Fehlenden Status im Freiwilligen-Export ergänzt

#### PAS
- Fehlende Prüfung der Kommissions-ID behoben

#### Winterthur
- Design-Fehler behoben

---

## 2026.44
*Veröffentlicht am 07.09.2026*

### Neuerungen

#### Allgemein
- PDF-Anhang bei Kundennachrichten möglich
- Hervorhebung bei Verlinkung auf einen bestimmten Reservationsplatz hinzugefügt
- Kalenderabo zeigt Zugriffshinweis an (wie bei Ressourcen)

#### Feriennet
- Tracking-Funktionen und Video-Einbettungen wiederhergestellt (CSP-Anpassung)

#### Winterthur
- Diverse Design-Anpassungen

### Behobene Fehler

#### Allgemein
- Fehler beim Verschieben von Seiten über das erste Element behoben
- Falsche Zeitanzeige bei Auswahl eines Zeitfensters in der zweiten Tageshälfte behoben

#### Agency
- Darstellung akademischer Titel korrigiert

#### Feriennet
- Fehler beim Löschen von Benutzern mit verknüpften Teilnehmern behoben

#### PAS
- Fehler behoben: Dateien-Dropdown öffnete sich automatisch und verursachte Probleme

---

## 2026.43
*Veröffentlicht am 30.08.2026*

### Neuerungen
#### Feriennet
- Freiwilligen-Anmeldungen werden neu als Tickets erfasst

---

## 2026.42
*Veröffentlicht am 28.08.2026*

### Neuerungen
#### Allgemein
- Erweiterte Emoji-Unterstützung in der Textverarbeitung
- Bulk-Kopie von Verfügbarkeitszeiträumen hinzugefügt
- Seiten-Schlagwörter werden prominenter angezeigt
- Feiertage werden in den Ergebnissen der Terminsuche angezeigt
- "Themendiagramm" zu "Informationsarchitektur" umbenannt
- "Kategorie" kann neu in einem Fieldset im Preisschema definiert werden
- Suche in den Einstellungen hinzugefügt
- Verfügbarkeitszeiträume auf maximal zwei Jahre begrenzt
- Mehr als eine übergeordnete Ressource pro Ressource möglich
- Suchergebnisse von RIS-Sitzungen und -Geschäften werden niedriger gewichtet

#### Feriennet
- Zielgruppe für Benachrichtigungsvorlagen ist neu als Dropdown wählbar

### Behobene Fehler
#### Allgemein
- Absturz beim Filtern von Veranstaltungen behoben
- Konflikt bei der Rechnungsvorlage behoben
- Absturz beim Bearbeiten sehr grosser Verfügbarkeitszeiträume behoben
- Fehler behoben, der zu falschen bzw. genullten Rechnungsbeträgen führen konnte
- Fehler mit blockierenden Ressourcen behoben
- Fehlende Breadcrumbs (Navigationspfad) ergänzt

#### PAS
- Darstellungsfehler behoben

---

## 2026.41
*Veröffentlicht am 14.08.2026*

### Neuerungen
#### Allgemein
- Verzeichnisse: E-Mail-Benachrichtigungen mit signiertem PDF-Anhang ermöglicht
- Formulare: Unterstützung für Fieldsets in verschachtelten Formularfeldern hinzugefügt
- Zweite iCal-URL hinzugefügt, welche auch blockierende Reservationen einschliesst
- Einstellungen für Kostenstelle/Rechnungsempfänger bei Formularen/Verzeichnissen hinzugefügt
- Erinnerungs-E-Mail für Reservationen wird neu 10 Tage im Voraus versendet

#### Feriennet
- Verbesserte Zahlenformatierung (Tausendertrennzeichen)

### Behobene Fehler
#### Allgemein
- Seltener Datenbankfehler bei bestimmten Abfragen behoben
- Ungültiges Exportformat wird nun korrekt abgefangen
- Fehlende Übersetzungen bei Validierungsmeldungen behoben
- Fehlerhafte Einrückung von Kommentaren bei Formularoptionen behoben
- Korrekte Abbrechen-Links in Editor-Ansichten hinzugefügt
- Preiseinstellungen werden neu bei der Reservation gespeichert, damit ältere Reservationen weiterhin korrekt berechnet werden
- Beim Löschen eines Tickets blieben reservierte Zeitslots zurück – behoben

#### Feriennet
- Rechnungen zeigten fälschlicherweise manuelle Positionen aus anderen Zeiträumen an

---

## 2026.40
*Veröffentlicht am 10.08.2026*

### Neuerungen
#### Allgemein
- Neues Preisschema für Reservationen für Stadtschulen Zug hinzugefügt

#### Feriennet
- Klonen einer Durchführung verweist neu auf den aktuellen oder nächsten Zeitraum

#### Winterthur
- Neue UI-Elemente für Winterthur

### Behobene Fehler
#### Allgemein
- Textmarkierung im Redactor-Editor in Safari wiederhergestellt
- Absturz bei leerem HTML nach Bereinigung in der PDF-Erstellung behoben
- Verknüpfte Rechnungspositionen werden vor dem Löschen eines Tickets entfernt
- Typumwandlungsfehler in SQL-Abfrage behoben

---

## 2026.39
*Veröffentlicht am 31.07.2026*

### Neuerungen
#### Allgemein
- Bearbeitungsleiste bei mehreren Ansichten verbessert
- Validierung von Telefonnummern erweitert
- Möglichkeit hinzugefügt, bei Feiertagen ein Jahr anzugeben
- „Zurück"-Navigation bei mehreren Ansichten verbessert
- Warnung bei Überschneidungen bei Erstellung/Bearbeitung von Verfügbarkeitszeiträumen
- Zählung betroffener Belegungen korrigiert
- Ansicht für Themenhierarchie hinzugefügt
- Themen-Diagramm: Export als SVG jetzt vollständig wie beim PNG-Export
- Verfügbare Login-Anbieter werden beim Login prominenter angezeigt
- Automatischer Wiederholungsversuch bei fehlgeschlagener Neuindexierung der Suche hinzugefügt

### Behobene Fehler
#### Allgemein
- Zählung passender Belegungen erfolgt nun per SQL
- Bei automatischer Annahme von Formular-Eingaben oder Reservationen wird der ausführende Benutzer neu im Aktivitätsverlauf angezeigt

---

## 2026.38
*Veröffentlicht am 23.07.2026*

### Neuerungen
#### PAS
- Präsidiumsanteil bei Rollenwechseln korrigiert

### Behobene Fehler
#### Allgemein
- Performance verbessert: N+1-Anfrage beim iCal-Export von Veranstaltungen behoben

#### Agency
- Konverter für Query-Parameter „browse" hinzugefügt

---

## 2026.37
*Veröffentlicht am 17.07.2026*

### Neuerungen
#### Allgemein
- Vorschaufeld für Kurzlinks hinzugefügt
- Lokaler Login kann neu vollständig ausgeblendet werden (JS-Nachbesserung)
- Rechnungsbetrag wird vor der Gesamtsumme auf 0.05 gerundet

#### ElectionDay
- Unterstützung für eCH-0252 V2 hinzugefügt, inklusive neuer Ansichten für Gemeinderesultate

#### WAB
- Kleinere Verbesserungen bei den Gemeindeansichten

### Behobene Fehler
#### ElectionDay
- Fehler bei der GROUP BY-Abfrage im Gemeindearchiv behoben

---
## 2026.36
*Veröffentlicht am 14.07.2026*

### Neuerungen
#### Allgemein
- Editor: Neue Formatierungsoptionen hinzugefügt (tiefgestellter Text, alphanumerische Listen, Blockzitate)
- Lokaler Login kann ausgeblendet werden, wenn externe Anmeldeanbieter vorhanden sind
- Möglichkeit zur Stornierung von Reservationen hinzugefügt

### Behobene Fehler
#### Allgemein
- Layout in der Benutzerverwaltung korrigiert
- Beschriftung des Versand-Buttons beim Newsletter zur besseren Verständlichkeit angepasst

#### PAS
- Abgleich von KUB-Rollen und Kommissionsmitgliedschaften korrigiert: Erfolgt neu anhand einer externen ID, wodurch Parlamentarier, die vorübergehend aus dem Kantonsrat ausschieden und später mit gleicher Partei und Rolle zurückkehrten, nicht mehr fälschlich überschrieben werden

---
## 2026.35
*Veröffentlicht am 14.07.2026*

### Neuerungen
#### Allgemein
- Admins können bei Baugesuchen benachrichtigt werden, wenn eine Publikation beginnt und endet
- Import von Veranstaltungen (Guidle): Ein Tag kann neu auf mehrere Tags gemappt werden
- Veranstaltungs-Exporte (Excel, CSV, JSON, XML) enthalten neu die Felder «highlight» und «syndicate»
- Beim Ändern des Kursstatus (FSI) werden nicht mehr automatisch E-Mails versendet
- URLs von Reservationen können neu geändert werden, wie bei Formularen und Seiten
- Feiertage werden in der Auslastungsansicht angezeigt
- Titel für die Veranstaltungsliste ist neu anpassbar
- Möglichkeit, einen generischen Link im täglichen Newsletter hinzuzufügen
- Dropdown für Textoptionen ist neu scrollbar

### Behobene Fehler
#### Allgemein
- «Alle auswählen» / «Alle abwählen» werden nicht mehr über die volle Breite verteilt dargestellt

#### PAS
- Dezimalstellen bei Ansätzen (Rate Sets) werden neu unterstützt

---
## 2026.34
*Veröffentlicht am 02.07.2026*

### Neuerungen
#### Allgemein
- Hash pro Verzeichniseintrag hinzugefügt (zur Überprüfung der Datenintegrität)
- Speicherung von Signaturanfragen für eine genauere Abrechnung
- Nummernabgleich unterstützt jetzt Präfixe (z.B. "AKK-1234-5678")
- Benutzerdefinierte Kurzlinks hinzugefügt (z.B. https://govikon.ch/@kurzlink)
- Konfigurierte Feiertage werden im Ressourcen-Kalender angezeigt
- Personensuche bei der Personenübersicht hinzugefügt
- Keine Bearbeitungslinks mehr in der Sortieransicht

#### Feriennet
- Banner ersetzt

### Behobene Fehler
#### Allgemein
- Standardsprache für RSS-Feed korrigiert, falls keine Organisationssprache gesetzt ist
- Fehler beim Hochladen behoben, wenn Dateifeld fehlte
- Regression bei der Löschung von Zuteilungsregeln ohne Kandidaten behoben
- Instabile Sortierreihenfolge von zugelassenen iFrame-Domains behoben
- Entfernen von Veranstaltungsfiltern verhindert, die noch verwendet werden
- Sortierfunktion repariert
- Ungültige Jahres-, Status- oder Typangaben bei politischen Geschäften führen nicht mehr zu Fehlern

#### Agency
- Kartenbreite angepasst

#### ElectionDay
- Ungültige Domain-Werte im Archiv-Suchfilter werden ignoriert

#### Feriennet
- Fehlendes Icon beim Rechnungsimport behoben

#### PAS
- Buchungstext angepasst

---
## 2026.33
*Veröffentlicht am 19.06.2026*

### Neuerungen

#### Allgemein
- Ticket-Handler-Codes zeigen jetzt sprechende Anzeigenamen
- E-Mail-Betreff bei Reservierungen enthält neu Ressourcenname, Datum und Angebot (z.B. «Turnhalle – 15.06.2026 – Anfrage»)
- Benachrichtigungszeitpunkt für Ressourcen-Benachrichtigungen konfigurierbar
- Bildgrösse in Formulareingaben wird nach allfälliger Skalierung korrekt aktualisiert

#### ElectionDay
- Verbesserte Fehlermeldungen in der API (u.a. korrekte JSON-Fehler für 401 und 500)
- Unterstützung für eCH-0252 V2.0.0
- Verbesserte Fehlermeldung bei nicht unterstütztem DOI
- Wahlen mit gleichem Datum werden nicht mehr gelöscht – Bereinigung beschränkt sich auf Wahlen innerhalb desselben ElectionCompound

### Behobene Fehler

#### Allgemein
- Absturz bei ungültigem oder gelöschtem Reservierungsslot behoben – es wird nun eine verständliche Fehlermeldung angezeigt
- Möglicher Absturz beim Laden von Personen nach Organisation behoben
---

## 2026.32
*Veröffentlicht am 15.06.2026*

### Neuerungen

#### Allgemein
- Schlüsselwörter (z.B. Synonyme) zu Themen/Seiten hinzufügbar – werden auch in der Suche berücksichtigt
- Interne Kommentarfunktion hinzugefügt
- Führende/nachfolgende Leerzeichen in Personennamensfeldern werden automatisch entfernt
- Verzeichnis: Doppelte Einträge erhalten automatisch ein hochgezähltes Suffix statt einer Fehlermeldung

#### ElectionDay
- SEO und Open Graph für WAB-Anwendungen
- Verbesserte Fehlermeldungen in der API (u.a. korrekte JSON-Fehler für 401 und 500)
- Unterstützung für eCH-0252 V2.0.0
- Verbesserte Fehlermeldung bei nicht unterstütztem DOI
- Wahlen mit gleichem Datum werden nicht mehr gelöscht – Bereinigung beschränkt sich auf Wahlen innerhalb desselben ElectionCompound

#### Landsgemeinde
- Titel vor der Abstimmungsliste hinzugefügt

### Behobene Fehler

#### Allgemein
- Reservierungsformular stürzt bei abgelaufener Sitzung nicht mehr ab
- Darstellung interner Kommentare verbessert
- Scrollverhalten beim Hochscrollen korrigiert
- Fehler bei Formularfeldern ohne Typdefinition wird korrekt gemeldet

#### Agency
- Agenturen ohne Portrait werden beim Link-Check übersprungen (kein Absturz mehr)

#### Landsgemeinde
- Abstimmungen im Entwurfsstatus werden nicht mehr angezeigt

#### PAS
- Parlamentariername wird in E-Mails nicht mehr angezeigt
---

## 2026.31
*Veröffentlicht am 05.06.2026*

### Neuerungen

#### Allgemein
- Stichwörter (z.B. Synonyme) zu Themen/Seiten hinzufügbar – werden auch in der Suche berücksichtigt
- Bezeichnung „Alle News" auf der Startseite in „Alle Beiträge" umbenannt

#### ElectionDay
- Verbesserte Fehlermeldungen in der API (u.a. korrekte JSON-Antworten bei Fehlern)
- Unterstützung für eCH-0252 V2.0.0
- Verbesserte Fehlermeldung bei nicht unterstütztem DOI
- Wahlen am gleichen Datum werden nicht mehr pauschal gelöscht, sondern nur noch Wahlen innerhalb desselben Wahlverbands

#### Winterthur
- Zurück-Button im iFrame für Verzeichnis-Einträge und Veranstaltungen hinzugefügt

### Behobene Fehler

#### Allgemein
- Fehler bei der Veranstaltungs-Suchindexierung nach dem Importieren behoben
- Scrollverhalten beim Drag-and-Drop von Listenelementen korrigiert

#### Onboarding
- Fehler im Gemeinde-Assistenten behoben

#### PAS
- Parlamentariername wird in E-Mails nicht mehr angezeigt

---

## 2026.29
*Veröffentlicht am 28.05.2026*

### Neuerungen

#### PAS
- Zulagen werden in der Übersicht angezeigt

#### Swissvotes
- Neues Design der Seite

### Behobene Fehler

#### Allgemein
- Fehler behoben, bei dem abgebrochene Transaktionen fälschlicherweise Erfolgsmeldungen auslösen konnten

#### PAS
- Sperrung nach Abschluss eines Abrechnungslaufs wird wieder korrekt verhindert
- E-Mail-Inhalt und verwendetes Datum in E-Mails korrigiert
---

## 2026.28
*Veröffentlicht am 22.05.2026*

### Neuerungen

#### Allgemein
- Mandantenspezifische E-Mail-Absender konfigurierbar
- Rechnungspositionen werden nach Erstellungsdatum so   rtiert (stabilere Reihenfolge)

#### Feriennet
- Freiwilligenmeldungen erstellen nun ein Ticket; Status kann im Ticket geändert werden, Mails werden bei Anmeldung und Abschluss versendet

### Behobene Fehler

#### Allgemein
- Darstellung von Tag-Namen korrigiert
- Link-Migrations-Tool korrigiert (korrekte Zählung von URL-Vorkommen pro Feld)
- Suche mit Suchvorschlägen korrigiert

#### PAS
- Anwesenheitsformulare zeigen nur noch aktive Kantonsratsmitglieder an

#### Swissvotes
- Leere Politikbereiche werden korrekt ignoriert

---

## 2026.27
*Veröffentlicht am 15.05.2026*

### Neuerungen

#### Allgemein
- "Täglicher Newsletter"-Checkbox standardmässig aktiviert
- Neue API-Endpunkte für Formulare, Ressourcen, Personen und RIS

#### Feriennet
- Registrierungen von Helfenden erstellen nun ein Ticket; Status kann im Ticket geändert werden, Mails werden bei Anmeldung und Abschluss versendet

#### Landsgemeinde
- Vota innerhalb eines Traktandums werden nach Vota-Nummer sortiert

#### PAS
- Warnmeldung, wenn kein Benutzerkonto einem Parlamentarier zugeordnet ist
- Parlamentarier sehen nur die Kommissionen, denen sie angehören
- Massen-ZIP-Download aller Parlamentarier-PDFs auf der Abrechnungslauf-Exportseite

#### ElectionDay
- Verbesserte Fehlermeldungen in der API (korrekte JSON-Fehler für 401 und 500)
- Unterstützung für eCH-0252 V2.0.0
- Verbesserte Fehlermeldung bei nicht unterstützten DOI
- Beim Import werden nur Wahlen innerhalb desselben ElectionCompound gelöscht, nicht alle Wahlen am gleichen Datum

### Behobene Fehler

#### Allgemein
- Tippfehler in Benutzertexten korrigiert
- Fallback-MIME-Typ für Audiodateien ergänzt

#### PAS
- Kommissionsname wird im Betreff der Abschluss-E-Mail korrekt angezeigt (statt Parlamentariername)
- Datumsposition im Brief korrigiert
---

## 2026.26
*Veröffentlicht am 08.05.2026*

### Neuerungen

#### Allgemein
- Verlinkungen können neu direkt auf oberster Ebene erstellt werden (wie bei Seiten)
- Importierte Veranstaltungen können beim Abrufen einbezogen werden

#### Landsgemeinde
- Abstimmungsergebnisse (Vota) werden in der Tagesordnungspunkt-Ansicht oberhalb des Textes angezeigt

#### PAS
- Zuordnung via ZG-Benutzername ermöglicht
- Benutzerkonten-Synchronisation per Kommandozeile hinzugefügt
- Manuelle Bearbeitungsansichten (Hinzufügen/Bearbeiten/Löschen) entfernt, um Missbrauchsrisiken zu minimieren

#### ElectionDay
- Verbesserte Fehlermeldungen in der API (korrekte JSON-Fehlerantworten für 401 und 500)
- Unterstützung für eCH-0252 V2.0.0 hinzugefügt
- Verbesserte Fehlermeldung bei nicht unterstützten DOI
- Wahlen auf demselben Datum werden nicht mehr pauschal gelöscht, sondern nur noch Wahlen innerhalb desselben Wahlverbunds

### Behobene Fehler

#### Allgemein
- Absturz beim Erstellen des Reservierungs-PDF behoben, wenn keine darstellbaren Felder vorhanden sind
- Verbesserte Zeitanzeige bei wiederkehrenden Veranstaltungen

#### Landsgemeinde
- Entwurfsstatus wird nur noch nach unten weitergegeben (nicht mehr nach oben)

#### PAS
- Falschen Literaltyp korrigiert
- Organisationstyp bei Parlamentarierfunktionen wird nun korrekt gespeichert
- Verlust von Rollenwechseln beim Import von Kommissionsmitgliedschaften behoben
- Kommissionspräsidenten-Ansicht wiederhergestellt

---

## 2026.25
*Veröffentlicht am 29.04.2026*

### Neuerungen

#### PAS
- Filter für Import-Logs nach Benutzer hinzugefügt
- Anzeige des ZG-Benutzernamens auf der Parlamentarier-Ansicht

### Behobene Fehler

#### Allgemein
- Fehlende Übersetzung für «Veranstaltungsfilter-Konfiguration bearbeiten» ergänzt

#### Agency
- Darstellungsfehler bei Personenübersicht in Safari behoben

#### PAS
- Erkennung des Vizepräsidenten korrigiert

#### Winterthur
- Fehler bei der Inline-Suche behoben

---

## 2026.24
*Veröffentlicht am 24.04.2026*

### Neuerungen

#### Allgemein
- Neue Filteroptionen in der API hinzugefügt

### Behobene Fehler

#### Allgemein
- Fehlender Filter für Plenarsitzungen in PAS ergänzt

#### Feriennet
- Fehler behoben, bei dem versteckte Bedarfe angezeigt wurden
- Fehlende Übersetzungen für Gruppencode ergänzt

#### PAS
- Anzeige des ZG-Benutzernamens auf Parlamentarier-Profil korrigiert

---

## 2026.23
*Veröffentlicht am 23.04.2026*

### Neuerungen

#### Allgemein
- Volltextsuche-Filter zu API-Endpunkten hinzugefügt
- Zusätzliche Ticket-Informationen in der Reservierungsübersicht als PDF verfügbar
- Verwaltungsleiste und Einstellungen neu angeordnet: Benutzerhandbuch-Link, neue Kategorie «Module» und kategorisierte Einstellungen
- OneGov API nun auch in Org-Apps verfügbar

#### PAS
- ZG-Benutzername wird gespeichert
- Vergütungen und Anwesenheiten: diverses überarbeitet (Berechtigungen, Paginierung, Filter, Export, Vorlagen)
- Massenbearbeitungen von Einzelbearbeitungen klar getrennt

### Behobene Fehler

#### Allgemein
- Logikfehler bei der Berechnung von Feiertagen (Karfreitag/Ostermontag wurden für die meisten Kantone fälschlicherweise übersprungen) behoben
- Fehler beim Auswählen von Zusatzterminen behoben
- Fehler beim Wiedereröffnen von Tickets behoben
- Fehlende Übersetzung für «Anhang» ergänzt
- Fehler in der Formcode-Einrückungsprüfung behoben
- Fehler im AI-Formcoder (falscher POST-Endpunkt) behoben

#### PAS
- Diverse Korrekturen bei Vergütungen, Anwesenheiten, PDF-Formatierung und E-Mail-Versand

---
## 2026.22
*Veröffentlicht am 10.04.2026*

Keine Änderungen seit dem letzten Release.

---
## 2026.21
*Veröffentlicht am 10.04.2026*

Keine Änderungen seit dem letzten Release.

---
## 2026.20
*Veröffentlicht am 10.04.2026*

Keine Änderungen seit dem letzten Release.

---
## 2026.19
*Veröffentlicht am 10.04.2026*

### Neuerungen

#### Allgemein
- Übergeordnete Ressource für Reservationsressourcen optional hinzufügbar (übergeordnete und untergeordnete Ressourcen blockieren sich gegenseitig, untergeordnete Ressourcen blockieren sich nicht gegenseitig)

#### Feriennet
- Aktualisierte Startseiten-Struktur für neue Instanzen
- Gruppencode optional gemacht – Aktivierung und Deaktivierung im Zeitraum-Formular möglich
- Helfer mit verschiedenen Status als Empfänger für Nachrichten auswählbar

#### PAS
- Stündliche Benutzerkonto-Synchronisation wird neu direkt nach dem Import ausgeführt

#### Übersetzerverzeichnis
- Operationskommentare für Mitglieder sichtbar gemacht

### Behobene Fehler

#### Allgemein
- Absturzrisiko beim mehrfachen Klicken auf «Ablehnen» bei Reservationen oder beim Öffnen in mehreren Tabs behoben
- Kopierfehler in Ansichten mit News-Sammlung behoben
- Darstellung von Personenorganisationen in Suchergebnissen korrigiert

#### Feriennet
- Möglicher Absturz in persönlichen Teilnehmeransichten behoben

#### PAS
- Import robuster gestaltet bei 0 abgerufenen Datensätzen

---

**Hinweis zu den Versionen 2026.20–2026.22:** Keine Änderungen seit dem letzten Release.

---
## 2026.18
*Veröffentlicht am 27.03.2026*

### Neuerungen

#### Allgemein
- CORS-Header für GET- und HEAD-Anfragen hinzugefügt

#### ElectionDay
- Verbesserte Fehlermeldungen in der API (u.a. für Authentifizierungs- und Serverfehler)
- Unterstützung für eCH-0252 V2.0.0 hinzugefügt
- Verbesserte Fehlermeldung bei nicht unterstütztem DOI
- Wahlen vom gleichen Datum werden beim Import nicht mehr gelöscht, sondern nur noch Wahlen innerhalb desselben Wahlverbunds

#### PAS
- Zertifikatsnutzung bei API-Anfragen aktiviert

### Behobene Fehler

#### Allgemein
- Fehlerhafte `href="False"`-Ausgabe in der Veranstaltungs-Ticket-Ansicht behoben
- Fehlende `connect-src`-Direktive für den Plausible-Analysedienst ergänzt

#### PAS
- Einheitliches Dropdown für die Spesenerfassung

---

## 2026.17
*Veröffentlicht am 26.03.2026*

### Neuerungen

#### Allgemein
- Erstellungsdatum zu Veranstaltungs-Export hinzugefügt
- Fehlermeldung bei verschachtelten Felddefinitionen in Formularen (werden aktuell nicht unterstützt)
- Breadcrumbs in Suchergebnissen für mehr Kontext hinzugefügt
- Neuer Callback zur Anpassung des Login-Verhaltens

#### Agency
- Ladeverhalten für API-Abfragen optimiert (Performance-Verbesserung)

#### ElectionDay
- Verbesserte Fehlermeldungen in der API (u.a. für Authentifizierungs- und Serverfehler)
- Unterstützung für eCH-0252 V2.0.0 hinzugefügt
- Verbesserte Fehlermeldung bei nicht unterstütztem DOI
- Wahlen vom gleichen Datum werden beim Import nicht mehr gelöscht, sondern nur noch Wahlen innerhalb desselben Wahlverbunds

#### Feriennet
- Zwei neue Empfängergruppen für den Versand: «Organisatoren ohne Angebote» und «Benutzer mit Teilnehmenden ohne Wünsche oder Buchungen»

#### Landsgemeinde
- Breadcrumbs in Suchergebnissen hinzugefügt

#### PAS
- SAML2-Login für Parlamentsmitglieder
- Spesenerfassung (Allowances) hinzugefügt

### Behobene Fehler

#### Allgemein
- Fehler beim Filtern von Veranstaltungen nach Quelle (Source-Filter) behoben

#### PAS
- PDF-Export verbessert: Logo hinzugefügt, Seitenränder angepasst
- Fehler bei der KUB-Konfiguration behoben

#### Allgemein (Org)
- Möglicher `KeyError` in der Kaba-Konfiguration behoben
- Seltener Fehler beim automatischen Akzeptieren von Reservations-Tickets behoben
- Absturz in der Ticket-Ansicht bei ungültigem Besitzerfilter behoben
---

## 2026.16
*Veröffentlicht am 18.03.2026*

### Neuerungen

#### ElectionDay
- Verbesserte Fehlermeldungen in der API (u.a. für Authentifizierungs- und Serverfehler)
- Unterstützung für eCH-0252 V2.0.0 hinzugefügt
- Verbesserte Fehlermeldung bei nicht unterstütztem DOI

### Behobene Fehler

#### Landsgemeinde
- Entwürfe waren öffentlich sichtbar und zugänglich – behoben

---

## 2026.15
*Veröffentlicht am 17.03.2026*

### Neuerungen

#### Allgemein
- Veranstaltungs-API-Endpunkt um Filtermöglichkeiten erweitert

---

## 2026.14
*Veröffentlicht am 17.03.2026*

### Neuerungen

#### Agency
- Neue Benutzeroberfläche auf Basis von Foundation 6

#### Allgemein
- HTML-Link zu Personen, Agenturen und Mitgliedschaften in der API hinzugefügt
- Verbesserter Prompt für den Formular-Code-Generator
---
## 2026.13
*Veröffentlicht am 13.03.2026*

### Neuerungen

#### Allgemein
- Maximale Zeichenanzahl für Ticket-Nachrichten erhöht
- Migrations-Links aus den Einstellungen entfernt
- KI-Unterstützung zur Generierung von Formular-Code hinzugefügt
- Formular-Code-Link zeigt neu auf docs.admin.digital

#### ElectionDay
- Anzahl eingegangener Stimmen wird nun explizit importiert und gespeichert (relevant für komplexe Abstimmungen)

### Behobene Fehler

#### Allgemein
- Fehlerhafte Anzeige von beliebigen Dateien in der Fotoalbum-Bildauswahl behoben
- Fehlerhafte Anzeige von beliebigen Dateien im Datei-Picker behoben
- Fehler beim erneuten Veröffentlichen eines zurückgezogenen Anlasses über dessen Ticket behoben
- Leerer Reservations-Export behoben
- Fehler im Formular-Code-Parser beim Escaping von Hilfetexten behoben

#### PAS
- Berechtigungen für den Datei-Download durch Parlamentsmitglieder korrigiert
---
## 2026.12
*Veröffentlicht am 09.03.2026*

### Neuerungen

#### Allgemein
- KI-Unterstützung zur Generierung von Formularcode hinzugefügt
- Link zum Formularcode zeigt neu auf docs.admin.digital
- E-Mail-Benachrichtigung wenn eine Kommission finalisiert wurde

#### Feriennet
- Bezeichnung «Teilnehmer» zu «Fahrgemeinschaftskontakte» geändert und Infopanel zur Erklärung hinzugefügt

#### PAS
- Bezeichnung für Dezimalstunden-Eingabe präzisiert

---

### Behobene Fehler

#### Allgemein
- Fehlendes Grössen-Attribut im Fotoalbum (Rastermodus) behoben
- Möglicher Float-Unterlauf-Fehler bei Suchanfragen behoben

#### PAS
- Zwei kleinere Fehler im Export behoben
---
## 2026.11
*Veröffentlicht am 27.02.2026*

### Neuerungen

#### Allgemein
- Funktion zum Ändern von Benutzernamen für Admins hinzugefügt (nur für Benutzer ohne externen Login-Anbieter, Admin muss YubiKey oder TOTP eingerichtet haben)

#### Feriennet
- Fehlermeldung bei nicht darstellbaren Dateien im Fotoalbum

#### Wab
- Behandlung ungültiger Abstimmungstag-Daten
- Verhinderung von Duplikaten beim Hochladen archivierter Resultate in Entwicklungs- und Staging-Umgebungen

---

### Behobene Fehler

#### Allgemein
- Verbesserte Stabilität bei Benutzer-Session (Fehler durch abgetrennte Benutzerobjekte behoben)
- Korrektur einer invertierten Bedingung in der Reservierungsanzeige

#### Feriennet
- Wunschlisteninformationen werden nun auch ausserhalb der aktiven Wunschlistenphase angezeigt
- Absturz bei fehlendem Attribut (z. B. bei Videos) im Fotoalbum und der Fotoalbum-Übersicht behoben

#### PAS
- Fehler mit Komma im Dateinamen unter Windows behoben
- Adresse passt nun korrekt in den Brief
- Korrekter Wert für Plenarsitzung wird angezeigt
- Werte werden auf zwei Dezimalstellen gerundet
---

## 2026.10
*Veröffentlicht am 20.02.2026*

### Neuerungen

#### Allgemein
- MIME-Typ-Validierung bei Datei-Upload-Feldern in Formularen hinzugefügt

#### Feriennet
- Kontaktformular, Fotoalben und Helfen zur Hauptnavigation hinzugefügt

### Behobene Fehler

#### Wab
- Verbessertes Fehlerhandling beim XML-Datei-Upload

---

## 2026.9
*Veröffentlicht am 19.02.2026*

### Neuerungen

#### Feriennet
- Aktualisierung der Startseiten-Vorlage

#### PAS
- Massenoperationen für kürzeste Sitzung hinzugefügt
- Detailverbesserungen basierend auf Rückmeldungen

### Behobene Fehler

#### Allgemein
- Formulardarstellung bei angehängten Dateien korrigiert

#### Feriennet
- Benutzerauswahl bei manueller Buchung wieder korrekt vorbelegt
- Problem mit der Freiwilligenliste behoben: Neu geladene Angebots-Bedarfe konnten nicht zur Liste hinzugefügt werden
---

## 2026.8
*Veröffentlicht am 17.02.2026*

- Keine Änderungen

---

## 2026.7
*Veröffentlicht am 17.02.2026*

### Neuerungen

#### Buchungsplattform Ferienangebote (Pro Juventute)
- Verbesserte Ladegeschwindigkeit der Startseite

---

## 2026.6
*Veröffentlicht am 16.02.2026*

### Neuerungen

#### Allgemein
- Verbesserter Beschreibungstext für Kartenkonfiguration in Verzeichnissen

#### ElectionDay
- Verbesserte Darstellung von Antrag, Gegenantrag und Stichentscheid

### Behobene Fehler

#### Allgemein
- Fehlendes Icon im MwSt.-Einstellungsmenü behoben
- Darstellungsfehler im Dashboard bei nicht verfügbaren Web-Statistiken behoben

#### ElectionDay
- Fehlende Einrückung bei komplexen Abstimmungen ohne Resultate behoben

---

## 2026.5
*Veröffentlicht am 10.02.2026*

### Neuerungen

#### Allgemein
- Suchleiste im Startseiten-Slider und -Video verfügbar
- Reservierungsslots ausserhalb des Buchungsfensters zeigen keine irreführende Verfügbarkeitsanzeige mehr

#### Landsgemeinde
- Suchergebnisse können nach Datumsbereich gefiltert werden

#### Wab
- Ergebnisse von Antrag, Gegenantrag und Stichentscheid bei komplexen Abstimmungen separat dargestellt

### Behobene Fehler

#### Allgemein
- Darstellungsfehler bei Bildern behoben
- Fehler bei Stripe/Datatrans-Zahlungen (Sicherheitsrichtlinien) behoben
- Fehler bei Reservierungssperren ohne gesetzten Grund behoben
- Fehler beim Versand von Ticket-E-Mails behoben

#### Buchungsplattform Ferienangebote (Pro Juventute)
- Darstellungsfehler bei Zeiträumen behoben

---

## 2026.4
*Veröffentlicht am 30.01.2026*

### Neuerungen

#### Allgemein
- Verbesserte Validierung von iFrame-Domains

### Behobene Fehler

#### Allgemein
- Absturz bei der Migration von Verzeichnissen beim Umbenennen von Auswahloptionen behoben

#### PAS
- Validierung der Anwesenheit innerhalb eines Abrechnungslaufs korrigiert
- Korrekte Abschlussverarbeitung der Anwesenheit für Kommissionen sichergestellt

---

## 2026.3
*Veröffentlicht am 29.01.2026*

### Neuerungen

#### Allgemein
- Ressource-Wechsler in der Belegungsansicht hinzugefügt
- Button für Auslastungsstatistiken in der Belegungsansicht hinzugefügt
- Newsletter können nun kopiert werden
- Italienischsprachige Suche (it_ch) unterstützt

#### Buchungsplattform Ferienangebote (Pro Juventute)
- Banner-Funktion hinzugefügt

### Behobene Fehler

#### Allgemein
- Fehlende Zugriffshinweise in Boardlets ergänzt
- Fehler bei Reservierungssperren für nicht teilweise verfügbare Slots behoben

---

## 2026.2
*Veröffentlicht am 23.01.2026*

### Behobene Fehler

#### Allgemein
- Darstellungsfehler bei Bildern (Hintergrundgrösse) behoben
- Fehler beim Laden von Formularen ohne verknüpfte PDF-Datei behoben

---

## 2026.1
*Veröffentlicht am 16.01.2026*

### Neuerungen

#### Allgemein
- Konfigurierbare Web-Analytics-Anbieter (statt freiem Code)
- Umbenennung des Kontaktfelds in der Seitenleiste von Verzeichnissen
- Verbesserte E-Mail-Thread-Gruppierung bei Ticket-Mails
- Angenommene Reservierungen können von Admins nachträglich angepasst werden
- Administrative Reservierungssperren im Belegungskalender
- Beim Löschen von Ressourcen werden archivierte Tickets mit ungültigen Datumsfeldern korrekt behandelt
- Letzter Login der Benutzer wird explizit gespeichert

#### ElectionDay
- Karten- und Gemeindedaten für 2026 hinzugefügt

#### Buchungsplattform Ferienangebote (Pro Juventute)
- Schmale Banner für E-Mails hinzugefügt

#### PAS
- Längere Timeouts für externe API-Aufrufe

### Behobene Fehler

#### Allgemein
- Fehler bei doppeltem E-Mail-Header behoben
- Absturz beim Rechnungsexport mit vielen Ticket-Gruppen behoben
- Fehler beim Schliessen der Seitennavigation behoben
- Darstellungsfehler bei bestimmten Links behoben
- Fehler bei der Bildauswahl behoben

#### ElectionDay
- Gemeinde- und Quartierdaten für 2026 korrigiert

#### Buchungsplattform Ferienangebote (Pro Juventute)
- Reihenfolge der Angebote im Angebots-Widget korrigiert
- Fehler beim „Mehr anzeigen"-Filter behoben

#### PAS
- Performance-Fehler (N+1-Abfrage) behoben
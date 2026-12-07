# Spezifikation: EDIFACT-Anbindung Würth (Streckengeschäft) an Enventa

Stand: 07.12.2026 · Status: Entwurf, wartet auf Beispielnachricht und Daten von Würth

## 1. Ziel
Bestellungen der Adolf Würth GmbH & Co. KG (Streckengeschäft) per EDI (UN/EDIFACT D96A)
in Enventa übernehmen und Rückmeldungen an Würth senden. Alternative laut Vertrag: Würth-Web-Portal.
Entscheidung offen: Eigenlösung (Enventa-B2B-Modul, ggf. kleiner Konverter) oder externer Anbieter (z. B. Transus).

## 2. Anforderungen aus dem Streckenvertrag (Vorlage vom 01.06.2026)
- Anbindung per EDI (EDIFACT D96A) oder Web-Portal; Anlage 1 vermerkt derzeit „noch keine Anbindungen“.
- Nachrichten: Bestellung, Auftragsbestätigung (innerhalb 48 Std.), Versandavis (innerhalb 48 Std.), Gutschrift (Gutschriftverfahren), Rückmeldung von Retouren (unverzüglich, möglichst tagaktuell).
- Bestellungen bis 10:00 Uhr werden bei Lagerverfügbarkeit am selben Tag ab 15:00 Uhr abgeholt.
- Würth-Bestellnummer ist als Kundenreferenz beim Transportdienstleister anzugeben. Beauftragt GH den Transport, gilt die GH-Auftragsnummer als Referenz.
- Sendungsnummer im Lieferavis: bei Paket per Versandbestätigung an vereinbarte E-Mail möglich, bei Spedition laut GH-Anmerkung im Vertrag nicht möglich (mit Würth klären).
- Ansprechpartner Würth: Datenübertragung/Zugangsdaten eprocurement.supplier@wuerth.com, Logistik streckenabwicklung@wuerth.com.

## 3. Vorhandener Stand in Enventa (Datenbank GHBau auf GH-DB, nur lesend geprüft)
- B2B-Modul mit Tabellen für ORDERS, ORDRSP, DESADV, INVOIC, INVRPT, ORDCHG, SLSRPT
  (`B2BORDERSKOPF/POS/ANSCHR/ZAHLBED`, `B2BORDRSP*`, `B2BDESADV*`, `B2BINVOIC*` u. a.).
- Steuerung über `B2BPARAM`, `B2BREFERENZPARAM` (je Partner: Typ K/L, Nummer, Richtung I/E, Nachricht, Transferart, Pfade, Auftragsart, Import-Profil, FTP-Verbindung), `B2BMESSAGES`; Protokoll in `B2BTRANSFERS`.
- GLN/ILN-Felder in den B2B-Tabellen; Kundenstamm hat Feld `ILN`.
- Historische Nutzung (über Ordner `D:\Broker`): ORDERS ein 7.298 (2010–2017), DESADV ein 3.914 (2014–2017), ORDERS aus 7.844 (2010–2019), keine Fehler. Aktuell nur INVOIC-Import (ZUGFeRD/XML, zuletzt 06/2025).
- Gateway-Adapter-Kontexte in Enventa: Nr. 1 „EDI Adapter“ (EDI), Nr. 11 „EDI Adapter“ (ZUGFeRD/XRechnung, Import), außerdem Datenimport-/Datenexport-Adapter (u. a. SalesOrderImport für den AI-Auftragsimport).
- Altes Modul `EDIINPUT*`/`EDIOUTPUT*`/`EDIREFERENZPARAM`: leer, nicht verwendet.
- Würth als Kunde angelegt: 12931 (Künzelsau), 12932, 12958, 22958; keine ILN, kein B2B-Referenzparameter.
- Nicht betroffen: NVinity und NVSTD (Systemdatenbanken), eGate (kein EDIFACT-Code).
- Offen/nicht geprüft: Inhalt der Enventa-Hilfe (nicht abrufbar), ob das Standardformat Würths D96A-Vorgaben trifft.

## 4. Fragen an Würth
1. Übertragungsweg (AS2, SFTP, VAN, Anbieter) und Zugangsdaten; Testumgebung vorhanden?
2. Welche Nachrichten genau (ORDERS, ORDRSP, DESADV, Gutschrift/Retoure) und in welcher Version (D96A bestätigt?)?
3. Beispielnachrichten je Typ (Test und echt), Implementierungsrichtlinie (MIG) von Würth.
4. GLN/ILN von Würth und der Lieferadressen; wie wird unsere GLN geführt?
5. Format der Rückmeldung für das Gutschriftverfahren (Liefermengen/Retouren).
6. Verhalten bei Speditionssendungen (Lieferavis ohne Sendungsnummer zulässig?).
7. Zeichensatz, Dateinamenskonvention, Quittungen (CONTRL/APERAK).
8. Zeitplan, Testverfahren und Freigabe.

## 5. Vorgehen
1. Beispielnachricht und Daten von Würth anfordern (Fragen oben).
2. Testpartner im Testsystem (`GH_Enventa_test`) über die Enventa-Oberfläche einrichten: Kunde, ILN, B2B-Referenzparameter, Ordner, Adapter-Kontext „EDI“.
3. Würth-ORDERS im vorhandenen Import testen; Ergebnis in `B2BTRANSFERS` prüfen.
4. Lücken schließen (ggf. kleiner Konverter als eigener Dienst); ORDRSP/DESADV-Export gegen Würth-Beispiel prüfen.
5. Transportweg anbinden, Abnahmetest mit Würth, Produktivstart.

## 6. Abweichungen vom Enventa-Standard
Bisher keine. Änderungen werden hier mit Datum, Datei/Konfiguration und Zweck nachgetragen.

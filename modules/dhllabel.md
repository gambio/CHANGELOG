---
module: DHL Label (GKV/BCS)
title: DHL Label (GKV/BCS)
---

## v4.2.5

**DE**
- Checkout-Präferenzen (Wunschtag, Wunschnachbar, Wunschort) werden jetzt direkt aus dem Modul gerendert statt aus dem Core.
- Deutsche Feiertage werden für die Wunschtag-Anzeige jetzt dynamisch berechnet statt hartkodiert.
- Diverse Fixes an der Checkout-Präferenzen-Logik (leere Konfiguration, Platzhalter-Tippfehler).

**EN**
- Checkout preferences (preferred day, preferred neighbour, preferred location) are now rendered directly from the module instead of the core.
- German public holidays for the preferred-day display are now computed dynamically instead of being hardcoded.
- Various fixes to the checkout preferences logic (empty-config guard, placeholder typo).

## v4.2.4

**DE**
- Hinzugefügt: Filial-Routing für DHL Kleinpaket.
- Behoben: Globale „Beilegretoure"-Option fehlte in der Modul-Konfigurationsoberfläche.
- Behoben: Rücksendelabel-PDF war auf Hosting-Umgebungen mit getrennten System-Usern nicht lesbar.
- Hinzugefügt: Fehlende DHL-Label-Druckformate in der Modulkonfiguration ergänzt.
- Behoben: Die Vorausverfügung (Endorsement) wird nur noch für das Produkt `V53WPAK` (DHL Paket International) angewendet; `V53WPAK` unterstützt zudem keinen Rücksendeservice.

**EN**
- Added: Filial routing for DHL Kleinpaket.
- Fixed: Global "Beilegretoure" (enclosed return label) option was missing from the module configuration UI.
- Fixed: Return label PDF was not web-readable on hosting environments with split system users.
- Added: Missing DHL label print formats to the module configuration.
- Fixed: The endorsement is now only applied for the `V53WPAK` product (DHL Paket International); `V53WPAK` also does not support the return service.

## v4.2.3

**DE**
- Behoben: PHP-Warnung „Undefined array key shipping_dimension_enabled".

**EN**
- Fixed: PHP warning "Undefined array key shipping_dimension_enabled".

## v4.2.2

**DE**
- Hinzugefügt: Konfigurierbares Präfix (`customer_reference_prefix`, Standard „Bestellnr.") für die Label-Referenznummer; REST-Referenznummer wird auf 8 Zeichen aufgefüllt.
- Hinzugefügt: Auswahl einer bevorzugten Standard-Absendernummer in der Adminoberfläche; wird bei der Labelerstellung automatisch vorausgewählt.
- Behoben: Versandgewicht wird als Integer in Gramm statt als Float übertragen, um Rundungsfehler durch Float-Serialisierung auf DHL-Labels zu vermeiden.
- Behoben: Die Vorausverfügung wurde bei internationalen Labels automatisch gesetzt, ohne dass der Nutzer sie ausgewählt hatte.
- Aktualisiert: DHL-App-Zugangsdaten auf offizielles Entwickler-Konto umgestellt.

**EN**
- Added: Configurable prefix (`customer_reference_prefix`, default "Bestellnr.") for the label reference number; REST reference number is now padded to 8 characters.
- Added: Selection of a preferred default billing number in the admin UI; automatically preselected on the label creation page.
- Fixed: Shipment weight is now sent as an integer in grams instead of a float, avoiding rounding errors from float serialization on DHL labels.
- Fixed: The endorsement was auto-applied on international labels without the user selecting it.
- Updated: DHL app credentials switched to the official developer account.

## v4.1.4

**DE**
- Behoben: Sprachschlüssel für den Rücksendetitel war falsch benannt (`title` → `return_title`), wodurch der Modultitel falsch angezeigt wurde.

**EN**
- Fixed: Language key for the return title was misnamed (`title` → `return_title`), causing the module title to display incorrectly.

## v4.1.3

**DE**
- Hinzugefügt: Fehlender Standardwert und Fallback-Handler für `parcel_service_id`.
- Verbessert: DHL-Rücksende-Logging erweitert (API-Antwort wird jetzt geloggt, nicht lesbare Objekt-Logs entfernt).

**EN**
- Added: Missing default value and fallback handler for `parcel_service_id`.
- Improved: DHL return logging extended (API response is now logged, unreadable object logs removed).

## v4.1.2

**DE**
- Hinzugefügt: DHL-Rücksendelabel-Funktion aus dem Core-Admin in dieses Modul migriert.
- Migriert: Rücksendeabwicklung läuft jetzt über die neue DHL-PRS4-Rückgabe-API statt über den bisherigen Client; separates Benutzername/Passwort-Feld für Rücksendungen entfällt.
- Hinzugefügt: „Go Green Plus"-Service auch für Rücksendungen wählbar.
- Verbessert: Umfassende Unit-Test-Suite, Refactoring auf Dependency Injection, eigene DHL-Exception-Klasse.
- Sicherheit: Validierung der Sendungsnummer, Schutz vor XSS über die Bestell-ID, Berechtigungsprüfung beim Export sowie strukturiertes Logging bei der Installation gehärtet.
- Kompatibilität: Datenbank-Zugriffsschicht (DBAL) jetzt kompatibel mit Doctrine 2.x und 3.x.

**EN**
- Added: DHL return label feature migrated from the core admin into this module.
- Migrated: Return handling now uses the new DHL PRS4 return API instead of the legacy client; the separate username/password field for returns is gone.
- Added: "Go Green Plus" service now selectable for returns as well.
- Improved: Comprehensive unit test suite, refactor to dependency injection, dedicated DHL exception class.
- Security: Hardened shipment number validation, protection against XSS via the order ID, export permission checks, and structured install-time logging.
- Compatibility: Database access layer (DBAL) is now compatible with both Doctrine 2.x and 3.x.

## v4.0.11

**DE**
- Behoben: Gewicht der Versandbox wurde beim Erstellen des DHL-Labels doppelt berücksichtigt.

**EN**
- Fixed: Shipping box weight was counted twice when creating the DHL label.

## v4.0.10

**DE**
- Behoben: Zoll-/Exportlabel- sowie Nachnahme-Label-URL wurden nicht aus der DHL-API-Antwort übernommen und waren daher nicht verfügbar.

**EN**
- Fixed: Customs/export label and cash-on-delivery label URLs were not extracted from the DHL API response and were therefore unavailable.

## v4.0.9

**DE**
- Hinzugefügt: Versionsinformationen werden beim Release jetzt automatisch generiert.

**EN**
- Added: Version information is now auto-generated during release.

## v4.0.8

**DE**
- Behoben: Postfiliale-PLZ-Feld las den falschen Schlüssel aus der Validierungsantwort.

**EN**
- Fixed: Postfiliale (post office) ZIP field was reading the wrong key from the validation response.

## v4.0.7

**DE**
- Geändert: Bezeichnung „Paketshop" zu „Postfiliale" korrigiert; Eingabefeld vergrößert.

**EN**
- Changed: "Parcel shop" label corrected to "Post office"; input field enlarged.

## v4.0.6

**DE**
- Hinzugefügt: Modul- und Hersteller-Logo für die Kompatibilität mit der neuen Store-API.

**EN**
- Added: Module and vendor logo for compatibility with the new Store API.

## v4.0.5

**DE**
- Umbenannt: Modul und Label-Beschriftungen auf „DHL Business Customer Shipping V4".
- Hinzugefügt: Automatisierter Release-Workflow (semantic-release) für npm-Pakete; Standard-Branch auf `main` umgestellt.
- Behoben: Build-Fehler beim Minifizieren von JS/CSS in der CI-Pipeline.
- Aktualisiert: Deutsche Titel-Übersetzung für das DHL-Label.

**EN**
- Renamed: Module and label wording updated to "DHL Business Customer Shipping V4".
- Added: Automated release workflow (semantic-release) for npm packages; default branch switched to `main`.
- Fixed: Build failure when minifying JS/CSS in the CI pipeline.
- Updated: German title translation for the DHL label.

## v4.0.3

**DE**
- Geändert: Ordnerstruktur an die neue Store-API angepasst.

**EN**
- Changed: Folder structure updated to be compatible with the new Store API.

## v4.0.2

**DE**
- Geändert: Modul-Center-Titel von V3 auf V4 aktualisiert.

**EN**
- Changed: Module Center title updated from V3 to V4.

## v4.0.1

**DE**
- Hinzugefügt: Feld „Bundesland/Staat" als Pflichtfeld für Länder, bei denen DHL dies erfordert.
- Beginn der V4-Modulreihe (Versionsnummer im Store-Manifest angehoben).

**EN**
- Added: "State" field made required for countries where DHL requires it.
- Start of the V4 module line (version bumped in the store manifest).

## v3.1.6

**DE**
- Behoben: SOAP-Vorausverfügungswerte (Endorsement) werden jetzt vollständig auf die REST-API-Enum-Werte abgebildet.

**EN**
- Fixed: SOAP endorsement values are now fully mapped to the REST API enum values.

## v3.1.5

**DE**
- Behoben: SOAP-zu-REST-Mapper entspricht jetzt der DHL-Parcel-DE-Shipping-API-Spezifikation.
- Behoben: Ungültiges oder leeres Versanddatum überschrieb nicht mehr den bestehenden Standardwert; Format wird auf `Y-m-d` normalisiert.
- Behoben: Standardwert für Nachnahme (COD) zurückgesetzt.

**EN**
- Fixed: SOAP-to-REST mapper now matches the DHL Parcel DE Shipping API specification.
- Fixed: Invalid or empty ship date no longer overwrites the existing default value; format is normalized to `Y-m-d`.
- Fixed: Default value for cash on delivery (COD) reset.

## v3.1.2

**DE**
- Behoben: Whitelist für die Label-Format-Validierung in der Konfigurationsspeicherung korrigiert.
- Behoben: Zuordnung der Vorausverfügungswerte für die REST-API aktualisiert.
- Aktualisiert: Beschriftungen für das Feld „Absendernummer" überarbeitet.

**EN**
- Fixed: Label format validation whitelist in the configuration storage corrected.
- Fixed: Endorsement value mapping for the REST API updated.
- Updated: Labels for the "billing number" field revised.

## v3.1.1

**DE**
- Behoben: Fehlerhaftes HTML-Input-Tag im Modulformular; HTML-Linting ergänzt.

**EN**
- Fixed: Broken HTML input tag in the module form; HTML linting added.

## v3.1.0

**DE**
- Erste eigenständige Veröffentlichung des DHL Business Customer Shipping Moduls, migriert von der SOAP-basierten Legacy-Anbindung auf die DHL-REST-API.
- Hinzugefügt: Paketmaße und „Go Green Plus"-Service im Label-Formular.
- Hinzugefügt: Tabelle für Absendernummern mit Spalten für Produktname und -typ.
- Hinzugefügt: Eingabehinweise für das Feld „Absendernummer".
- Behoben: REST-API-Zuordnung für Nachnahme-Zahlungsreferenz und Rücksende-Absendernummer.
- Hinzugefügt: Build-Tooling (npm-Skripte für CSS/JS) und dynamisches Nachladen von Assets.

**EN**
- Initial standalone release of the DHL Business Customer Shipping module, migrated from the SOAP-based legacy integration to the DHL REST API.
- Added: Parcel dimensions and "Go Green Plus" service to the label form.
- Added: Billing number table with product name and type columns.
- Added: Input guidance for the "billing number" field.
- Fixed: REST API mapping for cash-on-delivery payment reference and return billing number.
- Added: Build tooling (npm scripts for CSS/JS) and dynamic asset loading.

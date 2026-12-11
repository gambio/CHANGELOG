---
module: withdrawal-button
title: Widerruf-Button im Footer
---

## v1.0.1

**DE**
- Das Widerrufsformular fragt nur noch die Angaben ab, die § 356a BGB verlangt: Vor- und Nachname, Angaben zur Identifizierung des Vertrages und E-Mail-Adresse
- Neues Pflichtfeld „Angaben zur Identifizierung des Vertrages“ (z. B. Bestellnummer, Produktbezeichnung oder Bestelldatum) statt „Bestellnummer“; eine ausgewählte Bestellung wird weiterhin vorausgefüllt
- Die E-Mail-Adresse für die Eingangsbestätigung hat ein eigenes Pflichtfeld
- Anrede, Anschrift, Bestell-, Liefer- und Widerrufsdatum sowie der Mustertext entfallen im Formular und in der Bestätigungsmail
- Der Absende-Button heißt jetzt „Widerruf bestätigen“
- Die Bestätigungsmail enthält den Eingangsnachweis mit Verbraucher, Vertragsangaben und Eingangszeitpunkt

**EN**
- The withdrawal form now asks only for the details § 356a BGB requires: first and last name, contract identification and e-mail address
- New required field "Contract identification" (e.g. order number, product name or order date) instead of "Order number"; a selected order is still pre-filled
- The e-mail address for the receipt confirmation has its own required field
- Salutation, postal address, order, delivery and withdrawal dates and the sample text are removed from the form and the confirmation e-mail
- The submit button now reads "Confirm withdrawal"
- The confirmation e-mail holds the proof of receipt with consumer, contract details and time of receipt

## v1.0.0

**DE**
- Erste Version: Button „Vertrag widerrufen“ im Footer für Shops ab Version 4.6, die den Widerruf-Button noch nicht im Core haben (Honeygrid und Malibu)
- Das Widerrufsformular ist ohne Login erreichbar, auch wenn die Einstellung „Webformular anbieten“ aus ist
- Angemeldete Kunden wählen die Bestellung aus ihrer Bestellliste, das Formular wird damit vorausgefüllt
- Gäste tragen die Bestellnummer selbst ein; Vor- und Nachname sind Pflichtfelder
- Bestätigungsmail nach § 356a BGB mit Bestellnummer, Inhalt des Widerrufs und Eingangsnachweis
- Abstand, Ausrichtung und CSS-Klasse des Buttons sind in den Moduleinstellungen anpassbar

**EN**
- First version: "Withdraw from contract" button in the footer for shops from version 4.6 that do not have the withdrawal button in the core yet (Honeygrid and Malibu)
- The withdrawal form is reachable without login, even if the setting "Offer web form" is off
- Logged-in customers pick the order from their order list, which pre-fills the form
- Guests enter the order number themselves; first and last name are required
- Confirmation e-mail according to § 356a BGB with order number, withdrawal content and proof of receipt
- Spacing, alignment and CSS class of the button can be set in the module settings

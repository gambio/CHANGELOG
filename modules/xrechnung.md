---
module: xrechnung
title: XRechnung und ZUGFeRD
---

## 2.2.3

**DE**
- Das Modul heißt jetzt „XRechnung und ZUGFeRD“ und ist keine Beta-Version mehr. Einstellungen und Modulstatus bleiben beim Update erhalten
- Eine XRechnung wird jetzt für jede Bestellung eines Geschäftskunden erstellt: bei Firmenname, USt-IdNr. oder Status als Gewerbetreibender
- Eine XRechnung wird jetzt nur erstellt, wenn Shop und Rechnungsadresse in Deutschland liegen, wie es die E-Rechnungspflicht vorsieht
- Die Bestellübersicht zeigt im Bereich XRechnung jetzt an, warum keine XRechnung erstellt wird und was zu tun ist
- Neue Einstellung „Zahlungsziel in Tagen (Zahlart Rechnung)“: Das Fälligkeitsdatum ist das Rechnungsdatum plus diese Anzahl Tage, bei leerem Feld enthält die XRechnung kein Fälligkeitsdatum
- Als Lieferdatum steht in der XRechnung jetzt der Tag, an dem die Bestellung zuletzt den Status „Versendet“ erhalten hat
- In der ersten Adresszeile von Verkäufer und Käufer stehen jetzt Straße und Hausnummer, ein Adresszusatz in der zweiten Zeile
- Der Ansprechpartner des Käufers steht jetzt im Kontaktfeld der XRechnung
- Das Feld „Steuer ID“ in den Moduleinstellungen heißt jetzt „Steuernummer“. Gespeicherte Werte bleiben erhalten
- Die E-Mail mit der XRechnung an die Leitweg-E-Mail-Adresse wird jetzt zuverlässig versendet
- Leitweg-ID und Leitweg-E-Mail werden jetzt genau so gespeichert, wie sie eingegeben wurden
- Die Registrierung im Shop funktioniert jetzt auch zusammen mit anderen Modulen, die die Registrierung anpassen
- Nach einem Eingabefehler in der Gast-Registrierung zeigt der Shop jetzt wieder das Formular mit dem Hinweis auf das betroffene Feld
- Alle Änderungen an der XRechnung gelten auch für die in die PDF-Rechnung eingebettete XML (ZUGFeRD)
- Sicherheit: Die Sicherheit des Moduls wurde verbessert

**EN**
- The module is now called "XRechnung and ZUGFeRD" and is no longer a beta version. Settings and module status are kept on update
- An XRechnung is now created for every order of a business customer: with a company name, a VAT ID or the tradesperson status
- An XRechnung is now only created when the shop and the billing address are in Germany, as the e-invoicing obligation requires
- The order page's XRechnung section now shows why no XRechnung is created and what to do
- New setting "Payment term in days (payment method invoice)": the due date is the invoice date plus this number of days, with an empty field the XRechnung has no due date
- The delivery date in the XRechnung is now the day the order last got the status "Dispatched"
- The first address line of seller and buyer now contains street and house number, an address addition goes into the second line
- The buyer's contact person is now written into the XRechnung's contact field
- The field "Tax ID Number" in the module settings is now called "Tax number". Saved values are kept
- The e-mail with the XRechnung to the Leitweg e-mail address is now sent reliably
- The Leitweg-ID and Leitweg e-mail are now saved exactly as entered
- Registration in the shop now also works together with other modules that customise the registration
- After an input error in the guest registration, the shop shows the form again with a note on the affected field
- All changes to the XRechnung also apply to the XML embedded in the PDF invoice (ZUGFeRD)
- Security: the security of the module has been improved

## 2.1.5

**DE**
- Für eine Stornorechnung wird die XRechnung jetzt als Gutschrift (Rechnungsart 381) erstellt statt als normale Rechnung (380), mit Verweis auf die stornierte Rechnung (Rechnungsnummer und -datum). Zuvor konnten Empfänger, die E-Rechnungen automatisch verarbeiten, die Stornierung als weitere Rechnung verbuchen. Die Beträge bleiben positiv, wie es EN 16931 für Gutschriften vorsieht; die Rechnungsart kennzeichnet das Dokument als Gutschrift. Das gilt auch für die in die PDF eingebettete XML (ZUGFeRD).
- Die XRechnung einer Stornorechnung enthält nicht mehr die Zahlungsangaben der Bestellung (z. B. Lastschrift oder „zahlbar auf unser Konto“). Die E-Mail mit Leitweg-ID bezeichnet eine Stornorechnung als solche.
- Der Hinweistext in der XRechnung enthält jetzt den Infotext, den der Shop auch auf die PDF-Rechnung druckt, sofern dieser unter „PDF-Konfiguration“ aktiviert ist; andernfalls entfällt der Hinweis. Zuvor enthielt jede XRechnung – auch normale Rechnungen – einen Hinweis, der nur aus „:“ bestand.

**EN**
- The XRechnung of a cancellation invoice is now created as a credit note (type 381) instead of a regular invoice (380), and references the cancelled invoice (number and date). Previously, receivers that process e-invoices automatically could book the cancellation as another invoice. Amounts stay positive, as EN 16931 expects for credit notes; the type code marks the document as a credit. This also applies to the XML embedded in the PDF (ZUGFeRD).
- The XRechnung of a cancellation invoice no longer repeats the order's payment details (e.g. direct debit or "pay to our account"). The Leitweg-ID e-mail names a cancellation invoice as such.
- The note in the XRechnung now holds the info text the shop prints on the PDF invoice, if it is enabled in the PDF configuration; otherwise the note is left out. Previously every XRechnung, including regular invoices, carried a note consisting of ":" only.

## 2.1.4

**DE**
- Keine funktionalen Änderungen. Das Paket wurde neu veröffentlicht, weil sich Version 2.1.3 nicht über den Gambio Store installieren ließ (die Integritätsprüfung des Downloads schlug fehl).

**EN**
- No functional changes. The package was published again because version 2.1.3 could not be installed from the Gambio Store (the integrity check of the download failed).

## 2.1.3

**DE**
- Steuersätze mit Nachkommastellen (z. B. 7,8 % Durchschnittssatz für Land- und Forstwirtschaft) werden jetzt korrekt in die XRechnung übernommen. Zuvor wurden sie in der Umsatzsteueraufschlüsselung auf ganze Zahlen gekürzt, wodurch Aufschlüsselung und Rechnungssumme nicht stimmten und die Rechnung bei der Validierung abgelehnt werden konnte.
- Artikelmengen werden jetzt mit vier Nachkommastellen in die XRechnung geschrieben, so wie der Shop sie speichert. Zuvor wurden sie auf zwei Nachkommastellen gerundet, sodass z. B. 0,125 als 0,13 ausgegeben wurde.
- Zahlungsrabatte und -aufschläge aus dem Zahlungsmodul sowie der Mindermengenzuschlag erscheinen jetzt als Nachlass bzw. Zuschlag auf der Rechnung, und der fällige Betrag entspricht der Bestellsumme des Shops (Rundungsbetrag BT-114).
- Versandkosten, Nachnahmegebühr und Mindermengenzuschlag werden in der XRechnung jetzt mit dem Steuersatz ausgewiesen, den auch der Shop und die PDF-Rechnung verwenden: die Steuerklasse des jeweiligen Moduls, aufgelöst für Lieferland und Bundesland wie im Shop, inklusive zusammengesetzter Steuersätze. Zuvor konnten Versandkosten fälschlich mit 0 % (Steuerkategorie Z) ausgegeben werden, insbesondere bei den Versandmodulen „Versandkosten nach Preis/Gewicht“ und „Versandkosten pro Artikel“ sowie bei weiteren Modulen.
- Ist für das Versandmodul einer Bestellung keine Steuerklasse konfiguriert, wird keine XRechnung mit falschen Steuerangaben mehr erzeugt. Die Erstellung wird mit einer verständlichen Meldung (Bestellnummer und Versandmodul) im Protokoll `logfiles/xrechnung.log.txt` abgebrochen; die PDF-Rechnung wird weiterhin erstellt.
- Wird eine XRechnung nicht erstellt (z. B. fehlende Steuerklasse des Versandmoduls oder fehlende Händlerangaben), zeigt die Bestellübersicht im Bereich XRechnung jetzt den Grund an, statt nur „noch keine XRechnung erstellt“. Der Grund wird in der Sprache des Admins angezeigt und nennt, wo er behoben wird; der Hinweis verschwindet, sobald die XRechnung erfolgreich erstellt wurde.

**EN**
- Tax rates with decimals (e.g. the 7.8 % agricultural average rate) are now written to the XRechnung correctly. Previously they were truncated to whole numbers in the VAT breakdown, which made the breakdown and totals wrong and could cause validators to reject the invoice.
- Product quantities are now written to the XRechnung with four decimals, as the shop stores them. Previously they were rounded to two decimals, so e.g. 0.125 was printed as 0.13.
- Payment discounts and surcharges from the payment module and the minimum order surcharge now appear as allowances/charges on the invoice, and the amount due matches the shop's order total (rounding amount BT-114).
- Shipping costs, the cash on delivery fee and the minimum order surcharge in the XRechnung are now taxed at the rate the shop and the PDF invoice use: the respective module's tax class, resolved for the delivery country and state exactly as the shop does, including compound tax rates. Previously shipping could wrongly be written with 0 % (tax category Z), notably for the "table rate" and "per item" shipping modules and others.
- If no tax class is configured for an order's shipping module, no XRechnung with wrong tax data is produced any more. Creation is aborted with a readable message (order number and shipping module) in `logfiles/xrechnung.log.txt`; the PDF invoice is still created.
- If an XRechnung is not created (e.g. the shipping module has no tax class or seller details are missing), the order page's XRechnung section now shows the reason instead of only "no XRechnung has been created yet". The reason is shown in the admin language and says where to fix it; the notice disappears once the XRechnung has been created successfully.

## 2.1.2

**DE**
- Eine XRechnung wird nur erstellt, wenn die Rechnungsadresse einen Firmennamen enthält. Fehlt die Firma, zeigt die Bestellübersicht im Bereich XRechnung jetzt einen Hinweis an. Zuvor wurde die Erstellung ohne sichtbaren Hinweis übersprungen.

**EN**
- An XRechnung is only created when the billing address contains a company name. If the company is missing, the order page's XRechnung section now shows a notice. Previously creation was skipped without any visible notice.

## 2.1.1

**DE**
- Umsatzsteuer-ID, Steuernummer und Handelsregisternummer des Händlers werden jetzt unabhängig voneinander in die XRechnung geschrieben, sobald sie konfiguriert sind. Zuvor unterdrückte eine Umsatzsteuer-ID die Steuernummer, und die Handelsregisternummer konnte fehlen.
- Fehlt die Telefonnummer des Shopbetreibers (Pflichtangabe in deutschen E-Rechnungen) oder ist nur eine Steuernummer ohne Umsatzsteuer-ID und Handelsregisternummer hinterlegt, wird keine ungültige XRechnung mehr erzeugt. Die Erstellung wird mit einem Eintrag im Protokoll `logfiles/xrechnung.log.txt` abgebrochen, der auf die fehlende Angabe hinweist; die PDF-Rechnung wird weiterhin erstellt.

**EN**
- The seller's VAT ID, tax number and commercial register number are now written to the XRechnung independently whenever they are configured. Previously a VAT ID suppressed the tax number, and the commercial register number could be missing.
- If the shop owner's phone number (mandatory in German e-invoices) is missing, or only a tax number without a VAT ID and commercial register number is configured, no invalid XRechnung is produced any more. Creation is aborted with an entry in `logfiles/xrechnung.log.txt` that names the missing detail; the PDF invoice is still created.

## 2.1.0

**DE**
- Rechnungs-PDFs können die XRechnung-XML jetzt direkt eingebettet enthalten (ZUGFeRD/Factur-X-Hybridformat, `PDF/A-3`), sodass ein einziges Dokument sowohl menschen- als auch maschinenlesbar ist.
- Der Schalter „ZUGFeRD-PDF-Rechnungen erstellen" ist jetzt standardmäßig aktiviert.
- Der automatische Versand der XML-Datei per E-Mail ist jetzt standardmäßig aktiviert.
- Der E-Mail-Anhang mit der Leitweg-ID wird nun korrekt erzeugt, und der Schalter für den XML-E-Mail-Versand greift jetzt zuverlässig.

**EN**
- Invoice PDFs can now embed the XRechnung XML directly (ZUGFeRD/Factur-X hybrid format, `PDF/A-3`), producing a single document that is both human- and machine-readable.
- The "Create ZUGFeRD PDF invoices" switch is now enabled by default.
- Automatic e-mail delivery of the XML file is now enabled by default.
- Fixed the Leitweg-ID e-mail attachment so it is generated correctly, and the XML e-mail toggle now works reliably.

## 2.0.23

**DE**
- Ein Verpackungsfehler wurde behoben, durch den der Autoloader des Moduls in Produktivumgebungen nicht korrekt geladen werden konnte.

**EN**
- Fixed a packaging issue that could prevent the module's autoloader from resolving correctly in production deployments.

## 2.0.22

**DE**
- Keine für Shop-Betreiber relevanten Änderungen; dieses Release enthielt ausschließlich interne Build- und CI-Anpassungen.

**EN**
- No changes relevant to shop operators; this release contained only internal build and CI adjustments.

## 2.0.21

**DE**
- Keine für Shop-Betreiber relevanten Änderungen; dieses Release enthielt ausschließlich interne Aufräumarbeiten und Abhängigkeits-Updates.

**EN**
- No changes relevant to shop operators; this release contained only internal cleanup and dependency updates.

## 2.0.20

**DE**
- Ein Fehler wurde behoben, der beim Erstellen einer Rechnung für eine Bestellung ohne zugehörigen Kundendatensatz auftreten konnte; solche Bestellungen werden nun korrekt als Gastbestellungen verarbeitet.

**EN**
- Fixed an error that could occur when generating an invoice for an order with no matching customer record; such orders are now correctly processed as guest orders.

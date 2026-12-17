# Launch Checklist

Stand: 2026-12-17, abgeglichen mit dem Live-Stand von `https://www.intrinse.eu` und dem Code auf `main` (Launch-Commit `428a962`, Grundpreis-Commit `77f54bd`, Instagram-Commit `2f8d7bb`). Vorheriger Stand: 2026-07-31. Legende: ✅ erledigt & verifiziert · ⚠️ teilweise / zu prüfen · ❌ offen · ➖ nicht aus dem Code feststellbar (Hosting-/Konto-Ebene).

**Status: Launch erfolgt.** Kauf von ENERGY ist seit 2026-12-10 live freigeschaltet (`PRE_LAUNCH = false`).

## Technik

✅ Domain — `https://www.intrinse.eu` ist live (HTTP 200); `https://intrinse.eu` leitet auf `www` weiter. Canonical, Schema und Sitemap verwenden einheitlich `https://www.intrinse.eu`.

✅ SSL — gültiges Zertifikat auf `intrinse.eu` und `www.intrinse.eu` (per `curl` verifiziert, kein Zertifikatsfehler).

✅ robots — `robots.txt` live erreichbar (HTTP 200).

✅ sitemap — `sitemap.xml` live erreichbar, enthält alle 6 Seiten (Start, ENERGY, Impressum, Datenschutz, AGB, Widerruf), mit Canonicals abgeglichen.

✅ Canonical — auf allen 6 Seiten gesetzt.

⚠️ OG — vorhanden auf `index.html` und `energy.html` (inkl. Twitter Cards). **Nicht** vorhanden auf `impressum.html`, `datenschutz.html`, `agb.html`, `widerruf.html` — niedrige Priorität, da selten geteilt.

✅ Schema — `Organization`/`WebSite` auf der Startseite, `Product`/`Offer` auf der Produktseite; `availability` seit Launch `InStock` (vorher `PreOrder`).

✅ Consent — Cookie-Consent gated Google Analytics (GA4); Schriften sind selbst gehostet und laden consent-unabhängig.

✅ Checkout — Kauf erfolgt über den markengerechten Button „CHOOSE ENERGY. →“ mit Mengenwahl, der per Cart-Permalink direkt in den Shopify-Checkout auf `shop.intrinse.eu` führt. Das Shopify-Buy-Button-SDK wurde entfernt (Widget brachte Shopify-Standardoptik, Dollarpreise und englische Warenkorbtexte mit). Im Browser getestet (2026-12-10, ohne Bestellabschluss): Checkout auf Deutsch, INTRINSE-Branding, korrekte €-Preise (Menge 2 → 88,00 €), Rechtstexte verlinkt. Storefront-API liefert echte Produktdaten (ENERGY, 44 €, 200 Stück verfügbar).

✅ Mobile — 320–1440 px geprüft: kein horizontaler Overflow, keine Konsolenfehler. Layout-Sprung des Produktbilds auf Mobile behoben (`.p-visual{width:100%}`, Rendering pixelgleich), CLS auf 390×844 von 0,578 auf 0,052.

⚠️ Safari — frühere WebKit-Fehler behoben, aber seit dem Launch-Umbau nicht erneut auf echtem Safari/iPhone geprüft.

⚠️ Firefox — bislang in keinem Audit vollständig getestet.

✅ Chrome — primärer Testbrowser, Launch-Stand vollständig geprüft (lokal und live).

---

## Shop

❌ Testbestellung — noch keine echte Bestellung durchgeführt. Checkout bis zur Eingabemaske verifiziert; ein vollständiger Kauf (Zahlung, Bestätigungsmail, anschließende Stornierung/Erstattung) steht als manueller Livetest aus.

➖ Versandmail — Shopify-Backend-Konfiguration; wird mit der Testbestellung prüfbar.

⚠️ Zahlungsarten — im Shopify-Checkout aktiv: Shop Pay, PayPal, Apple Pay, Google Pay (plus reguläre Zahlungsmaske). Eine Übersicht der Zahlungsarten auf der Website selbst gibt es weiterhin nicht.

✅ Retouren — Widerrufsbelehrung und Muster-Widerrufsformular unter `widerruf.html` (über IT-Recht-Kanzlei-Schnittstelle gepflegt) und im Shopify-Checkout unter „Geschäftsbedingungen und Richtlinien“ hinterlegt.

➖ Rechnung — Shopify-Backend-/Rechnungskonfiguration; wird mit der Testbestellung prüfbar.

---

## Recht

✅ Impressum — vorhanden, automatisch über IT-Recht-Kanzlei-Schnittstelle aktualisiert.

✅ Datenschutz — vorhanden, automatisch über IT-Recht-Kanzlei-Schnittstelle aktualisiert.

✅ AGB — `agb.html` vorhanden (IT-Recht-Kanzlei-Schnittstelle), zusätzlich im Shopify-Checkout.

✅ Widerruf — Widerrufsbelehrung vorhanden (`widerruf.html` + Shopify-Checkout).

✅ Widerrufsformular — Muster-Widerrufsformular in `widerruf.html`.

✅ Preisangaben — Hinweis „Gemäß § 19 UStG wird keine Umsatzsteuer ausgewiesen.“ direkt unter dem Preis; Versandhinweis „Kostenfreier Versand • 1–3 Werktage“ vorhanden.

✅ Grundpreis (PAngV § 4) — „92,63 € / kg“ (44,00 € / 475 g) direkt unter dem Preis auf `energy.html`, ohne Klick sichtbar, kleiner als der Preis. Live seit 2026-12-10 (Commit `77f54bd`), geprüft auf 320–1440 px. Einzige Preisanzeige auf der Website (Startseite zeigt keinen Preis, kein Shopify-Widget). Steht fest im HTML wie der Preis selbst: **bei einer Preisänderung Preis und Grundpreis in `energy.html` gemeinsam anpassen.**

---

## Marketing

✅ OG Image — Startseite und Produktseite mit realen Assets.

✅ Favicon — `favicon.ico`, `favicon.svg` und `apple-touch-icon.png` vorhanden und auf allen Seiten eingebunden.

⚠️ Social Share — Vorschau-Metadaten vorhanden (Start/Produkt); aktive Share-Buttons existieren nicht (nur relevant, falls gewünscht).

✅ Instagram — Textlink „Instagram“ (`https://www.instagram.com/intrinse.eu/`, neuer Tab, `rel="noopener"`) im Footer aller 6 Seiten, im bestehenden Footer-Link-Stil; live seit 2026-12-17 (Commit `2f8d7bb`). Profilbild aus `favicon.svg` exportiert: `export/INTRINSE_Instagram_Profilbild_1080.png` (1080 × 1080 px, Monogramm bei rundem Zuschnitt vollständig sichtbar; Datei nicht im Repo eingecheckt).

➖ Search Console — externe Kontoeinrichtung, Sitemap einreichen.

➖ Bing Webmaster — externe Kontoeinrichtung.

---

## Soft Launch

➖ 200 Dosen — Bestand im Shop: 200 Stück verfügbar (Storefront-API, 2026-12-10).

➖ Freunde — organisatorisch.

➖ Coaches — organisatorisch.

➖ Feedback — organisatorisch.

➖ Fehler dokumentieren — `docs/PROJECT_LOG.md` kann als laufendes Protokoll dienen.

---

## Zusammenfassung: was noch offen ist

**Zeitnah nach Launch:**
1. Echte Testbestellung auf der Live-Domain (inkl. Bestätigungsmail, Rechnung, Stornierung/Erstattung).
2. Kontrolldurchgang auf echtem Safari/iPhone und Firefox.

**Sollte:**
- Zahlungsarten-Übersicht auf der Website ergänzen.
- OG-Tags auf Impressum/Datenschutz/AGB/Widerruf (niedrige Priorität).

**Nicht code-bezogen (extern/organisatorisch):**
- Versandmail, Rechnung, Search Console, Bing Webmaster, Soft-Launch-Logistik.

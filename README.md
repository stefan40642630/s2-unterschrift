# s2-unterschrift

Leere Unterschriftsseite für die App **S2 Precision Logbook** (Schießbuch).

- Die Seite enthält keine Daten. Die angefragten Einträge stehen nur im `#`-Teil des Links, den die App per WhatsApp verschickt; dieser Teil wird vom Browser nie an den Server übertragen.
- Die Unterschrift wird nur im Browser gezeichnet und per WhatsApp (`wa.me`) direkt an den Schützen zurückgeschickt. Nichts wird gespeichert oder an Dritte gesendet.
- Keine externen Skripte, keine Cookies, kein Tracking (Content-Security-Policy `connect-src 'none'`).

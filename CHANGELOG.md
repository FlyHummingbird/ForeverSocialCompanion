# API 1.2.1 · Forever Social Companion

## English

- Expired content is removed at startup and every six hours, including periods without uploads. The 30-day retention period is unchanged.
- Expired records no longer count against upload limits.
- Docker now checks API health every two minutes.
- Added regression tests for retention, restart and account access.

Existing Companion 1.4.0 installations need no update. This release is for server operators.

## Deutsch

- Der Server entfernt abgelaufene Inhalte beim Start und alle sechs Stunden, auch ohne neue Uploads. Die Aufbewahrungsfrist bleibt bei 30 Tagen.
- Abgelaufene Einträge zählen beim Hochladen nicht mehr gegen das Speicherlimit.
- Docker prüft alle zwei Minuten, ob die API antwortet.
- Neue Tests prüfen die Aufbewahrungsfrist, den Neustart und den Kontozugriff.

Für die Windows-App 1.4.0 ist kein Update nötig. Diese Version richtet sich an Serverbetreiber.

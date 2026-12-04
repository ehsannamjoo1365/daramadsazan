# Architecture
- Runtime: static HTML/JS compatible with simple shared hosting.
- Flow: manual numeric input -> validate positive quantities -> calculate total/quantity -> compare only like-for-like units.
- Data/API: no server, database, checkout, order or payment integration.
- Security: no supplier personal data; do not persist quote details by default.
- Tests: zero/negative/empty values, decimal precision, mismatched unit warning, keyboard access.
- Roadmap: CSV export, supported conversion table with tests, user validation.
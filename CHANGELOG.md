# Changelog

## 1.0.0

Erste deutsche Version (`humanizer-de`), abgeleitet von [blader/humanizer](https://github.com/blader/humanizer) v4.0.0:

- Vollständige deutschsprachige `SKILL.md` und `README.md` mit allen 26 Mustern in sechs Kategorien (A–F), angepasst an typische deutschsprachige KI-Muster statt wörtlicher Übersetzung.
- Deutschspezifische Anpassungen:
  - Duzen/Siezen-Treue sowie Erhalt schweizerischer (`ss`) und österreichischer Varianten unter „Stimme und Tonfall“.
  - Informelle deutsche Textsorten (Chats, Kommentare, Rants, Bewertungen) mit Modalpartikeln und Abkürzungen vor Überbearbeitung geschützt.
  - §8: Unterscheidung zwischen englischen Geviertstrichen (`—`) und deutschen Halbgeviertstrichen (`–`).
  - §10: Angepasst auf falsche Bindestriche und Getrenntschreibung bei deutschen Komposita (*daten-getrieben*, *Nutzer Erfahrung*) statt englischer Prädikat-Bindestriche.
  - §11: Erweitert um deutschen Nominalstil (*„Es erfolgt eine Sicherung“*).
  - §12: Eigenständige deutsche KI-Wortliste (*eintauchen*, *nahtlos*, *Landschaft*, *Wandteppich*, *orchestrieren*, *maßgeblich*, *vielschichtig*, *Zeugnis* u. a.).
  - §15: Übertragen auf hohle Partizipial- und *wobei/wodurch/was*-Anhängsel im Deutschen.
  - §20: Angepasst auf englische Großschreibung in deutschen Überschriften.
  - §21: Angepasst auf englische Anführungszeichen (`“...”`) in deutschen Texten.
- Paket-Metadaten (`.claude-plugin/`, `.cursor-plugin/`, `package.json`, `agents/openai.yaml`) und `scripts/validate-package.py` auf `humanizer-de` umgestellt.

---

Frühere Versionshistorie der englischen Vorlage siehe Git-Historie von `blader/humanizer` bis v4.0.0.

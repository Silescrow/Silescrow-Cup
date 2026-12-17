# SILESCROW CUP

> **Für Claude (beide Accounts):** Regeln, Entwicklungsstand und „Zuletzt gemacht“ stehen in [WICHTIG.md](WICHTIG.md) – vor jeder Arbeit lesen, danach ergänzen.

Browser-Fußballspiel 11 gegen 11 – du steuerst alle Feldspieler. Hier liegen alle Dateien, die das Spiel benutzt, und die neueste Spielversion.

**Online spielen:** https://silescrow.github.io/SilescrowCupGithub/

| Ordner | Inhalt |
|---|---|
| `01. Ladebildschirm` | Hintergrund, Logo und Spielerfigur des Ladebildschirms |
| `02. Hauptmenü Spielerkarten` | 497 Kartenbilder: `01. Gold` (16), `02. Silber` (36), `03. Bronze` (64), `04. Standard` (381) |
| `03. Spielfiguren` | `Spieler/<Name>/` mit `vorne`, `seitlich`, `hinten` für alle 497 Spieler, dazu 4 Zuschauer; `Schiedsrichter` |
| `04. Figurenblätter` | Gemini-Bilder: `01. Durchgänge`, `02. Vorlagen`, `03. Verworfen` |
| `05. Musik` | Musik für Ladebildschirm und Hauptmenü; ältere Lieder in `Alt/` |
| `06. Geräusche` | Stadion- und Tor-Geräusche (`Stadion …`, `Tor …`) |
| `07. Kommentator` | 667 Kommentator-Sätze (B01-02 = Block 1, Satz 2); `Halle Kommentatorin` mit 388 Sätzen der Hallen-Kommentatorin |
| `08. Texte` | Satzlisten (Kommentator, Kommentatorin Halle, Trainer, Presse) und `Spielerliste.json` (alle 497 Spieler) |
| `09. Grafiken` | Rasen-, Stadion- und Hall-of-Fame-Bilder; `App/` mit Icons, `manifest.webmanifest` und `sw.js` für die installierte App |
| `10. Alle Versionen` | nur die neueste Version (`SILESCROW CUP V3.57`); jede neue Version kommt dazu |

Zum Spielen reicht die Datei in `10. Alle Versionen` – alle Bilder und Töne sind dort eingebaut.

## Versionsnummern

Alle alten Versionen wurden neu durchnummeriert: `V1.00`, `V1.01` … `V1.99`, `V2.00` … Die frühere Nummer V11.47 heißt jetzt `V2.02`.

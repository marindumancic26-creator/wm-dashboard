# Closing-Loop-Learnings (Hermes)

Laufendes Protokoll: Prognose vs. Realität, abgeleitete Anpassungen. Nicht aus
Einzelspielen überlernen — Regeländerungen erst bei wiederkehrenden Signalen (n≥5).

## Spieltag 1–2 (11.–12.06.2026), Stand 13.06.

**Datenlage:** Nur Kanada–Bosnien hatte eine echte Vorab-Prognose (Projektstart 12.06.).
Mexiko–Südafrika und Korea–Tschechien sind Retrodiktionen (heutiges Modell, ohne
Turnierform; Elo minimal nachspiel-kontaminiert) — nur als Plausibilitätscheck werten.

| Spiel | Ergebnis | Modell-Tendenz | Brier (Modell) | Brier (Markt) | Brier (Ensemble) | Brier (Whale) |
|---|---|---|---|---|---|---|
| Mexiko–Südafrika | 2:0 | richtig (74 % MEX) | 0.112 (retro) | – | – | – |
| Korea–Tschechien | 2:1 | richtig (42 % KOR) | 0.506 (retro) | – | – | – |
| Kanada–Bosnien | 1:1 | falsch (59 % CAN) | 1.082 | **0.847** | 0.992 | 1.744 |

(Gleichverteilungs-Benchmark: 0.667. Bei einem Remis "verlieren" alle Favoriten-Quellen — normal.)

## Erkenntnisse (belegt)
1. **Markt < Ensemble < Modell < Whale** (Brier, Kanada-Spiel): Der Markt war am
   vorsichtigsten beim Remis (28 % vs. Modell 21 %) und lag damit am besten.
2. **Whale-Signal war die schlechteste Quelle** (86 % Kanada): Top-Holder waren long
   Kanada und verloren. Bestätigt die defensive Gewichtung (0,15, konfidenz-gedämpft).
   Erst nach ≥5 aufgelösten Spielen über Gewichtssenkung entscheiden.
3. **Kanada dominierte statistisch** (13:8 Schüsse, 61 % Ballbesitz, 9:4 Ecken, Bosnien
   20 Fouls) — die Favoriteneinschätzung war prozessual nicht absurd; Chancenverwertung
   fehlte. Einordnung: erheblicher Varianzanteil, kein reiner Modellfehler.
4. **Elo-Basis funktioniert** in beiden Retro-Spielen (Richtung korrekt, Mexiko fast perfekt).

## Hypothesen (plausibel, noch nicht belegt)
- Unabhängige Poisson **unterschätzt Remis** bei moderaten Favoriten → Dixon-Coles-
  Korrektur ist Priorität 1 (struktureller Standard-Fix, kein Overfitting auf 1 Spiel).
- Gastgeber-Bonus +60 ggf. zu hoch für Co-Gastgeber Kanada (Modell 66 % vs. Markt 54 %).
  Beobachten bei den nächsten CAN/MEX/USA-Spielen, noch nicht ändern.
- Tor-Baseline 2,6: bisher 2/3/2 Tore (Ø 2,33) — Stichprobe zu klein, keine Änderung.

## Prozess-Fixes (bereits umgesetzt)
- Snapshots pro Lauf statt pro Tag (Pre-Kickoff-Stände bleiben erhalten).
- Kalibrierung wertet nur Prognosen VOR Anpfiff (Leakage-Schutz).
- Datums-Matching ±1 Tag (Slug = US-Ostküste, football-data.org = UTC; Fix 13.06.).
- Ab jetzt entsteht für jedes Spiel automatisch eine saubere Closing-Line-Prognose →
  dieses Protokoll füllt sich aus [[data_sources|football-data.org]]-Auflösungen.

## Update 13.06. — Dixon-Coles umgesetzt + erste echte Pre-Kickoff-Auflösung

**Dixon-Coles (rho=-0,10)** in `poisson_1x2` UND Monte Carlo (per Importance-Weighting)
eingebaut. Effekt: Remis +2,0–2,6 pp (Kanada-Fall 20,9 %→22,9 %, Richtung Markt 27,6 %).
Tests 13/13 grün, MC↔Analytik unter DC konsistent (±3 pp). Begründung war strukturell
(bekannte Poisson-Schwäche), nicht aus dem Kanada-Spiel gelernt → kein Overfitting.

**USA–Paraguay 4:1** (erste saubere Pre-Kickoff-Auflösung, Prognose 22:33 UTC vor 01:00-Anpfiff):

| Quelle | Prognose USA | Brier | Rang |
|---|---|---|---|
| Whale | ~96 % | **0,001** | 1 |
| Ensemble | 48 % | 0,400 | 2 |
| Kalshi | 47 % | 0,419 | 3 |
| Markt | 47 % | 0,427 | 4 |
| Bücher | 46 % | 0,444 | 5 |
| Modell | ~25 % | 0,858 | 6 |

**Zentrales Learning — Whale ist hochvariant, nicht systematisch gut/schlecht:**
- Kanada–Bosnien: Whale Brier **1,744** (schlechteste Quelle, lag 86 % auf Kanada → Remis).
- USA–Paraguay: Whale Brier **0,001** (beste Quelle, lag ~96 % auf USA → 4:1).
- Über beide gemittelt ~0,87 ≈ Gleichverteilung. Das bestätigt die defensive Dämpfung
  EINDRÜCKLICH: Whale darf nie hoch gewichtet werden, weil es zwischen genial und
  wertlos schwankt. KEINE Gewichtserhöhung, auch wenn USA spektakulär aussah.

**Modell-Schwäche bestätigt:** Bei USA–Paraguay unterschätzte das Elo-Modell den
Gastgeber USA deutlich (25 % vs. Realität klarer Sieg). Gegensatz zu Kanada, wo der
Gastgeber-Bonus eher zu HOCH war. → Gastgeber-Effekt ist team-/gegnerabhängig, nicht
konstant +60. Weiter beobachten (USA, Mexiko, Kanada), noch nicht ändern (n=2).

**Offen für die nächsten Auflösungen** (heute Nacht: Katar–Schweiz, Brasilien–Marokko,
Haiti–Schottland — alle mit sauberen Pre-Kickoff-Ständen): Prüfen, ob Markt/Bücher/Kalshi
konsistent unter ~0,30 Brier landen (gut kalibriert) und ob das Ensemble sie schlägt.

## Update 13.06. (2) — Minimalversion CLV + erweiterte Kennzahlen umgesetzt
Nach Quant-Review umgesetzt: **Log Loss, Hit-Rate, ROI (Referenz-Policy: 1 Einheit auf
Ensemble-Favorit @ Bestquote), CLV** (Opening- vs. Closing-Snapshot) + **model_version**
(m-491f305c). Alles in `calibration.py`, sichtbar in `_closing_loop.md` + Dashboard.
- LogLoss bestätigt Brier-Ranking schärfer: Modell 1,37 (> Zufall 1,099, also überzeugt-falsch),
  Whale 0,028, Ensemble 0,726. Hit-Rate: alle außer Modell trafen den Favoriten (USA).
- ROI/CLV-Quoten noch n=0, weil alte USA-Paraguay-Snapshots keine `odds_1x2` hatten —
  füllt sich ab den Spielen ab 13.06. abends automatisch.
- **CLV wird erst aussagekräftig, wenn der 09:00-Job Tage im Voraus läuft** (aktuell
  Snapshots ~30 min eng → Marktbewegung ≈ Rauschen). Nächster echter Hebel: Backtest-Harness.

## Update 13.06. (3) — Roadmap-Rest umgesetzt + Backtest-Lehren
Umgesetzt: Datenqualitäts-Score+Gate, **Bivariate-Poisson-Engine** (getrennte Angriff/Abwehr,
ersetzt `(w/(1-w))^0.7`), Backtest-Harness, **σ-basierte EV-Grenze**+Liquiditäts-Gate,
Dashboard-Cockpit+Value-Ranking+CSV. 19 Tests grün.

**Backtest-Befund (wichtig, ehrlich):** Reines Within-Tournament-Fitting von Angriff/Abwehr
(`src/model/backtest.py`, 128 WM-Spiele 18/22, 5-fold-CV) **schlägt die Basisraten NICHT**
(LogLoss 1,70 vs. 1,06) — bei nur ~3 Spielen/Team überfittet der Fit massiv. Lehre:
**Elo-Backbone (gepoolte Historie) + stark geshrunkene Angriff/Abwehr ist die richtige
Bauweise** — genau was die Produktions-Engine macht. rho=0 war im Backtest minimal best,
aber im Rauschen; rho=−0,10 bleibt als Struktur-Prior (Literatur, große Datensätze) mit
diesem Caveat. ELO_PER_GOAL ist historisch NICHT backtestbar (kein altes Elo).

**Engine-Kalibrierung:** Neue Engine war zunächst überkonfident (Modell-vs-Markt-Fehler 10,2 %);
`ELO_PER_GOAL=240` (gegen Markt getunt) senkt ihn auf **5,6 %**. Markt bleibt Kalibrier-Proxy.

**Offene „später"-Punkte** (brauchen Daten/Quellen, die wir nicht haben → bewusst nicht erzwungen):
Reliability-Diagramm (n=1 zu wenig), Quotenverlauf-Charts (Snapshots noch eng), xG-Form
(FBref-xG für WM noch leer), Aufstellung/Verletzung ins Modell, Wetter/Höhe/Schiri (neue APIs,
erst nach Zustimmung), korrelationsbewusstes Staking.

## 2026-06-15
- [Beobachtung] Kalshi und Ensemble führen nach n=8 nahezu gleich: Kalshi Brier/RPS/LogLoss 0.6502/0.1928/1.0446, Ensemble 0.6502/0.1930/1.0622; Markt liegt knapp dahinter bei 0.6566/0.1953/1.0568.
- [Beobachtung] Modell bleibt schwach kalibriert: Brier 0.7247, RPS 0.2253, LogLoss 1.1436, Treffer 3/8; Whale ist mit n=4 und Brier-Spannweite 0.0014-1.4648 zu variant fuer hoehere Gewichtung.
- [Hypothese] Der kleine Ensemble-Vorsprung kommt eher aus punktueller Diversifikation als aus robuster Modellueberlegenheit; Markt/Buecher/Kalshi sind stark korreliert, und historische StatsBomb plus 0-Spiele-Form reichen noch nicht fuer verlaessliche Favoriten-Korrekturen.
- [Aktion] `weights_suggestion` nur notieren, nicht anwenden: vorgeschlagen Markt 0.276, Buecher 0.244, Kalshi 0.147, Modell 0.198, Whale 0.135 bei status=data-driven/n=8; abwarten bis n>=15 und Stabilitaet ueber mehrere Tage pruefen.

## 2026-06-16
- [Beobachtung] Nach n=12 fuehrt Kalshi den rollierenden Score: Brier/RPS/LogLoss 0.7376/0.2047/1.1539; Markt und Buecher liegen bei Brier 0.7431, Ensemble faellt auf 0.7729 und Modell auf 0.8317.
- [Beobachtung] Die drei neuen aufgeloesten Spiele vom 15.06. waren Remis; die Ensemble-Favoriten verfehlten alle drei, Referenz-Policy ROI steht bei -57.9 % ueber 11 Bets, CLV bleibt mit +0.93 % bei n=10 nur schwach positiv.
- [Hypothese] Das aktuelle Problem ist Draw-/Favoriten-Kalibrierung plus Whale-Varianz, nicht fehlende Live-Quellen: Elo/Buecher/Kalshi/ESPN live, StatsBomb historisch, Turnierform 0 Spiele; Whale verschlechtert die letzten drei Remis mit Brier 1.892-1.996.
- [Aktion] Keine Gewichte automatisch aendern: `weights_suggestion` data-driven/n=12 empfiehlt Markt 0.201, Buecher 0.202, Kalshi 0.205, Modell 0.303, Whale 0.088; abwarten bis n>=15 und stabile Mehrtages-Tendenz, Whale keinesfalls erhoehen.

## 2026-06-17
- [Beobachtung] Vier neue aufgeloeste Favoritensiege trafen die Ensemble-Headline-Picks: Tages-Brier/RPS/LogLoss fuer diese vier Spiele Ensemble 0.1204/0.0445/0.3248 vs. Markt 0.1280/0.0472/0.3354; Referenz-Policy +1.67 Einheiten, ROI rollierend -57.9% -> -31.3%.
- [Beobachtung] Rollierend fuehrt weiter Kalshi bei n=16: Brier/RPS/LogLoss 0.5854/0.1654/0.9495; Ensemble bleibt trotz gutem Tag hinter Markt/Kalshi mit 0.6098/0.1733/0.9907, Modell 0.6792/0.2072/1.0834, Whale 0.8013/0.2226/2.0079 bei n=11.
- [Hypothese] Der heutige Sprung ist ein Favoriten-Cluster und keine robuste Entwarnung: Whale war in den vier neuen Spielen stark, bleibt aber wegen frueherer Remis-Fehler hochvariant; das Modell trifft Favoriten, ist aber weniger scharf als Markt/Whale bei Norwegen und Oesterreich.
- [Aktion] `weights_suggestion` data-driven/n=16 nur notieren, nicht anwenden: empfohlen Markt 0.195, Buecher 0.195, Kalshi 0.198, Modell 0.307, Whale 0.106; abwarten bis n>=20 und Stabilitaet ueber mehrere Tage, besonders Ensemble-vs.-Markt und Modell-Kalibrierung.

## 2026-06-18

- [Beobachtung] Kalshi fuehrt rollierend bei n=19 mit Brier/RPS/LogLoss 0.541/0.159/0.893; Ensemble bleibt schlechter bei 0.562/0.166/0.928.
- [Beobachtung] Die drei neuen Aufloesungen vom 17.06.2026 trafen alle Ensemble-Picks; Tages-Brier: Whale 0.117, Kalshi 0.305, Ensemble 0.310, Modell 0.522.
- [Hypothese] Die juengsten Favoriten-Treffer verbessern die Tagesbilanz, loesen aber die strukturelle Ensemble-Schwaeche nicht, weil Modell-Brier 0.654 und Whale-LogLoss 1.640 weiter zu hoch sind.
- [Aktion] `weights_suggestion` data-driven/n=19 nur notieren, nicht anwenden; abwarten bis mindestens n>=20-25 und stabile Mehrtages-Tendenz, Parameter-Tuning prior/n=18 unveraendert lassen.

## 2026-06-19

- [Beobachtung] Rollierend fuehrt Kalshi bei n=23 mit Brier/RPS/LogLoss 0.516/0.150/0.862; Ensemble bleibt mit 0.536/0.157/0.892 schlechter als Polymarkt 0.520/0.151/0.866.
- [Beobachtung] Die 4 neuen Aufloesungen liefern Tages-Brier Modell 0.383, Markt 0.397, Kalshi 0.399, Ensemble 0.410, Whale 0.630; Referenz-ROI steigt von -11.7% auf -7.8%, CLV faellt von -0.97% auf -1.32%.
- [Hypothese] Der heutige Modell-Vorsprung ist noch kein stabiles Signal, weil Whale-Remisfehler und die rollierende Ensemble-Unterperformance gegen Markt/Kalshi weiter dominieren.
- [Aktion] `weights_suggestion` data-driven/n=23 nur notieren: 0.189/0.182/0.191/0.318/0.120 fuer Polymarkt/Buchmacher/Kalshi/Modell/Whale; keine Auto-Uebernahme, bis n>=30 und Ensemble-vs.-Markt mehrere Tage stabil positiv ist.

## 2026-06-22

- [Beobachtung] Kalshi fuehrt rollierend bei n=34 mit Brier/RPS/LogLoss 0.495/0.147/0.833; Ensemble liegt bei 0.505/0.151/0.849 und damit +0.008 Brier hinter Polymarkt.
- [Beobachtung] Referenz-Policy bleibt negativ: 32 Wetten, 62% Trefferquote, ROI -1.3%, CLV -0.49%; Whale bleibt hochvariant mit Brier-Spannweite 0.000-1.996 ueber 29 Spiele.
- [Hypothese] Das vorgeschlagene hoehere Modellgewicht 0.341 ist noch nicht robust genug, weil die Modellkalibrierung Brier 0.558 hat und das Ensemble den Markt weiterhin nicht schlaegt.
- [Aktion] `weights_suggestion` nur notieren: 0.177/0.174/0.178/0.341/0.130 fuer Polymarkt/Buchmacher/Kalshi/Modell/Whale; keine Auto-Uebernahme bis Ensemble-vs.-Markt mehrere Tage positiv ist.

## 2026-06-25

- [Beobachtung] Rollierend fuehrt Kalshi bei n=47 mit Brier/RPS/LogLoss 0.461/0.144/0.789; Ensemble liegt mit 0.468/0.148/0.801 weiter hinter Polymarkt 0.464/0.145/0.793.
- [Beobachtung] Seit 24.06. kamen 5 Aufloesungen dazu: Ensemble 4/5 richtig, Tages-Brier ca. 0.349; groesster Fehler RSA-Korea mit Ensemble-Brier 1.203 und Whale-Brier 1.945.
- [Hypothese] Das Ensemble profitiert kurzfristig von Favoritenclustern, aber Modell- und Whale-Varianz verhindern noch robuste Markt-Outperformance; CLV +0.01% bei n=40 stuetzt keinen klaren Preis-Edge.
- [Aktion] `weights_suggestion` data-driven/n=47 nur notieren: 0.168/0.163/0.169/0.343/0.157 fuer Polymarkt/Buchmacher/Kalshi/Modell/Whale; keine Auto-Uebernahme bis Ensemble-vs.-Markt mehrtaegig positiv ist.

## 2026-06-27

- [Beobachtung] Rollierend fuehrt Kalshi bei n=58 mit Brier/RPS/LogLoss 0.455/0.144/0.779; Polymarkt liegt praktisch gleichauf bei 0.456/0.145/0.782, Ensemble bleibt bei 0.462/0.148/0.792 dahinter.
- [Beobachtung] Seit 25.06. kamen 11 Aufloesungen hinzu; Tages-Brier ca. Buchmacher 0.419, Polymarkt 0.424, Kalshi 0.426, Ensemble 0.437, Modell 0.494, Whale 0.612.
- [Hypothese] Die ROI-Verbesserung auf +11.0% kommt eher aus Favoriten-/Ergebnisclustern als aus robuster Wahrscheinlichkeitskalibrierung, weil das Ensemble den Markt bei Brier/RPS/LogLoss weiter nicht schlaegt.
- [Aktion] `weights_suggestion` data-driven/n=58 nur notieren: 0.169/0.166/0.170/0.355/0.141 fuer Polymarkt/Buchmacher/Kalshi/Modell/Whale; keine Auto-Uebernahme bis Ensemble-vs.-Markt mehrtaegig positiv ist und Modell-Brier klar unter Marktblock-Niveau faellt.

## 2026-06-28

- [Beobachtung] Kalshi fuehrt rollierend bei n=63 mit Brier/RPS/LogLoss 0.4458/0.1389/0.7672; Polymarkt liegt mit 0.4470/0.1391/0.7696 praktisch gleichauf, Ensemble bleibt bei 0.4518/0.1422/0.7778 dahinter.
- [Beobachtung] Die 5 neuen Aufloesungen liefern Ensemble 4/5 Treffer und Tages-Brier ca. 0.329; Referenz-Policy steigt auf 60 Wetten, 70.0% Trefferquote, ROI +12.55%, CLV +0.69% bei beat-close-rate 47.06%.
- [Hypothese] Die kurzfristige ROI- und Tages-Brier-Verbesserung ist noch kein stabiler Preis-Edge, weil das Ensemble rollierend Markt/Kalshi nicht schlaegt und CLV mit 47.06% beat-close-rate keinen klaren Marktbewegungsbeleg liefert.
- [Aktion] `weights_suggestion` data-driven/n=63 nur notieren: 0.168/0.165/0.168/0.359/0.140 fuer Polymarkt/Buchmacher/Kalshi/Modell/Whale; keine Auto-Uebernahme bis Ensemble-vs.-Markt mehrere Tage positiv bleibt und Modell-Brier klar unter Marktblock-Niveau faellt.

## 2026-06-30

- [Beobachtung] Kalshi fuehrt rollierend bei n=63 mit Brier/RPS/LogLoss 0.446/0.139/0.767; Ensemble liegt bei n=67 mit 0.465/0.152/0.801 hinter Polymarkt 0.462/0.150/0.797.
- [Beobachtung] Die 4 neuen Aufloesungen liefern Tages-Brier Modell 0.578, Ensemble 0.671, Buchmacher 0.688, Polymarkt 0.696, Whale 0.873; ROI faellt von +12.55% auf +10.9%, CLV von +0.69% auf +0.63%.
- [Hypothese] Das erhoehte Modellgewicht wird durch den Mini-Tag gestuetzt, ist aber noch nicht robust, weil das Ensemble rollierend den Marktblock nicht schlaegt und Whale-Upsets weiter grosse Fehler erzeugen.
- [Aktion] `weights_suggestion` data-driven/n=67 nur notieren: 0.165/0.163/0.175/0.370/0.128 fuer Polymarkt/Buchmacher/Kalshi/Modell/Whale; keine Auto-Uebernahme bis Ensemble-vs.-Markt mehrere Tage positiv ist und CLV klar >1% bei n>=60 liegt.

## 2026-07-01

- [Beobachtung] kalshi fuehrt rollierend bei n=70 mit Brier/RPS/LogLoss 0.4458/0.1389/0.7672; Ensemble liegt bei 0.457/0.1502/0.7905.
- [Beobachtung] Daily verarbeitete 6 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.163, books 0.161, kalshi 0.170, model 0.370, whale 0.137); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-07-02

- [Beobachtung] 2026-07-02: Ensemble verbessert sich von Brier 0,457/n=70 auf 0,451/n=72 und liegt minimal vor Polymarkt 0,452/n=72, aber weiter hinter Kalshi 0,446/n=63.
- [Beobachtung] Die 2 neuen Aufloesungen BEL-SEN 3:2 und USA-BIH 2:0 wurden beide vom Ensemble getroffen; Tages-Brier Ensemble 0,373 und 0,117 vs. Polymarkt 0,450 und 0,138.
- [Hypothese] Der neue Ensemble-Vorsprung ist noch ein Mini-Cluster-Signal, weil RPS gegen Polymarkt leicht schlechter bleibt (0,149 vs. 0,148) und CLV nur +0,64% bei 48% Beat-Close-Rate erreicht.
- [Aktion] Gewichte nur notieren: 0,162/0,158/0,168/0,369/0,143 fuer Polymarkt/Buchmacher/Kalshi/Modell/Whale; keine Uebernahme bis Ensemble-vs.-Markt mehrtaegig positiv bleibt und CLV >1% bei n>=60 liegt.

## 2026-07-03

- [Beobachtung] Ensemble verbessert sich von Brier 0.451/n=72 auf 0.4408/n=75 und liegt nun knapp vor Polymarkt 0.4443/n=75; Kalshi bleibt bei RPS/LogLoss mit 0.139/0.767 auf n=63 sehr stark.
- [Beobachtung] Die 3 neuen Aufloesungen wurden vom Ensemble sauber verarbeitet: Brier 0.276, 0.070 und 0.232; rollierende Referenz-Policy steht bei 71 Wetten, 72% Trefferquote, ROI +18.6%, CLV +0.77% bei n=59.
- [Hypothese] Der Ensemble-Vorsprung ist ein belastbareres Signal als am 02.07., aber noch favoritencluster-getrieben; Whale-Treffer verbessern den Tages-Brier, ohne die hohe Whale-Varianz 0.000-1.998/n=70 zu entkraeften.
- [Aktion] Gewichte nur notieren: Polymarkt 0.160, Buchmacher 0.157, Kalshi 0.162, Modell 0.367, Whale 0.153; keine Auto-Uebernahme bis Ensemble-vs.-Markt mehrere Tage positiv bleibt und CLV >+1.0% bei n>=60 liegt.

## 2026-07-04

- [Beobachtung] ensemble fuehrt rollierend bei n=77 mit Brier/RPS/LogLoss 0.4375/0.1451/0.764; Ensemble liegt bei 0.4375/0.1451/0.764.
- [Beobachtung] Daily verarbeitete 4 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.159, books 0.156, kalshi 0.160, model 0.366, whale 0.158); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-07-05

- [Beobachtung] Ensemble verbessert sich im Snapshotvergleich von Brier/LogLoss/RPS 0.4352/0.7610/0.1445 bei n=78 auf 0.4302/0.7536/0.1429 bei n=79.
- [Beobachtung] Referenz-Policy bleibt stabil: 75 Bets, ROI +21.5%, CLV +0.95% bei n=62, Beat-Close-Rate 48.4%; aktuelle Value-Bets 0 und Gesamtstake 0.0%.
- [Hypothese] Der Ensemble-Vorsprung gegen Polymarkt ist ein echtes, aber noch kleines Signal; Whale-Treffer helfen kurzfristig, bleiben wegen Brier-Spannweite 0.000-1.998 bei n=74 nicht verlässlich.
- [Aktion] Gewichte nur notieren: 0.159/0.156/0.157/0.363/0.165 für Polymarkt/Buchmacher/Kalshi/Modell/Whale; keine Übernahme bis Ensemble-vs.-Markt und CLV über mehrere Tage stabil bleiben.

## 2026-07-06

- [Beobachtung] Ensemble liegt rollierend bei n=81 knapp vor Polymarkt: Brier 0.440 vs. 0.444, LogLoss 0.768 vs. 0.774; RPS ist mit 0.149 vs. 0.149 praktisch gleich.
- [Beobachtung] Die zwei neuen Auflösungen verschlechtern das Ensemble von Brier 0.430/n=79 auf 0.440/n=81; Brasilien-Norwegen war der Hauptschaden mit Ensemble-Brier 1.129 und Whale-Brier 1.867.
- [Hypothese] Der Ensemble-Vorsprung ist real, aber fragil: Modell-Diversifikation hilft bei Mexiko-England (Modell-Brier 0.448 bester Wert), während Whale wegen LogLoss 1.274/n=76 weiter kein höheres Vertrauen verdient.
- [Aktion] Gewichte nur notieren, nicht übernehmen: Empfehlung 0.158/0.156/0.161/0.365/0.161 für Polymarkt/Buchmacher/Kalshi/Modell/Whale; abwarten bis CLV >1.0% bei Beat-Close-Rate >50% und Ensemble-vs.-Markt mehrere Tage stabil bleibt.

## 2026-07-08

- [Beobachtung] Ensemble liegt rollierend bei n=85 knapp vor Polymarkt: Brier 0,441 vs. 0,446, RPS 0,151 vs. 0,152, LogLoss 0,770 vs. 0,777.
- [Beobachtung] Whale bleibt die riskanteste Quelle: Brier 0,513, RPS 0,189, LogLoss 1,263 bei n=80 und Spannweite 0,000-1,998; Schweiz-Kolumbien lieferte erneut Whale-Brier 1,771.
- [Hypothese] Der Ensemble-Vorsprung ist ein echtes, aber kleines Diversifikationssignal; ohne CLV >1,0% und Beat-Close-Rate >50% ist der ROI +23,4% noch kein belastbarer Preis-Edge.
- [Aktion] Gewichte nur notieren, nicht uebernehmen: 0,156/0,153/0,159/0,368/0,163 fuer Polymarkt/Buchmacher/Kalshi/Modell/Whale; abwarten bis Ensemble-vs.-Markt und CLV mehrere Tage stabil positiv bleiben.

## 2026-07-09

- [Beobachtung] 2026-07-09 brachte 2 verarbeitete Pre-Match-Spiele, 0 Fehler und 0 neue Aufloesungen; Kalibrierung bleibt bei n=85 mit Ensemble Brier/RPS/LogLoss 0,441/0,151/0,770.
- [Beobachtung] Ensemble schlaegt Polymarkt knapp mit Brier 0,441 vs. 0,446 und LogLoss 0,770 vs. 0,777, aber CLV bleibt nur +0,89% bei n=67 und Beat-Close-Rate 49%.
- [Hypothese] Der Ensemble-Vorsprung ist ein kleines Diversifikationssignal, aber noch kein belastbarer Preis-Edge, weil Kalshi in RPS/LogLoss fuehrt und Whale mit Brier-Spannweite 0,000-1,998 hochvariant bleibt.
- [Aktion] `weights_suggestion` data-driven/n=85 nur notieren: 0,156/0,153/0,159/0,368/0,163 fuer Polymarkt/Buchmacher/Kalshi/Modell/Whale; keine automatische Uebernahme bis CLV >1,0% und Ensemble-vs.-Markt mehrere Tage stabil positiv sind.

## 2026-07-10

- [Beobachtung] 2026-07-10: Ensemble fuehrt rollierend nach Brier/LogLoss mit 0.438/0.766 bei n=86; Kalshi fuehrt RPS mit 0.139 bei n=63.
- [Beobachtung] Frankreich-Marokko 2:0 war ein neuer Ensemble-Treffer mit Brier 0.179 vs. Polymarkt 0.225 und Buchmacher 0.230; Whale traf extrem mit Brier 0.015, bleibt aber bei Spannweite 0.000-1.998/n=81 hochvariant.
- [Hypothese] Der Ensemble-Vorsprung ist inzwischen mehr als ein Einzelspiel-Signal, aber noch kein belastbarer Pricing-Edge, weil CLV nur +0.87% bei n=68 und Beat-Close-Rate 50% erreicht.
- [Aktion] Gewichte nur notieren: 0.156/0.153/0.158/0.368/0.166 fuer Polymarkt/Buchmacher/Kalshi/Modell/Whale; keine Auto-Uebernahme, bis CLV >1.0% und Ensemble-vs.-Markt mehrere Tage stabil positiv bleiben.

## 2026-07-14

- [Beobachtung] 0 neue Auflösungen; Ensemble unverändert bei Brier/RPS/LogLoss 0,431/0,148/0,757 über n=89.
- [Beobachtung] 85 Referenzwetten liefern +25,9% ROI, aber nur +0,85% CLV über n=71 und 51% Beat-Close-Rate.
- [Hypothese] Der Brier-Vorsprung von 0,007 gegenüber Polymarkt ist stabil, belegt bei CLV <1,0% aber noch keinen robusten Pricing-Edge.
- [Aktion] Empfehlung 0,154/0,152/0,154/0,368/0,173 nur notieren; 0 Gewichte ändern und Whale wegen Spannweite 0,000–1,998 nicht erhöhen.

## 2026-07-15

- [Beobachtung] 1 neue Auflösung erhöhte Ensemble-Brier 0,431→0,435 und RPS 0,148→0,150 bei n=89→90.
- [Beobachtung] Referenz-ROI fiel +25,9%→+24,4% bei 85→86 Wetten; CLV fiel +0,85%→+0,72% bei n=71→72.
- [Hypothese] Der Brier-Vorsprung von 0,007 gegenüber Polymarkt ist bei nur +0,72% CLV noch kein robuster Pricing-Edge.
- [Aktion] Empfehlung 0,154/0,151/0,155/0,370/0,170 nur notieren; 0 Parameter ändern und Whale wegen der Brier-Spannweite 0,000–1,998 nicht erhöhen.

## 2026-07-16

- [Beobachtung] ensemble fuehrt rollierend bei n=91 mit Brier/RPS/LogLoss 0.4375/0.1522/0.7661; Ensemble liegt bei 0.4375/0.1522/0.7661.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.156, model 0.371, whale 0.170); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-07-17

- [Beobachtung] 1 Spiel verarbeitet, 0 Fehler, 0 neue Auflösungen; Kalibrierung n=91, Value-Bets 0 und Gesamtstake 0,0 %.
- [Beobachtung] Ensemble schlägt Polymarkt mit Brier 0,438 vs. 0,445; CLV beträgt +0,71 % bei n=73 und Beat-Close 52 %.
- [Hypothese] Der Ensemble-Vorsprung ist ein Diversifikationssignal, aber noch kein robuster Preis-Edge; Whale bleibt bei Brier 0,508 und LogLoss 1,227 über n=86 zu variant.
- [Aktion] Gewichte 0,153/0,150/0,156/0,371/0,170 nur notieren; 0 automatische Änderungen, bis CLV klar über 1,0 % und die Mehrtagestendenz stabil bleibt.

## 2026-07-19

- [Beobachtung] Ensemble Brier/RPS/LogLoss 0,443/0,155/0,774 bei n=92 schlägt Polymarkt 0,450/0,156/0,783; Kalshi führt RPS/LogLoss mit 0,139/0,767 bei n=63.
- [Beobachtung] Frankreich–England 4:6 ergab Brier 0,959 Ensemble, 0,680 Modell und 1,966 Whale; ROI +21,6 % bei 88 Wetten, CLV +0,75 % bei n=74.
- [Hypothese] Der Ensemble-Vorsprung ist ein kleines Diversifikationssignal, aber CLV +0,75 % und Beat-Close 51 % belegen noch keinen robusten Pricing-Edge.
- [Aktion] Gewichte 0,154/0,151/0,158/0,376/0,161 nur notieren und 0 Parameter ändern; Whale wegen LogLoss 1,269 und Spannweite 0,000–1,998 bei n=87 nicht erhöhen.

## 2026-07-20

- [Beobachtung] ensemble fuehrt rollierend bei n=0 mit Brier/RPS/LogLoss None/None/None; Ensemble liegt bei None/None/None.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.300, books 0.250, kalshi 0.100, model 0.200, whale 0.150); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-07-21

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-07-22

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-07-23

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-07-24

- [Beobachtung] 0 Spiele geladen, 0 Fehler und 0 neue Auflösungen; Kalibrierung unverändert bei n=93.
- [Beobachtung] Ensemble-Brier 0,444 schlägt Polymarkt 0,450 um 0,006; Kalshi führt beim RPS mit 0,139 bei n=63.
- [Hypothese] ROI +22,9 % bei 89 Wetten ist mit CLV +0,74 % bei n=75 und Beat-Close 52 % noch kein robuster Preisvorteil.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 nur vormerken, 0 Konfigurationswerte ändern und Whale bei Brier-Spannweite 0,000–1,998 nicht erhöhen.

## 2026-07-25

- [Beobachtung] 0 Spiele geladen, 0 Fehler und 0 neue Auflösungen; die Kalibrierung bleibt bei n=93 unverändert.
- [Beobachtung] Ensemble-Brier 0,444 schlägt Polymarkt 0,450 um 0,006, während Kalshi beim RPS mit 0,139 gegenüber 0,156 führt.
- [Hypothese] ROI +22,9 % bei 89 Wetten ist mit CLV +0,74 % bei n=75 und 52 % Beat-Close noch kein robuster Pricing-Edge.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 nur notieren, 0 Konfigurationswerte ändern und Whale bei Brier-Spannweite 0,000–1,998 nicht erhöhen.

## 2026-07-26

- [Beobachtung] 0 Spiele geladen, 0 Fehler und 0 neue Auflösungen; Kalibrierung unverändert bei n=93, FBref stale.
- [Beobachtung] Ensemble-Brier 0,444 schlägt Polymarkt 0,450 um 0,006; Kalshi führt RPS/LogLoss mit 0,139/0,767 bei n=63.
- [Hypothese] ROI +22,9 % bei 89 Wetten ist angesichts CLV +0,74 % bei n=75 und 52 % Beat-Close noch kein robuster Pricing-Edge.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 nur dokumentieren, 0 Konfigurationswerte ändern und Whale wegen der Brier-Spannweite 0,000–1,998 nicht erhöhen.

## 2026-07-27

- [Beobachtung] 0 Spiele geladen, 0 Fehler und 0 neue Auflösungen; Kalibrierung unverändert bei n=93, Laufdauer 19,7 s und FBref stale.
- [Beobachtung] Ensemble schlägt Polymarkt bei Brier/RPS/LogLoss mit 0,444/0,156/0,775 gegen 0,450/0,157/0,784; Kalshi erreicht 0,446/0,139/0,767 bei n=63.
- [Hypothese] ROI +22,9 % bei 89 Wetten ist mit CLV +0,74 % bei n=75 und 52 % Beat-Close noch kein robuster Pricing-Edge; Whale bleibt bei Brier 0,527 und Spannweite 0,000–1,998 hochvariant.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 nur vormerken, 0 Konfigurationswerte ändern und ELO_PER_GOAL 180 statt 240 bei `adoption_ready=false` nicht übernehmen.

## 2026-07-28

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-07-29

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-07-30

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-07-31

- [Beobachtung] Ensemble erreicht Brier/RPS/LogLoss 0,444/0,156/0,775 bei n=93; Kalshi erreicht 0,446/0,139/0,767 bei n=63.
- [Beobachtung] Der Tageslauf verarbeitete 0 Spiele in 8,8 s bei 0 Matchfehlern; FBref ist stale und der Lauf degradiert.
- [Hypothese] Der Brier-Vorsprung von 0,006 gegenüber Polymarkt ist klein; ROI +22,9 % bei 89 Wetten wird durch CLV +0,74 % bei n=75 und 52 % Beat-Close nicht stark bestätigt.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 dokumentieren, 0 Konfigurationswerte ändern und Whale bei Brier 0,527 sowie Spannweite 0,000–1,998 defensiv halten.

## 2026-08-03

- [Beobachtung] Ensemble-Brier 0,444 schlägt Polymarkt 0,450 um 0,006 bei jeweils n=93.
- [Beobachtung] Kalshi führt RPS/LogLoss mit 0,139/0,767 bei n=63; Whale liegt bei 0,202/1,265 und einer Brier-Spannweite von 0,000–1,998 bei n=88.
- [Hypothese] ROI +22,9 % über 89 Wetten ist bei CLV +0,74 % über n=75 und 52 % Beat-Close noch kein robuster Pricing-Edge.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 dokumentieren, aber 0 Konfigurationswerte ändern; zunächst neue Auflösungen und eine stabilere CLV-Mehrtagestendenz abwarten.

## 2026-08-04

- [Beobachtung] Am 2026-08-04 wurden 0 Spiele bei 0 Fehlern und 0 neuen Auflösungen verarbeitet; Ensemble-Brier bleibt 0,4441 über n=93.
- [Beobachtung] Ensemble schlägt Polymarkt mit Brier/RPS/LogLoss 0,444/0,156/0,775 gegen 0,450/0,157/0,784; ROI +22,9 % über 89 Wetten, CLV aber nur +0,74 % über n=75.
- [Hypothese] Der kleine Ensemble-Vorsprung ist ein bestehendes Diversifikationssignal, aber ohne neue Auflösungen und bei 52 % Beat-Close kein zusätzlicher Beleg für einen robusten Pricing-Edge.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 nur dokumentieren, 0 Konfigurationswerte ändern und Whale bei Brier 0,5275 sowie Spannweite 0,000–1,998 defensiv halten.

## 2026-08-06

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-08-07

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-08-08

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-08-09

- [Beobachtung] 0 neue Auflösungen; Ensemble bleibt bei Brier/RPS/LogLoss 0,444/0,156/0,775 über n=93 und schlägt Polymarkt 0,450/0,157/0,784.
- [Beobachtung] Kalshi führt RPS/LogLoss mit 0,139/0,767 bei n=63; Whale ist mit 0,527/0,202/1,265 bei n=88 und Brier-Spannweite 0,000–1,998 am schwächsten.
- [Hypothese] ROI +22,9 % bei 89 Wetten ist angesichts CLV +0,74 % bei n=75 und 52 % Beat-Close noch kein robuster Pricing-Edge.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 nur dokumentieren, 0 Konfigurationswerte ändern und Whale bei höchstens 0,150 halten.

## 2026-08-11

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-08-12

- [Beobachtung] 0 Spiele, 0 Fehler und 0 neue Auflösungen in 18,1 s; FBref war über 20 h alt.
- [Beobachtung] Ensemble schlägt Polymarkt beim Brier mit 0,444 gegenüber 0,450 über jeweils n=93.
- [Hypothese] ROI +22,9 % bei 89 Wetten ist mit CLV +0,74 % bei n=75 und 52 % Beat-Close noch kein robuster Edge.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 dokumentieren, aber 0 Konfigurationswerte ändern und neue Auflösungen abwarten.

## 2026-08-13

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-08-14

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-08-15

- [Beobachtung] Ensemble erreicht Brier/RPS/LogLoss 0,444/0,156/0,775 bei n=93 und schlägt Polymarkt mit 0,450/0,157/0,784.
- [Beobachtung] Der Lauf verarbeitete 0 Spiele mit 0 Fehlern in 15,7 s; Whale bleibt bei 0,527/0,202/1,265 über n=88.
- [Hypothese] ROI +22,9 % bei 89 Wetten ist mit CLV +0,74 % bei n=75 und 52 % Beat-Close noch kein robuster Preis-Edge.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 dokumentieren, aber 0 Konfigurationswerte ändern und neue Auflösungen abwarten.

## 2026-08-16

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-08-17

- [Beobachtung] Ensemble erreicht Brier/RPS/LogLoss 0,444/0,156/0,775 bei n=93 und schlägt Polymarkt mit 0,450/0,157/0,784.
- [Beobachtung] Der Lauf verarbeitete 0 Spiele bei 0 Fehlern in 32,1 s; Whale bleibt bei 0,527/0,202/1,265 über n=88 und einer Brier-Spannweite von 0,000–1,998.
- [Hypothese] ROI +22,9 % bei 89 Wetten ist mit CLV +0,74 % bei n=75 und 52 % Beat-Close noch kein robuster Pricing-Edge.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 nur dokumentieren, 0 Konfigurationswerte ändern, Whale höchstens bei 0,150 halten und neue Auflösungen abwarten.

## 2026-08-24

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-08-25

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-08-26

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-08-27

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-08-28

- [Beobachtung] Ensemble erreicht Brier/RPS/LogLoss 0,444/0,156/0,775 bei n=93 und schlägt Polymarkt mit 0,450/0,157/0,784.
- [Beobachtung] Der Lauf lud 0 Spiele bei 0 Fehlern; ROI bleibt +22,9 % über 89 Wetten, CLV +0,74 % und Beat-Close 52 % bei n=75.
- [Hypothese] Der Brier-Vorsprung von 0,006 ist im bisherigen Sample vorhanden, ohne neue Auflösungen heute aber nicht zusätzlich bestätigt; Whale bleibt bei Brier 0,527 und n=88 zu instabil.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 und ELO_PER_GOAL 180 nur dokumentieren, 0 Konfigurationswerte ändern und Whale höchstens bei 0,150 halten.

## 2026-08-29

- [Beobachtung] 0 Spiele, 0 Fehler und 0 neue Auflösungen; n_resolved=93, Laufdauer 19,5 s und FBref stale.
- [Beobachtung] Ensemble 0,444/0,156/0,775 schlägt Polymarkt 0,450/0,157/0,784; ROI +22,9 % bei 89 Wetten, CLV +0,74 % bei n=75.
- [Hypothese] Der Brier-Vorsprung von 0,006 ist ein bestehendes Diversifikationssignal, aber 0 neue Auflösungen liefern keine zusätzliche Evidenz; Whale bleibt bei Brier 0,527 und Spannweite 0,000–1,998 zu variant.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 sowie ELO_PER_GOAL 180 nur dokumentieren, 0 Konfigurationswerte ändern und Whale nicht über aktuell 0,150 erhöhen.

## 2026-08-30

- [Beobachtung] 0 Spiele, 0 Match-Fehler und 0 neue Auflösungen; n_resolved=93 und Laufdauer 17,6 s.
- [Beobachtung] Ensemble-Brier 0,444 schlägt Polymarkt 0,450 um 0,006; Kalshi-RPS 0,139 basiert auf n=63.
- [Hypothese] ROI +22,9 % bei 89 Wetten ist mit CLV +0,74 % und 52 % Beat-Close bei n=75 noch kein robuster Preisvorteil.
- [Aktion] Gewichte 0,153/0,150/0,158/0,376/0,162 dokumentieren, 0 Konfigurationswerte ändern und Whale höchstens bei 0,150 halten.

## 2026-08-31

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-01

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-02

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-03

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-04

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-05

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-06

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-07

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-08

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-09

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-10

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-11

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-13

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-14

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-15

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-16

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-17

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-18

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-19

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-20

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-21

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-22

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-23

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-24

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-25

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-26

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-27

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-28

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-29

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-09-30

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-01

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-03

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-04

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-05

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-06

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-07

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-08

- [Beobachtung] ensemble fuehrt rollierend bei n=0 mit Brier/RPS/LogLoss None/None/None; Ensemble liegt bei None/None/None.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.300, books 0.250, kalshi 0.100, model 0.200, whale 0.150); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-09

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-10

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-11

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-12

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-13

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-14

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-15

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-16

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-17

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-18

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-19

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-20

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-21

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-22

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-23

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-24

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-25

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-26

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-27

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-28

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-10-29

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-01

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-02

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-03

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-04

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-06

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-07

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-08

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-09

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-11

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-12

- [Beobachtung] ensemble fuehrt rollierend bei n=0 mit Brier/RPS/LogLoss None/None/None; Ensemble liegt bei None/None/None.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.300, books 0.250, kalshi 0.100, model 0.200, whale 0.150); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-13

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-14

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-15

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-16

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-17

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-18

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-19

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-20

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-21

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-22

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-23

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-24

- [Beobachtung] ensemble fuehrt rollierend bei n=0 mit Brier/RPS/LogLoss None/None/None; Ensemble liegt bei None/None/None.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.300, books 0.250, kalshi 0.100, model 0.200, whale 0.150); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-25

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-26

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-27

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-28

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-29

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-11-30

- [Beobachtung] ensemble fuehrt rollierend bei n=0 mit Brier/RPS/LogLoss None/None/None; Ensemble liegt bei None/None/None.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.300, books 0.250, kalshi 0.100, model 0.200, whale 0.150); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-01

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-02

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-03

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-04

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-05

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-06

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-07

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-08

- [Beobachtung] ensemble fuehrt rollierend bei n=0 mit Brier/RPS/LogLoss None/None/None; Ensemble liegt bei None/None/None.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.300, books 0.250, kalshi 0.100, model 0.200, whale 0.150); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-09

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-10

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-11

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-12

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-13

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-14

- [Beobachtung] ensemble fuehrt rollierend bei n=0 mit Brier/RPS/LogLoss None/None/None; Ensemble liegt bei None/None/None.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.300, books 0.250, kalshi 0.100, model 0.200, whale 0.150); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-16

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-17

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-18

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-19

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-20

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-22

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-23

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-24

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-25

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-26

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-27

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-28

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-29

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-30

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2026-12-31

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2027-01-01

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

## 2027-01-02

- [Beobachtung] ensemble fuehrt rollierend bei n=93 mit Brier/RPS/LogLoss 0.4441/0.1563/0.7752; Ensemble liegt bei 0.4441/0.1563/0.7752.
- [Beobachtung] Daily verarbeitete 0 Spiele mit 0 Fehlern; Value-Bets 0, Gesamtstake 0.0%, FBref-Status stale.
- [Hypothese] ROI +0.00% und CLV +0.00% sind noch kein stabiler Preis-Edge, solange Modell und Whale schlechter kalibriert sind als der Marktblock.
- [Aktion] `weights_suggestion` nur notieren (market 0.153, books 0.150, kalshi 0.158, model 0.376, whale 0.162); keine Auto-Uebernahme von Modell-, Gewichts- oder Staking-Parametern.

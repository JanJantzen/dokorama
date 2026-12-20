# ROBERT_IMPORT.md – Gedächtnis für den Foto-Import aus Roberts Büchlein

> Diese Datei ist das Gedächtnis für Claude beim Transkribieren von Roberts handgeschriebenen
> Spielabenden in das Dokorama-Import-JSON-Format.
> Sie wird zu Beginn jedes Import-Chats gelesen und nach jedem Abend aktualisiert.
> Letzte Aktualisierung: 21. Dezember 2026 – elfter Abend (21.1.2026, 17 Spiele/4 Runden, So/Da/Ja/Ro, seats 1–4, bei Dani) erstmals DIREKT VOM FOTO des Büchleins gelesen (ohne Excel-Zwischenschritt). Endstand So 10 / Da −18 / Ja −2 / Ro 10, alle Checks sauber, per Supabase-SQL importiert (`import_260121.json`). Neue Learnings: Spaltenkopf „Ru" = Ro; letzte Zeile 3↔8 (Da −13→−18, nur so Nullsumme); ein „C" in der Sp-Spalte kann wie ein Schnörkel der Zahl aussehen (R1S4 übersehen, Jan korrigierte); Wert 1 + C ohne SP = gespaltener Arsch (Range 120–120); bei unklärbarer Feigheit (niemand erinnert sich) wie geschrieben als Feigheit erfassen, keine Absage erfinden. Details in Abschnitt 8/9.
>
> Vorherige Aktualisierung: 29. Juni 2026 – zehnter Abend (7.1.2026, 15 Spiele/3 Runden, 4 Spieler:innen
> Ja/Ka/So/Da, seats 1–4) vollständig abgeschlossen, JSON erstellt (`dokorama_import_2026-01-07.json`).
> Endstand Ja 35 / Ka 7 / So −3 / Da −39 (Summe 0), alle drei Checks (A Endstand, B Spielwert,
> C Feigheit) sauber, zusätzlich JSON→Endstand als vierter Gegencheck. Wichtigste neue Learnings dieses
> Abends: **Reiter-Tippfehler in der JAHRESZAHL (220107 statt 260107):** Das Reiter-Format ist JJMMTT,
> aber Robert kann sich in der Jahres-Stelle vertippen – Tag/Monat (07.01.) stimmten, nur „22" statt „26".
> Anders als beim 18.3.-Learning („Reiter schlägt Mund") war hier die mündliche Angabe (Jan: 7.1.26) korrekt
> und der Reiter falsch. **Regel-Verfeinerung: Stimmen Tag+Monat des Reiters mit der mündlichen Angabe
> überein und nur das Jahr weicht ab UND alle anderen Reiter der Datei sind aus demselben Jahr wie die
> mündliche Angabe, ist es ein Robert-Jahres-Tippfehler – mit Jan bestätigen, dann mündliches Jahr nehmen.**
> NICHT blind den Reiter nehmen (sonst landet ein 2026er Abend fälschlich in 2022). **Führende Ziffer 2↔3
> verlesbar (21↔31):** Klassischer gegengleicher Nullsummen-Bruch −10/+10 über R3·S3/R3·S4; Jans Stand 21
> war in Wahrheit 31. Anker-Methode (Jan-Stand R3·S2=36 + Endstand 35) erzwingt 31 eindeutig, beide Zeilen
> gehen auf, Endstand unberührt (reiner Lesefehler im gegengleichen Paar, keine Rückfrage). Reiht sich in
> 1↔2 (18.3.) ein – führende Ziffern sind generell die anfälligste Stelle. **Ungerader Wert bei Verdopplung
> war diesmal KEIN fehlender Doppelkopf, sondern ein ZUVIEL gelesener Sonderpunkt (R1·S2):** Sp 9, Re ang +
> sichtbares „K" (Karlchen) bei Sophia + Fuchs ergäbe 8 und bräuchte scheinbar einen Doppelkopf auf 9 (wie
> 4.3./28.1.). Tatsächlich war das „K" gar nicht da (Jan: Sophia hat kein Karlchen gemacht) → ohne Karlchen
> ist nur Jans Fuchs (+1) der einzige SP, und (Gew+K90g+K90a+K60g=4)×2 +Fuchs = 9 geht parität-sauber auf.
> **Lehre: „ungerader Wert + Verdopplung" kann auch heißen, dass ein sichtbarer SP zu VIEL ist (Robert-
> Schreibfehler), nicht nur dass einer fehlt – beide Richtungen prüfen, immer nachfragen statt Doppelkopf
> zu erfinden.** **Echte Mehrdeutigkeit korrekt als Rückfrage behandelt (R2·S1):** Hochzeit, Wert 3 mit
> Karlchen-Abzug ging mit ODER ohne Re-Ansage auf (ohne = K30-Feigheit; mit = (Gew+K90)×2 −1, feigheitsfrei).
> Beide Lesarten denselben Wert → NICHT die feigheitsfreie Variante eigenmächtig wählen (Forcing-Verbot),
> sondern gefragt – Jan bestätigte Jans Re-Ansage. Frühere Learnings (28.1.): **Ein Ansage-Kürzel (R) kann in der Excel um EINE Zeile verrutscht sein und dadurch zwei
> Spiele gleichzeitig kaputtmachen** – das fälschlich obenstehende Spiel wird mit Ansage unlösbar
> (gerader Wert wird ungerade-erzwungen), das untenstehende fehlt die nötige Verdopplung. Leitsignal:
> Ein „R" in einer Zeile, deren Wert mit Re mathematisch unmöglich ist (R2S2: Re ⇒ min 3, aber Sp 2),
> PLUS eine Nachbarzeile, die nur mit Ansage aufginge. NICHT vorschnell „Armut statt Re" (A↔R) deuten –
> das war hier der Notnagel, der den Wert zufällig auch traf; die wahre Lösung war Jans Korrektur „R
> gehört eine Zeile tiefer" (nach R2S3, Sophias verlorenes Re-Solo). **Lehre: bei einem Ansage-Kürzel,
> das seine Zeile sprengt, IMMER auch den Zeilenversatz zur Nachbarzeile prüfen, nicht nur Lese-
> Alternativen derselben Zeile.** **Verlorenes Re-Solo (R2S3):** Solist sagt Re an und geht unter –
> die Re-Ansage verdoppelt trotzdem (×2), Kontra (die drei Gegner) gewinnt; Solo hat KEIN „Gegen die
> Alten". Kontra Gew+K90 gg Solist = 2 ×2 = 4 (Sp 12 = 3×4). Augen-Range aus Re(=Solist)-Sicht GESPIEGELT,
> weil Kontra gewinnt: Kontra K90 geschafft ⇒ Re-Augen 60–89 (nicht 151–180). KEINE Feigheit, weil Re
> verloren hat (nicht zu vorsichtig gewonnen). **Nicht übertragener Doppelkopf bei ungeradem Wert
> (R3S2):** R9 (Re+K90 ang) ⇒ Verdopplung ⇒ alle GP-Produkte gerade; Sp 9 ungerade ⇒ es FEHLT genau
> ein ±1-Sonderpunkt. Kein SP-Kürzel sichtbar → nachgefragt (nicht geraten), Jan bestätigte Sophias
> Doppelkopf: (Gew+K90g+K90a+K60g=4)×2 +DK = 9. Bestätigt das 4.3.-Learning exakt. **Null-Spiel mit
> ausgeschriebener Re-Partei (R3S3):** Robert hat diesmal „Sophia + Dani Re Partei" in die Sp-Sonderspalte
> GESCHRIEBEN statt nur zu unterstreichen – noch eindeutiger. So+Da Re (netto 0), Jan (Kontra) fängt
> Danis Fuchs → gleicht den +1-Grundpunktsieg von Re exakt aus → alle vier Deltas 0. Saubere
> Null-Spiel-Mechanik, keine Rückfrage nötig. Frühere Learnings (4.3.): **Spaltenverrutscher in der Excel (Robert→Jan):** Roberts kumulierter
> Stand (−16) war versehentlich in Jans Nachbarzelle dupliziert. Leitsignal: **zwei identische
> Nachbarwerte in derselben Zeile** PLUS gegengleicher Nullsummen-Bruch (−10/+10) über zwei Zeilen.
> Lösung über die Anker-Methode (sichere Stände der Spiele davor/danach erzwingen die Zwischenzeile)
> + Kürzel-Logik (Jan fängt Roberts Karlchen → Jan ist Kontra-Sieger, also positiv) – eindeutig, kein
> Raten, Endstand unberührt (gegengleiches Paar). **Ungerader Spielwert bei Verdopplungsansage = es
> FEHLT zwingend ein Sonderpunkt:** Re/Kontra verdoppelt (×2), Grundpunkt-Produkte sind also immer
> gerade; ein ungerader Wert (S12: 9 bei Ro-Kontra) ist ohne genau einen ±1-Sonderpunkt mathematisch
> unmöglich. Fehlt das SP-Kürzel in der Excel → gezielt nachfragen, NICHT raten. War an diesem Abend
> dreimal ein nicht übertragener **Doppelkopf** (S7, S12, S13). **Zwei Sp-Verleser am selben Abend
> (S3: 3↔4, S8: 4↔3, gegenläufig!):** Wenn Delta (über Nullsumme + Anker gesichert) und Sp-Zahl
> auseinandergehen, ist das **Delta die verlässlichere Größe** – die Sp-Spalte ist der „verlierbare"
> Posten. Beide Spiele über die Spiellogik („richtig herum") aufgelöst: S3 Wert 4 (Armut + Doppelkopf),
> S8 Wert 3 (Armut, 4 Grundp. − gegnerischer Fuchs). **Methodik-Korrektive von Jan (verbindlich):**
> (a) **H-/A-Partner (eingeheiratet / Retter) ergeben sich DETERMINIERT aus den Deltas** – wer das
> gleiche Vorzeichen wie der/die H-/A-Markierte hat, ist der Partner. Kein ⚠️, keine Rückfrage, nicht
> jedes Mal daran zweifeln. (b) **Rundenstruktur IMMER selbst durchzählen** über Spielzahl + Solos
> (4 Sp. = 4 Basis-Spiele/Runde, +1 je angesagtem Solo), NIE aus Trennstrichen (die in die Excel
> ohnehin nicht übertragen werden). (c) **Sitzposition ist festgeschrieben durch die Spaltenreihenfolge
> im Block: ganz links = erster Geber = seat_position 1**, dann der Reihe nach. `seat_position` ist
> damit immer aus der Excel determiniert, keine Rückfrage nötig. Keine Feigheiten an diesem Abend,
> beide Abschluss-Checks exakt (Endstand So 18 / Ka −4 / Ro −34 / Ja 20). Frühere Learnings (18.3.):
> **Reiter-Datum schlägt mündliche Datumsangabe** – Jan bat um „18.06.", die Excel hatte nur Reiter
> `260318` = 18.03. (JJMMTT); immer das Reiter-Datum als Wahrheit nehmen und den Konflikt sofort
> ansprechen, nie einen nicht existierenden Abend „herbeideuten". **Zwei gegengleiche Nullsummen-
> Brüche (+10/−10 bzw. +9/−9 über zwei aufeinanderfolgende Zeilen) = ein einzelner verlesener Stand
> in der oberen Zeile**, der sich in beide Deltas fortpflanzt; Korrektur der einen Zahl repariert
> beide Zeilen (hier R2S2 Ja −15→−25 führende Ziffer 1↔2; R3S1 Da 0→−9 Schleife/0 verlesen). Beide
> sind reine Verschreiber INNERHALB eines gegengleichen Paares → Endstand bleibt unberührt (kein
> Robert-Offset-Fehler). **Spieltyp-Kürzel löst „unmögliche" Sonderpunkte auf:** ein „K" (Karlchen)
> beim Solo ist ein Widerspruch (Damensolo/Fleischlos haben keine Buben bzw. kein Karlchen) → war in
> Wahrheit Solo-Typ-Korrektur (Fleischlos→Damensolo) + K gestrichen. **Fehlendes Paar-Gegenstück
> (F+ ohne F−, K ohne K−) ist das Leitsignal zum Nachfragen** – nicht raten; mehrere „K"-Kürzel
> dieses Abends entpuppten sich als gar nicht existent (Robert-Schreibfehler) oder als Solo-/Typ-
> Fehler. **Default „Re gewinnt" ist nur Default:** R2S5 schien Re Ro+Ka, war aber Kontra (Jan
> korrigierte) – erst dadurch ging Wert 2 = (Gew+GgdA+K90+K60) −2 SP auf statt eines erfundenen
> 4-Grundpunkt-Re ohne GgdA. **Robert schreibt „A" für Armut direkt in die Spielerspalte** (R2S3:
> Ro A = Armut, Ka R = Retter+Re-Ansage). **augen_re ist IMMER aus Re-Sicht, nie aus Gewinner-Sicht** –
> bei Kontra-Sieg die Range spiegeln (Kontra K60 geschafft ⇒ Re-Range 30–59, nicht 181–210). Drei
> echte Feigheiten an diesem Abend (R1S4, R1S5, R2S5: je ohne Ansage K60/K30 geschafft) – Werte
> stimmen, nur als Kommentar vermerkt, keine Korrektur. Frühere Learnings: **Anker-Methode bei
> unleserlichen Blöcken** – wenn ein Block (hier R4) zu dicht geschrieben ist, NICHT raten: Endstand
> des Abends + zwei sauber vorgelesene durchlaufende Spalten (hier Ja und Ro) zwingen die beiden
> übrigen Spalten und jede Zeile rechnerisch eindeutig (Nullsumme je Zeile + Solo-Bedingung). Damit
> wird jede Zeile *verifiziert* statt geraten. **Kürzel-Zuordnung im engen Block über die Zahl-Position,
> nicht die optische Zeile**: Sophias „RDK" schien zur w=1-Zeile zu gehören, gehörte aber zur Solo-Zeile
> darüber (So-Stand 9) – erst der Wert-Gegencheck (RDK passt nur zum Bubensolo, nicht zu Wert 1) deckte
> es auf. **Doppelfuchs als exakter Null-Spiel-Ausgleich**: F+F+ (+2 fürs Fänger-Team) gleicht einen
> Grundpunkt-Sieg von genau 2 (Gewonnen + Gegen die Alten) exakt auf 0 aus – klassische Null-Spiel-
> Mechanik ohne jede Augen-Sonderregel. **Bubensolo mit Ansage + Sonderpunkt**: einfacher Wert 9 =
> (Gewonnen + K90 + K60 + K30 geschafft = 4) × 2 (Re angesagt) + 1 (Doppelkopf); Sp zeigt 3×9 = „27 BS".
> Keine Robert-Fehler an diesem Abend (Endstand deckt sich exakt). Frühere Kern-Learnings unverändert gültig: **NIE eine
> mathematisch erzwungene Ansage als Antwort akzeptieren** – wenn ein Wert nur mit einer Re/Kontra-
> Ansage aufgeht, ist das ein Alarmsignal für „genau hinschauen", kein Beweis, dass die Ansage da ist;
> bei Verdacht sofort in der Ersterfassung mit ⚠️ einhaken, nicht erst am Schluss. **Roberts eigene
> Fehler** treten in zwei Spielarten auf: (a) Personen-Vertauschung zwischen zwei Spielenden bei
> gleichem Betrag (R1·S3, Re/Kontra-Konstellation falsch zugeordnet), (b) kompletter Wert-Fehler,
> bei dem der ganze Folge-Verlauf zu niedrig weitergeschrieben wurde (R4·S1, Wert 3 statt 6) – beide
> Fehlertypen sind über die Quersumme NICHT erkennbar (die geht in Roberts Buch immer auf), sondern
> nur über die Spiellogik-Rückrechnung. Weitere Learnings: systematischer Ansagen-Audit per Skript
> (für jedes Spiel prüfen: hart gelesen / einzige mathematische Lösung / echte Mehrdeutigkeit – nur
> die letzte Kategorie braucht Rückfrage), Doppelfuchs-Fänger/Verlierer können in der ersten Lesung
> vertauscht werden, explizite Verneinungen („keine Ansagen") sind harte Fakten und schließen Fälle
> ab.
>
> *(Vorherige Abende: 27.5., 29.4., 3.6., 10.6. – siehe Abschnitt 9. Kern-Learnings von 3.6.: Spielwert
> „richtig herum", 3-gegen-1-Regel, dreistufige Korrektur-Gegenprüfung, 7↔1, Linien-Inventur,
> Unterstrichen=Re-Team. Kern-Learnings von 10.6. (5-Spieler-Logik): siehe Abschnitt 1d.
> Kern-Learnings von 22.4. (Anker-Methode, Doppelfuchs-Nullspiel, Bubensolo-Wert): siehe Abschnitt 1e.)*

---

## 1. Struktur von Roberts Büchlein

### Tabellenaufbau

- Jede Seite = ein Spielabend
- **Datum** steht oben rechts (z.B. „27.5.")
- **Erste Zeile** = Spaltenköpfe: Spielernamen-Kürzel + letzte Spalte „Sp" (Spielwert)
- **Jede weitere Zeile** = ein Spiel, mit dem **kumulierten Spielstand** je Spieler:in + Kürzeln
- **Trennlinien** markieren das Ende einer Runde – ABER: die **Zählung** ist maßgeblich, nicht
  Roberts Linien. Eine Runde endet, wenn die Spielzahl stimmt (Anzahl Spieler + angesagte Solos),
  nicht zwangsläufig dort, wo Robert einen Strich zieht. Linien sind ein Hinweis, kein Beweis.
- **Wellenlinie = durchgestrichene Linie = KEIN Rundenende.** Robert markiert eine versehentlich
  gezogene Trennlinie durch Durchstreichen/Wellen als ungültig. Nur eine **glatte, durchgezogene
  Linie** ist ein echtes Rundenende. (Beispiel 3.6., Runde 1: nach Spiel 4 eine Wellenlinie –
  die Runde lief mit dem Solo-verlängerten 5. Spiel weiter, erst danach die echte Linie.)

### Wichtige Grundregeln

- Die Zahlen in den Spieler-Spalten sind **kumulierte Spielstände**, NICHT Deltas!
  → Deltas immer erst selbst berechnen: aktueller Stand minus vorheriger Stand
- Kürzel stehen **direkt hinter der Zahl** des jeweiligen Spielers (z.B. „4 F+" = Stand 4, Fuchs gefangen)
- **Kürzel-Zuordnung über die Zahl-Position, NICHT über die Spaltenbreite!** Alle Kürzel zwischen
  der Zahl einer Person und der nächsten eigenständigen Zahl gehören zu der Person *davor* –
  auch wenn die Kürzel-Kette optisch weit in die Nachbarspalte hineinragt. Roberts Ketten ziehen
  sich oft so weit nach rechts, dass sie unter dem Spaltenkopf der nächsten Person zu liegen
  scheinen. Das täuscht: maßgeblich ist „nach welcher Zahl / vor welcher nächsten Zahl", nicht
  „unter welchem Spaltenkopf". (Beispiel 3.6., R1S5: „23 HRDKF+ 9" – HR, DK und F+ gehören ALLE
  zu Kathrins 23, obwohl F+ fast über Jans Spalte steht; die 9 ist Jans Stand.)
- Kürzel können **direkt aneinandergehängt** sein ohne Trennzeichen (z.B. „8 R96" = Stand 8, Re angesagt + Keine 90 + Keine 60). Die Kürzel müssen selbst auseinandergelesen werden.
- Die **nächste eigenständige Zahl** (die keine Absage-Ziffer ist) gehört zur nächsten Spalte. Absage-Ziffern 9, 6, 3, 0 sind immer Teil der Kürzel-Kette, nie ein eigenständiger Spielstand.
- Kürzel in der **Sp-Spalte** enthalten NUR: Spielwert (Zahl) + optional C + optional Solo-Typ (FL etc.). Niemals Ansage-Kürzel (R, K, 9, 6, 3, 0) – diese stehen immer bei den Spielern!
- Roberts Handschrift: **9 kann wie 7 aussehen**, **8 kann wie „e" aussehen**, **19 kann wie „1J" aussehen**
  → Wenn ein Delta nicht aufgeht: erst prüfen ob eine Zahl falsch gelesen wurde, bevor nachgefragt wird

### Schreibfehler und Korrekturen

- Durchgestrichene Spalten = Schreibfehler, komplett ignorieren
- Fehlende Kürzel (z.B. vergessenes C) sind möglich → Plausibilitätsprüfung!

### Roberts EIGENE Fehler (nicht Claudes Lesefehler!) – seit 3.6./10.6.2026 bekannt

Neben Lesefehlern (Claude verliest eine Ziffer/ein Kürzel) gibt es eine zweite, unabhängige
Fehlerquelle: **Robert selbst verbucht ein Spiel falsch**, und zwar konsequent weiter – die
Quersumme bleibt dabei IMMER bei 0 (Check A schlägt nicht an!), weil Robert in sich stimmig
weiterrechnet. Solche Fehler fallen ausschließlich über die **Spiellogik-Rückrechnung** (Check B /
„richtig herum") auf, nie über die Arithmetik allein. Zwei bekannte Spielarten:

1. **Personen-Vertauschung bei gleichem Betrag:** Robert schreibt den richtigen Betrag, aber bei
   der falschen Person (z.B. +9 bei Spieler A statt bei Spieler B, −9 umgekehrt). Erkennbar daran,
   dass sich der Spielwert rechnerisch nicht herleiten lässt, obwohl die Beträge stimmen. Beispiel
   3.6./10.6., R1·S3: Robert gab Jan +9 und Kathrin −9, richtig wäre Jan −9 und Kathrin +9 gewesen
   (Kathrin+Dani haben zusammengespielt, nicht Jan+Dani).
2. **Kompletter Wert-Fehler:** Robert verbucht das ganze Spiel mit einem zu niedrigen/hohen Wert,
   und alle Folgezeilen schreiben auf dieser falschen Basis konsistent weiter. Beispiel 10.6.,
   R4·S1: Robert schrieb Wert 3, tatsächlich war es 6 (Gewonnen+K90 geschafft+K90 angesagt=3 ×2(Re)
   =6, +Fuchs(eigen)=7, −Karlchen(gegnerisch)=6). Der Fehler hat sich bis zum Abend-Ende durchgezogen.

**Konsequenz für die Abend-Endstände:** Beide Fehlertypen erzeugen einen **konstanten Offset**, der
sich von der Fehlerstelle bis zum Ende des Abends durchzieht (da Robert ab dort korrekt, aber auf
falscher Basis weiterschreibt). Der von Jan/Robert gegebene „Endstand laut Büchlein" ist deshalb
NICHT automatisch der wahre Endstand – er muss um JEDEN gefundenen Fehler-Offset korrigiert werden.
Bei mehreren Fehlern am selben Abend addieren sich die Offsets unabhängig (siehe 10.6.: R1·S3 und
R4·S1 zusammen ergaben einen anderen Endstand als nur einer der beiden Korrekturen allein).
**Solche Fehler werden nur durch telefonische/persönliche Rückfrage bei Robert aufgedeckt**, nicht
durch nochmaliges Hinschauen aufs Blatt – das Blatt selbst ist ja in sich konsistent falsch.

---

## 1a. Eingangsprüfung pro Abend (Schritt 0 – IMMER zuerst!)

Bevor ein einziges Spiel ausgewertet wird, immer diese zwei Checks durchführen und
das Ergebnis mit Jan bestätigen:

**1. Datum bestätigen**
- Datum vom Blatt ablesen (steht oben rechts oder unten)
- Explizit an Jan zurückspiegeln (z.B. „Datum: 29.4.")
- Prüfen, ob dieser Abend schon in Abschnitt 9 (transkribierte Abende) steht → Doppel-Import vermeiden

**2. Spieler:innen checken – bekannt oder neu?**
- Alle Spaltenköpfe ablesen (Kürzel + die letzte Spalte „Sp")
- Jedes Spieler-Kürzel gegen das Lexikon (Abschnitt 2) abgleichen
- Bei bekannten Kürzeln: bestätigen
- Bei **neuen/unbekannten Kürzeln**: STOPP – bei Jan nachfragen, wer das ist.
  Niemals einen Namen oder eine player_id erfinden oder raten.
- Erst nach Auflösung aller Kürzel ins Lexikon aufnehmen und mit der Auswertung beginnen

Erst wenn Datum und alle Spieler:innen geklärt und von Jan bestätigt sind → mit der
Auswertungs-Reihenfolge (Abschnitt 3) starten.

---

## 1b. Leseweise: IMMER spaltenweise (wichtigste Methodik-Regel!)

Roberts Tabelle wird **Spalte für Spalte** gelesen, jede Spieler-Spalte (und die Sp-Spalte)
isoliert von oben nach unten – NICHT zeilenweise hin- und herspringen.

**Warum:** Beim zeilenweisen Lesen „erbt" man leicht Zahlen aus der Nachbarzeile
(z.B. denselben Wert zweimal lesen) oder verrutscht zwischen Spalten. Das war die
mit Abstand häufigste Fehlerquelle. Spaltenweises Lesen zeigt den **Verlauf** einer
Spalte (Ausreißer fallen sofort auf) und hält die Zuordnung sauber.

**Vorgehen (Schritt A – Erst-Read, NUR einlesen, noch nicht rechnen):**
1. Alle fünf (bzw. n+1) Spalten einzeln einlesen: Ja, Jö, Ka, Ro, …, Sp
2. Die **Sp-Spalte gleich mit-einlesen** – sie ist die Spielwert-Kontrolle UND der Solo-Indikator
3. **Linien-/Struktur-Inventur:** Schon beim Erst-Read alle Trennlinien notieren UND ihren
   Typ erfassen – **glatte, durchgezogene Linie** vs. **Wellenlinie**. Das gibt die
   Rundenstruktur (wie viele Spiele bis zur nächsten echten Linie) von Anfang an vor und
   verhindert, dass man eine Runde zu früh abschließt. (Unterstreichungen einzelner Stände
   gehören NICHT in den Erst-Read – die sucht man erst gezielt, wenn die Deltas ein Null-Spiel
   zeigen, siehe Abschnitt 3 Schritt 3.)
4. Erst dann (Schritt B/C) zeilenweise die Deltas rechnen und Spiel für Spiel auswerten.

**Reihenfolge nicht vermischen!** Erst *alle* Spalten komplett einlesen (A), dann *eine* Zelle
nach der anderen verifizieren (B), dann erst rechnen/deuten (C). Nicht mitten im Einlesen schon
ein Spiel auswerten – das führt zu vorschnellen Rückfragen, bevor die volle Spalten-Sicht da ist.

**Die 3-gegen-1-Regel bei Delta-Abweichungen (sehr wichtig!):**
Wenn von vier Deltas **drei übereinstimmen** (z.B. Betrag 4) und nur **eines abweicht**, dann ist
die überwältigend wahrscheinliche Erklärung: **Der Spielwert ist der der drei (hier 4), und die
eine abweichende Zahl ist falsch gelesen** – NICHT umgekehrt. Niemals einen Spielwert „fabulieren",
der zur einen Ausreißer-Zahl passt. Die Mehrheit der Deltas gewinnt. Danach: welcher Stand müsste
stehen, damit das Delta zur Mehrheit passt?

**Dreistufige Gegenprüfung einer Korrektur** (mind. eine, idealerweise mehrere bestätigen):
1. **Sp-Spalte prüfen:** Steht dort der vermutete Spielwert? (Achtung 7↔1: Sp „7" ist oft eine 1!)
2. **Optische Re-Inspektion:** Die Ausreißer-Zahl nochmal genau ansehen – oft ist eine vermeintliche
   Ziffer in Wahrheit etwas Durchgekritzeltes/Korrigiertes (z.B. „−15" entpuppt sich als „−5").
3. **Folgespiel-Quergegenprüfung:** Geht das Delta des *nächsten* Spiels mit der Korrektur sauber
   auf? Der korrigierte Stand muss auch als Ausgangswert des Folgespiels stimmen.
- Erst wenn alle drei nicht greifen: bei Jan nachfragen.

---

## 1c. Verifikations-Konvention (was die Tabelle bedeutet)

Nach jeder gelesenen Runde wird Jan eine Tabelle im Standardformat (Abschnitt 3a) gezeigt.

- **Was in der Tabelle steht, ist von Claude verifiziert** (Nullsumme, Deltas, Spielwert
  gegen Sp, Re/Kontra, Sonderpunkt-Paarigkeit). Jan muss das NICHT händisch nachrechnen.
- **Unsichere Zellen werden mit ⚠️ markiert** + kurze Notiz darunter, was angenommen/vermutet
  wird. Nur diese Stellen brauchen Jans Blick aufs Foto oder seine Entscheidung.
- Zwei Sorten echter Unsicherheit, die Claude nicht allein lösen kann:
  1. **Reine Lese-Unsicherheit** (Schrift mehrdeutig, Logik hilft nicht weiter)
  2. **Logik-Unsicherheit** (mehrere Lesarten ergeben denselben Spielwert, aber unterschiedliche
     Statistik-Folgen; Null-Spiel ohne Unterstreichung; Widersprüche in den Kürzeln)

---

## 1c2. Forcing-Verbot: mathematisch erzwungen ≠ bestätigt (seit 10.6.2026 verbindlich)

**Eine Ansage (Re/Kontra), die nur deshalb angenommen wird, weil ohne sie der Wert nicht aufgeht,
ist NIEMALS eine fertige Antwort – sie ist ein Alarmsignal.** Dieser Fehler ist besonders
verräterisch, weil er sich „richtig" anfühlt (die Rechnung geht ja auf) und deshalb leicht
unbemerkt durchläuft.

**Vorgehen, sobald eine Ansage mathematisch erzwungen wirkt:**
1. Sofort in der Ersterfassung mit ⚠️ markieren – nicht erst in der Abend-Zusammenfassung.
2. Aktiv ein zweites Mal genau auf die Zeile schauen, ob das erzwungene Kürzel tatsächlich dort
   steht. In aller Regel steht es wirklich da, man hat es beim ersten Durchgang übersehen
   (Beispiel 10.6., R1·S2/R1·S5/R3·S1/R3·S3/R3·S5: alle vier „erzwungenen" Ansagen waren beim
   genauen Nachschauen tatsächlich vorhanden – R, RF+, 0R, R9 etc.).
3. Erst wenn der zweite Blick nichts zeigt: konkret nachfragen, mit der Begründung „nur mit
   Re/Kontra geht der Wert auf, ohne bräuchte es X Stufen unangesagt".

**Sauberer Test, um Forcing von echter Mehrdeutigkeit zu unterscheiden:** Für jedes fragliche Spiel
per Skript durchrechnen, ob *ohne* jede Ansage eine plausible Stufenzahl (0–2, ggf. mit Sonderpunkten
verrechnet) zum Wert führt. Gibt es **nur eine** gültige Lösung und die erfordert eine Ansage → das
ist Forcing, zweimal hinschauen. Gibt es **zwei gleich plausible** Lösungen (mit und ohne Ansage,
beide ≤2 Stufen) → das ist **echte Mehrdeutigkeit**, eine legitime Rückfrage. Gibt es **nur eine**
Lösung **ohne** Ansage → gar keine Rückfrage nötig, einfach „keine Ansage" setzen.

---

## 1d. Mehr als vier Spieler:innen – der Geber setzt aus (ab 10.6.2026)

Bei 5 (bis 7) Spieler:innen spielt nicht jede:r jedes Spiel mit. **Der/die Geber:in setzt aus**
(bei 5 genau eine Person, bei 6 zwei, bei 7 drei). Das ändert die Auswertung an mehreren Stellen –
hier gebündelt:

- **Aussetzer = „−" in der Spalte = Delta 0.** Der kumulierte Stand der aussetzenden Person bleibt
  unverändert. Ein „−" ohne Zahl ist also kein Spielergebnis, sondern „hat nicht mitgespielt".
- **Quersumme 0 je Zeile gilt über ALLE Spieler:innen** (auch die Aussetzer, deren Delta 0 ist).
  Jede gelesene Zeile muss über alle fünf Stände eine in sich schlüssige Verteilung ergeben.
- **Nullsummen- und ±-Prüfung NUR über die Aktiven.** Bei 5 Spieler:innen rechnest du die Deltas
  der **vier Aktiven** und erwartest dort das übliche Muster: Normalspiel = zweimal +v / zweimal −v;
  Solo = einmal +3v / dreimal −v. Der Aussetzer ist nicht Teil dieser vier.
- **Achtung Zeilenversatz beim Aussetzer (häufige Falle!):** Wenn in einer Zeile *fünf* Werte sich
  zu ändern scheinen, hast du sehr wahrscheinlich ein „−" als Zahl fehlgelesen (oder eine Spalte um
  eine Zeile verrutscht). Spaltenweise lesen, das „−" suchen. (Beispiel 10.6.: ein „− über dem 6F−"
  bei Jan – die 6F− gehörte zum Spiel *danach*.)

### Geber-Rotation und Rundenlänge bei n Spieler:innen

- **Jede Runde beginnt der Geber bei Sitzplatz 1** und rotiert dann durch die Sitzpositionen.
  Bei 5 Spieler:innen setzt also S1 = Sitz 1, S2 = Sitz 2, … aus. Das ist ein starker, von der
  Schrift unabhängiger Anker: du weißt vor dem Lesen, wer aussetzt.
- **Ein angesagtes Solo verlängert die Runde um 1 Spiel** (CLAUDE.md): der/die Solist:in kommt
  selber raus, der/die Geber:in **muss nochmal geben** – also setzt **derselbe Geber zweimal
  hintereinander** aus. Die Geber-Folge einer 5er-Runde mit einem Solo ist z.B. Ja, Ro, **Ka, Ka**,
  So, Da (das doppelte Ka ist das Solo-Nachgeben).
- **Spielezahl je Runde IMMER aus Zeilenanzahl/Solo-Markern ableiten, nie „= Spielerzahl" annehmen.**
  5 Spieler:innen → 5 Spiele **+ 1 je angesagtem Solo**. Ein im Foto übersehenes Solo macht aus
  5 Spielen 6. (Beispiel 10.6., R4: ich rechnete fälschlich mit 5 Spielen und lief gegen die Wand,
  bis Danis Spalte 6 Einträge hatte – das versteckte Fleischlos-Solo war Spiel 4 der Runde.)

### Endstand & Rundengrenzen als harte Anker (sehr mächtig bei n>4)

Wenn die Innenzeilen schwer lesbar sind: Lass dir die **Rundengrenzen** (letzte Zeile je Block) und
den **Endstand** geben/bestätigen. Mit Anfangs- und Endstand je Runde + den Regeln (Quersumme 0,
gleiche Beträge je Spiel, ein Geber raus) lässt sich jede Runde **rückwärts** so stark eingrenzen,
dass man Lesungen *verifiziert* statt *rät*. Eine einzelne durchlaufende Spalte (am 10.6. Jans und
Danis Spalten) liefert oft schon genug Zwischenanker, um eine ganze Runde zu knacken.

---

## 1e. Anker-Methode bei unleserlichen Blöcken (ab 22.4.2026)

Wenn ein ganzer Block so dicht/unleserlich ist, dass die Zwischenzeilen nicht sicher gelesen
werden können (22.4., Runde 4): NICHT raten und NICHT mit erfundenen Zwischenständen rechnen.
Stattdessen die Runde **zwischen zwei harten Ankern aufspannen und rechnerisch erzwingen**:

1. **Start-Anker** = Endstand der Vorrunde (bereits verifiziert).
2. **End-Anker** = Endstand des Abends (von Jan/Robert bestätigen lassen).
3. **Rundenlänge** = Anzahl Spiele klären (bei n=4: 4 Spiele + 1 je Solo). Bei 22.4. R4: das BS in
   der Sp-Spalte signalisierte 1 Solo, Jan bestätigte 5 Spiele.
4. **Zwei durchlaufende Spalten vorlesen lassen** (nur die kumulierten Zahlen, ohne Kürzel). Schon
   zwei Spalten + beide Anker genügen: pro Zeile gilt Nullsumme der vier Deltas, also ist
   `dSo + dDa = −(dJa + dRo)` je Zeile vorgegeben. Zusammen mit dem Wissen „eine Zeile ist das Solo"
   (Solist +3w, drei Gegner −w) und „Normalspiel = zwei +w / zwei −w" sind die beiden übrigen
   Spalten **eindeutig erzwungen**, nicht geraten.
5. **Solo-Zeile identifizieren**: die Zeile mit dem großen, einseitigen Ausschlag (22.4. R4: Sophia
   +28 über die Runde, davon +27 allein im Solo). Solist-Vorzeichen verrät gewonnen/verloren.
6. **Erst danach** die Kürzel (Ansagen/Sonderpunkte) den nun bekannten Zeilen zuordnen und jeden
   Wert „richtig herum" gegenrechnen.

**Königsregel:** Zwei Anker + zwei Spalten schlagen jede unsichere Einzelzeilen-Lesung. Lieber Jan
zwei Spalten vorlesen lassen als fünf Zeilen raten.

### Kürzel-Zuordnung im engen Block über die Zahl, nicht die optische Zeile (22.4.)

Ein Kürzel, das optisch in einer bestimmten Zeile zu stehen scheint, kann zur Zeile darüber/darunter
gehören. **Der Wert-Gegencheck entscheidet, nicht das Auge.** Beispiel 22.4. R4: „RDK" schien zur
w=1-Zeile zu gehören, passte dort aber nicht (Re-Ansage ×2 + Doppelkopf ergäbe ≥3, nicht 1). Es
gehörte zur Solo-Zeile darüber (So-Stand 9 = Bubensolo), wo es exakt aufgeht (4×2+1=9). Regel:
Wenn ein Ansage-/Sonderpunkt-Kürzel den Wert seiner vermeintlichen Zeile sprengt, gehört es
mit hoher Wahrscheinlichkeit zur Nachbarzeile – über die Zahl-Position verifizieren.

### Doppelfuchs als exakter Null-Spiel-Ausgleich (22.4. R4S1)

Ein Doppelfuchs (F+F+, +2 fürs Fänger-Team, −2 fürs Gegner-Team) gleicht einen Grundpunkt-Sieg
von genau 2 exakt aus → Spielwert netto 0, alle vier Deltas 0. Klassische Konstellation: Kontra
gewinnt mit Gewonnen + Gegen die Alten (=2), das verlierende Re-Team fängt aber den Doppelfuchs
(+2) → 0. Hier war Re=Ro+So (verloren grundpunktlich, +2 Fuchs), Kontra=Da+Ja (Gewonnen+GgdA=2, −2 Fuchs).

**PFLICHT-PAARIGKEITSCHECK (Lehre aus 22.4., Fehler-Wiederholung vermeiden!):** Zwei F+ erfordern
ZWINGEND zwei F− – jeder gefangene Fuchs hat genau einen Verlierer. Bei F+F+ (Doppelfuchs) müssen
also **zwei** F− bei den Gegnern stehen (22.4. R4S1: Ro F+F+ ↔ Ja F− **und** Da F−). Ebenso gehört
jedes K+ zu genau einem K− und umgekehrt. **Wenn die Paarigkeit nicht aufgeht, ist ein Kürzel der
falschen Zeile zugeordnet (Zeilenversatz beim Sonderpunkt) – NICHT erfinden, sondern die richtige
Zeile suchen.** Am 22.4. habe ich die Karlchen- und Fuchs-Zeilen mehrfach vertauscht; korrekt ist:
R4S2 Ja K+ ↔ Da K− (Karlchen), R4S4 Ja K+ ↔ Da K− (Karlchen) UND Ro F+ ↔ Ja F− (Fuchs), R4S1 Ro F+F+ ↔ Ja F− + Da F−. Merke:
**fängt ein Spieler aus dem Verlierer-Team einen Sonderpunkt, zieht das den Spielwert um 1 nach
unten** (R4S2: Wert 1 = Gew+K90=2 −1 Karlchen). Wenn ein Gewinner einen SP fängt und ein Verlierer
auch (R4S4: Ja K+ eigen, Ro F+ gegnerisch), heben sich beide auf → Wert = reine Grundpunkte
(R4S4: Wert 2 = Gewonnen + Keine 90 geschafft, netto-SP 0).

### Bubensolo-Wert mit Ansage + Doppelkopf (22.4. R4S3)

Einfacher Wert 9 = (Gewonnen + **Solopunkt** + Keine 90 + Keine 60 = 4 Grundpunkte)
× 2 (Re vom Solisten angesagt) + 1 (Doppelkopf, eigen). Sp-Spalte zeigt den 3-fachen Wert „27 BS".
Beim Solo gibt es **kein „Gegen die Alten"** (das ist Kontra-spezifisch im Normalspiel). **Der
Solopunkt ist ein eigener Grundpunkt jedes Solos** – er erhöht den Wert, zählt aber NICHT zur
Augen-Stufen-Leiter (wichtig für den Feigheits-Check, s. Abschnitt 4a Check C). Erreichte
Augen-Stufen hier: nur K90 + K60 (Level 2); bei Re-Ansage (Level 0) Abstand 2 → **keine Feigheit**.
Augen-Range Re 181–210 (Keine 60 geschafft).

---

## 2. Kürzel-Lexikon

### Spieler-Kürzel (Jans Runde)

| Kürzel | Name    | player_id |
|--------|---------|-----------|
| Ja     | Jan     | jan       |
| Ro     | Robert  | robert    |
| Da     | Dani    | dani      |
| So     | Sophia  | sophia    |
| Jö     | Jörn    | joern     |
| Ka     | Kathrin | kathrin   |

### Kürzel an Spieler:innen (hinter dem kumulierten Stand)

| Kürzel | Bedeutung                                      | Hinweis                                      |
|--------|------------------------------------------------|----------------------------------------------|
| R      | Re angesagt                                    | Von dieser Person                            |
| C      | Kontra angesagt                                | Robert schreibt Kontra IMMER als C, NIE als K! |
| A      | Armut                                          | Diese Person hat die Armut (Partner = Retter:in) |
| H      | Hochzeit                                       | Diese Person hatte die Hochzeit (Hochzeiter:in) |
| HR     | Hochzeit + Re angesagt                         | Kombination                                  |
| F+     | Fuchs gefangen                                 | Sonderpunkt +1 für diese Person              |
| F−     | Fuchs verloren                                 | Nur Statistik-Notiz, KEIN negativer Sonderpunkt! |
| K+     | Karlchen gefangen                              | Sonderpunkt +1 für diese Person              |
| K−     | Karlchen verloren                              | Nur Statistik-Notiz, KEIN negativer Sonderpunkt! |
| K      | Karlchen gemacht                               | Letzten Stich mit Kreuz-Buben gemacht, Sonderpunkt +1. K allein = Karlchen, NICHT Kontra! |
| DK     | Doppelkopf                                     | Stich mit 40+ Augen gemacht                  |
| 9/6/3/0 | Keine 90 / Keine 60 / Keine 30 / Schwarz (angesagt) | Teil der Kürzel-Kette, z.B. „R9DK" = Re + Keine 90 + Doppelkopf |

### Kürzel in der Sp-Spalte

Die Sp-Spalte enthält NUR den Spielwert (Zahl) + folgende optionale Kürzel:

| Kürzel | Bedeutung |
|--------|-----------|
| C      | Kontra-Partei hat gewonnen (positiver Indikator, aber Robert vergisst es manchmal) |
| FL     | Fleischloses Solo |
| BS     | Bubensolo |
| DS     | Damensolo |

**WICHTIG – Spielwert bei Solo:** In der Sp-Spalte notiert Robert beim Solo den
**DREIFACHEN** Spielwert (= was der Solist bekommt), NICHT den einfachen.
Beispiel: „12 BS" = Bubensolo, Solist bekommt +12, einfacher Spielwert = 4 (jeder Gegner −4).
Das ist die Ausnahme zur sonstigen Sp-Regel (sonst steht dort der einfache Spielwert).
→ Der Solo-Typ in der Sp-Spalte ist auch der **sichere Solo-Indikator**: Steht dort kein
Solo-Kürzel, ist es KEIN Solo – egal wie verlockend ein Faktor-3-Sprung in den Deltas aussieht.

Ansage-Kürzel (R, C, 9, 6, 3, 0) stehen NIEMALS in der Sp-Spalte – immer beim jeweiligen Spieler.

### Re-Partei vs. Sieger – nicht verwechseln!

Der **Spieltyp bestimmt, WER die Re-Partei ist**, aber NICHT, wer gewinnt:
- Solo: Solist:in = Re
- Hochzeit: Hochzeiter:in + Eingeheiratete:r = Re
- Armut: Armut + Retter:in = Re
- Normalspiel: das Team mit den Kreuz-Damen = Re

Diese Re-Partei kann durchaus **verlieren** (siehe Abend 29.4., Spiel 13: Armut verliert,
Spiel 14: Hochzeit mit Re-Ansage verliert). Dann gewinnt Kontra. In der Standard-Tabelle
steht immer die **Gewinnerpartei** – das kann also Kontra sein, obwohl der Spieltyp (Armut/
Hochzeit/Solo) bei der Re-Partei „hängt".

### Gescheiterte Absage

Sagt die Re-Partei eine Absage an (z.B. „Keine 90") und schafft sie nicht, **verliert Re**
und Kontra gewinnt – die gescheiterte Absage zählt als Grundpunkt für Kontra, plus „angesagt".
Die Re-Ansage verdoppelt trotzdem (auch wenn Re verliert). Beispiel Spiel 18 (29.4.):
Re sagt Re + Keine 90, schafft es nicht → Kontra: (Gewonnen + Gegen die Alten + K90 + K90
angesagt) × 2 − gegnerische Sonderpunkte.

### Null-Spiele (Spielwert 0)

- Robert unterstreicht die kumulierten Spielstände von **zwei Spieler:innen**. **FESTGELEGT
  (4.6.2026): Die Unterstrichenen sind das RE-Team** (Robert ist entsprechend gebrieft). Daraus
  Gegner-Team = Kontra ableiten und den Sieger über Grundpunkte/Sonderpunkte rekonstruieren
  (siehe Abschnitt 3, Schritt 3).
- Hat er das Unterstreichen vergessen → nachfragen, wer das Re-Team war
- Erkennungsmerkmal: alle vier Deltas = 0 (Stände ändern sich nicht). Siehe auch Schritt 3.

---

## 3. Auswertungs-Reihenfolge (je Spiel)

**Schritt 1: Zeile sauber lesen**
- Kumulierten Stand und Kürzel für jeden Spieler sauber trennen
- Sp-Spalte separat lesen

**Schritt 2: Deltas berechnen und gegen Sp abgleichen**
- Delta = aktueller Stand minus vorheriger Stand
- Deltas müssen paarweise +Sp und −Sp ergeben (außer bei Solo: einmal +3×Sp, dreimal −Sp)
- Nullsumme der Deltas muss 0 ergeben
- Wenn ein Delta nicht aufgeht: erst selbst überlegen welche Zahl falsch gelesen wurde!

**Schritt 3: Wer hat zusammengespielt?**
- Gleiche Vorzeichen der Deltas = zusammengespielt
- Ausnahme: Null-Spiel → Vorzeichen helfen nicht (alle Deltas 0), Robert unterstreicht zwei Namen
- **Null-Spiel-Erkennung:** Bei einem Null-Spiel (Sp=0) ändern sich die kumulierten Stände
  NICHT – alle vier Deltas sind 0. Das ist das sichere Erkennungsmerkmal (zusätzlich zur
  Unterstreichung). Erst NACH dieser Delta-Erkennung gezielt in genau dieser Zeile nach den
  zwei unterstrichenen Ständen suchen (nicht schon im Erst-Read pauschal danach fahnden).
  Ein gefangener Fuchs oder Karlchen wirkt dabei teamrelativ (+1 eigenes Team / −1
  Gegnerteam) und kann den Sieg-Grundpunkt exakt ausgleichen → netto 0 für alle.
- **FESTGELEGT (4.6.2026): Unterstrichen = das RE-Team** (Robert wurde entsprechend gebrieft).
  Begründung: Beim Null-Spiel ist Re/Kontra die einzige Information, die sich aus nichts anderem
  ableiten lässt (Vorzeichen sind alle 0, oft kein Spieltyp-Kürzel). Der *Sieger* dagegen ist
  meist rekonstruierbar (über Grundpunkte + Sonderpunkte). Robert liefert mit der Unterstreichung
  also genau die nicht-ableitbare Größe. Zusätzlich passt es direkt ins `party`-Feld des Schemas
  (alle Augen-Ranges sind „aus Sicht der Re-Partei" definiert).
- **Sieger aus der Partei rekonstruieren:** Wer +1 Grundpunkt gewinnt, kann das nur als **Re**
  („Gewonnen"). Ein Kontra-Sieg brächte zwingend Gewonnen + Gegen die Alten = 2 – AUSSER beim
  gespaltenen Arsch, wo Kontra nur „Gegen die Alten" (+1) bekommt. Genau deshalb macht erst die
  Re/Kontra-Zuordnung einen gespaltenen Arsch erkennbar. (Beispiel 3.6., R3S3: Ro+Ka unterstrichen
  = Re, gewinnen mit +1; Ja hat Karlchen +1 für Kontra → gleicht aus → netto 0 für alle.)
- Hat Robert das Unterstreichen vergessen → nachfragen, wer mit wem gespielt hat (Re-Team).
- **WICHTIG – Null-Spiel ≠ Gespaltener Arsch:**
  - Null-Spiel = der **Spielwert** ist 0 (nach Grundpunkten × Verdopplung ± Sonderpunkten).
    Die **Augen** können dabei alles sein! Eine Partei kann sogar K60 erreicht haben und der
    Spielwert trotzdem 0 sein, wenn die andere genug Sonderpunkte hat. Die Augen-Range ergibt
    sich aus den **tatsächlich erreichten Schwellen**, NICHT aus dem Spielwert 0.
  - Gespaltener Arsch = beide Parteien haben genau **120 Augen**. Per se Spielwert > 0
    (Kontra gewinnt mit „Gegen die Alten" +1). Wird nur durch Re-Sonderpunkte zum Null-Spiel.

**Schritt 4: Wer ist Re, wer ist Kontra?**
Mehrstufig – in dieser Reihenfolge:
1. Direkte Hinweise: Ansage (R), Spieltyp (A, H, HR, Solo) → eindeutig
2. C im Sp-Feld → Kontra hat gewonnen (100% sicher wenn vorhanden)
3. Kein C, kein direkter Hinweis → Default: Re hat gewonnen
4. Wenn Re rechnerisch nicht plausibel → Kontra, Robert hat C vergessen

**Wichtig:** C ist ein **positiver Indikator**, kein negativer Beweis. Fehlendes C bedeutet NICHT automatisch Re!

**Schritt 5: Ansagen und Absagen ablesen**
- Direkt aus den Kürzeln beim jeweiligen Spieler – werden nicht abgeleitet!
- Kürzel können aneinandergehängt sein: R=Re, C=Kontra, 9=Keine 90, 6=Keine 60, 3=Keine 30, 0=Schwarz
- **K ist NICHT Kontra!** K allein = Karlchen gemacht (Sonderpunkt). Kontra = C.
- Beispiel: „R9DK" = Re angesagt + Keine 90 angesagt + Doppelkopf

**Schritt 6: Sonderpunkte ablesen**
- F+, K+, K, DK = echte Sonderpunkte (+1 für den Erzielenden)
- F− und K− = nur Statistik-Notizen (wessen Fuchs/Karlchen wurde gefangen) – KEIN negativer Sonderpunkt!
- Sonderpunkte sind teamrelativ: eigene +1, gegnerische −1

**Finaler Sanity Check: Spielwert nachrechnen – IMMER „richtig herum" denken!**

Die zentrale Methodik (häufigste Fehlerquelle bei der Deutung): **Nicht** von einer angenommenen
Grundpunkt-Konstellation ausgehen und schauen, ob sie zur Sp-Zahl passt. Das ist rückwärts und
führt in die Irre. Stattdessen:

1. **Alle sichtbaren Fakten sind Pflicht-Input:** Die Sp-Zahl und ALLE sichtbaren Kürzel (Ansagen,
   Absagen, Sonderpunkte) MÜSSEN in die Rechnung. Eine Re-Ansage *muss* verdoppeln, ein sichtbarer
   Sonderpunkt *muss* rein – das ist nicht verhandelbar.
2. **Dann die passende Grundpunkt-Konstellation suchen**, die (a) mit allen sichtbaren Kürzeln
   konsistent ist, (b) zur Sp-Zahl führt und (c) spielerisch plausibel ist (keine erfundenen
   Extra-Schwellen).
3. **Fehlende Grundpunkte kommen aus GESCHAFFTEN, nicht angesagten Schwellen – NIEMALS eine
   Ansage erfinden, um einen Wert zu treffen!** Wenn die sichtbaren Ansagen den Wert nicht voll
   erklären, ist die Lücke fast immer eine in den **Augen erreichte** Schwelle (Keine 90 / Keine 60
   geschafft = je +1 Grundpunkt, auch ohne Ansage). Diese Schwelle hinterlässt **keine Ziffer** im
   Büchlein, sondern schlägt sich in der **Augen-Range** (`augen_re_min/max`) nieder. Die
   **Verdopplung** steigt ausschließlich durch **real notierte** Re/Kontra-Kürzel – eine Re- oder
   Kontra-Ansage, die nicht auf dem Blatt steht, gibt es nicht. (Lehrbeispiel 10.6., R4·S2: Kontra
   angesagt (×2), Wert 9, Sophia fängt Karlchen (+1). Falsch wäre, eine zweite Ansage zu erfinden
   um auf ×4 zu kommen. Richtig: Gewonnen + Gegen die Alten + **Keine 90 geschafft** + **Keine 60
   geschafft** = 4 Grundpunkte × 2 + 1 = 9. → Re-Augen-Range 30–59, weil Kontra die hohen Augen hat.)
4. **MATHEMATISCH ERZWUNGEN ≠ BESTÄTIGT – das größte Learning vom 10.6.2026!** Wenn ein Wert nur
   dann aufgeht, wenn eine Re/Kontra-Ansage existiert (keine andere Grundpunkt-Konstellation passt),
   ist das ein **Alarmsignal, genau hinzuschauen**, NIEMALS ein Beweis, dass die Ansage da ist und
   NIEMALS ein Freibrief, sie als gelesen zu präsentieren. Vorgehen bei einer solchen Erzwingung:
   a) Sofort in der Ersterfassung mit ⚠️ markieren, nicht erst am Ende der Auswertung.
   b) Aktiv noch einmal genau auf die Zeile schauen, ob das erzwungene Kürzel tatsächlich da steht
      (in aller Regel steht es wirklich da – man hat es beim ersten Lesen nur übersehen).
   c) Erst wenn auch der zweite Blick nichts zeigt: bei Jan/Robert nachfragen, mit der konkreten
      Begründung „nur mit Re/Kontra geht der Wert auf, ohne bräuchte es X Stufen unangesagt".
   Ein eigenes Prüfskript (für jedes Spiel: Wert mit/ohne Verdopplung durchrechnen, prüfen ob nur
   eine Variante eine plausible Stufenzahl ergibt) macht diese Fälle systematisch sichtbar, statt sie
   einzeln zu erraten. Nur echte **Mehrdeutigkeit** (mehrere Lesarten ergeben denselben Wert, keine
   ist erzwungen) ist eine legitime Rückfrage – „erzwungen, aber ungeprüft" ist keine.

Rechenreihenfolge:
- Grundpunkte summieren (Gewonnen, Gegen die Alten, Solo-Punkt, geschaffte/angesagte Absagen)
- **Grundpunkte × Verdopplung** (nur Re/Kontra-Ansagen verdoppeln; Absagen allein nicht)
- **DANACH** Sonderpunkte addieren/abziehen (eigene +1, gegnerische −1)
- Ergebnis muss mit Sp-Spalte übereinstimmen
- **Spielwert beim Solo = was die Gegner bekommen** (einfach), nicht das Dreifache des Solisten!

**„Gegen die Alten" ist ein GRUNDPUNKT, kein Sonderpunkt!** Es wird also mit-verdoppelt (bei
Re/Kontra-Ansage) und gehört in Schritt „Grundpunkte summieren", NICHT zu den Sonderpunkten am Ende.
Grundpunkte = Gewonnen, Gegen die Alten, Solo-Punkt, Absagen. Sonderpunkte (erst nach Verdopplung)
= nur Fuchs, Karlchen, Doppelkopf.

Beispiel-Logik (3.6., R1S1): Sp=4, Re angesagt + Re gewinnt, keine Sonderpunkte.
→ Grundpunkte × 2 = 4 → Grundpunkte = 2 → plausibel „Gewonnen (+1) + Keine 90 geschafft (+1)".
K90 wurde nicht angesagt (sonst stünde das Kürzel da und es wären 3 Grundpunkte → Sp=6).

**Feigheits-Kriterium (Plausibilitäts-Auffälligkeit) – als Stufen-Logik:** Die Schwellen-Stufen
über einer bloßen Re/Kontra-Ansage („ich gewinne") sind: **K90 = 1 Stufe**, **K60 = 2 Stufen**,
**K30 = 3 Stufen**, Schwarz = 4. Faustregel:

- **Bis 2 Stufen geschafft ohne Ansage = unauffällig.** Re/Kontra gesagt + Keine 90 geschafft
  (1 Stufe) ist völlig normal. **Kontra gesagt + Keine 60 geschafft (2 Stufen) geht *gerade noch*
  durch** – nicht meckern, so erfassen wie gelesen.
- **Ab 3 Stufen (Keine 30 geschafft, aber nur Re/Kontra/nichts angesagt) = Feigheitsverdacht** →
  **Finger heben**: erst prüfen, ob eine höhere Ansage (Absage) übersehen wurde, bevor man die
  geschaffte K30 als ungesagt erfasst.

Feigheit heißt: deutlich mehr *geschafft* als *angesagt* (≥3 Stufen). „Angesagt, aber nur knapp
geschafft" ist NIE feige (eine Ansage darf knapp aufgehen). Und auch ein Verdacht ist nur Anlass
zum **Gegenprüfen**, kein Korrektur-Freibrief: Ist das Blatt eindeutig und Robert erinnert nichts,
wird erfasst wie geschrieben – ohne erfundene Ansage.

> **Als systematischer Abschluss-Check formalisiert in Abschnitt 4a (Check C).** Dort steht das
> exakte Level-Mapping aus den Re-Augen. Gezählt wird inklusiv mit „Gewonnen" als unterster Stufe;
> das ist identisch zur Stufen-Zählung hier (K30 ohne Ansage = 3). Lehre vom 22.4.: Diesen Check
> für JEDES Spiel programmatisch laufen lassen, nicht nur stichprobenartig. **Solo-Falle:** Der
> Solopunkt ist ein Grundpunkt, aber keine Augen-Stufe – nicht in den Ansage-Abstand einrechnen.
> Am 22.4. schien Sophias Bubensolo R4S3 zunächst feige (fälschlich als Gew+K90+K60+K30 zerlegt);
> korrekt zerlegt (Gew+Solopunkt+K90+K60) ist die erreichte Augen-Stufe nur K60 (Level 2) → keine
> Feigheit. Der Abend hatte am Ende NULL Feigheiten.

---

## 3a. Standard-Tabellenformat (Anzeige je Runde)

Nach jeder gelesenen Runde wird Jan die Runde in diesem Format gezeigt – konsequent
**nur die Gewinnerpartei**:

| Runde | Spiel | Gewinner | Art | Partei | Ansage | Schwelle | Range | Sonderpunkte (Gew. \| Gegner) | Wert |

- **Runde / Spiel**: Zählung **genau wie im Datenmodell/JSON** – Spiel-Nummer startet in jeder
  Runde neu bei 1 (also „Runde 2, Spiel 1", nicht durchlaufend „Spiel 6"). Auch im Gespräch immer
  so benennen, damit Anzeige und JSON deckungsgleich sind und beim JSON-Bau nichts verrutscht.
- **Gewinner**: Spieler:innen der Gewinnerpartei
- **Art**: N=Normal, H=Hochzeit, A=Armut, BS/DS/FL/… (Solo). Bei H/A die Rollen dazu,
  z.B. „A (Armut: Ro, Retter: Jö)" oder „H (Hochz.: Ro, Eingeh.: Jö)"
- **Partei**: Re oder Kontra (der Gewinner)
- **Ansage**: z.B. „Re (Ro)" – Person in Klammern, wie bei Sonderpunkten
- **Schwelle**: höchste erreichte Schwelle (Gew. / K90 / K60 / K30 / Schwarz / Gegen d. Alten / gescheiterte Absage)
- **Range**: abgeleitete Re-Augen-Range (siehe Abschnitt 10)
- **Sonderpunkte**: erst Gewinner, dann mit „|" getrennt die Gegnerpartei; Person in Klammern;
  Kürzel K+/K−/K/F+/F−/DK
- **Wert**: Spielwertberechnung kurz als Formel, Ergebnis fett. Bei Solo zusätzlich „(Solist +3×Wert)"

Legende immer mitdenken: K+=Karlchen gefangen, K−=Karlchen verloren, K=Karlchen gemacht,
F+=Fuchs gefangen, F−=Fuchs verloren, DK=Doppelkopf.

---

## 4. Sanity Checks

| Check | Was wird geprüft | Wann |
|-------|-----------------|------|
| Delta-Check | Deltas paarweise ±Sp (bzw. Solo-Schema) | Schritt 2 |
| Nullsumme | Summe aller Deltas = 0 | Schritt 2 |
| Re/Kontra-Plausibilität | Passt die Konstellation zu Ansagen/Spieltyp? | Schritt 4 |
| Spielwert-Check | Berechneter Spielwert = Sp-Spalte | Finaler Check |
| Rundenende | Anzahl Spiele = Anzahl Spieler + angesagte Solos | Nach Trennlinie |
| Paarigkeit | F+ muss F− gegenüberstehen (Statistik), K+ muss K− gegenüberstehen (Statistik) | Schritt 6 |
| Plausibilität | Ist das Spiel spielerisch realistisch? (z.B. Schwarz ohne Ansage = sehr unwahrscheinlich) | Finaler Check |
| **Endstand-Abgleich** | **Summe aller Deltas je Spieler = letzter kumulierter Stand im Büchlein** | **Abschluss des Abends** |
| **Spielwert-Rückrechnung** | **Jeder Spielwert unabhängig aus Grundpunkten × Verdopplung ± Sonderpunkten = Sp** | **Abschluss des Abends** |
| **Feigheits-Check** | **Geht der Wert nur auf, wenn ≥3 Level zwischen Ansage und Ergebnis liegen? → Hand heben** | **Abschluss des Abends** |

**Wann nachfragen:**
- Wenn nach eigenem Nachdenken noch echte Unklarheiten bleiben
- Bei Null-Spielen ohne Unterstreichung (wer hat mit wem gespielt?)
- Bei spielerisch unplausiblen Ergebnissen (z.B. sehr hoher Spielwert ohne Ansagen)
- Wenn Re rechnerisch nicht aufgeht und kein C notiert ist

---

## 4a. Verbindlicher Abend-Abschluss-Check (vor dem JSON-Bau!)

Bevor das Import-JSON gebaut wird, IMMER zwei voneinander unabhängige Gesamtprüfungen
durchführen – am besten programmatisch (kleines Python-Skript), das ist schnell und fehlerfrei:

**Check A – Endstand-Abgleich (arithmetisch):**
- Alle Deltas je Spieler über den ganzen Abend aufsummieren
- Ergebnis muss exakt dem **letzten kumulierten Stand im Büchlein** (Spalte, letzte Zeile) entsprechen
- Zusätzlich: Gesamtsumme aller Endstände muss 0 sein
- Findet jeden übersehenen Lese- oder Vorzeichenfehler, der sich sonst versteckt

**Check B – Spielwert-Rückrechnung (inhaltlich):**
- Jeden Spielwert UNABHÄNGIG von den Deltas neu herleiten:
  `(Grundpunkte × Verdopplung) + eigene Sonderpunkte − gegnerische Sonderpunkte`
- Muss den einfachen Spielwert (= Sp, bei Solo Sp/3) ergeben
- Prüft, ob die erfasste Spiel-Logik (Ansagen, Schwellen, Sonderpunkte) den Wert wirklich erzeugt

Erst wenn BEIDE Checks für ALLE Spiele sauber durchlaufen, ist der Abend wasserdicht und das
JSON kann gebaut werden. Die Checks sind unabhängig: A prüft, ob die Zahlen aufgehen, B prüft,
ob die Spiel-Logik den Wert erzeugt. Beide zusammen schließen versteckte Fehler aus.

**Check C – Feigheits-Check (Auffälligkeit, kein Fehler):** Für jedes Spiel den Abstand zwischen
*Ansage* und tatsächlichem *Ergebnis* prüfen. Die Stufen-Leiter (jeweils mitgezählt, **„Gewonnen"
ist die unterste Stufe**): Gewonnen (0) → Keine 90 (1) → Keine 60 (2) → Keine 30 (3) → Schwarz (4).
Eine **Feigheit** liegt vor, wenn `erreichtes Level − angesagtes Level ≥ 3` (Re/Kontra ohne Stufe =
angesagtes Level 0; gar nichts angesagt = Level −1). Beispiele (jeweils 3 Level Abstand):
Re angesagt, Keine 30 gespielt · Keine 90 angesagt, Schwarz gespielt · nichts angesagt, Keine 60
gespielt. **Wichtig: 1 oder 2 Stufen Abstand sind KEINE Feigheit** (normales vorsichtiges Spiel).
**Beim Solo zählt der Solopunkt NICHT als Augen-Stufe** – für den Abstand nur die echten
Augen-Stufen (K90/K60/K30/Schwarz) gegen die Ansage rechnen (Lehre 22.4. R4S3: Wert 9 = Gew +
Solopunkt + K90 + K60; erreichte Augen-Stufe nur K60/Level 2 → Abstand 2 → keine Feigheit).
Bei einer Feigheit die Hand heben und im Spiel-Kommentar vermerken – der Wert ist trotzdem korrekt,
es ist nur eine spielerische Auffälligkeit (jemand hat viel höher gespielt als angesagt). Das
geschaffte Level leitet sich aus den Re-Augen ab, **immer aus Sicht der Gewinner-Partei**
(bei Kontra-Sieg also die Kontra-Augen). Augen-Mapping (Gewinner-Augen): ≥151 = Keine 90,
≥181 = Keine 60, ≥211 = Keine 30, 240 = Schwarz; 121–150 und 91–120 = nur Gewonnen.

**Warum BEIDE nötig sind (Beispiel 3.6.2026):** Beim Solo R1S4 waren in der Prüf-Tabelle
versehentlich Ka und Ja vertauscht (+12 bei Ja statt Ka). Check B lief trotzdem sauber durch –
die Spiel-Logik war ja korrekt. Erst Check A deckte es auf: Endstand Ka/Ja stimmte nicht mit dem
Büchlein. Solche **Übertragungsfehler** (richtig gelesen/gedeutet, aber falsch in Tabelle/JSON
übertragen) fängt nur der Endstand-Abgleich.

**Tipp zur Fehlerlokalisierung:** Wenn Check A scheitert, nicht nur die Endstände, sondern die
**kumulierten Stände Zeile für Zeile** gegen das Büchlein abgleichen (kleines Skript). Eine
Abweichung, die ab einem bestimmten Spiel auftaucht und konstant bleibt, stammt aus genau diesem
einen Spiel. Gegengleiche Abweichungen zweier Spieler (z.B. {Ka −16, Ja +16}) deuten auf eine
Vertauschung/Fehlverteilung genau zwischen diesen beiden.

---

## 5. Arbeitsanweisungen

- **Erst selbst zu Ende denken, dann fragen.** Wenn ein Delta nicht aufgeht oder ein Kürzel unklar ist: erst alle Rechenwege durchgehen, erst dann nachfragen.
- **Spielwert ist immer das Einfache.** Beim Solo: was die Gegner bekommen, nicht das Dreifache des Solisten.
- **Sonderpunkte kommen nach der Verdopplung.** Nie vom bekannten Spielwert abziehen um Grundpunkte zu ermitteln – stattdessen: (Sp − Sonderpunkte) / Verdopplungsfaktor = Grundpunkte.
- **F− ist nur Statistik.** Kein negativer Sonderpunkt, nur eine Notiz wessen Fuchs gefangen wurde.
- **Kürzel gehören zum Spieler davor.** Nie Kürzel der falschen Spalte zuordnen.
- **C ist positiver Indikator, kein negativer Beweis.**
- **Roberts Schrift kennen:** 9↔7, 8↔e, 19↔1J – erst optisch prüfen bevor nachgefragt wird.
- **Fehlende Werte = null**, nie schätzen oder erfinden.
- **Spielwert 1 ⇒ in aller Regel Re-Sieg.** Ein gewonnenes Kontra bringt normalerweise
  „Gewonnen" (+1) UND „Gegen die Alten" (+1) = mindestens 2. AUSNAHME: Gespaltener Arsch
  (genau 120:120) – dort bekommt Kontra NUR „Gegen die Alten" (+1), also Spielwert 1 für Kontra.
  Das ist sehr selten, aber möglich. Im Zweifel über Augen/Kürzel prüfen.
- **Feigheit / Plausi-Auffälligkeit ist ein Anlass zum Gegenprüfen, kein Korrektur-Freibrief.**
  Wenn ein Solist hohe Schwellen schafft, aber gar nichts angesagt hat (≥3 Stufen Abstand =
  „feige"), erst prüfen ob eine Ansage übersehen wurde. Aber wenn das Blatt eindeutig ist und
  Robert sich an nichts erinnert → erfassen wie geschrieben (ohne Ansage), nichts dazuerfinden.
- **Spielwert immer „richtig herum" plausibilisieren.** Alle sichtbaren Kürzel (Ansagen, Absagen,
  Sonderpunkte) sind Pflicht-Input und MÜSSEN in die Rechnung; dann die passende, plausible
  Grundpunkt-Konstellation suchen. Nie von einer angenommenen Konstellation ausgehen und schauen,
  ob sie zufällig passt.
- **„Gegen die Alten" ist ein Grundpunkt** (wird mit-verdoppelt), kein Sonderpunkt. Sonderpunkte
  sind nur Fuchs, Karlchen, Doppelkopf und kommen nach der Verdopplung.
- **3-gegen-1-Regel:** Stimmen drei Deltas überein und eines weicht ab, ist der Spielwert der der
  drei und die eine Zahl falsch gelesen – nicht umgekehrt.
- **Korrektur dreifach gegenprüfen:** Sp-Spalte / optische Re-Inspektion / Folgespiel.
- **Zählung schlägt Roberts Linien; Wellenlinie ≠ Rundenende.** Im Erst-Read Linientypen
  inventarisieren.
- **Kürzel gehören zur Zahl davor, nicht zur optischen Spalte.** Position relativ zu den Zahlen
  schlägt Position relativ zu den Spaltenköpfen.
- **Unterstrichen = Re-Team** (bei Null-Spielen).
- **Runde/Spiel zählen wie im Datenmodell** – Spielnummer startet je Runde neu bei 1.
- **Beide Abschluss-Checks (A und B) sind Pflicht** – B allein übersieht Übertragungsfehler.
- **7↔1 beachten** (Roberts Schrift) – besonders in der Sp-Spalte.
- **NIEMALS eine Ansage erfinden, um einen Wert zu treffen.** Fehlende Grundpunkte = geschaffte
  (nicht angesagte) Schwellen → Augen-Range. Verdopplung nur durch real notierte Re/Kontra-Kürzel.
- **Mathematisch erzwungen ≠ bestätigt.** Erzwungene Ansagen sofort in der Ersterfassung mit ⚠️
  markieren und ZWEIMAL hinschauen, bevor man sie als gelesen präsentiert oder nachfragt.
- **Roberts eigene Fehler sind eine andere Kategorie als Lesefehler:** Personen-Vertauschung bei
  gleichem Betrag, oder kompletter Wert-Fehler mit durchlaufendem Offset. Beide unsichtbar für
  Check A (Quersumme bleibt 0!), nur über Check B / Rückfrage bei Robert auffindbar.
- **Feigheit als Stufen-Logik:** bis 2 Stufen ungesagt geschafft = ok (Kontra + K60 = gerade noch
  durch); ab 3 Stufen (K30 ungesagt) = Verdacht, Finger heben und gegenprüfen.
- **Geber setzt aus (n>4 Spieler:innen).** „−"/Delta 0; Quersumme 0 je Zeile über ALLE Spieler:innen;
  Nullsummen-/±-Prüfung nur über die Aktiven. Fünf sich ändernde Werte in einer Zeile = ein „−"
  wurde als Zahl fehlgelesen.
- **Geber startet je Runde bei Sitz 1; Solo-Geber gibt zweimal** (setzt zweimal hintereinander aus).
- **Spielezahl je Runde aus Zeilen/Solo-Markern ableiten, nie „= Spielerzahl" annehmen.** Verstecktes
  Solo macht aus 5 Spielen 6.
- **Rundengrenzen & Endstand als harte Anker nutzen**, um Runden rückwärts zu verifizieren statt zu raten.
- **Doppelfuchs F+F+ / F−F−** ist möglich (zwei gefangene Füchse) – beide Kürzel hintereinander.
- **Solo in Sp = dreifacher Spielwert.** „12 BS" → einfacher Spielwert 4. Kein Solo-Kürzel in Sp = kein Solo.
- **Sitzposition = Spaltenreihenfolge im Block.** Ganz links = erster Geber = `seat_position` 1, dann
  der Reihe nach (2, 3, 4 …). Immer aus der Excel/dem Block determiniert – nie raten, nie nachfragen.
- **H-/A-Partner determiniert aus den Deltas.** Eingeheiratete:r (Hochzeit) bzw. Retter:in (Armut) ist,
  wer dasselbe Vorzeichen wie der/die H-/A-Markierte hat. Kein ⚠️, keine Rückfrage – nicht daran zweifeln.
- **Rundenstruktur selbst durchzählen, nie aus Trennstrichen.** n Spieler:innen = n Basis-Spiele je
  Runde, +1 je angesagtem Solo. Trennstriche werden in die Excel nicht übertragen und sind ohnehin
  nur ein Hinweis. Die Spielzahl ist maßgeblich.
- **Ungerader Wert bei Re/Kontra-Ansage ⇒ es fehlt zwingend ein Sonderpunkt.** Verdopplung macht
  alle Grundpunkt-Produkte gerade; ein ungerader Wert braucht genau einen ±1-Sonderpunkt. Fehlt das
  Kürzel in der Excel → gezielt nachfragen (war am 4.3. dreimal ein nicht übertragener Doppelkopf).
- **Spaltenverrutscher in der Excel:** Ein kumulierter Stand kann in die Nachbarzelle dupliziert sein.
  Leitsignal: zwei identische Nachbarwerte in einer Zeile + gegengleicher Nullsummen-Bruch über zwei
  Zeilen. Über Anker-Methode + Kürzel-Logik auflösen, nicht raten.
- **Delta schlägt Sp.** Geht das (über Nullsumme + Anker gesicherte) Delta gegen die Sp-Zahl, ist das
  Delta die Wahrheit; die Sp-Spalte ist der „verlierbare" Posten (am 4.3. zwei gegenläufige Sp-Verleser).

---

## 6. Import-JSON Format

> **Entwurf – wird nach Fertigstellung des Datenbankschemas (Phase 1) finalisiert.**
> Das JSON ist **menschenlesbar** gehalten – also mit sprechenden Namen statt echter DB-IDs.
> Ein Import-Script (gebaut von Claude Code, Anweisungen dazu später in der CLAUDE.md) übersetzt
> dieses Format beim Einspielen in die echten Datenbank-IDs.
> Fehlende Werte werden als `null` gesetzt – nie schätzen oder erfinden.

```json
{
  "session": {
    "date": "2026-05-27",
    "group_id": "jan-runde",
    "venue_id": null,
    "status": "completed"
  },
  "rounds": [
    {
      "number": 1,
      "status": "completed",
      "participations": [
        { "player_id": "jan",    "seat_position": 1 },
        { "player_id": "robert", "seat_position": 2 },
        { "player_id": "dani",   "seat_position": 3 },
        { "player_id": "sophia", "seat_position": 4 }
      ],
      "games": [
        {
          "number": 1,
          "game_type": "normal",
          "solo_color": null,
          "augen_re": null,
          "augen_re_min": null,
          "augen_re_max": null,
          "timestamp": null,
          "results": [
            { "player_id": "jan",    "party": "re",     "special_role": null, "points": 2  },
            { "player_id": "robert", "party": "kontra", "special_role": null, "points": -2 },
            { "player_id": "dani",   "party": "kontra", "special_role": null, "points": -2 },
            { "player_id": "sophia", "party": "re",     "special_role": null, "points": 2  }
          ],
          "announcements": [],
          "special_points": []
        },
        {
          "number": 2,
          "game_type": "armut",
          "solo_color": null,
          "augen_re": null,
          "augen_re_min": null,
          "augen_re_max": null,
          "timestamp": null,
          "results": [
            { "player_id": "jan",    "party": "re", "special_role": "retter",  "points": 2  },
            { "player_id": "robert", "party": "re", "special_role": "armut",   "points": 2  },
            { "player_id": "dani",   "party": "kontra", "special_role": null,  "points": -2 },
            { "player_id": "sophia", "party": "kontra", "special_role": null,  "points": -2 }
          ],
          "announcements": [],
          "special_points": [
            { "player_id": "jan",  "type": "fuchs_gefangen", "loser_id": "dani" }
          ]
        }
      ]
    }
  ]
}
```

### Spieltypen (game_type)
| Wert | Bedeutung |
|------|-----------|
| `normal` | Normalspiel |
| `hochzeit` | Hochzeit |
| `armut` | Armut |
| `fleischlos` | Fleischloses Solo |
| `buben_solo` | Buben-Solo |
| `damen_solo` | Damen-Solo |
| `farb_solo` | Farb-Solo (+ solo_color: "karo"/"herz"/"pik"/"kreuz") |
| `stilles_solo` | Stilles Solo |

### Sonderrollen (special_role)
| Wert | Bedeutung |
|------|-----------|
| `solist` | Solist:in |
| `hochzeiter` | Hat die Hochzeit |
| `eingeheiratet` | Hat eingeheiratet |
| `armut` | Hat Armut gespielt |
| `retter` | Hat die Armut gerettet |

### Ansage-Typen (announcements)
| Wert | Bedeutung |
|------|-----------|
| `re` | Re angesagt |
| `kontra` | Kontra angesagt |
| `keine_90` | Keine 90 angesagt |
| `keine_60` | Keine 60 angesagt |
| `keine_30` | Keine 30 angesagt |
| `schwarz` | Schwarz angesagt |

### Sonderpunkt-Typen (special_points)
| Wert | Bedeutung | loser_id? |
|------|-----------|-----------|
| `fuchs_gefangen` | Fuchs gefangen | Ja (wer hat verloren) |
| `karlchen_gemacht` | Karlchen gemacht | Nein |
| `karlchen_gefangen` | Karlchen gefangen | Ja (wer hat verloren) |
| `doppelkopf` | Doppelkopf (40+ Augen) | Nein |

---

## 7. Offene Nachfragen (aktueller Abend)

### Abend 29.4.2026

| Spiel | Nachfrage | Status |
|-------|-----------|--------|
| 14 | Widerspruch R (Ka) vs. H (Ro) | ✓ Geklärt: R gehört zu Ro (Hochzeit+Re), Ja+Ka = Kontra-Sieger |
| 16 | Null-Spiel ohne Unterstreichung – wer mit wem? | ✓ Geklärt: Ja+Ka (Re) gegen Jö+Ro (Kontra) |

Keine offenen Punkte mehr – Abend vollständig.

### Abend 27.5.2026

| Spiel | Nachfrage | Status |
|-------|-----------|--------|
| 8  | Wer hat mit wem gespielt? (Null-Spiel, keine Unterstreichung) | ✓ Geklärt: Ro+So gegen Ja+Da |
| 9  | Fehlende Ansagen – Jan hat Re angesagt, K60 geschafft | ✓ Geklärt |
| 13 | Fehlende Ansage – K30 ohne Ansage unplausibel | Offen – bei Robert klären |

### Abend 3.6.2026

| Spiel | Nachfrage | Status |
|-------|-----------|--------|
| R3/S2 | Re oder Kontra? Wert 4 ohne sichtbare Ansage. Re-Default ⇒ K30 ohne Ansage (unplausibel); Kontra (C vergessen) ⇒ K60, plausibler. Auge kann es nicht entscheiden. | ⏳ Vorläufig als Re-Sieg angenommen (Annahme: Robert hat korrekt aufgeschrieben). Verifikation bei Robert ausstehend – ggf. später korrigieren (dann Schwelle K60, Range 181–210; Wert bleibt 4) |

### Abend 25.3.2026

| Spiel | Nachfrage | Status |
|-------|-----------|--------|
| R1S3 | Wert 1, aber Dani (vermeintl. Gewinner) hat K+ UND F+ → ergäbe 3 | ✓ Geklärt (Jan): Re = Robert+Jan, gewinnen einfach (+1); die 2 gefangenen SP von Dani drehen das Netto → So+Da (Kontra) bekommen trotz Niederlage je +1 |
| R2S2 | Wert 8 nur mit Verdopplung erklärbar, aber nur „9" (K90) sichtbar – erzwungen | ✓ Geklärt (Jan): Robert hat Re angesagt (beim ersten Lesen übersehen) → (Gew+K90 gesch.+K90 ang.+K60 gesch.=4)×2 = 8 |
| R4S1 | Wert 4 ganz ohne Kürzel nach CK-Korrektur → Feigheitsverdacht (K30 ungesagt) | ✓ Geklärt (Jan): Robert hat den Kontra-SIEG vergessen zu verzeichnen → So+Da Kontra: Gew+GgdA+K90+K60 = 4. Keine Feigheit |
| R4S2 | „CDK" bei Sophia, Wert 8 ging mit Doppelkopf nicht auf (→7 oder 9) | ✓ Korrigiert in Excel: nur „C" (Kontra), kein DK. (Gew+GgdA+K90+K60=4)×2 = 8 |
| R4S3 | „CK" stand fälschlich bei R4S1 (Zeilenversatz) | ✓ Korrigiert in Excel: CK gehört zu Robert in R4S3. Ja+Ro Kontra, Ro Karlchen gemacht, Ja fängt Fuchs → (Gew+GgdA+K90=3)×2 +Karlchen +Fuchs = 8 |
| R4S5 | Damensolo Sophia „RDK", Wert 24 ging mit Doppelkopf nicht auf (→27) | ✓ Korrigiert in Excel: Doppelkopf entfernt → (Gew+Solopkt+K90+K60=4)×2 = 8 (Sp 24) |
| R4S6 | F− bei Jan ohne paariges F+ (einziger unpaariger Fuchs) | ✓ Korrigiert in Excel: Sophia „HR9F+" → Sophia fängt Jans Fuchs. (Gew+K90 gesch.+K90 ang.+K60 gesch.=4)×2 +Fuchs = 9 |

Offene Detailpunkte: Bei den Hochzeiten R2S1 und R3S3 ist der/die Eingeheiratete aus dem
Gewinner-Delta abgeleitet (plausibelste Zuordnung), nicht explizit im Blatt vermerkt. Falls
Robert/Jan die echten Eingeheirateten kennen, nachtragen. Keine offenen Werte mehr – Abend
inhaltlich vollständig.

### Abend 10.6.2026

Alle ursprünglich offenen Punkte (R1·S3 Konstellation, R4·S1 Wert-Diskrepanz, vier
„mathematisch erzwungene" Ansagen in R1·S5/R3·S1/R3·S3/R3·S5, diverse Sonderpunkte und
Sonderspiele) sind geklärt – siehe Lernprotokoll und Abschnitt 9. Keine offenen Punkte mehr.

**Status-Typen:** ✓ Geklärt · Offen (im Chat mit Jan zu klären) · **⏳ Vorläufig angenommen,
Verifikation bei externer Quelle (Robert) ausstehend** – mit Default-Annahme weiterarbeiten,
Wiedervorlage-Flag setzen. Diese dritte Sorte greift, wenn weder Logik noch das menschliche Auge
die Frage lösen können.

### Abend 22.4.2026

| Spiel | Nachfrage | Status |
|-------|-----------|--------|
| R1S4 | ⚠️ „1 SP fehlt" (F+ oder K+?) | ✓ Geklärt: Jan K+ (Karlchen gefangen), Ro K− Gegenstück – Wert paarig, Kontostände unverändert |
| R4S1 | Null-Spiel: Re-Team? | ✓ Geklärt (Jan): Re = Ro+So (verloren, +Doppelfuchs), Kontra = Da+Ja (Gewonnen+GgdA) → netto 0. Ro F+F+ ↔ Ja F− **und** Da F− |
| R4S2 | Sonderpunkte? | ✓ Geklärt (Jan): Ja K+ ↔ Da K− (Karlchen). Wert 1 = Gew+K90=2 −1 Karlchen |
| R4S4 | Sonderpunkte? | ✓ Geklärt (Jan): Ja K+ ↔ Da K− (Karlchen) UND Ro F+ ↔ Ja F− (Fuchs). SP heben sich auf → Wert 2 = Gew+K90 |
| R4S3 | Feigheit? | ✓ Keine Feigheit: Wert 9 = Gew+Solopunkt+K90+K60 (×2 Re +DK). Erreichte Augen-Stufe nur K60 (Level 2), Re angesagt → Abstand 2 |
| R4 gesamt | Block unleserlich | ✓ Geklärt: per Anker-Methode (Endstand + Ja/Ro-Spalten vorgelesen) eindeutig rekonstruiert |

Keine offenen Punkte mehr – Abend vollständig.

---

## 8. Lernprotokoll Roberts Schrift

| Beobachtung | Gelernt am |
|-------------|------------|
| Direkt vom Foto lesen klappt gut, wenn konsequent spaltenweise gelesen und per Skript Zeile für Zeile Nullsumme + Delta=Sp geprüft wird – 17 Spiele, nur ein Ziffern-Verleser | 21.1.2026 |
| Spaltenkopf „Ru" = Ro (Robert) – Roberts o kann wie u aussehen | 21.1.2026 |
| 3↔8 in der letzten Zeile (Da −13 war −18): letzte Zeile hat keinen Folge-Anker, Nullsumme der Zeile + Sp-Wert erzwingen die Zahl – Endstand ändert sich damit | 21.1.2026 |
| „C" in der Sp-Spalte kann mit der Zahl zu einem Schnörkel verschmelzen (R1S4 „2C" als „2" gelesen) – Sp-Spalte gezielt auf angehängtes C prüfen, bevor Re-Default greift | 21.1.2026 |
| Wert 1 + C in Sp + kein Sonderpunkt = gespaltener Arsch (Kontra nur GgdA). augen_re_min = augen_re_max = 120 | 21.1.2026 |
| Feigheit ohne Klärungsmöglichkeit (Robert/Jan erinnern nichts): wie geschrieben erfassen (ungesagte Schwellen, Feigheit als Notiz), KEINE Absage erfinden – auch wenn eine Absage-Variante „plausibler" wäre (R2S2 K60, R2S5 K30) | 21.1.2026 |
| Import: `import_session.mjs` setzt venue immer null und das Device-Shell hat kein Netz zu Supabase → Import per Supabase-SQL (ein DO-Block = alles-oder-nichts) mit venue_id; danach Endstand per Abfrage gegenprüfen | 21.1.2026 |
| Reiter-Tippfehler in der JAHRESZAHL möglich (220107 = 07.01.2022 gemeint war 260107 = 07.01.2026); wenn Tag+Monat stimmen, nur Jahr abweicht und alle anderen Reiter aus dem mündlich genannten Jahr sind → Robert-Jahres-Tippfehler, mündliches Jahr nehmen (mit Jan bestätigen). NICHT blind den Reiter nehmen | 7.1.2026 |
| Führende Ziffer 2↔3 verlesbar (21↔31); gegengleicher Nullsummen-Bruch −10/+10 über zwei Zeilen, Anker-Methode erzwingt den wahren Wert, Endstand unberührt | 7.1.2026 |
| „Ungerader Wert + Verdopplung" kann auch ein ZUVIEL gelesener Sonderpunkt sein (Robert schrieb ein Karlchen, das es nicht gab), nicht nur ein fehlender Doppelkopf – beide Richtungen prüfen, nachfragen statt SP zu erfinden | 7.1.2026 |
| Echte Mehrdeutigkeit (mit/ohne Re-Ansage gleicher Wert, eine Variante feigheitsfrei): NICHT die feigheitsfreie Lesart eigenmächtig wählen (Forcing-Verbot), sondern fragen | 7.1.2026 |
| Ein Ansage-Kürzel (R) kann um EINE Zeile verrutscht sein und zwei Spiele zugleich zerstören (obenstehend unlösbar/erzwungen, untenstehend fehlt Verdopplung) – bei „R sprengt seine Zeile" IMMER Zeilenversatz prüfen, nicht nur Lese-Alternativen | 28.1.2026 |
| Nicht „Armut statt Re" (A↔R) deuten, nur weil es den Wert zufällig trifft – erst Zeilenversatz ausschließen (R2S2: Armut-Notnagel traf 2, wahr war: R gehört nach R2S3) | 28.1.2026 |
| Verlorenes Re-Solo: Solist sagt Re an, geht unter; Re verdoppelt trotzdem (×2), Kontra (3 Gegner) gewinnt; Solo hat kein „Gegen die Alten" (R2S3: Kontra Gew+K90=2 ×2=4) | 28.1.2026 |
| Bei Kontra-Sieg Augen-Range aus Re-Sicht SPIEGELN: Kontra K90 geschafft ⇒ Re-Augen 60–89 (nicht 151–180). Verlorenes Re-Solo ist KEINE Feigheit (Re verlor, nicht zu vorsichtig) | 28.1.2026 |
| Ungerader Wert bei Re/Kontra-Ansage ohne SP-Kürzel = fehlender Sonderpunkt → nachfragen (R3S2: Sophias Doppelkopf, von Jan bestätigt; (Gew+K90g+K90a+K60g=4)×2 +DK=9) – bestätigt 4.3. | 28.1.2026 |
| Robert kann die Re-Partei beim Null-Spiel AUSSCHREIBEN („Sophia + Dani Re Partei" in Sp-Sonderspalte) statt zu unterstreichen – noch eindeutiger (R3S3) | 28.1.2026 |
| 8 kann wie „e" aussehen | 27.5.2026 |
| 19 kann wie „1J" aussehen | 27.5.2026 |
| Durchgestrichene erste Spalte = Schreibfehler, ignorieren | 27.5.2026 |
| Null-Spiele: zwei Namen unterstrichen = haben zusammengespielt | 27.5.2026 |
| C in Sp wird manchmal vergessen | 27.5.2026 |
| Ansagen werden manchmal nicht vollständig notiert | 27.5.2026 |
| 10 kann wie 20 aussehen (führende 1 / Schleife) | 29.4.2026 |
| 9 kann wie 5 aussehen | 29.4.2026 |
| F+ kann wie „E+" aussehen – wenn ein F− in der Zeile ist, ist es ein F+ | 29.4.2026 |
| A (Armut) und R (Re) können verwechselt werden | 29.4.2026 |
| Häufigster Fehler: Zeilenversatz beim spaltenübergreifenden Lesen → IMMER spaltenweise lesen | 29.4.2026 |
| Sonderpunkt-/Fuchs-Kürzel sind oft nach rechts gezogen und sehen aus wie Nachbarzeile/-spalte | 29.4.2026 |
| 7 kann wie 1 aussehen (v.a. in der Sp-Spalte) – „7" entpuppt sich oft als „1" | 3.6.2026 |
| 17 (mit Kürzel dahinter) kann wie „1 R" aussehen – führende 1 + Schnörkel verschmilzt | 3.6.2026 |
| Verkritzelte/korrigierte Ziffern: vermeintliche führende Ziffer ist oft Durchgekritzeltes (−15→−5, −2x→−24) | 3.6.2026 |
| Wellenlinie = von Robert durchgestrichene/ungültige Trennlinie (≠ Rundenende) | 3.6.2026 |
| Kürzel-Ketten ragen weit in die optische Nachbarspalte – Zuordnung über Zahl-Position, nicht Spaltenbreite | 3.6.2026 |
| Unterstreichung bei Null-Spiel = Re-Team (ab 4.6.2026 mit Robert so festgelegt) | 3.6.2026 |
| 8 kann wie 4 aussehen (24↔28 am Zeilenrand) | 10.6.2026 |
| 4 kann wie 2 aussehen / 6 kann wie 2 aussehen (−24↔−22, −16↔−22 am Rand) | 10.6.2026 |
| Erfundenes führendes „−": ein Schnörkel/Vorzeile lässt „18" wie „−18" aussehen | 10.6.2026 |
| „9" direkt hinter einer Zahl ist eine Absage-Ziffer (Keine 90), KEIN eigener Stand und kein Vorzeichen | 10.6.2026 |
| Aussetzer-„−" wird leicht als Zahl gelesen → Zeilenversatz (Jans „6F−" gehörte ins Spiel danach) | 10.6.2026 |
| Doppelfuchs F+F+ bzw. F−F− (zwei gefangene Füchse) | 10.6.2026 |
| Solo-Kürzel in Sp: FL = Fleischlos, DS = Damensolo (Wert ist 3-fach, „6 FL" = einfach 2) | 10.6.2026 |
| Doppelfuchs-Fänger/Verlierer können beim ersten Lesen vertauscht aussehen (F+F+/F−F− steht bei wem?) | 10.6.2026 |
| Mathematisch erzwungene Ansagen sind beim zweiten, gezielten Hinschauen fast immer real vorhanden | 10.6.2026 |
| Robert kann ein ganzes Spiel mit falschem Wert verbuchen (nicht nur Personen vertauschen) – Quersumme bleibt trotzdem 0 | 10.6.2026 |
| Anker-Methode: Endstand + 2 vorgelesene Spalten erzwingen eine ganze unleserliche Runde rechnerisch | 22.4.2026 |
| Kürzel kann zur Nachbarzeile gehören – wenn es den Wert seiner optischen Zeile sprengt, über die Zahl zuordnen (RDK gehörte zur Solo-Zeile) | 22.4.2026 |
| Doppelfuchs F+F+ (+2) gleicht Grundpunkt-Sieg von 2 exakt zu Null-Spiel aus | 22.4.2026 |
| PFLICHT: jedes F+ braucht ein F−, jedes K+ ein K− – F+F+ ⇒ ZWEI F−. Geht Paarigkeit nicht auf = Zeilenversatz beim SP, richtige Zeile suchen (nicht erfinden) | 22.4.2026 |
| Bubensolo-Wert 9 = (Gew+K90+K60+K30)=4 ×2(Re) +1(DK); Sp zeigt 3×9 = „27 BS"; im Solo kein „Gegen die Alten" | 22.4.2026 |
| Feigheits-Check für JEDES Spiel programmatisch (≥3 Level Ansage↔Ergebnis, „Gewonnen" zählt mit) – nicht nur stichprobenartig; am 22.4. gab es NULL Feigheiten | 22.4.2026 |
| Beim Solo ist der Solopunkt ein eigener Grundpunkt, aber KEINE Augen-Stufe – beim Feigheits-Check nicht mitzählen (R4S3: Wert 9 = Gew+Solopunkt+K90+K60, nur Level 2) | 22.4.2026 |
| **Grundpunkt-Sieger ≠ positives Delta:** Fangen die Verlierer genug Sonderpunkte, drehen sie das Netto und stehen trotz Niederlage im Plus. NIE „positives Delta = Gewinner-Team" als Skript-Annahme verdrahten – immer aus Ansagen/Spieltyp bestimmen, wer Re ist (R1S3: Re Ro+Ja gewinnt +1, aber Da fängt K+ und F+ → So+Da netto +1) | 25.3.2026 |
| Robert kann einen kompletten Kontra-SIEG vergessen zu verzeichnen (leere Kürzel-Zelle) – fällt nur über Check B auf, sieht sonst wie ungesagte K30 (Feigheit) aus | 25.3.2026 |
| Excel-Reiter-Format `JJMMTT` (z.B. `260325` = 25.03.26); Spalte „Spiel" ganz rechts = Sp-Wert (+ Solo-Marker), Kürzel-Spalte rechts neben jeder Personenspalte | 25.3.2026 |
| Zeilenversatz auch in der digitalen Excel möglich (CK saß ein Spiel zu hoch); Paarigkeits- und Wert-Check finden ihn, dann richtige Zeile suchen – nicht erfinden | 25.3.2026 |
| Mathematisch erzwungene Re/Kontra-Ansage war auch hier real (R2S2: Robert-Re beim ersten Lesen übersehen) – bestätigt das 10.6.-Learning | 25.3.2026 |
| Reiter-Datum (JJMMTT) schlägt mündliche Datumsangabe – `260318`=18.3., nicht 18.6.; Konflikt sofort ansprechen | 18.3.2026 |
| Zwei gegengleiche Nullsummen-Brüche (+10/−10, +9/−9) über zwei Zeilen = EIN verlesener Stand in der oberen Zeile; eine Korrektur repariert beide | 18.3.2026 |
| Führende Ziffer 1↔2 verlesbar (−15↔−25); „0"/Schleife verlesbar (0↔−9) | 18.3.2026 |
| „K" (Karlchen) bei einem Solo ist logisch unmöglich (Damensolo: keine Buben; Fleischlos: kein Karlchen) → Signal für Solo-Typ-Fehler, nicht Sonderpunkt | 18.3.2026 |
| Fehlendes Paar-Gegenstück (F+ ohne F−, K ohne K−) = Leitsignal zum Nachfragen; mehrere „K" entpuppten sich als nicht existent (Robert-Schreibfehler) | 18.3.2026 |
| „A" in der Spielerspalte = Armut (R2S3: Ro A); leicht mit R (Re) zu verwechseln – Spieltyp aus Delta-Muster gegenprüfen | 18.3.2026 |
| Default „Re gewinnt" ist nur Default – Jan-Korrektur R2S5 zu Kontra ließ erst den Wert sauber aufgehen | 18.3.2026 |
| Spaltenverrutscher in der Excel: ein Stand wird in die Nachbarzelle dupliziert (Ro −16 → Jans Zelle); zwei identische Nachbarwerte + gegengleicher Nullsummen-Bruch = Leitsignal | 4.3.2026 |
| Ungerader Spielwert bei Re/Kontra-Ansage ist ohne Sonderpunkt unmöglich (×2 ⇒ gerade) – fehlt das SP-Kürzel, nachfragen, nicht raten (3× vergessener Doppelkopf) | 4.3.2026 |
| Zwei gegenläufige Sp-Verleser am selben Abend möglich (3↔4 und 4↔3); Delta (Nullsumme + Anker) schlägt die Sp-Zahl | 4.3.2026 |
| Sitzposition = Spaltenreihenfolge im Block; ganz links = erster Geber = seat_position 1 (immer determiniert, nie raten) | 4.3.2026 |
| H-/A-Partner (eingeheiratet/Retter) determiniert aus dem Delta-Vorzeichen – kein ⚠️, keine Rückfrage | 4.3.2026 |
| Rundenstruktur selbst durchzählen (n Basis + 1 je Solo), nie aus Trennstrichen (in Excel nicht übertragen) | 4.3.2026 |
| Reiner Excel-Zahlendreher in einem kumulierten Stand (8↔0, −4↔−6) erzeugt gegengleiches +x/−x-Paar über zwei Zeilen; Anker (Zeile davor+danach) erzwingt den wahren Wert, Endstand unberührt – eigenmächtig korrigierbar | 11.2.2026 |
| Gescheiterte Re-Absage: Re sagt Re + Keine 90 an, schafft K90 nicht → Kontra siegt mit (Gewonnen+GgdA+K90 gerissen+K90 angesagt)=4; die **Re-Ansage verdoppelt trotzdem** (×2), auch wenn Re verliert. Re-Augen-Range dann 91–120 (Re unter 120) | 11.2.2026 |
| Bei verlorener Re-Partei steht das R-Kürzel bei der/dem Verlierer:in – nicht mit Kontra-Sieg verwechseln. Re-Team = wer R/Spieltyp hat, Sieger = Vorzeichen | 11.2.2026 |
| Excel-Korrekturrunde von Jan: vergessene R-Ansagen können nachgereicht UND fehlplatzierte Kürzel (unpaariger F+) in die richtige Zeile verschoben werden – nach jeder Jan-Korrektur ALLE Checks neu fahren, auch unveränderte Zahlendreher bleiben sonst stehen | 11.2.2026 |
| Null-Spiel ohne ableitbares Re-Team: Sieger-Mechanik (wer fängt den Fuchs) ist klar, aber party muss Jan setzen; Re kann an den Augen GEWINNEN (Range 121–150) und nur durch verlorenen Fuchs wertmäßig auf 0 fallen | 11.2.2026 |

---

## 9. Vollständig transkribierte Abende

| Datum | Spieler | Spiele | Runden | Offene Fragen | Status |
|-------|---------|--------|--------|---------------|--------|
| 7.1.2026 | Ja, Ka, So, Da | 15 | 3 (R1: 4 Sp. · R2: 6 Sp. inkl. So-Bubensolo + Ja-Bubensolo · R3: 5 Sp. inkl. Ka-Bubensolo) | keine | ✓ Komplett – aus Excel `Roberts_Block2Excel.xlsx` (Reiter `220107` = Robert-Jahres-Tippfehler, korrekt 07.01.2026, von Jan bestätigt). Endstand Ja 35 / Ka 7 / So −3 / Da −39 = Büchlein, alle drei Checks (A/B/C) + JSON→Endstand-Gegencheck sauber. JSON erstellt (`dokorama_import_2026-01-07.json`). 1 eigenmächtige Lese-Korrektur (R3S3 Jan 21→31, führende Ziffer 2↔3; gegengleiches −10/+10-Paar, Anker-Methode, Endstand unberührt). 3 Jan-Korrekturen: R1S2 Sophias „K"(Karlchen) gestrichen (existierte nicht → Wert 9 = (Gew+K90g+K90a+K60g=4)×2 +Fuchs, kein Doppelkopf nötig); R2S1 Jan-Re ergänzt (löste Feigheitsverdacht: (Gew+K90)×2 −Karlchen = 3); R1S3 Kontra-Sieg (C von Robert vergessen) bestätigt (Gew+GgdA+K90+K60=4 +DK+Fuchs = 6). 2 Feigheits-Notizen (R1S3, R3S5: K60 ohne Ansage; Werte korrekt, Jan bestätigte „keine Ansage" für R3S5) |
| 21.1.2026 | So, Da, Ja, Ro | 17 | 4 (R1: 4 Sp. · R2: 5 Sp. inkl. Ro-Fleischlos · R3: 4 Sp. · R4: 4 Sp.) | keine | ✓ Komplett – direkt vom Foto gelesen, Ort Bei Dani (Jan). Endstand So 10 / Da −18 / Ja −2 / Ro 10, alle Checks (A/B/C) sauber. JSON `import_260121.json`, per Supabase-SQL in die DB importiert. 1 eigenmächtige Lese-Korrektur (letzte Zeile Da −13→−18, 3↔8). Jan-Entscheidungen: R1S4 Kontra (C in Sp), R2S1 gespaltener Arsch, R4S2 Re-Default, R4S1 Ro K+/Da K−. 2 Feigheiten als Notiz (R2S2 Re Da+Ro K60 ohne Ansage; R2S5 Ja-Re K30) |
| 29.4.2026 | Ja, Jö, Ka, Ro | 18 | 4 (inkl. 2 Solos in R3, 1 Null-Spiel in R4) | keine | ✓ Komplett |
| 3.6.2026 | Ka, Ja, Ro, Da | 13 | 3 (inkl. 1 Bubensolo in R1, 1 Null-Spiel in R3) | R3/S2: Re/Kontra bei Robert verifizieren | ⏳ Inhaltlich verifiziert (beide Abschluss-Checks ok), 1 Robert-Rückfrage offen; JSON wartet auf Roberts Antwort |
| 10.6.2026 | Ja, Ro, Ka, So, Da (**5 Spieler:innen**) | 23 | 4 (R1: 6 Sp. inkl. Ja-Damensolo · R2: 5 Sp. · R3: 6 Sp. inkl. Ro-Damensolo + Hochzeit · R4: 6 Sp. inkl. Ja-Fleischlos-Solo + Hochzeit) | keine | ✓ Komplett – JSON erstellt (`dokorama_import_2026-06-10.json`), inkl. zwei korrigierter Robert-Schreibfehler (R1·S3 Personentausch, R4·S1 Wert 3→6) |
| 22.4.2026 | So, Da, Ja, Ro | 19 | 4 (R1: 4 Sp. · R2: 5 Sp. inkl. So-Bubensolo · R3: 5 Sp. inkl. Ro-Damensolo · R4: 5 Sp. inkl. So-Bubensolo) | keine | ✓ Komplett – Endstand So 9 / Da −9 / Ja 13 / Ro −13 deckt sich exakt mit Büchlein (kein Robert-Fehler). R4 per Anker-Methode rekonstruiert; Sonderpunkte über Paarigkeitscheck (R4S1 F+F+/2×F−, R4S2 K+/K−, R4S4 K+/K− + F+/F−). R3S4 Damensolo mit Re-Ansage. R1S4 um Jan-K+/Ro-K− ergänzt. JSON ausstehend |
| 25.3.2026 | So, Da, Ja, Ro | 19 | 4 (R1: 5 Sp. inkl. So-Damensolo · R2: 4 Sp. · R3: 4 Sp. · R4: 6 Sp. inkl. Ro-Farbsolo Herz + So-Damensolo) | keine | ✓ Komplett – aus Excel `Roberts_Block2Excel.xlsx` (Reiter `260325`). Endstand So 9 / Da 21 / Ja −15 / Ro −15 = Büchlein. Beide Abschluss-Checks ok, keine Feigheit. JSON erstellt (`import_2026-03-25.json`). 4 Excel-Korrekturen durch Jan (R4S2 DK→C, R4S3 CK-Zeilenversatz, R4S5 DK entfernt, R4S6 F+ ergänzt) + 2 nachgetragene Ansagen (R2S2 Robert-Re, R4S1 vergessener Kontra-Sieg) |
| 18.3.2026 | Ja, Ro, Ka, Da | 14 | 3 (R1: 5 Sp. inkl. Ro-Fleischlos-Solo · R2: 5 Sp. inkl. Ja-Damensolo + Ro-Armut · R3: 4 Sp.) | keine | ✓ Komplett – aus Excel `Roberts_Block2Excel.xlsx` (Reiter `260318`). Endstand Ja −11 / Ro 35 / Ka −7 / Da −17 = Büchlein, beide Abschluss-Checks ok. JSON erstellt (`dokorama_import_2026-03-18.json`). 2 korrigierte Robert-Verschreiber (R2S2 Ja −15→−25, R3S1 Da 0→−9; gegengleiche Paare, Endstand unberührt). Jan-Korrekturen: R2S3 Fleischlos→Armut (Ro A), R2S4 Fleischlos→Damensolo (kein K), R2S5 Re→Kontra, mehrere nicht-existente „K"-Kürzel gestrichen. 3 Feigheiten (R1S4, R1S5, R2S5) nur als Notiz |
| 4.3.2026 | So, Ka, Ro, Ja | 18 | 4 (R1: 5 Sp. inkl. Ja-Fleischlos-Solo · R2: 4 Sp. · R3: 4 Sp. · R4: 5 Sp. inkl. Ka-Damensolo) | keine | ✓ Komplett – aus Excel `Roberts_Block2Excel.xlsx` (Reiter `260304`). Endstand So 18 / Ka −4 / Ro −34 / Ja 20 = Büchlein, beide Abschluss-Checks exakt, keine Feigheit. JSON erstellt (`dokorama_import_2026-03-04.json`). 1 Excel-Spaltenverrutscher korrigiert (R2S1/Spiel 6: Roberts −16 war in Jans Zelle dupliziert → Jan +16; Anker-Methode + Karlchen-Logik). 2 gegenläufige Sp-Verleser (Spiel 3 Sp 3→4, Spiel 8 Sp 4→3; Delta schlägt Sp). 3 nicht übertragene Doppelköpfe ergänzt (von Jan bestätigt: S7 So, S12 Ja, S13 Ka) – nötig, weil ungerade/zu kleine Werte bei Verdopplungsansage sonst nicht aufgehen. S5 Null-Spiel: Re = Ja+Ka (einfach gewonnen, dann Karlchen an Ro verloren → netto 0). Rundenstruktur selbst durchgezählt (Solos in Spiel 2 + 15) |
| 11.2.2026 | So, Ka, Ro, Ja | 17 | 4 (R1: 4 Sp. · R2: 4 Sp. · R3: 4 Sp. inkl. 1 Null-Spiel · R4: 5 Sp. inkl. Ja-Damensolo) | keine | ✓ Komplett – aus Excel `Roberts_Block2Excel.xlsx` (Reiter `260211`). Endstand So −2 / Ka −4 / Ro −8 / Ja 14 = Büchlein, beide Abschluss-Checks (A+B) exakt. JSON erstellt (`dokorama_import_2026-02-11.json`). seats So1/Ka2/Ro3/Ja4. 2 reine Excel-Zahlendreher eigenmächtig korrigiert (R1S3-Zeile So 8→0; R3S4-Zeile Ka −4→−6; beide gegengleiche Paare, Endstand unberührt). 1 Jan-Korrekturrunde löste 4 Flags: R1S3 Ja-Re nachgereicht (Wert 7 = (Gew+GgdA+K90 gerissen+K90 ang=4)×2 − So-Fuchs), R2S4 Ka-Re nachgereicht (analog Wert 9 + So-Fuchs), R3S2 unpaariger Ka-F+ in die richtige Zeile (Null-Spiel R3S1) verschoben → Wert 3 sauber, R4S5 R aus „RDK" entfernt → Wert 1 (Gew+GgdA − Ro-DK gegnerisch). R3S1 Null-Spiel: Re = Ja+So (Jan gesetzt), gewinnt augenmäßig, Ka(Kontra) fängt Jans Fuchs → wertmäßig 0. 1 Feigheit als reine Notiz (R4S1 Ja-Damensolo: K60 geschafft, nichts angesagt – Wert korrekt) |

---

## 10. Augen-Felder: echt vs. historisch

Roberts Büchlein enthält keine Augenzahlen. Stattdessen lässt sich aus dem Spielwert und den
Ansagen/Absagen eine exakte Range ableiten (immer genau 29 Punkte breit):

| Feld | Wann gesetzt | Bedeutung |
|------|-------------|-----------|
| `augen_re` | Nur bei App-Erfassung | Echter gezählter Wert |
| `augen_re_min` | Nur bei historischem Import | Untergrenze der Range |
| `augen_re_max` | Nur bei historischem Import | Obergrenze der Range |

Nie `augen_re` UND `augen_re_min/max` gleichzeitig setzen.

**Range-Grenzen** (aus Sicht der Re-Partei, Gesamtaugen = 240):
- Kontra gewinnt (gespaltener Arsch oder knapp): augen_re 91–120
- Re gewinnt knapp (nur Gewonnen): 121–150
- Keine 90 geschafft: 151–180
- Keine 60 geschafft: 181–210
- Keine 30 geschafft: 211–239
- Schwarz: 240 (exakt, keine Range)

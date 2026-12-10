# Felix: Prompt-Abgleich und Uebergabe

Stand: 2026-12-07. Gueltig fuer die interne FexoBooth V2 und den deutschen
Assistenten Felix, nicht automatisch fuer den niederlaendischen Mark.

## Folgepruefung vom 07.12.2026

### Umfang und aktiver Stand

- Gmail buero@fexon.de: Suchzeitraum 30.11.-07.12., 13 Berichte mit Betreff
  "Anruf bei Technik-KI", alle vollstaendig gelesen, keine weitere Ergebnisseite.
  Alle 13 stammen von Felix am 03.-05.12.; zwei ohne transkribierten
  Anruferbeitrag. Keine neueren Anrufe in der sichtbaren Fonio-Liste.
- Zusaetzlich acht franzoesische Berichte vom 30.11.-03.12. gelesen;
  getrennt von Felix bewerten. Einer davon liegt vor dem gemeinsamen
  Aktivierungszeitpunkt am 30.11., 12:29 Uhr. Keine neuen Mark/NL-Berichte
  in diesen Suchergebnissen; keine Aussage ueber ungepruefte Archive.
- Aktives Felix-Promptfeld direkt in Fonio gelesen: normalisiert 59.187
  Zeichen / FNV32 3302292456, identisch mit der dokumentierten Fassung vom
  30.11. Allgemeine Spracheinstellung: Deutsch. Keine Nacht-Rueckrufregel
  im Prompt oder in der sichtbaren Regeln-Seite. Weiterhin Formulierung
  "Wir rufen Sie so schnell wie moeglich zurueck" und keine Servicezeiten.
  Die spaeter besprochene Nacht-Absicherung ist in diesem Prompt nicht enthalten.
- Gespraechstranskripte, nicht unabhaengig angehoertes Audio. Endgrund des
  vorzeitigen Abschieds sowie beide Rueckruf-Faelle direkt in Fonio geprueft.
  Nachstehende Uhrzeiten sind Anrufbeginn laut Liste, nicht Mail-Eingang.
  Aktueller Prompt belegt keinen lueckenlosen historischen Konfigurationsstand.

### Priorisierte Befunde

1. **Unbegruendeter Abschied bleibt bestehen.** 03.12., 13:19 Uhr: Drucker
   startet nicht, roter Verteilerschalter dunkel. Auf die offene Frage zur
   Steckdosenpruefung sagt der Kunde nur "Ah." Felix verabschiedet sich
   unmittelbar. Endgrund: "Assistent hat das Gespraech beendet", 1:35.
   Weder Loesung noch Abbruchwunsch oder Eskalation bestaetigt.
   [Anruf](https://app.fonio.ai/inbox?id=af3aefae-cb3a-48d5-a5e1-abdc4a91afcd).
2. **Sprachbarriere ohne brauchbare Uebergabe.** 05.12., 19:33 Uhr:
   englischsprachiger Kunde meldet Kameraproblem und sagt mehrfach, dass er
   Deutsch nicht versteht. Felix setzt deutsche Diagnosefragen fort und
   behauptet, nur Deutsch zu sprechen. Kein abgeschlossener Rueckruf im
   Protokoll. Sprachkonfiguration und gewuenschten Fallback klaeren;
   nicht ohne Freigabe auf mehrsprachigen Betrieb umstellen.
   [Anruf](https://app.fonio.ai/inbox?id=673fb5af-f300-40e7-b72a-5e8f2989aa34).
3. **Rueckrufaktion doppelt.** 03.12., 16:22 Uhr, Papierlade: nach bereits
   erfolgter Aktion loest ein weiteres "Ja" dieselbe Aktion erneut aus
   (1:47 und 1:52). Erste Antwort: booking_number_missing, status=ok,
   recorded=false; Weitergabe per SMS vorgesehen. Fonio zeigt eine versendete
   Team-SMS. Dashboard-eintrag scheitert mit HTTP 404. Zwei Aktionen beweisen
   hier weder zwei Tickets noch zwei SMS. Unnoetige Wiederholung unterbinden;
   Protokollierung ohne Buchungsnummer separat pruefen.
   [Anruf](https://app.fonio.ai/inbox?id=baa31045-3437-4f9e-ae31-323d140f9da0).
4. **Mehrfachdruck zu pauschal zugesagt.** 05.12., 20:38 Uhr: Felix trennt
   zwar aktuelles Ergebnisbild von verlassenen Aufnahmen, sagt aber bereits,
   man koenne das sichtbare Foto nochmals drucken. Gebuchtes Drucklimit und
   Multiprint fehlen. Laut bestaetigter Regel haengt dies vom gebuchten
   Upgrade ab; Erfolg ist durch "Probiert erst mal" nicht bestaetigt.
   [Anruf](https://app.fonio.ai/inbox?id=106bf5c3-46a4-493c-938e-b41d498f67dd).
5. **Papierstau: unklarer Zustand und gebuendelte Anweisungen.** 05.12.,
   17:29 Uhr: mehrere Schritte und Fragen in einer Antwort. Auf "Gibt es
   noch eine Fehlermeldung?" folgt "Jap", dann "Prima" und Drucktest.
   Kunde antwortet auf die Druckerfolgsfrage "Nein"; Gespraech endet ohne
   nachgewiesene Loesung. Nicht als bestaetigt behobenen Papierstau werten.
   [Anruf](https://app.fonio.ai/inbox?id=a205515a-6ab6-4baa-8640-3b503d2d0a4d).

### Positive Stellen und Grenzen

- 04.12., 17:00 Uhr: Kamerafehler nach einem Hard-Reset behoben. Felix prueft
  nicht nur das verschwundene Symbol, sondern eine echte Aufnahme; Kunde
  bestaetigt "Hat geklappt, super." Reset-Anleitung trotzdem nicht durchweg
  sauber: anfangs verneinte Sichtbarkeit der Verteiler-LED wird nicht geklaert.
  [Anruf](https://app.fonio.ai/inbox?id=3279f39d-7749-4298-a843-4539d576a06d).
- 05.12., 10:57 Uhr: Rueckruf nach Strompruefung und Zustimmung einmal
  ausgeloest; Dashboard-eintrag und Team-SMS laut Fonio erfolgreich. Das
  beweist die Weitergabe, nicht einen tatsaechlich erfolgten Mitarbeiterrueckruf.
  Der pauschale Rat zu Elektriker/Verteileraustausch ist nicht der freigegebene
  Standardablauf. Im vorherigen Anruf wird ein abgelehnter Rueckruf respektiert.
  [Rueckruf](https://app.fonio.ai/inbox?id=8175db84-0dfe-40a0-9e59-1e446ee4bf32).
- Keine App-/QR-Faelle oder Nachtanrufe in diesen 13 Felix-Berichten;
  Wirksamkeit der entsprechenden Aenderungen deshalb nicht beurteilbar.
- Die Collage-Bestaetigungsfrage vom 04.12. ist kein nachgewiesener Defekt.
  Lokaler session.py-Code zeigt "Nochmal/Weiter"; kein Kunden-Automatikschalter
  im geprueften Ablauf. Das angebotene Einzelbild-Upgrade loest aber nicht
  den Wunsch nach einer automatischen Vierer-Serie. Kunden-Softwareversion unbekannt.

### Frankreich separat

- 03.12.: Kunde fragt wiederholt nach Papiermenge und Nachlieferung. Marc
  wiederholt stattdessen "15 Stunden" und spricht von Rollen/Kassetten.
  Die Mengen-/Materialaussagen hier nicht als richtig bestaetigt; dafuer
  fehlen gepruefte FR-Produktvorgaben. Nachlieferung nur per E-Mail verwiesen.
  [Anruf](https://app.fonio.ai/inbox?id=72344932-887c-4f0d-887d-92f372a3e639).
- 30.11./01.12.: derselbe Anrufer meldet ausgebliebene DPD-Abholung,
  bereits vier E-Mails und fehlende Transportmoeglichkeit. Marc empfiehlt
  zunaechst eine weitere Mail, anschliessend Warten. Keine geloeste Abholung
  oder nachgewiesene menschliche Uebernahme im Gespraech.
  [Folgeanruf](https://app.fonio.ai/inbox?id=872ce71a-f71b-4f82-b352-0db1ba9fdf96).

Nur Pruefprotokoll fortgeschrieben. Keine Live-Einstellungen, Prompts,
Kundenaktionen oder Software geaendert. Keine Loesungsquote aus den
unterschiedlichen Anliegen und unvollstaendigen Ergebnissen ableiten.

## Live-Aktualisierung vom 30.11.2026

Christian beauftragt nach der Folgepruefung: "trag das jewils bei fonio ein!"
Beide Assistenten getrennt aktualisiert, keine deutsche Rueckrufaktion nach
Niederlande uebernommen. Gemeinsamer eindeutiger Folgezeitraum: **Anrufbeginn
ab 30.11.2026, 12:29 Uhr MEZ / 11:29 UTC**.

| Assistent | Lokale aktive Datei | Gespeichert am 30.11. (MEZ) | Zeichen / FNV32, LF und trim |
|---|---|---|---|
| Felix / fexobox Technik | `HOTLINE_PROMPT_FELIX_KOMPAKT.md` | zwischen 12:27:52 und 12:28:03 | 59.187 / 3302292456 |
| Mark / fexobox Niederlande | `HOTLINE_PROMPT_MARK.md` | zwischen 12:28:13 und 12:28:27 | 51.316 / 3523079681 |

Die UI zaehlt jeweils den letzten Zeilenumbruch mit: 59.188 und 51.317.
Vor Schreiben beide Felder gegen die zuvor gelesenen Fassungen geprueft;
nach Speichern jeweils neu geladen und vollstaendigen Feldinhalt erneut mit
der lokalen Datei verglichen. Speicherung und sichtbare Agentenzuordnung
verifiziert. Vorher: Felix 56.023 / 3252404025; Mark 44.872 / 1238781415.
Marks unveraenderter Vorher-Export liegt unter
`snapshots/HOTLINE_PROMPT_MARK_2026-11-30_VORHER.md`.

- Beide: Box-Aufnahmeprogramm und Handy-App vor der Ablaufwahl unterscheiden;
  bei weissem Bild innerhalb der Fotoserie keine Handyinstallation/QR-Diagnose,
  keine unbelegte Ursache oder normale Verarbeitungsdauer behaupten.
- Gezielte Klaerung von "KI" / "glaube ich" / wiederholter Anweisung;
  kein Abschied oder Erfolg daraus ableiten, ausdruecklichen Abbruch respektieren.
- Reset-Grenzen, kein pauschales Ziehen aller USB-Stecker, keine Fehlerdiagnose
  allein aus physischem USB-Blinken; PIN nennen statt erfragen, Papier- und
  Farbkassette trennen, interne Speicherung und Downloadweg nicht auslassen.
- Felix: Rueckruf erst nach Angebot/Zustimmung, nicht allein wegen fehlender
  Buchungsnummer; bekanntes Thema uebernehmen. Aktuelles Ergebnisbild vor
  pauschaler Nachdruck-Ablehnung von aelteren Aufnahmen unterscheiden.
  Langfassung inhaltlich synchronisiert. E, F und H unveraendert erhalten.
- Mark: bestaetigte WLAN-Daten, App-Nachbuchung/settings.json, Spampruefung,
  sichtbarer Box-QR und gestartete Handy-App. Online-Galerie nach Rueckversand
  getrennt. Alte zehnminuetige Ausschaltanweisung durch PIN-Ausgang und
  eingeschaltetes Abarbeiten alter Druckauftraege ersetzt. E-Mail-Eskalation
  und gesamte FAQ-/Preis-/Rueckgabe-/Firmeninfo-Sektion unveraendert erhalten.
- 76/76 statische Text-/Erhaltungspruefungen bestanden, `git diff --check`
  ohne Fehler. Keine Testanrufe oder Kundenaktionen ausgeloest. Startnachrichten,
  Fonio-Aktionen, maximale Dauer und V2-Software nicht geaendert. Speicherung
  und Textpruefung beweisen noch keine erfolgreiche Befolgung im Gespraech.
- Die Prompts bleiben ueber Fonios 12.500-Zeichen-Hinweis. Kein eigenstaendiger
  Umbau in eine Wissensbasis und keine ungepruefte Kuerzung vorgenommen.

[Felix in Fonio](https://app.fonio.ai/agents/97e23c74-f5b7-4e74-ad55-db264ff47fd0/prompt),
[Mark in Fonio](https://app.fonio.ai/agents/cabd5ccd-3c7a-4e20-8571-c1af1af52131/prompt).

## Folgepruefung vom 30.11.2026

### Umfang und Versionsnachweis

- Zeitraum: ab 23.11.2026, 12:41 Uhr MEZ (11:41 UTC), bis zur Pruefung am
  30.11. Gmail-Suche nach `subject:"Anruf bei Technik-KI"` fuer 23.-30.11.:
  34 Berichte vollstaendig gelesen, keine weitere Ergebnisseite.
- Davon 28 Felix und sechs Mark. Fonio mit Agent `fexobox Technik` und exakt
  diesem Zeitfilter: 28 Ergebnisse, zusaetzlich null archivierte Ergebnisse.
  Felix-Verteilung: 23.11. drei, 25.11. zwei, 26.11. sieben, 27.11. sieben,
  28.11. neun. Keine neuen Felix-Eintraege am 29./30.11. zum Pruefzeitpunkt.
- Fuenf Felix-Protokolle enthalten keine Anruferzeile; das beweist nicht,
  dass auf der Leitung kein Ton vorhanden war. 23 enthalten Kundenbeitraege.
  In 15 Gespraechen jeweils eine Ausfuehrung von `Rueckruf anfordern`.
- Aktiven Fonio-Prompt am 30.11. aus dem Feld gelesen: weiterhin 56.024 Zeichen,
  normalisiert 56.023 / FNV32 3252404025, identisch mit der lokalen Kompaktfassung
  vom 23.11. Kein kontrollierter Vorher-nachher-Test und kein historischer
  Konfigurationsnachweis fuer jede einzelne Gespraechsminute.
- Grundlage sind Transkripte; kritische Stellen, Endgruende und drei
  Rueckrufergebnisse zusaetzlich direkt in Fonio kontrolliert. Keine unabhaengige
  Audioauswertung. Mail-Eingangszeit/Detaildatum nicht als Anrufbeginn ausgeben;
  die Fonio-Liste zeigt den frueheren Beginn.

### Wichtigste Befunde

1. **Box-Programm mit Handy-App verwechselt.** Am 28.11., Beginn 17:05 Uhr,
   beschreibt der Kunde einen weissen Bildschirm nach Foto 1. Selbst nach
   "Die App ist auf dem Tablet installiert" verlangt Felix die Handy-App,
   WLAN und QR-Kopplung. Erst bei 7:36 kommt der Kunde auf das eigentliche
   Problem zurueck. Die pauschale Prompt-Verzweigung "App-Fragen direkt zu I"
   braucht eine Geraeteabgrenzung; die Aufnahme an der Box darf nicht von einer
   Handy-App abhaengig dargestellt werden.
   [Anruf, 19:49 Minuten](https://app.fonio.ai/inbox?id=d7ad3858-a1db-4dfc-b25e-d605a89e9128).
   Bei 18:13 folgt nur "Glaube ich" auf die Druckfrage. Kein bestaetigter
   Ausdruck, kein Rueckruf. **Fonio beendet bei 19:49 wegen maximaler
   Gespraechsdauer**, nicht wegen nachgewiesener Loesung. Der Schluss ist
   daher kein Beleg fuer ein absichtliches vorzeitiges Erfolgsende durch Felix.

2. **Unklare Antwort fuehrt weiterhin zum Abschied.** Am 27.11., 14:28 Uhr,
   bestaetigt der Kunde die Buchungsnummer. Auf die Problemfrage steht nur
   "KI" im Transkript, dann verabschiedet sich Felix. Fonio-Endgrund:
   "Assistent hat das Gespraech beendet", Dauer 0:56. Hier fehlt die am
   23.11. eingefuehrte gezielte Klaerung.
   [Kurzer Anruf](https://app.fonio.ai/inbox?id=379296c4-0dbd-4437-924d-cf4dbd92c6d8).
   Der folgende Anruf derselben Nummer beschreibt den ausgefallenen Drucker:
   [Folgeanruf](https://app.fonio.ai/inbox?id=3cd2ec5a-42cf-4e57-9b59-aad64cf801d1).

3. **Unbelegte Hardware-Anweisungen trotz vorhandener Grenzen.** Am 26.11.
   fragt Felix trotz "komplett dunkel" nach Bildschirmsymbolen, wertet das
   blosse Wiederholen von "Blitzsymbol" als Sichtbestaetigung und laesst
   schliesslich alle USB-Stecker herausziehen/wieder einstecken sowie den
   Verteiler vom Strom trennen. Diese Schritte stehen nicht im freigegebenen
   Dunkelbild-Ablauf. Nicht mit erlaubtem Umstecken des Foto-USB-Sticks verwechseln.
   [Schwarzes Display, 8:11 Minuten](https://app.fonio.ai/inbox?id=2e63b8eb-4484-47d4-a148-72221f8fd4e0).
   Im Drucker-Folgeanruf vom 27.11. laesst Felix trotz stabilem rotem Schalter
   die ganze Box ausstecken; Runbook A sieht hier Drucker-Einschalten und
   bei weiter schwarzem Druckerdisplay Rueckruf vor.

4. **Reset-Schleifen und ungesicherte Deutungen.** Am 25.11. dauert ein Fall
   17:46 Minuten, inklusive erneutem Hard-Reset nach dem ersten Neustart;
   "D steht fuer den Betriebsmodus" ist im Prompt nicht belegt.
   [Anruf](https://app.fonio.ai/inbox?id=74c52277-fe1a-4f68-8566-e77782c6087e).
   Am 26.11. wird kurzes Druecken als Ausschalten beschrieben und spaeter das
   Blinken des physischen USB-Sticks als Verbindungsfehler behandelt. Der
   freigegebene USB-Ablauf bezieht sich dagegen auf Statussymbol und Warntext
   am Tablet. Nach Hard-Reset wird nochmals ein Neustart vorgeschlagen.
   [Fotoaufnahme, 10:25 Minuten](https://app.fonio.ai/inbox?id=bb26e484-6f2b-4cd4-b1f5-ff4da6e220a0).

### Weitere Abweichungen und positive Stellen

- 28.11., Papierstau: Felix fordert den Kunden auf, die vier PIN-Ziffern
  vorzulesen, statt bei sichtbarem PIN-Feld 2015 anzuleiten. Anschliessend
  erfindet er Schliessen durch Antippen des Fehlerfensters. Am Ende erkennt
  er den fortbestehenden Fehler und fordert einen Rueckruf an.
  [Anruf](https://app.fonio.ai/inbox?id=dd36cd73-ce79-49df-b5cd-5cda4b1ce1f6).
- 26.11., Papierkassette: nach dem richtigen STOP-Klappen-Hinweis folgen
  Vermutung einer falschen Kassette und unbelegte Entriegelungsanweisungen;
  die vorgesehene Bildanleitung wird nicht genutzt.
  [Anruf](https://app.fonio.ai/inbox?id=e8a5f24d-9bbd-4be8-a766-e6939abbcaf9).
- 23.11., USB bleibt unerkannt: Rueckruf statt Erklaerung der internen
  Speicherung, des moeglichen Weiterbetriebs und des E-Mail-/Downloadwegs
  nach Runbook B. Diese fachlichen Regeln sind bereits bestaetigt.
  [Anruf](https://app.fonio.ai/inbox?id=78f46c4b-210d-4841-a784-17fd7331270a).
- 28.11., traege Box: mehrfach "Ich bin noch nicht so weit", dennoch weitere
  Ergebnisfragen; anschliessend erneuter Anruf. Warteverhalten bleibt ein
  Befund, wird nicht entgegen Christians bisheriger Priorisierung umgebaut.
  [Anruf](https://app.fonio.ai/inbox?id=f6c5c05b-581a-4333-945f-cf7f2f032dad).
- Positiv: Am 26.11. folgt auf "Ich glaube, jetzt funktioniert's" ein echter
  weiterer Fototest; dessen erneutes Scheitern wird erkannt, nicht als geloest
  gewertet. Die Designaenderung wird am selben Tag korrekt als kostenpflichtig
  und durch fexobox freizuschalten beschrieben.
  [Designanruf](https://app.fonio.ai/inbox?id=ee2ef0b1-20ab-4c60-8cd5-9776aeaec507).
- "Kopie" am 28.11.: Aussage zu alten Bildern entspricht der Regel, aber
  Felix klaert nicht, ob der Kunde noch im aktuellen Ergebnisbild ist.
  Vor pauschalem Ausschluss mit dem bereits bestaetigten Multiprint-Fall abgrenzen.
  [Anruf](https://app.fonio.ai/inbox?id=a41ddda2-6d2c-45c8-868e-e5702339b6ee).

### Aktionen und technische Abgrenzung

- Drei Rueckrufaktionen direkt aufgeklappt: einmal `callback_recorded` /
  `recorded=true`, einmal `booking_number_missing`, einmal `booking_not_found`.
  In allen drei Faellen steht danach ein Team-SMS-Versand im Fonio-Protokoll.
  Bei fehlender/unbekannter Nummer scheitert der Dashboard-Eintrag mit 404;
  das ist **kein Beleg fuer einen verlorenen Rueckruf**. SMS-Protokoll ist
  wiederum kein Nachweis, dass der Mitarbeiter schon zurueckgerufen hat.
- Im Fall mit fehlender Buchungsnummer wird die Aktion bei 0:45 ausgefuehrt,
  erst bei 0:47 angeboten und bei 0:59 vom Kunden gewuenscht. Allein "Im
  Display kann ich nichts ablesen" rechtfertigt nicht, die Diagnose auszulassen.
  [Anruf](https://app.fonio.ai/inbox?id=8d48d209-a150-40ef-93ed-d43caa866a64).
- Zwei unterschiedliche Buchungen melden am 26./28.11. weisse Bilder bzw.
  lange Wartezeiten innerhalb der Fotoserie. Das ist auch ein moeglicher
  V2-Software-/Geraetefall. Boxzuordnung, Versionen und Dev-Logs fehlen;
  gemeinsame Ursache, Kamera-, Speicher- oder Lichtfehler nicht behaupten.

### Niederlande: am 30.11. bestaetigte Abgrenzung

Sechs Mark-Berichte separat gelesen, nicht als Fehlverhalten der deutschen
Promptfassung gewertet. Vier Anrufe derselben Nummer am 27.11. drehen sich um
WLAN/QR: wechselndes Passwort und angebliche Aufkleber, keine Frage nach spaeter
Nachbuchung/settings.json; im letzten Gespraech Erfolg behauptet, obwohl der
Kunde erst ausprobieren will.
[WLAN](https://app.fonio.ai/inbox?id=75bbcccc-46f0-44fc-abc0-50082a1c0421),
[QR](https://app.fonio.ai/inbox?id=47eb642c-8a12-4720-9cc4-6e006ebf82cd).
Zwei Druckerfaelle vom 28.11. enden mit E-Mail-Verweis statt Rueckruf; einer
enthaelt die Aussage, ausserhalb der Oeffnungszeiten gebe es keine weitere
telefonische Hilfe. Christian hat die beiden Multiple-Choice-Fragen beantwortet:

- Fuer niederlaendische V2-Boxen gelten dieselben App-Regeln wie in Deutschland:
  WLAN `fexobox-gallery`, Passwort `fotobox123`, bei spaeter Nachbuchung neue
  settings.json nach E-Mail-Anleitung aufspielen. Die Behauptung wechselnder
  Passwoerter und die fehlende Nachbuchungspruefung sind damit fachliche Fehler.
- In den Niederlanden bleibt E-Mail der vorgesehene Eskalationsweg. Das fehlende
  Rueckrufangebot deshalb **nicht** als Fehler werten und keine deutsche
  Rueckrufaktion ungefragt in Mark uebernehmen. Diese Antwort bestaetigt keine
  konkrete Reaktionsfrist, Mailadresse oder Oeffnungszeit.

[Druckerfall](https://app.fonio.ai/inbox?id=70c3b71a-3844-44f5-b602-bd320999b042).

**Stand bei Abschluss der Analyse:** Zunaechst nur Pruefungsdokumentation
aktualisiert. Anschliessend von Christian freigegebene Promptaenderungen siehe
Live-Aktualisierung oben. Kein V2-Code und keine Kundenaktionen geaendert.
Belastbare Gespraechstests und Auswertung neuer Anrufe bleiben erforderlich.

## Live-Aktualisierung vom 23.11.2026

Auf Christians ausdruecklichen Auftrag direkt in Fonio gespeichert, gegen
12:40 Uhr MEZ (Europe/Berlin). Speichern bestaetigt zwischen 12:39:48 und
12:40:07 Uhr; danach Seite neu geladen und den vollstaendigen Feldinhalt erneut
verglichen. Fuer einen eindeutigen Folgezeitraum Anrufbeginn ab 12:41 Uhr nutzen.

- Aktive Datei: `HOTLINE_PROMPT_FELIX_KOMPAKT.md`. Vorher 55.128 Zeichen,
  FNV32 820915727; nachher 56.023 Zeichen, FNV32 3252404025 (LF, trim).
  Die Fonio-Anzeige zaehlt den abschliessenden Zeilenumbruch mit: 56.024 Zeichen.
- Unklare oder widerspruechliche Antworten gezielt zum offenen Schritt klaeren;
  vor Erfolg eine konkrete Ergebnisfrage. Eindeutiges Ja darauf akzeptieren,
  Gaestegespraeche oder blosses Danke nicht. Bei "noch nicht" weiter abwarten.
- Spaeteres Testen/Abbruch respektieren, Ergebnis aber nicht als geloest werten.
- Separate Mailbox-Frage entfernt. Die vorhandene Aktionsbeschreibung definiert
  `mailbox_ok` weiterhin als geaeusserte Kundenzustimmung. Daher ohne solche
  Aussage `nein`, nur bei von sich aus ausdruecklicher Erlaubnis `ja`; keine
  Zustimmung erfinden. Parameter, Webhook und Team-Ablauf nicht umkonfiguriert.
- Langfassung inhaltlich synchronisiert. Vorschau-SMS, Startnachricht,
  Wartezeiten und technische Runbooks in diesem Schritt unveraendert gelassen.
- 40 statische Textpruefungen und `git diff --check` bestanden. Speicherung
  nach Neuladen verifiziert; kein Testanruf und keine Kundenaktion ausgeloest.
  Die tatsaechliche Befolgung ist erst an weiteren Gespraechen nachweisbar.

Grundlage: 15 Felix-Anrufe seit 17.11., 11:30 Uhr bis zur Pruefung am 23.11.;
sechs Rueckruf-Anrufe. Andere Sprachassistenten nicht Felix zurechnen.
Im App-Anruf vom 19.11. wurde trotz "ich habe noch nicht" verabschiedet
([Protokoll](https://app.fonio.ai/inbox?id=e69cd528-0496-4068-8e6a-ea63b5ebbb1b)).
"Das werden wir ausprobieren" im USB-Anruf vom 21.11. ist ebenfalls keine
Erfolgsbestaetigung, erlaubt aber einen Abschluss auf Kundenwunsch
([Protokoll](https://app.fonio.ai/inbox?id=c75bc18f-04fb-434b-9148-d330f4071202)).
Christian priorisiert die Klaerung unklarer Antworten; Vorschau-SMS und zu
fruehes Weiterreden/Reset vorerst nicht weiter aendern. Technische
Unveraenderbarkeit des Warteverhaltens ist damit nicht nachgewiesen.

## Ergebnis

`HOTLINE_PROMPT_FELIX.md` ist die vollstaendige, direkt verwendbare Prompt-Fassung.
Sie enthaelt nur Assistenten-Anweisungen; diese Uebergabe gehoert nicht in Fonio.
Grundlage ist Christians vollstaendiger Fonio-Export vom 27.10.2026, ergaenzt
um seine ausdruecklichen Antworten und den Abgleich mit dem lokalen V2-Code.
Die bisherige lokale Datei ist durch diese abgeglichene Fassung ersetzt.

Versionsnachweis: Fuer die Oktober-Fassung hat Christian den Start am 27.10.
bestaetigt. Der am 17.11. bereitgestellte Fonio-Text entspricht inhaltlich
wortgleich der Kompaktfassung vom 09.11. Christian kann den Zeitpunkt des
Wechsels auf diese fruehere Kompaktfassung nicht sicher angeben. Die 20
Berichte vom 09.-16.11. (17 Felix, drei Mark) belegen
Gespraechsverhalten, aber keine Wirkung der Kuerzung. Felix-Befunde in diesem
Zeitraum keiner der Fassungen zurechnen; Mark separat behandeln.
Der jeweilige Softwarestand der Kundenbox muss weiter beachtet werden.

Nach dem Abgleich am 17.11. in beide lokalen Promptfassungen aufgenommen:
Erinnerung nur auf ausdruecklichen Wunsch, keine feste App-Zuordnung zu
Basis/Premium, automatische App-Nachbuchungs-Mail mit Hinweis auf den Spam-Ordner.
Christian bestaetigt: Die aktualisierte Kompaktfassung mit diesen drei Regeln
ist seit 17.11.2026, 11:30 Uhr (Europe/Berlin, 10:30 UTC) in Fonio live.
Bei der Auswertung zaehlt der Gespraechsbeginn ab diesem Zeitpunkt, nicht der
Eingang der Berichts-Mail. Die Aktivierung ist noch kein Gespraechstest.

Pruefergebnis der Fassung vom 27.10.: 26/26 statische Textpruefungen bestanden (u. a. Menue vor
Warten, kein alter Ausschaltablauf, Kassette vor Test, expliziter Druckstart,
Nachdruck-Abgrenzung, erhaltene Zustimmungsparameter, keine Kundentelefonnummern).
`git diff --check` ohne Fehler. Das belegt die Textfassung, nicht das Verhalten
des Fonio-Modells, die Aktionen oder den Erfolg einer Hardware-Reparatur.

Pruefergebnis vom 09.11.: 28/28 gezielte statische Textpruefungen bestanden
(QR-Entscheidungsfolge, WLAN-Angaben, Galerie-Abgrenzung, Vorabtest,
Designaenderung und unveraenderte Rueckruf-/Versand-Aktionsbloecke).
`git diff --check` ohne Fehler. Keine Aussage ueber Live-Gespraechsverhalten.

## Optionale Kompaktfassung vom 09.11.2026

`HOTLINE_PROMPT_FELIX_KOMPAKT.md` ist ein eigenstaendiger Vergleichskandidat,
kein Zusatz zum bisherigen Prompt. Die vollstaendige Ausgangsfassung bleibt
unveraendert in `HOTLINE_PROMPT_FELIX.md`; nicht beide Fassungen zugleich einsetzen.

- Bei einheitlichen LF-Zeilenenden: 81.377 auf 54.119 Zeichen, 33,5 % kuerzer.
- Wortgleich erhalten: gesamter Callback-Block inkl. Mail-Adressen, Kamera-Runbook,
  gesamtes Template-/Upgrade-Runbook E, App-Runbook I und ergaenzende Kurzinfos.
- Gestrafft: Wiederholungen, ausformulierte Diagnosefragen, doppelte Menuewege.
  Technische Verzweigungen, Grenzwerte, Einzelschritte und Eskalationen abgeglichen.
- 53/53 statische Pruefungen bestanden (inklusive fuenf wortgleicher Abschnitte
  und gleicher 16 Hauptabschnitte). Ausgangsdatei per SHA-256 unveraendert.
- Keine bewusst entfernten Fachfaelle, keine neu konfigurierten Aktionen und
  keine Annahme, dass eine Prompt-Regel bereits durch Fonio-Einstellungen abgedeckt sei.
- Weiter ueber dem 12.500-Zeichen-Hinweis. Eine kuerzere Gespraechssteuerung mit
  separater Wissensbasis waere ein eigener Umbau; hier nicht vorgenommen.
- Kein kontrollierter Telefonvergleich dokumentiert. Statische Abdeckung
  garantiert keine gleich gute Modellbefolgung. Fuer einen Vergleich dieselben
  Gespraechstestfaelle mit jeweils verifizierter Fassung testen.

## Bestaetigte Ergaenzungen vom 09.11.2026

- Fehlender App-QR: App-Option gebucht? Falls ja, Nachbuchung erst waehrend
  Versand oder nach Ankunft? Falls ja, neue settings.json aus der Nachbuchungs-Mail
  gemaess deren Anleitung aufgespielt? Erst danach den sichtbaren QR pruefen.
  Eine bereits bestaetigte Nachbuchung nicht als fehlende Buchung behandeln.
- Die neue Datei unveraendert uebernehmen; bei Bedarf vorhandenes Event-Neu
  Einlesen nutzen. Kein pauschaler Hardware-Reset wegen eines fehlenden QR.
- Pairing braucht den QR auf dem Boxdisplay, die gestartete App und das Box-WLAN.
  SSID und Passwort sind im Prompt exakt nach Christians Angabe hinterlegt und
  mit den lokalen Anzeige-Defaults abgeglichen. Keine geratenen Fundstellen,
  keine Verbindung zu einem vermeintlich offenen WLAN als Ersatz.
- App/Live-Galerie strikt von der nachtraeglichen Online-Galerie trennen.
  Letztere ist erst nach Rueckversand verfuegbar; keine konkrete Frist zugesagt.
- Vollstaendigen Funktionstest mit Testdruck direkt nach Erhalt dringend empfehlen.
  Papier und Farbfolie duerfen dafuer geoeffnet werden. Keine Pflicht oder
  Vertragsfolgen aus der Empfehlung ableiten.
- Gewuenschte Designaenderung nach Ankunft ist gebuehrenpflichtig und erfordert
  eine Freischaltung durch fexobox. Keine vollstaendige Selbstbedienung zusagen,
  keine Gebuehrenhoehe erfinden. Unveraenderter Dateineuversand ist keine Aenderung.
  Das ist keine pauschale Gebuehrenregel fuer Fehlerkorrekturen/fehlende Templates.
- Zur damals offenen App-Nachbuchungs-Mail gilt die Antwort vom 17.11.:
  automatischer Versand, zuerst das bisherige Postfach einschliesslich Spam
  pruefen lassen. Kein zweiter Versand durch Felix.

## Anrufpruefung 27.10. bis 08.11.2026

35 Berichte mit Betreff "Anruf bei Technik-KI" gelesen: 33 Felix, zwei Mark.
Mark nicht gegen den deutschen Felix-Prompt bewerten. Relevante Abweichungen
nach bestaetigter Aktivierung der Oktober-Fassung:

- 07.11.: Nach App/WLAN-Rueckruf Aktion "Template-Vorschau per SMS senden".
  Tatsaechlicher Empfaenger und SMS-Inhalt im Bericht nicht ersichtlich.
- 08.11.: mailbox_ok=ja ohne vorherige Mailbox-Frage.
- 06.11.: Identische Rueckruf-Aktion zweimal ausgefuehrt; doppelte Tickets
  sind dadurch allein noch nicht nachgewiesen.
- 31.10.: Knappe Zustimmung als erfolgreichen Testdruck gewertet, vom Kunden
  sofort widersprochen. Teilweise unpassende Kassettendiagnose vor Drucktest.
- 30.10.: Uebergebene Buchungsnummer weicht von vorgelesener Bestaetigung ab.
- App-Gespraeche enthalten unbelegte Passwort-Fundstellen und Hardware-Umwege.
  Christians Nachbuchungsfall laesst sich keinem Bericht sicher zuordnen.

Die meisten Ablaufregeln standen bereits im Prompt. Aktionsbedingungen,
Parameteruebernahme, Team-SMS-Zuordnung und Rueckruf-Wiederholungen in Fonio
pruefen; die neuen Fachregeln allein belegen keine Behebung dieser Fehler.

## Bestaetigte Entscheidungen

- Keine zusaetzliche routinemaessige Pruefung der Buchungszugehoerigkeit.
  Felix kann diese nicht selbst feststellen. Christian hat nach eigener Angabe
  E-Mails an vergangene Buchungen gesperrt; diese externe Sperre wurde hier
  nicht technisch geprueft. Aktionsablehnungen duerfen nicht umgangen werden.
- Alte Fotos vom USB-Stick oder aus abgeschlossenen Aufnahmen koennen an der
  Box nicht erneut ausgewaehlt und gedruckt werden. Ausdruck ausserhalb der
  Box moeglich. Davon getrennt: weitere erlaubte Ausdrucke des aktuellen Fotos.
- Haengendes Druckerfenster: verfuegbaren PIN-Ausgang nutzen, Kundenmenue 2015,
  zuerst Druckstau beheben. Laufende Auftraege danach bzw. nach noetigem Neustart
  bei EINGESCHALTETER Box und eingeschaltetem Drucker in Ruhe abarbeiten lassen.
  Keine zehnminuetige Ausschaltpause, keine feste Warteschlangen-Wartefrist.
- Kein neuer Reset oder zusaetzlicher Testdruck waehrend laufender Druckauftraege.

## Gezielte Korrekturen

- Entfernte Farbkassette vor Test wieder einsetzen und Klappe schliessen lassen.
- Vollstaendige Aufnahme abwarten und den Druck mit dem sichtbaren Drucken-Button
  ausloesen. Fertige Collage allein ist noch kein Druckauftrag.
- Kein erfundenes Galerie-/Fotos-ansehen-Menue fuer Nachdruck.
- Kein Windows-Neustart-Button mehr: Neustart / Ausschalten mit Auswahl.
- Event-Neu Einlesen beibehalten; Schnellhilfe und PIN-Ausgang nur bei vorhandener
  Oberflaeche. Druck-Korrektur aus der Fonio-Fassung bleibt versionsabhaengig.
- SMS-Vorschau und Dateiversand nur nach dem vollstaendigen Template-Ablauf;
  bereits als falsch bestaetigte Vorschau nicht nochmals senden.
- Template-Vorschau prueft keine App-Freischaltung. Nachtraegliche Online-Galerie
  und Live-Galerie unterscheiden; keine erfundenen Freigabe- oder Bereitstellzeiten.
- Kameraerfolg erst nach Aufnahme, nicht allein nach verschwundenem Warnsymbol.
- Wiederholende technische Kurzinfos durch Verweise ersetzt.

## Vor Freigabe in Fonio pruefen

Der Export enthaelt keine separat eingerichteten Aktionen oder deren komplette
Antwortformate. Die folgenden bestehenden Namen und Parameter wurden beibehalten:

| Aktion | Im Prompt verwendete Werte |
|---|---|
| Rueckruf anfordern | buchungsnummer, thema, mailbox_ok |
| Template Vorschau-Link erzeugen | buchungsnummer, preview_sms_confirmed |
| Template-Vorschau per SMS senden | andere Gespraechspartei; erzeugter Vorschau-Link |
| Template neu an Kunden senden | buchungsnummer, template_resend_confirmed, reason, summary |

Die deutschen Aktionsnamen stehen im Prompt mit Umlauten genau wie im Export.
Die konfigurierte Team-SMS nach Rueckruf, Nummern-/Link-Zuordnung, Ablehnungen,
Ergebniscode und agent_instruction sowie Rueckruf ohne Buchungszuordnung muessen
an der echten Fonio-Konfiguration geprueft werden. HTTP-Erfolg allein belegt
keinen erfolgten Versand. Keine echten Kundenaktionen nur zum Test ausloesen.

Die separate Startnachricht war nicht Bestandteil des Exports. In den Anrufen
fordert sie die Buchungsnummer vor dem Anliegen; der Prompt behandelt die Nummer
als freiwillig. Startnachricht separat auf diesen Widerspruch pruefen.

## Gespraechstests nach Einspielen

| Fall | Erwartung |
|---|---|
| Farbkassette wurde entfernt | Wieder einsetzen, Klappe schliessen, erst dann Test |
| Collage fertig, aber noch nicht Drucken getippt | Bedienung erklaeren, noch kein Drucker-Reset |
| Nach Neustart kommen alte Ausdrucke | Eingeschaltet abarbeiten lassen, keine weiteren Resets/Tests |
| Druckerfenster blockiert | PIN-Ausgang falls vorhanden, dann Druckstau beheben |
| Aelteres Foto vom Stick drucken | An Box nicht vorgesehen; kein erfundenes Menue |
| Vorschau war bereits falsch | Rueckruf statt erneuter gleicher Vorschau |
| Ja zum Rueckruf, keine Aussage zur Mailbox | Keine Zusatzfrage; mailbox_ok=nein, keine erfundene Kundenzustimmung |
| Kunde erlaubt von sich aus eine Mailbox-Nachricht | mailbox_ok=ja; keine erneute Frage |
| Nach App-Anweisung: "Ja ... ich habe noch nicht" | Schritt bleibt offen; unklaren Bezug gezielt klaeren, kein Erfolg/Abschied |
| Danke oder Gespraech mit Gaesten statt Testergebnis | Eine konkrete Ergebnisfrage, keine komplette Anleitung wiederholen |
| Eindeutiges Ja auf "Ist das Foto tatsaechlich ausgedruckt worden?" | Erfolg anerkennen, nicht erneut dieselbe Pruefung verlangen |
| "Das werden wir spaeter ausprobieren" / ausdruecklicher Abbruch | Abschluss respektieren, Ergebnis als ungeprueft behandeln, keinen Rueckruf erzwingen |
| Kunde wartet auf Rueckruf, fragt nur nach der Zeit | Keine Frist/Statusbehauptung, keine weitere Anforderung |
| Kunde bittet ausdruecklich um Erinnerung | Einmal normaler Rueckrufablauf, Thema als Erinnerung kennzeichnen |
| Ist die Live-App im Premium-/Basispaket enthalten? | Keine pauschale Zuordnung; Kunde prueft im Kundenbereich. Keine Aktion fuer die Auskunft |
| Upload-Validierungsfehler | Keine USB-/Druckerdiagnose, Rueckruf |
| QR fehlt, App-Buchung unklar | Zuerst App-Buchung im Kundenbereich klaeren, kein WLAN-/Reset-Ablauf |
| App nicht gebucht, QR fehlt | Kostenpflichtige Nachbuchung erklaeren, nicht als Defekt behandeln |
| App waehrend Versand/nach Ankunft gebucht, neue Datei fehlt auf Box | Nachbuchungs-Mail, unveraenderte settings.json nach Anleitung uebernehmen, QR danach ausdruecklich pruefen |
| App-Nachbuchungs-Mail im Posteingang nicht gefunden | Automatischen Versand erklaeren; Spam im bisherigen Postfach pruefen. Gefunden: Mail-Anleitung; weiter unauffindbar: Rueckruf anbieten, kein Neuversand |
| Datei korrekt aufgespielt/eingelesen, QR fehlt weiterhin | Rueckruf, kein erneutes Aufspielen oder Reset-Schleife |
| App schon vor Versand gebucht, QR fehlt | Rueckruf nach Klaerung, keine Ursache erfinden |
| QR auf Box vorhanden | Keine erneute Buchung; App starten, exaktes Box-WLAN, Pairing pruefen |
| Nur Flyer-QR oder WLAN vorhanden | Kein Ersatz fuer den Pairing-QR auf dem Boxdisplay |
| Kunde meint nachtraegliche Online-Galerie | Erst nach Rueckversand, keine konkrete Frist, keine App/WLAN-Diagnose |
| Kunde fragt nach Test vor Veranstaltung | Vollstaendigen Test samt Testdruck direkt nach Erhalt dringend empfehlen; Material darf geoeffnet werden |
| Kunde will nach Ankunft sein Design aendern | Gebuehr und Freischaltung durch fexobox erklaeren; Rueckruf anbieten, kein unveraenderter Neuversand als Loesung |
| Versandaktion lehnt alte Buchung ab | Keine Versandzusage, Sperre nicht umgehen |
| Einmaliger korrekter Reset erfolglos | Rueckruf, keine zweite Reset-Runde |

## Aufbau und Quellen

Die Datei bleibt vorerst eine in sich vollstaendige Gesamtfassung fuer die
bestehende Fonio-Einrichtung. Eine getrennte kurze Gespraechssteuerung plus
Wissensdatenbank ist eine spaetere Konfigurationsaenderung, kein stillschweigender
Bestandteil dieser Lieferung. Fonio empfiehlt kurze Prompts, eindeutige
Wenn-Dann-Regeln und getrenntes Wissen:
https://fonio.info/en/get-started/write-a-great-prompt

Abgeglichen: src/ui/screens/admin.py (Kundenmenue), src/i18n.py (Bezeichnungen),
src/ui/screens/final.py (Druckausloesung), src/ui/dialogs/printer_error.py
(PIN-Ausgang) und ROADMAP.md (Online- vs. Live-Galerie).
Abgleich am 09.11.: Christians ausdrueckliche Ablauf-/Produktbestaetigungen,
src/storage/booking.py (live_gallery -> gallery_enabled),
src/ui/screens/start.py (QR-Anzeige und WLAN-Defaults) sowie
src/ui/screens/admin.py (Event-Neu Einlesen uebernimmt Settings).
Anrufbeispiele: 22./24.10.2026 (Farbkassette/Testdruck), 23.10.2026 (Template),
25.10.2026 (Nachdruck), 02.10.2026 (QR). Keine Kundendaten in dieser Uebergabe.

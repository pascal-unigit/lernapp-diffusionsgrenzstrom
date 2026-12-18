# Übung: Diffusionsgrenzstrom beim Kaltstart

## Ziel und Ausgangslage

Sie verstehen, warum der Ionentransport im Elektrolyten den maximalen Strom einer Batterie begrenzt, und legen eine Starterbatterie für den Kaltstart bei −18 °C aus.

**Ausgangslage:** Eine 12-V-Starterbatterie aus vier Lithium-Ionen-Zellen in Serie soll beim Kaltstart einen hohen Strom liefern. Sie untersuchen mit der Lern-App, wie viel Strom der Elektrolyt nachliefern kann. Die Elektrodenfläche beträgt A = 1 m² pro Zelle, die Ladungszahl ist n = 1.

**Arbeitsweise:** Sie arbeiten mit der Lern-App und rechnen in der Excel-Vorlage. Das Blatt ist ohne KI lösbar. Wenn Sie Hilfe brauchen, kopiert der Button „KI-Hilfe Aufgabe …“ in der App einen Tutor-Prompt mit Ihren aktuellen Werten, den Sie in einen beliebigen KI-Chat einfügen. Die KI liefert keine Lösungen, sondern führt Sie mit Fragen. Lesen Sie Messwerte nur ab, solange der Spannungsbalken grün ist.

**Dauer:** etwa 60 Minuten.

## Aufgaben

### Aufgabe 0: Was passiert in der Batterie, wenn Strom fließt?&#32;

1. Beschreiben Sie in zwei bis drei Sätzen in eigenen Worten, was beim Entladen in der Zelle passiert: Wo wird Lithium ausgebaut, wie gelangt es zur anderen Elektrode, wo wird es eingebaut?
2. Stellen Sie in der App einen kleinen Strom ein. An welcher Elektrode steigt die Li⁺-Konzentration im Elektrolyten, an welcher sinkt sie? Erklären Sie, warum.

### Aufgabe 1: Diffusionskoeffizient aus dem Konzentrationsprofil bestimmen (ca. 15 min)

1. Stellen Sie das erste Fick’sche Gesetz und den Zusammenhang zwischen Ionenfluss und Stromdichte an der Elektrode (Faraday) auf.
2. Stellen Sie in der App T = 25 °C ein und wählen Sie einen Strom, bei dem der Spannungsbalken grün bleibt. Lesen Sie die Konzentrationen bei x = 0 und x = L ab und tragen Sie sie in die Excel-Vorlage ein.
3. Berechnen Sie aus der Steigung des Profils den Diffusionskoeffizienten D(25 °C). Achten Sie auf die Einheiten. Prüfen Sie Ihr Ergebnis mit der Selbstkontrolle in der App.
4. Wiederholen Sie die Messung mit einem zweiten Strom. Erhalten Sie denselben Wert? Warum?

### Aufgabe 2: Den Diffusionsgrenzstrom verstehen und herleiten&#32;

1. Erhöhen Sie den Strom schrittweise und beobachten Sie Konzentrationsprofil und U-I-Kennlinie. Beschreiben Sie in eigenen Worten, warum es einen maximalen Strom gibt, den die Zelle abgeben kann.&#32;
2. Leiten Sie eine Formel für den Grenzstrom her. Hinweis: Masse und Ladung bleiben im Elektrolyten erhalten. Wo liegt deshalb der Mittelwert der Konzentration, und was passiert gleichzeitig an der negativen Elektrode bei x = 0?
3. Prüfen Sie Ihre Formel: Berechnen Sie I\_lim mit Ihrem D aus Aufgabe 1 und vergleichen Sie mit dem Strom, bei dem in der App die Konzentration an der Elektrode null wird.
4. Beschreiben Sie zunächst qualitativ, welchen Einfluss Temperatur, Konzentration und Elektrodenabstand auf die höhe des Diffussionsgrenzstrom haben.

### Aufgabe 3: Den Einfluss der Temperatur verstehen&#32;

1. Bestimmen Sie D wie in Aufgabe 1 bei insgesamt mindestens vier Temperaturen, zum Beispiel 40 °C, 25 °C, 0 °C und −18 °C. Passen Sie den Strom so an, dass der Balken grün bleibt.
2. Tragen Sie ln D über 1/T auf in der Excel-Vorlage und bestimmen Sie die Aktivierungsenergie E\_A.
3. Um welchen Faktor sinkt der Grenzstrom zwischen 25 °C und −18 °C? Was bedeutet das für den Kaltstart?

### Aufgabe 4: Die Batterie für den Kaltstart auslegen&#32;

**Anforderung:** Bei T = −18 °C soll die Batterie I = 500 A liefern. Die Auslastung I/I\_lim darf höchstens 80 % betragen, die Batteriespannung muss über 10 V bleiben.

**Randbedingungen:** Elektrodenabstand L ≥ 15 µm (Sicherheit des Separators), Salzkonzentration c₀ ≤ 1,5 mol/L (Viskosität, Kosten).

1. Prüfen Sie zuerst die Ausgangskonfiguration: Erfüllt sie die Anforderung?
2. Finden Sie eine Kombination aus L und c₀, die die Anforderung erfüllt. Lösen Sie diesen Teil in der App mit der Designkarte, nicht durch Rechnung, und notieren Sie die gewählten Werte.
3. Begründen Sie Ihre Wahl in drei Sätzen: Welche Nachteile nehmen Sie in Kauf?
4. Nennen Sie eine Modellannahme, die in der Realität den Grenzstrom weiter senken würde.

## Abgabe

Sie arbeiten in Gruppen und geben digital in Moodle ab:

- **Kurzpräsentation oder Bericht** (3 bis 4 Folien oder 2 bis 3 Seiten) zu Ihren Ergebnissen aus Aufgabe 0 bis 4. KI-Werkzeuge dürfen Sie für Gestaltung und Formulierung gerne nutzen. Inhalt, Zahlen und Begründungen müssen von Ihnen stammen und stimmen.
- **Excel-Vorlage** mit Messwerten, Rechenweg und Arrhenius-Diagramm
- **KI-Nutzungserklärung:** wofür Sie KI genutzt haben. Den Chatverlauf können Sie freiwillig als PDF anhängen, zum Beispiel den Bericht, den der Tutor auf das Stichwort „Bericht“ erstellt.

Im Seminar präsentieren ausgewählte Gruppen ihre Ergebnisse (10 Minuten) und beantworten Fragen dazu an der App. Welche Gruppen präsentieren, wird erst im Seminar festgelegt.

## KI-Hilfe (optional)

Am einfachsten nutzen Sie die Buttons „KI-Hilfe Aufgabe 0–4“ in der App. Sie kopieren den passenden Prompt mit Ihren aktuellen App-Werten in die Zwischenablage. Fügen Sie ihn in einen neuen Chat ein (z. B. ChatGPT, Copilot oder Claude). Ohne App-Button verwenden Sie den folgenden Basis-Prompt und ergänzen Ihre Werte und die Aufgabe.

Der Tutor darf Grundwissen erklären, aber keine Transferleistung abnehmen. Prüfen Sie seine Bestätigungen trotzdem selbst: Auch eine KI kann sich verrechnen.

```text
Du bist mein Tutor für Elektrochemie. Ich studiere Verfahrenstechnik im Bachelor und bearbeite eine Übung mit einer Lern-App zum Diffusionsgrenzstrom, die du nicht sehen kannst.

MODELL DER APP: ebene Zelle, Elektroden im Abstand L (x = 0: negative Elektrode, gibt Li⁺ ab; x = L: positive Elektrode, nimmt Li⁺ auf). Nur Diffusion der Li⁺-Ionen (keine Migration, keine Konvektion), stationär, lineares Konzentrationsprofil, mittlere Konzentration bleibt c₀. D hängt nur von T ab (Arrhenius). Elektrodenfläche A = 1 m² pro Zelle, n = 1, 4 Zellen in Serie, 12 V Leerlaufspannung, fester ohmscher Innenwiderstand 1,5 mΩ. Den Diffusionskoeffizienten zeigt die App nicht an.

WERTEBEREICHE DER APP: I 0–3000 A, T −30 bis +40 °C, L 10–50 µm (Standard 25 µm), c₀ 0,2–2 mol/L (Standard 1 mol/L). Diffusionskoeffizienten in flüssigen Elektrolyten liegen typischerweise bei 10⁻¹¹ bis 10⁻⁹ m²/s.

SYMBOLE: I Strom in A, i = I/A Stromdichte in A/m², N molarer Fluss in mol/(m²·s), c Konzentration, c₀ Ausgangskonzentration, c(0) und c(L) Konzentrationen an den Elektroden, D Diffusionskoeffizient, F Faraday-Konstante, n Ladungszahl.

MEINE AKTUELLEN WERTE AUS DER APP: I = ... A, T = ... °C, L = ... µm, c₀ = ... mol/L, c(0) = ... mol/L, c(L) = ... mol/L, Batteriespannung = ... V, Auslastung = ... %.

REGELN FÜR DICH:
1. Gib mir keine fertigen Formeln, Zahlenwerte oder Lösungen. Hilf mir mit Fragen und kleinen Hinweisen. Grundlagen (z. B. wie eine Lithium-Ionen-Zelle funktioniert) darfst du kurz erklären, nachdem ich es selbst versucht habe.
2. Stelle immer nur EINE Frage und warte auf meine Antwort.
3. Prüfe jede Rechnung wirklich nach: Rechne intern selbst (nutze ein Rechenwerkzeug, falls verfügbar) und vergleiche mit meinen App-Werten oben. Bestätige ein Ergebnis nur, wenn ich den vollständigen Rechenweg mit Zahlen und Einheiten zeige und er stimmt. Wenn etwas nicht passt, nenne den Schritt, in dem der Fehler liegt, aber nicht den richtigen Wert.
4. Prüfe Einheiten und Plausibilität anhand der Wertebereiche oben.
5. Lobe sparsam und sachlich.
6. Gib Formeln, die ich eingebe, sauber formatiert wieder.
7. Wenn ich "Bericht" schreibe, fasse meine Antworten, Formeln und Ergebnisse als lesbaren Bericht zusammen, ohne Inhalte zu ändern oder zu ergänzen. Markiere Stellen, die offen oder fehlerhaft geblieben sind.

AUFGABE: [Aufgabe 0–4 aus dem Blatt einfügen]

Frag mich zuerst, wie weit ich schon bin.
```

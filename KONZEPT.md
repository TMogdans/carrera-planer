# Konzept: carrera-planer

**Status: abgenommen am 2026-11-23.** Dieses Dokument ist die Wurzel. Spätere
Änderungen werden vor dem Weiterbauen abgenommen.

## Ziel

Ein Streckenplaner für unsere Carrera GO!!!-Bahn, den wir zu zweit im Browser benutzen (Laptop,
Tablet, Handy). Er läuft auf dem Raspi im Heimnetz und ist von unterwegs per VPN erreichbar.

Nicht-Ziele: andere Carrera-Systeme, 3D-Ansicht, Login, Veröffentlichung im Internet.

## Modi

| Modus | Verhalten |
|---|---|
| **Bestand** | Die Teileleiste bietet nur, was wir besitzen, mit Restzähler. Ist ein Teil aufgebraucht, ist es gesperrt. |
| **Sandbox** | Alle bekannten Teile in beliebiger Zahl. Dazu eine Einkaufsliste: benötigt minus vorhanden, je Teiletyp. |

Ein Layout wird nicht an einen Modus gebunden. Ein Sandbox-Entwurf lässt sich jederzeit gegen den
Bestand prüfen und umgekehrt.

**Bestand pflegen:** Zähler je Teiletyp, dazu Set-Vorlagen zum Anklicken (Mach 8, Ausbauset 1,
Ausbauset 3, Wireless Kit), die ihren Inhalt auf den Bestand addieren.

## Geometrie

Grundlage: [docs/recherche.md](docs/recherche.md). R1 = 171 mm ist nachgemessen.

**Modell.** Jedes Teil hat einen Eingang und einen Ausgang. Ein Layout ist eine **geordnete Folge
von Teilen**; der Ausgang des einen ist der Eingang des nächsten. Verzweigungen gibt es bei GO!!!
analog nicht: Der Spurwechsel tauscht nur die Spuren innerhalb eines Teils. Eine Kurve hat
zusätzlich eine Richtung (links/rechts).

**Kreuzung (Acht).** Die Kreuzung ist das einzige Teil, das die Strecke zweimal durchfährt: einmal
längs (342 mm) und einmal quer durch die Mitte. Die Queranschlüsse liegen mittig, 171 mm hinter
dem Eingang, und 114 mm voneinander entfernt (eine Schienenbreite). Der Querweg ist also 114 mm
lang und steht im rechten Winkel zum Längsweg (nachgemessen 2026-11-23). In der Kette ist der
zweite Durchgang ein eigenes Element **Querung**, das auf eine frühere Kreuzung verweist. Die
Strecke muss exakt an einem Queranschluss ankommen und verlässt die Kreuzung am gegenüberliegenden.
Die Querung verbraucht kein Teil. Fehler sind: Verweis auf keine Kreuzung, zweite Querung derselben
Kreuzung, ungenaue Ankunft. Für die Überschneidungsprüfung ist die Kreuzung die einzige erlaubte
Stelle ohne Markierung.

**Raster.** Fast alle Längen sind Vielfache von 114 mm (Schienenbreite = ⅓ Standardgerade). Die
Kurve 1/90° mit R1 = 171 mm und die halbe Gerade bringen halbe Schritte hinein; das gemeinsame
Raster ist deshalb 57 mm. Ausnahmen: die Gerade 100 (Packung 20061658) liegt nicht darauf, und
45°-Kurven verlassen jedes Raster.

**Exakte Rechnung statt Toleranz.** Alle Richtungen sind Vielfache von 45°. Sinus und Cosinus sind
damit immer 0, ±1 oder ±√2/2. Jede Koordinate lässt sich exakt als `a + b·√2` darstellen, mit
rationalen a, b und einem kleinen festen Nenner (intern Viertel-Millimeter). Intern sind das
ganze Zahlen; das 57-mm-Raster wird dafür nicht gebraucht. „Geschlossen“ heißt: Endpunkt gleich
Startpunkt und Endrichtung gleich Startrichtung —
ein exakter Vergleich ohne Millimeter-Toleranz.

**Geschlossen ist nicht gleich baubar.** Der Editor meldet zusätzlich:
- **Überschneidung:** zwei Teile liegen übereinander, obwohl keins davon als Brücke oder Loop
  markiert ist.
- **Offen:** Lücke zwischen Ende und Start, angezeigt als Versatz in mm und Winkel.

**Baugruppen.** Manche Elemente bestehen aus mehreren Katalogteilen. Im Editor ist eine Baugruppe
ein einzelnes Element mit Eingang und Ausgang; im Bestand verbraucht sie alle ihre Teile. Beispiel
Looping (8 L-Teile): ein voller Kreis, dessen Ausgang in gleicher Richtung 114 mm seitlich versetzt
liegt, links oder rechts wählbar.

**Steilkehre** ist keine feste Baugruppe, sondern wird frei gebaut: Rampe, beliebige Teile, Rampe.
Eine Rampe besteht aus 2 einspurigen K-Teilen nebeneinander und liegt in der Draufsicht wie eine
Gerade 171. Weil die beiden Rampen spiegelbildlich sind, entspricht die Endlage der flach gelegten
Folge; die übliche Kehre (Rampe, 2 × Kurve 1/90°, Rampe) endet 342 mm seitlich versetzt mit
umgekehrter Richtung. Der geneigte Abschnitt ist in der Zeichnung nach vorn verzerrt. Ob eine Kehre
real aufbaubar ist, prüft der Planer nicht.

**Höhe** gibt es in Version 1 nur als Markierung (Teil ist erhöht / ist Brücke / ist Loop). Eine
markierte Überschneidung ist erlaubt, eine unmarkierte ist ein Fehler.

**Vermessen** (#1, 2026-11-28): Die Steilkurve 1/45° hat die Geometrie der Kurve 1/45° (Radius 171),
der Wireless-Anschluss die der Geraden 114; beide sind im Katalog. Looping und K-Teil sind
vermessen, ihre Umsetzung folgt; bis dahin sind sie als „Maße fehlen“ gekennzeichnet.

**Prägungen.** Manche Teile haben keine eigene Artikelnummer (z. B. das K-Teil der Steilkehre). Auf
den Teilen ist aber eine Form- oder Teilenummer eingeprägt (z. B. `141903-1B` am K-Teil,
`142202-1` an der Geraden 342), über die man sie bei Händlern und Kleinanzeigen findet. Der
Katalog führt sie getrennt von den 8-stelligen Artikelnummern im Feld `praegung`; die
Einkaufsliste zeigt sie als Suchbegriff. → #28

## Bedienung

- Teil aus der Leiste antippen → wird am offenen Ende angehängt. Kurve: Richtung umschaltbar.
- Teil in der Strecke auswählen → löschen, ersetzen, davor einfügen. Die Folgeteile rücken nach.
- Rückgängig/Wiederholen.
- Zoomen und Verschieben per Maus und Touch.
- Statusleiste: geschlossen/offen, Fehler, Teileverbrauch, Gesamtlänge.

## Architektur

| Teil | Wahl | Grund |
|---|---|---|
| Datenvertrag | Effect Schema für Katalog, Layout, Bestand, API | einmal definiert, in Frontend und Backend geprüft; alte Layouts scheitern laut statt still |
| Geometriekern | reines TypeScript-Modul, ohne UI, I/O und Effect-Laufzeit | reine Mathematik, Effect wäre nur Zeremonie |
| Teilekatalog | Daten, gegen das Schema geprüft, mit Quelle und Sicherheit je Maß | Recherche bleibt nachvollziehbar |
| Frontend | Vite + TypeScript, Preact, Darstellung in SVG; Effect nur als Schema | klein, React-ähnlich, SVG reicht für 2D |
| Backend | Node, `@effect/platform` (HttpApi), `@effect/sql-sqlite-node` | typisierte Fehler, API aus dem Schema; Muster wie in paperless-mcp |
| Deploy | Docker auf dem Raspi, eigener Port | kein Login, Heimnetz + VPN |

Gleichzeitiges Bearbeiten: Versionsnummer je Layout. Wer auf einer veralteten Version speichert,
bekommt einen Hinweis statt still überschrieben zu werden. Live-Mitbearbeitung ist kein Ziel.

## Prüfen

- Eigenschaftstests (fast-check, Generatoren aus dem Schema abgeleitet) für den Kern, zum Beispiel: acht 45°- oder vier 90°-Kurven
  derselben Richtung schließen exakt; ein Layout verschoben oder gedreht bleibt geschlossen;
  ein zusätzliches Teil öffnet ein geschlossenes Layout.
- Bekannte reale Layouts als Abnahmefälle: Oval aus Bestand; das Mach-8-Layout aus der Anleitung,
  sobald der Loop vermessen ist.
- Mutationsproben am Kern: Winkel oder Radius verfälschen, ein Test muss rot werden.

## Meilensteine

| | Inhalt | Ergebnis |
|---|---|---|
| M1 | Geometriekern + Teilekatalog | Tests, keine UI |
| M2 | Editor im Sandbox-Modus, Layout lokal im Browser | erste Strecken planbar |
| M3a | Bestand, Set-Vorlagen, Bestandsmodus, Einkaufsliste, Prägungen — im Browser, ohne Server | Kern der Idee nutzbar |
| M3b | Backend (`@effect/platform`, SQLite), Bestand und Layouts geräteübergreifend, API-Schema | Kern der Idee fertig |
| M4 | Deploy auf den Raspi | im Heimnetz nutzbar |
| später | Zufallsstrecke aus dem Bestand (#3), Drag & Drop im Editor (#4), Leaderboard für Rennzeiten, später mit digitalem Rundenzähler (#5), Spurlängen je Spur (Fairness), Tischmaß-Prüfung, „Strecke schließen“-Vorschlag, Einkaufsliste in kaufbaren Packungen, Höhen genauer | – |

**Zufallsstrecke.** Ein aus dem Schema abgeleiteter Generator liefert *formal gültige* Layouts,
aber fast nie *geschlossene*. Eine Zufallsstrecke zum Nachbauen braucht deshalb eine eigene Suche:
zufällige Teilefolgen aus dem Bestand, die exakt schließen und sich nicht unmarkiert überschneiden.
Der exakte Kern macht das „schließt?“ billig. Interessant wird es mit deutlich mehr Teilen.

## Arbeitsweise

- Rechenkern (M1): devloop-Kette — Spec → Tests → Implementierung → Kritiker.
- Editor und Backend: freier pro Meilenstein, Fehler sind dort sichtbar.
- Offene Punkte und Ideen als GitHub-Issues in TMogdans/carrera-planer.

## Offen

1. Looping (Versatz ±114) und Rampe (2 K-Teile) in Katalog und Editor umsetzen; Maße in #1.
2. Inhalt Ausbauset 1 am Karton bestätigen (Händlerangabe: 2× Kurve 1/90°, 2× Spurwechsel,
   2× Gerade 342). → #2

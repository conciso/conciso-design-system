# Mitwirken am Conciso Design System

Dieses Dokument hält die **Konventionen** fest, nach denen das System gebaut ist. Wer Tokens oder Komponenten ergänzt, folgt ihnen — so bleibt das System konsistent, barrierefrei und wartbar. Viele Regeln haben eine bewusste Begründung (oft Light/Dark-Verhalten oder WCAG); die steht jeweils dabei, damit niemand sie versehentlich „wegoptimiert“.

Leitbild (Markenrad): **Gelassenheit** durch *Ruhig · Klar · Energiegeladen*. Farbe und Elevation sind **Akzent und Bedeutung**, nicht Dekor.

---

## 1. Grundprinzipien

- **Tokens statt Hardcodes.** Nie rohe Hex-/px-Werte, wo ein Token existiert. Farben, Abstände, Radien, Typo, Elevation kommen aus `packages/css/css/tokens.css`.
- **Beide Modi mitdenken.** Jede Änderung in Light **und** Dark prüfen. Leitfrage bei fast jedem Bug dieser Codebasis: *„Flippt der Hintergrund mit dem Theme — und hat das Element eine andere Flächen-Stufe als sein Grund?“*
- **Konformitätsstufe AA ist Pflicht, AAA ist Zugabe.** Stufe AA schließt Stufe A ein: gefordert sind **alle** Erfolgskriterien beider Stufen, und zwar für jedes Thema, nicht nur für Kontrast (also auch Tastaturbedienung, Fokus, Struktur, Beschriftung, Bewegung, Zielgrößen). Für Kontrast konkret: Normaltext ≥ 4,5:1, Großtext/UI ≥ 3:1; disabled & rein dekorative (`aria-hidden`) Elemente ausgenommen. **AAA** nehmen wir mit, wo es ohne Nachteil für Gestaltung oder Verständlichkeit erreichbar ist (die meisten Textfarben liegen darüber, Touch-Targets bei 44 px statt der geforderten 24 px), aber es ist **kein Abnahmekriterium**: an einem AAA-Kriterium scheitert kein PR. Wer AAA an einer Stelle bewusst nicht erfüllt, schreibt es dazu, statt es offen zu lassen (Beispiel: der 2-px-Hover-Lift auf klickbaren Karten gegen 2.3.3).
- **Elevation = Interaktivität.** Schatten ist ein Affordanz-Signal, kein Schmuck (siehe §4).

---

## 2. Namens-Konventionen

**CSS-Klassen**
- Komponenten: `.btn-*`, `.badge-*`, `.card-*`, `.chip*`, `.field`, `.seg*` (Segmented Control), `.bk-*` (Buchungsformular), `.stoerer*` (Störer über dem Hero)
- Bereichs-Varianten: `-co` (Corporate) · `-ki` (AI.Applied) · `-es` (Effektive Software) · `-wo` (Wirksame Organisationen).
  Trägt eine Komponente eine Bereichsfläche, braucht sie **alle vier** Varianten, nicht nur die gerade
  benötigte. Sonst fällt ein Bereichsformular still auf den Corporate-Default zurück und trägt zwei
  Brand Areas gleichzeitig. Umsetzung über lokale Variablen wie bei `.btn` (`--c500`) und `.seg`
  (`--seg-fill`/`--seg-on`), nicht über feste Farben in der Basisregel.
- Beispielseiten-Muster: `.ep-*` (z. B. `.ep-card`, `.ep-nav-*`, `.ep-section`)
- Text-/Akzent-Utilities: `.t-co` / `.t-ki` / `.t-es` / `.t-wo`
- Doku-/Site-Meta: `.ds-*`

**Token-Präfixe** (`packages/css/css/tokens.css`)
- Farbe: `--co-* --ki-* --es-* --wo-* --ro-* --n-*` (Skala `-50 … -900`), semantisch `--c-success/-warning/-error` (Status-Fläche in Grafiken `--c-*-fill`), Datenvisualisierung `--dv-*`
- Flächen/Text: `--bg-* --tx-*`
- Typo: `--ty-*` · `--font` / `--font-display`
- Maß: `--s1…--s16` (Spacing) · `--r-*` (Radius) · `--e0…--e5` (Elevation) · `--tonal-*`
- Sonstiges: `--m-*` (Motion) · `--bd` / `--bd-strong` (Border) · `--focus-*` · `--icon-stroke-*`

Neue Tokens folgen demselben Präfix-Schema und gehören in `tokens.css` (Light = Source of Truth), Dark-Abweichungen in `dark-mode.css`.

---

## 3. Farbe & Kontrast

**Zwei Ebenen, und sie werden oft verwechselt.**

1. **WCAG ist Pflicht und gilt für den Inhalt.** Text 4,5:1 (Großtext 3:1). Grenzen von Bedienelementen und Grafik, die Bedeutung trägt, 3:1. Das war es. Für die *Fläche* einer Pill, eines Badges oder einer Icon-Kachel verlangt WCAG **nichts**: sie ist kein Bedienelement, und ein Glyph, der `aria-hidden` ist und nur das Label daneben wiederholt, trägt keine Bedeutung.
2. **Darüber hinaus entscheidet das Markenrad**, nicht der Kontrastrechner. „Ruhig“ heißt: eine dekorative Fläche darf zart bleiben. Deshalb tragen Icon-Kacheln und Timeline-Marker den ruhigen `--XX-50`-Tint ohne Rand, und das Glyph darauf trägt die Erkennbarkeit (7,5 bis 11,4:1 im Light, 6,9 bis 8,6:1 im Dark). 48 px gesättigte Farbe wären das Gegenteil davon.

Wo die Fläche dagegen **selbst** die Aussage ist, gilt die Hausregel: Pill und Bereichs-Badge stehen für eine Kategorie, sie müssen als Bauteil lesen. Für sie, und nur für sie, gilt 1,3:1 **und** 10 L\*, und `npm run check:contrast` prüft das mit. Die Rollen haben eigene Token, damit die Entscheidung am Namen hängt und nicht am Gefühl: **`--XX-50`** ruhige dekorative Fläche · **`--XX-fill`** textführendes Bauteil · **`--XX-band`** große Sektionsfläche · **`--XX-ink`** farbiger Text.

- **Farbiger Text: immer `--XX-ink`.** Das Token flippt mit dem Theme (Light `-700`, KI `-800`, weil `ki-700` nur 4,05:1 trägt · Dark `-200`, ES `-100`) und ist damit der einzige Weg, farbigen Text zu setzen, ohne einen der beiden Modi zu verlieren. Ein fest gesetztes `-700` trägt auf Weiß 5,52:1 und im Dark nur 3,17:1; ein fest gesetztes `-200` umgekehrt. Es gibt `--co-ink`, `--ki-ink`, `--es-ink`, `--wo-ink`.
- **Nie `-500`/`-600` als Textfarbe** auf Weiß: `co-600` trägt 3,29:1, `co-500` 2,31:1. `-600` ist auch für Großtext knapp; nur als Fläche oder Rahmen einsetzen.
- **Getönte Fläche unter Text macht die Farbe nicht schwächer, sondern den Grund heller.** Ein Link mit `--co-ink` auf einem Status-Tint reißt AA (auf dem Erfolgs-Tint 3,87:1). Auf getönten Callout-Flächen erbt Text die Textfarbe des Callouts (`color:inherit`), die Unterstreichung trägt die Link-Affordanz.
- **Gedämpfter Text:** `--tx-muted` ist auf 5,20:1 gegen Weiß ausgelegt und trägt auch auf `n-50` (4,84:1) und getönten Hellflächen (4,66:1). Auf **dunklen** Card-Flächen bleibt `--tx-secondary` die Wahl.
- **`--XX-ink` ist für farbigen Akzenttext** (Eyebrows, Preise, Häkchen, Labels), **nicht** für Elemente, die neutral schwarz/weiß sein sollen → dort `--tx-primary`.
- **Farbiger Text/Icon auf heller `-100`-Kachel** (Chip, Häkchen-Kreis): fest auf `--XX-800`, **nicht** `.t-*`/`ink` — die `-100`-Kachel flippt im Dark nicht, `.t-*`/`ink` kippt auf hell `-200` → hell-auf-hell, unsichtbar.
- **Der Stand ist 0 Verstöße** in beiden Modi, gemessen über 11.585 Textknoten der Doku, alle getönten Bauteil-Füllungen und alle Bedienelement-Rahmen. Das ist kein Zielwert, sondern der Ist-Stand, den das Gate festhält.
- **`npm run check:contrast` ist das Gate.** Es rendert `docs/legacy-site/index.html` in **beiden** Modi in Chromium, löst für jeden Textknoten den effektiven Grund über die Elternkette auf (halbtransparente Schichten werden aufeinander komponiert) und prüft drei Dinge: Text gegen 4,5:1 bzw. 3:1 bei Großtext, getönte Bauteil-Füllungen gegen den 1,3:1-Faustwert, Bedienelement-Rahmen gegen 3:1. Weil es die **fertige Kette** misst und nicht das CSS, findet es auch inline gesetzte Farben, die kein Token-Check sieht. Läuft in `storybook-angular.yml`, weil es einen Browser braucht; lokal reicht ein installiertes Chrome.
  - **Genau eine Ausnahme:** Swatches in den Kontrast-Tabellen (`.cswatch`, `.cbadge`), die ein Farbpaar als *Inhalt* zeigen und das gemessene Verhältnis daneben ausschreiben. Alles andere zählt, auch Paletten-Beschriftungen, Code-Blöcke und Specimen. Wer eine zweite Ausnahme braucht, hat sehr wahrscheinlich einen Befund vor sich.
  - **Text über Fotos und Verläufen** wird nur gezählt, nicht gewertet: sein Grund steht nicht in der Elternkette, das braucht eine Pixelmessung (Vorgehen siehe Hero-Scrim im CHANGELOG).
  - **Restliste statt Ausnahmeliste:** Das Gate vergleicht gegen eine Zahl pro Kategorie im Skript und schlägt fehl, wenn sie **steigt** (Regression) und ebenso, wenn sie **sinkt**, ohne nachgezogen zu werden. Der Stand bleibt so ehrlich im Repo sichtbar und kann sich nur nach unten bewegen. Ziel ist überall 0.

**Farbe in Daten und Status-Flächen.** Diagramme bekommen ihre Farben aus der Datenpalette `--dv-*`, nie aus den Bereichsfarben: Ein Kunde in Grün ist kein Bereich „Wirksame Organisationen“, und die Bereichsfarben würden ihre Bedeutung verlieren.

- **Palette nach Datentyp:** kategorial (`--dv-cat-1…6`, `--dv-other`) für Dinge ohne Reihenfolge, sequenziell (`--dv-seq-1…5`) für Mengen, divergierend (`--dv-div-n2…p2`) für Abweichungen um eine Mitte. Zustände (bezahlt, offen, storniert) sind keine Kategorien, sie nehmen die Status-Farben; als Fläche `--c-success`, `--c-warning-fill`, `--c-error`, `--c-info-fill`. `--c-warning` ist Textfarbe und wirkt als Fläche braun.
- **Höchstens sechs Kategorien.** Mit einer siebten und achten Farbe fällt der Abstand unter Deuteranopie im Dark auf ΔE 0,011, die Farben verschmelzen. Weitere Kategorien werden zu „Sonstige“ oder direkt beschriftet.
- **Neue Farbe nur bei neuer Bedeutung.** Mehr Badges, Chips oder Reihen ohne neue Bedeutung unterscheiden sich über Text, Icon oder Variante. Eine neue Bedeutung bekommt einen Token-Namen und einen Light- und Dark-Wert im Design System, nie einen Farbwert im Produkt.
- **`npm run check:data-palette` ist das Gate dafür.** Es liest die gebauten Tokens und prüft 3:1 gegen die Diagrammflächen (Light `bg-surface` und `n-50`, Dark `bg-page` und `bg-surface`), die Helligkeitsfolge und den Stufenabstand der sequenziellen Skala und den Mindestabstand der kategorialen Farben in OKLab (ΔE ≥ 0,06), auch unter Simulation von Deuteranopie und Protanopie. `check:contrast` sieht das nicht, weil Diagrammfarben in der Doku nicht als Text stehen. Läuft in `css-core.yml` nach dem Token-Build.
- **Farbe ist nie das einzige Merkmal** (WCAG 1.4.1): Legende, Beschriftung am Wert oder Tooltip tragen die Aussage mit.
- **Sequenzielle Skala: Spanne vor 3:1.** Die Stufen einer Menge trennt das Auge über die Helligkeit; müsste jede Stufe 3:1 gegen Weiß tragen, läge die ganze Light-Skala im Dunklen (ΔE 0,076 je Stufe, kaum unterscheidbar). `--dv-seq-*` reicht deshalb bis L 0,86 (ΔE 0,13 je Stufe), Stufe 1 und 2 liegen unter 3:1. Das Gate lässt für die sequenziellen Tokens bis 1,3:1 zu; im Gegenzug muss ein Diagramm mit diesen Farben seine Werte als Beschriftung, Tooltip oder Tabelle zeigen (WCAG 1.4.11). Die anderen Paletten bleiben bei 3:1.

---

## 4. Elevation = Interaktivität

- **Statische** Cards/Flächen ruhen **flach** mit Rahmen (`--e0` + `--bd-strong`).
- **`--bd` und `--bd-strong` sind zwei Rollen, nicht zwei Stärken.** Beide sind 1 px. `--bd-strong` ist die **Außenkante einer Fläche** (Karte, Kasten, schwebendes Panel), `--bd` die **Trennlinie innerhalb** eines Bauteils (Card-Footer, Testimonial-Footer, Caption-Kante, Tabellenzeile). Die Kante muss mehr tragen, weil sie eine Fläche gegen ihren Grund abgrenzt; die Trennlinie liegt innerhalb einer schon abgegrenzten Fläche. Wer eine neue Fläche baut, nimmt `--bd-strong`, ohne zu überlegen. Ausgenommen sind **Bedienelemente**: Formularfelder und Buttons haben mit `--field-border` (4,13:1) ihr eigenes Token, weil für sie WCAG 1.4.11 mit 3:1 gilt, und Pills/Chips tragen ihren eigenen, kräftigeren Rand.
- **Interaktive** Elemente (Links, klickbare Cards `.ep-card-link`) tragen Schatten (`--e1`) und heben auf Hover (`--e3`).
- Begründung: Schatten signalisiert „anfassbar“. Statische Info-Cards mit Schatten täuschen Interaktivität vor.
- **Entscheidend ist die Fläche, nicht der Inhalt.** Eine Karte mit Buttons oder Text-Links im Footer ist **statisch**: die Buttons sind die Interaktion, die Fläche führt nirgendwohin. Sie ruht flach. Schatten bekommt sie erst, wenn sie selbst der klickbare Bereich ist, also `<a class="card card-elevated">` oder `<a class="ep-card ep-card-link">`.
- **Der Riegel steht im CSS:** `.card-elevated` ist auf `a.card-elevated` gescoped, eine `<article>`/`<div>`-Karte kann den Schatten also auch mit gesetzter Klasse nicht bekommen. Wer eine statische Fläche erhöhen will, findet keinen Weg dorthin, und das ist beabsichtigt. Gleiches gilt für Inline-`box-shadow` auf statischen Blöcken: nicht setzen, auch nicht mit Token.

---

## 5. Dark Mode

- **Nur zwei Flächen-Stufen:** `--bg-page` (Basis) < `--bg-surface` (gehoben). **Keine dritte Stufe.** Ein Element hebt sich nur ab, wenn sein Grund eine *andere* Stufe hat.
- **Section-Rhythmus:** `.ep-section` ist im Dark pauschal `bg-page`; `n-50`-Sektionen werden auf `bg-surface` gehoben; getönte Hero/CTA-Sektionen behalten ihren Bereichs-`-50`-Tint (co/ki/es/wo).
- **Der Sektions-Rhythmus läuft im Dark wie im Light, ohne Ausnahme für Karten.** `n-50`-Sektionen werden im Dark auf `bg-surface` gehoben, alle, auch kartentragende. Eine gehobene Sektion hat damit denselben Ton wie ihre Karten, und das ist in Ordnung: im Light steht die weiße Karte auf der weißen Sektion genauso, sie liest über ihren **Rand**. Damit das trägt, ist die Außenkante `--bd-strong`: im Light 2,25:1 gegen Weiß und 2,09:1 gegen eine `n-50`-Sektion, im Dark 4,21:1 gegen die Kartenfläche. Vorher stand dort `--bd` mit 1,10:1, die Begründung stützte sich also auf eine Linie, die man nicht sah. Deshalb braucht jede Kartenfläche im Dark einen Rand: `.card`, `.ep-card` und `.ep-card-link` bekommen ihn in `dark-mode.css`, auch die Link-Karten, die im Light `border:none` tragen und sich auf `--e1` verlassen. **Neue Kartenkomponente → Rand im Dark mitgeben.** Die Sektion zu senken (früher `.ep-section-cards`) ist kein Weg: gemessen über die 24 Beispielseiten kostet das 63 statt 20 verschmolzene Sektionsübergänge, bei 17 im Light.
- **Getönte Flächen im Dark: zwei Token, zwei Aufgaben.** `--XX-50` ist die **kleine Füllung** (Badge, Pill, Icon-Kachel) und liegt bei 9,8:1, also 1,78:1 über der Seite und 1,32:1 über Karten. `--XX-band` ist die **große Sektionsfläche** (Hero, CTA-Band) und liegt bei 16,5:1, knapp über der Seite (1,06:1, dort trennt der Farbton) und weiterhin dunkler als die Karten darauf (1,27:1). Im Light sind beide identisch. Grund für die Trennung: ein Band muss *dunkler* als seine Karten bleiben, eine Füllung *heller* als ihr Grund, und bei `bg-page` auf 17,5:1 reicht der Spielraum nicht für beides. Neue getönte Flächen also nach Größe entscheiden, nicht nach Bereich. Sättigung **unter 0,70** halten (aktuell 0,60), sonst „vibriert“ die Fläche auf dunklem Grund.
- **Bereichsfarbe über die Klasse setzen, nie inline.** `.btn-filled` ohne `.btn-co`/`-ki`/`-es`/`-wo`, dafür mit einem inline gesetzten `--c500`, sieht im Light korrekt aus und bricht im Dark: die Dark-Regel für die **Fläche** hängt an der Bereichsklasse, die für die **Textfarbe** an `.btn-filled`. Ohne Klasse greift nur die zweite, und dunkler Text landet auf dunkler Fläche (gemessen 3,51:1). `npm run check:dark-states` kann das nicht sehen, weil der Bruch nicht in einer Regel steht, sondern im Markup entsteht.
- **Eine textführende Füllung, die keine Fläche mehr bildet, ist ein Fehler.** Badge, Pill und Chip werden als Bauteil erkannt, weil ihre Fläche sich vom Grund abhebt (dekorative Flächen siehe oben, die dürfen zart bleiben). Faustwert: mindestens **1,3:1** gegen jeden Grund, auf dem sie vorkommen können (Seite *und* Karte). Darunter liest das Element nur noch als farbiger Text. Gegenprobe immer auf beiden Gründen rechnen, nicht nur auf einem. Dafür gibt es **`--XX-fill`**: Pill und Bereichs-Badge füllen damit, nicht mit `--XX-50` (das ist im Light der Sektions-Tint und trug als Füllung nur 1,06 bis 1,14:1). Neue getönte Bauteil-Füllung → `--XX-fill`.
- **Eine textführende Füllung braucht ZWEI Werte: 1,3:1 UND 10 L\*-Punkte Helligkeitsabstand.** Der Kontrastquotient allein unterschätzt satte Farben. Die Dark-Füllungen lagen bei 1,32 bis 1,33:1, erfüllten den Faustwert also, hatten aber nur **ΔL\* ≈ 8**: der Unterschied lag fast vollständig in Farbton und Sättigung, und eine satte Fläche auf gleicher Helligkeit liest als dunkler Fleck statt als hellere Stufe (am deutlichsten bei ES, weil Blau bei gleichem L\* am dunkelsten wirkt). Sie sind deshalb um gut 4 L\*-Punkte gehoben, Farbton und Sättigung unverändert: jetzt 1,54 bis 1,56:1 und ΔL\* 11 bis 12,7. **Beide Kriterien prüft `npm run check:contrast` mit.** Zum Anheben in Lab rechnen und nur L verändern, dann bleibt der Markenton erhalten.
- **Die Basisfläche ist auf mindestens 15,8:1 gegen Weiß auszulegen.** Das ist die Material-Schwelle und zugleich der Puffer, der Fließtext auch auf der höchsten Elevationsstufe noch 4,5:1 sichert. Wer `--bg-page` im Dark anfasst, rechnet diesen Wert nach. **Nie eine Textfarbe als Fläche einsetzen:** Textfarben sind auf Lesbarkeit gegen Weiß optimiert und liegen dafür systematisch zu hoch.
- **Schwebende Panels (Menüs, Popover) tragen im Dark einen `--bd-strong-c`-Rand.** Im Light grenzt `--e3` sie vom Inhalt darunter ab; auf der tiefen Basisfläche leistet ein schwarzer Schatten das nicht mehr. Gemessen stand ein Topnav-Menü über einem Hero-Foto nur 1,34:1 gegen die hellste Stelle daneben. Der Rand ist unabhängig davon lesbar, was zufällig hinter dem Panel liegt. Für reine Farbwerte gibt es `--bd-c` / `--bd-strong-c`; `--bd` und `--bd-strong` sind Shorthands und funktionieren in `border-color` nicht.
- **Tiefe kommt im Dark primär aus der Fläche, nicht aus dem Schatten.** Auf 17,5:1 tragen die schwarzen `--e*`-Schatten wenig. Interaktive Flächen heben deshalb zusätzlich auf `--bg-surface-hover`. Das ist ein **Zustand**, keine dritte statische Stufe.
- **`dark-mode.css` steht komplett in `@media screen`**, Token-Block und Komponenten-Regeln. Im Druck greifen dadurch die Light-Werte aus `tokens.css`, ohne dass sie ein zweites Mal gepflegt werden müssen. Die Komponenten-Regeln müssen mit hinein: 183 von ihnen setzen eine helle Tint- oder Festfarbe (`co-200`, `ki-200`, `es-100`, heller `tx-primary`), die auf dem hellen Druckgrund 1,2 bis 1,9:1 trägt. Neue Dark-Regeln und neue Dark-Tokens gehören **innerhalb** des Blocks, sonst drucken sie dunkel mit.
- **Trennlinien & Rahmen:** **nie** rohes `var(--XX-100)` oder `var(--n-100)` als Border — immer **`var(--bd)`** für Trennlinien und **`var(--bd-strong)`** für Außenkanten (Rollen-Regel in §4) (theme-aware: Light `n-100`, Dark `#6F7A89`). Rohes `-100` ist im Dark entweder eine grelle helle Linie (getönt) oder unsichtbar (neutral, gemessen 1,18:1 gegen eine Karte statt 2,99:1). Der neutrale Fall ist der tückischere: im Light löst `--bd` genau auf `--n-100` auf, der Rahmen sieht dort also korrekt aus und die Abweichung fällt erst im Dark auf. Wer nur die Farbe braucht, nimmt `--bd-c` / `--bd-strong-c`.
- **`data-accent` tönt nur den Inhalt**, nicht die Chrome: Footer- und Topnav-`.t-co` werden auf `co` zurückgesetzt (`[data-accent] .ep-topnav .t-co` etc.). Die Nav bleibt überall Corporate.
- **`data-accent` sitzt an jedem Container**, der einen Bereichsblock aufspannt (Seiten-Root `.ep-page`, aber auch nur der Wrapper um einen Block wie das Buchungsformular, eine Anmeldesektion oder ein Bereichsformular). Für einzelne Links im Block **keine** Inline-Bereichsfarbe schreiben, die bricht im Dark-Mode.
- **Zustände (`:hover`, `:focus`, `:active`) brauchen im Dark einen eigenen Override.** `dark-mode.css` wird **vor** `components.css` geladen (Reihenfolge ist Teil der API). Eine Zustands-Regel in `components.css` gewinnt dadurch bei gleicher Spezifität gegen die Dark-Grundregel — setzt sie einen nicht mitflippenden Ton, läuft der Zustand im Dark dunkel-auf-dunkel. Faustregel: Der Zustand macht heller, nicht dunkler. Den Override mit `[data-theme="dark"]` davor schreiben, dadurch liegt er automatisch eine Spezifitätsstufe höher und die Ladereihenfolge spielt keine Rolle mehr. `npm run check:dark-states` prüft das und läuft in der Pipeline; bewusste Ausnahmen stehen mit Begründung im Skript.
- **Die Neutrals kippen im Dark, die Bereichstöne nicht.** `--n-50` und `--n-100` werden im Dark-Block neu belegt und werden dort **dunkel** (`--n-100` = `#1E262E` statt `#E8EDED`); alle anderen Stufen behalten ihren Wert. Wer im Dark ein helles Neutral braucht, nimmt `--n-200` (`#C9D3D3`, wird nicht umbelegt) oder `--tx-primary`. Ein Icon-Hover auf `var(--n-100)` sah in der Quelle nach „heller“ aus und ergab 1,60:1. Entscheidend ist nie der Name eines Tokens, sondern sein Wert im jeweiligen Theme.
- **Gewählte Zustände invertieren im Dark**, statt nur nachzudunkeln: Light füllt mit `-700`/`-800` und schreibt weiß, Dark füllt mit `-300` und schreibt `-900`. So machen es das Segmented Control (`--seg-fill`/`--seg-on`) und die gedrückten Chips. Grund: Eine dunkle Füllung auf dunklem Grund grenzt den Zustand nicht mehr ab (gemessen 1,13 bis 1,60:1), er wäre nur noch am Text erkennbar. Wird die Füllung eines solchen Paars von einer anderen Regel überschrieben, muss die Textfarbe mitgehen — sonst steht heller Grund unter weißem Text (1,53:1). `npm run check:dark-states` prüft genau das.
- Dark-Overrides in `dark-mode.css` mit dem Format kommentieren: `/* Dark-only: … ❌ → … ✓. (Light: …) */`. In Kontrast-Tabellen `.a11y-mode`-Pill (`Light`/`Dark`/`Beide Modi`).
- **Kein `*/` im Kommentar-Text** (z. B. `t-*/Badges`) — das schließt CSS-Kommentare vorzeitig und killt die Folgeregel.

---

## 6. Typografie

- **Skala: 16 / 14 / 12 px** für Body/Label (`--ty-body-md/-sm/-xs`, `--ty-label-*`), Title-Sm 20 px, darüber die Serif-Display-Stufen.
- **Minimum 12 px** systemweit. **Keine Freihand-Größen** (kein `font:… 13px`, kein `font-size:13px`) — immer ein `--ty-*`-Token. Ausnahmen nur: Monospace-Code-Blöcke und in die Geometrie eingepasste SVG-Diagramm-Labels (dokumentiert).
- **Deutsche Typografie:** Anführungszeichen „… “ (99 unten öffnend, 66 oben schließend; U+201E / U+201C), **nicht** gerade ASCII-Quotes.
- **Keine Gedankenstriche** (— / –) in Copy-Texten → Komma, Doppelpunkt, Punkt oder Klammern. (Begründung: Markenwert „Ruhig“ + gerade/strichlose Interpunktion liest sich menschlicher.)
- **Zeitspannen mit „bis“, nie mit Strich:** „18:00 bis 21:00 Uhr“, „9 bis 17 Uhr“, „18:30 bis 18:50“. Gilt auch für „2 Tage, 9 bis 17 Uhr“ und für Beispielwerte in Stories und JSDoc. (Folgt aus der Regel zu den Gedankenstrichen: auch der Bis-Strich „9–17“ bleibt aus der Copy.)
- Hierarchie über **Weight/Case/Color**, nicht über Mini-Schriftgrößen.
- **Du-Schreibung zweigeteilt:** Kundentexte (Website-Copy, CTAs, Formularfelder, E-Mails und Beispiel-Copy, die so auf der Website stehen würde) schreiben **Du/Dir/Dein** groß (Markenregel). Entwickler-Doku (Storybook-Fließtext, README, GETTING-STARTED, dieses Dokument, JSDoc-Prosa) schreibt **du** klein nach amtlicher Rechtschreibung.
- **Die Eyebrow-Form ist voll belegt: keine fünfte Bedeutung darauf.** `--ty-label-xs` + `uppercase` + `letter-spacing:.09em` + `--co-ink` ist pixelgleich in vier Rollen im Einsatz: `.ep-hero-eyebrow` (Haltung, „Verbunden gedacht“) · `.ep-section-label` (Sektions-Thema, „Was wir tun“) · `.ep-card-eyebrow` (Brand Area, in Bereichsfarbe) · `.stoerer-topic` (Inhaltstyp, „Nächste Veranstaltung“). Aufgelöst wird das nur durch die Position (in einer Kachel, über einer Sektion), nicht durch die Form. Das trägt, ist aber die Grenze: eine neue Komponente, die noch eine Bedeutung auf dieselbe Form legt, macht die kleinste Label-Ebene beliebig. Wer eine fünfte Rolle braucht, gibt ihr ein eigenes Unterscheidungsmerkmal (Glyph vor dem Label, neutrale statt farbiger Schrift) oder benutzt eine vorhandene Rolle.
- **Ein Domänenwort pro Domäne.** Nav, Sektions-Label und Verweis-Komponenten benennen dieselbe Sache mit demselben Wort. Auf der Startseite standen für Veranstaltungen zeitgleich „Events“ (Nav), „Treffen“ (Sektion) und „Alle Veranstaltungen ansehen“ (Link). Das ist nicht nur unsauber: sobald zwei Elemente auf **dasselbe Ziel** verlinken, stehen dort zwei Links mit verschiedenen Namen, und für Screenreader sind das zwei verschiedene Dinge. Gegenprobe: das Wort auf der Seite suchen und die Varianten zählen. **Die Regel gilt pro Domäne, nicht pro Vokabel:** „Teamevents“ und „Kochevents“ auf der Arbeitgeber-Seite bleiben stehen, weil sie interne Team-Aktivitäten bezeichnen und nicht die Veranstaltungen mit Übersichtsseite, Anmeldung und Nav-Eintrag. Zwei Dinge, zwei Wörter ist richtig; ein Ding, zwei Wörter ist der Fehler.

---

## 7. Spacing & Layout

- Alle `padding`/`margin`/`gap` aus der Skala `--s1 … --s16`. Ausnahmen nur für Touch-Targets, Hairlines, Icon-Maße, Container-Breiten oder optische Korrekturen — und dann **mit Kommentar**.
- Akzentbilder auf Content-Breite via `.ep-media-band` (nicht full-bleed), nur der Hero ist randlos.
- **Der Abstand gehört dem Container, nicht dem Kind.** Ein Bauteil kennt seinen Kontext nicht und kann darum nicht wissen, wie viel Luft darunter richtig ist: Abstände zwischen Geschwistern kommen aus dem `gap` des anordnenden Containers, nicht aus einer Außenmarge am Kind. Wer die Regel bricht, zahlt sie zweimal, denn im Flex- und Grid-Layout kollabieren Margen nicht, sie addieren sich zum `gap`. So wurde `.pill` mit ihrer `margin-bottom:var(--s5)` in jeder Karten-Spalte zum Sonderfall (36 px statt 16 px unter der Pill), und jeder Kontext musste die Marge einzeln zurücknehmen. `.card-eyebrow` und `.card-cta-link` haben ihre Margen deshalb abgegeben, den Rhythmus der Karte trägt allein `.card-body { gap:var(--s3) }`. Braucht eine Instanz mehr Luft, wird der `gap` überschrieben, nicht eine Marge nachgeschoben.
- **Eine Klasse trägt das Layout, das ihr eigenes Rezept voraussetzt.** Sonst ist sie kein Bauteil, sondern ein Fragment mit Montageanleitung: `.card-body` dokumentierte `.card-cta-link--pinned` (`margin-top:auto`), war selbst aber nur `padding`, also stand die Flex-Spalte 43-mal im `style`-Attribut der Doku-Mockups, und wer das Rezept ohne diese Inline-Styles übernahm, bekam ein anderes Layout als dokumentiert. Prüfstein: das Rezept aus der Doku muss allein mit seinen Klassen so aussehen, wie es die Doku zeigt.
- **Bildslots in Karten sind 16/9 und kommen aus `.card-media`.** Listing-Grid und Featured-Card teilen sich das Verhältnis, damit Redaktion pro Beitrag **ein** Bild in **einem** Zuschnitt pflegt statt einen je Slot. Den Bildausschnitt setzt `object-position` am `<img>`, nicht `background-position` an einem Container, sonst gilt der Zuschnitt nur in einem Slot. Eigene Verhältnisse haben nur Hero und Slider (21/9) sowie Avatare (1/1). Steht ein Bild neben Text, bestimmt das **Bild** die Höhe: die Featured-Card erreicht das über einen absolut positionierten Content-Block, weil eine normale Spalte mit ihrer Inhaltshöhe die Zeile aufzieht und das Bild mitstreckt (so driftete das Verhältnis auf 1,62). Ein `aspect-ratio` auf der Karte genügt nicht, es ist eine Wunschgröße und verliert gegen die Inhaltshöhe (1,50 gemessen). Reicht die Höhe nicht, wird **Text gekappt, nicht das Verhältnis gedehnt**.
- **Hängt ein Layout am Platz *in* einem Bauteil, entscheidet die Container-Breite, nicht die Fensterbreite.** Eine Media Query fragt das Fenster; ob ein Overlay in sein Bezugselement passt, sagt aber dessen eigene Breite. Der Störer hing zuerst an `@media (min-width:1025px)` und ragte in der Doku-Vorschau 41 px in die nächste Sektion, weil der Hero dort 898 px breit war statt 1200. Jetzt trägt `.stoerer-hero` ein `container-type:inline-size` und die Regel steht in `@container`. Faustregel: Breakpoints auf **Viewport** für Seiten-Rhythmus (Sektionsabstände, Spaltenzahl), auf **Container** für alles, was in ein Elternelement passen muss. Ohne `@container`-Support greift die Regel nicht — der Default-Zweig muss deshalb der funktionierende Fall sein (beim Störer: Set als Block unter dem Hero).

---

## 8. Komponenten-Verhalten

- **Topnav-Dropdowns sind ein Disclosure-Pattern** (`aria-expanded`, Escape, Pfeiltasten, Außenklick, `closeAllNavItems`). Öffnen per Klick/Tap, Tastatur oder — nur auf `pointer:fine` — per Hover (JS-gesteuert, Intent-Delay + unsichtbare Brücke, WCAG 1.4.13). Der Label-Link navigiert dabei weiterhin direkt zur Übersicht; nur der Caret-Button klappt auf. Regeln, die bleiben: **kein reines CSS-`:hover`-Öffnen** (der Reveal muss an `.is-open` hängen, damit `aria-expanded` mitläuft) und **nie zwei Menüs gleichzeitig offen** (immer `closeAllNavItems` vor dem Öffnen).
- **Verlinkte Rechtstexte in Einwilligungen sind echte `<a class="body-link">`**, nie ein `<span>` mit `cursor:pointer`. Ein Span ist nicht per Tab erreichbar und für Screenreader kein Link, obwohl genau dieser Text die Grundlage der Einwilligung ist. Im `<label for>` ist der Anker unkritisch: die Label-Aktivierung läuft bei interaktiven Nachfahren nicht, der Klick auf den Link setzt kein Häkchen.
- Icon-only Buttons brauchen `aria-label`. Tab-/Panel-Muster mit korrektem ARIA (`role`, `aria-selected`, `aria-controls`).

---

## 9. Do / Don't darstellen

In „Verwendung“-Sektionen die **positive Variante zuerst** (✓ links/oben), die negative danach (✕ rechts/unten) — einheitlich in allen Paaren.

---

## 10. Eine Komponente / ein Token hinzufügen

1. **Token** (falls nötig) in `packages/css/css/tokens.css` ergänzen (Präfix-Schema, Light-Wert), Dark-Abweichung in `packages/css/css/dark-mode.css`. Vorher prüfen, ob die Rolle schon ein Token hat: farbiger Text → `--XX-ink`, Füllung eines textführenden Bauteils → `--XX-fill`, dekorative Fläche → `--XX-50`, Sektionsfläche → `--XX-band`, Rahmenfarbe → `--bd-c` / `--bd-strong-c`, Status als Fläche in Grafiken → `--c-*-fill`, Diagrammfarbe → `--dv-*` (§ 3). Eine neue Rolle braucht einen neuen Namen, eine bekannte Rolle nicht.
2. **Komponente** als CSS-Klasse in `packages/css/css/components.css` (Namens-Konvention §2, Tokens statt Hardcodes).
3. **Icon** (falls nötig): Zuerst prüfen, ob Lucide das Icon hat (ADR-0016): dann `lucide-static` bzw. `@lucide/angular` nutzen, nichts ins Paket legen. Nur für ein DS-eigenes Glyph ohne Lucide-Pendant: normalisiertes SVG als `packages/css/icons/source/{area|ui}-{name}.svg` ablegen — Farben als `currentColor`, Outline-Icons mit inline `stroke-width`, `width`/`height` weglassen (Größe beim Consumer). Key-Präfix `co|ki|es|wo` für Bereichs-Glyphen, `ui` nur für die wenigen DS-eigenen UI-Glyphen. Label/Verwendung optional in `packages/css/icons/manifest.json` pflegen. `npm run build:icons` erzeugt daraus `dist/icons/{icons.json,icons.js,icons.d.ts,README.md}`. Der gesamte Ordner `dist/` ist gitignored; Build-Ergebnisse werden weder editiert noch committet.
4. **Dokumentieren:** neue Sektion/Beispiel in `index.html` (Code-Snippet, „Verwendung“, Do/Don't). Wohin sie gehört, wie sie aufgebaut ist und wie der Nav-Eintrag heißt: §11.
5. **Prüfen:** `npm run check:contrast` (misst die gerenderte Doku in beiden Modi, muss 0 melden) und `npm run check:dark-states`, bei Daten- oder Status-Flächen zusätzlich `npm run check:data-palette`. Dazu Tastatur- und Screenreader-Pfad bei interaktiven Komponenten. Eine neue getönte Füllung, die als Fläche lesen muss, gehört in die `FILL_SELECTOR`-Liste des Gates; eine dekorative nicht (die Begründung steht im Skript).
6. **Commit-Konvention einhalten** (§ 14) — das CHANGELOG wird nicht mehr von Hand gepflegt, das Release entsteht aus dem Commit.

**Verifikation:** Für reine Markup-/CSS-Änderungen genügt visuelle Prüfung in Light+Dark. Bei JS-/Interaktions-/Responsive-Änderungen im Browser testen (z. B. headless via puppeteer-core: Theme setzen, Komponente öffnen, computed styles / Screenshot prüfen). Kontrastwerte mit der WCAG-Formel gegen die konkreten Token-Werte rechnen.

---

## 11. Dokumentationsstruktur

Die Dokumentation umfasst 35 Sektionen und eine Sidebar als einzigen Index. Wer eine Sektion nicht in die Navigation einträgt, versteckt sie.

**Die sechs Gruppen.** Reihenfolge und Inhalt:

| Gruppe | Was hineingehört |
|---|---|
| Marke | Markenrad, Brand Areas, Logo, Bildsprache |
| Grundlagen | Farben, Typografie, Spacing, Responsive, Elevation, Design Tokens, Icons, Barrierefreiheit. Design Tokens stehen hinter den Themen, deren Werte sie festhalten; Barrierefreiheit als querschnittliches Thema zuletzt |
| Komponenten | einzelne Bauteile, in der Folge Aktion, Kennzeichnung, Eingabe, Feedback, Container, Daten, Editorial, Medien, Seiten-Chrome (Navigation, Hero, Footer in Lesereihenfolge) |
| Seitenmuster | ganze Seitentypen samt ihrer Übersichten |
| Beispielseiten | fertige Seiten als Tab-Leiste |
| Referenzen | Quellen |

**Nav-Eintrag ist Pflicht.** Jede `.ds-section` braucht ein `.nav-item`, jede `h2.group-title` einen `.nav-sub-item`. Keine Überschrift ohne Eintrag, kein Eintrag ohne Ziel.

**Anker-Schema** `gt-<sektion>-<thema>`. Das Präfix ist die eigene Sektion, auch wenn der Inhalt von woanders kam. `gt-` ist reserviert für Überschriften mit Nav-Eintrag. Ein Anker, der nur Sprungziel eines Querverweises ist und keine Gruppe eröffnet, bekommt einen Namen ohne dieses Präfix (`colors-semantik`, `seminar-termine`).

**Reihenfolge innerhalb der Sektion.** Bei Seitenmustern eröffnet „Aufbau“, danach die Bausteine in der Lesereihenfolge der fertigen Seite. „Verwendung“ schließt ab, immer zuletzt. Dokumentiert eine Sektion mehrere Bauteile, heißt der Block `<Bauteil> · Verwendung` (z. B. „Bild-Carousel · Verwendung“, „Störer · Verwendung“), damit beide Einträge unterscheidbar bleiben.

**Bereichsreihenfolge** überall co · ki · es · wo, wie in §2.

**Nav-Label** ist die Überschrift oder ihr Anfang. Kürzen ist erlaubt, umformulieren nicht: wer in der Sidebar ein anderes Wort liest als über dem Absatz, sucht zweimal. Das gilt auch für Querverweise im Fließtext, die eine Sektion beim Namen nennen.

**Ein Trennzeichen pro Aufgabe.** `·` bestimmt einen Namen näher („Bandstreifen · flache Variante“). `:` steht nur, wenn ein Satz folgt („Tonalität: Du statt Sie“). Klammern nur für einen kurzen Einschub („Shape (5 Stufen)“). Nicht mischen, sonst tragen drei Formen dieselbe Bedeutung.

**Sprache.** Gruppen- und Konzeptnamen deutsch (Grundlagen, Komponenten, Farben, Typografie, Barrierefreiheit). Etablierte Bauteil- und Token-Namen bleiben in der Form, die im CSS und im Storybook steht (Buttons, Cards & Teaser, Dropdowns, Spacing, Elevation, Brand Areas). Maßstab ist nicht die Sprache, sondern ob der Begriff im System schon einen Namen hat: dann diesen, sonst deutsch.

**Heading-Ebenen** `h1.sec-title` → `h2.group-title` → `h3`, ohne Stufe zu überspringen. Anker sitzen auf Überschriften. Einzige Ausnahme ist die Tab-Leiste der Beispielseiten: sie ist ein Bedienelement, keine Gliederung, ihre Einträge sind deshalb Buttons und die Sidebar verlinkt den ersten Tab der Gruppe.

**So prüfst du es** (vor dem Commit, ersetzt kein Gate):

```bash
# Im Verzeichnis docs/ ausführen
cd docs

# Nav-Links ohne Ziel
rg -o 'nav-sub-item"[^>]*href="#([^"]+)"' -r '$1' index.html | sort -u > /tmp/nav
rg -o '\sid="([^"]+)"' -r '$1' index.html | sort -u > /tmp/ids
comm -23 /tmp/nav /tmp/ids

# gt-Überschriften ohne Nav-Eintrag
rg -o '\sid="(gt-[^"]+)"' -r '$1' index.html | sort -u | comm -23 - /tmp/nav
```

---

## 12. Storybook-Sidebar (`apps/storybook/src`)

Die Sidebar ist ein eigener Index neben der Dokumentationsstruktur (§11) und folgt einer eigenen Taxonomie.

**Die Regel.** Ebene 1 ist die Gruppe (dieselben sechs wie in §11). Ebene 2 ist die Sektion, benannt wie der Nav-Eintrag der Dokumentationsstruktur. Ebene 3 sind ausschließlich echte Angular-Bauteile, Ebene 4 deren Stories. Abschnitte einer Seite gehören nicht in die Seitenleiste, sie stehen im Inhaltsverzeichnis rechts.

**Eine Sektion mit genau einem Bauteil ist selbst das Bauteil.** Es gibt keine Doppelebene: Der Titel lautet `<Gruppe>/<Bauteil>` (Beispiele: `Komponenten/Button`, `Marke/Logo`, `Komponenten/Navigation`), nicht `Komponenten/Buttons/Button` oder `Marke/Logo/Logo`. Eine Gruppe mit mehreren Bauteilen heißt nie wie eines ihrer Kinder. Ein Bauteil, das fachlich nicht zu einer vorhandenen Sektion gehört, steht als eigener Knoten unter der Gruppe (`Komponenten/Tabelle` und `Komponenten/Vergleichstabelle` sind Geschwister, nicht Eltern und Kind).

**Die Dokumentationsseite ist immer das erste Kind der Sektion, wenn die Sektion mehrere Bauteile hat.** Wer Stories direkt an eine Sektion hängt, die weitere Bauteile als Unterordner trägt, bekommt sie von Storybook vor die Unterordner sortiert und schiebt die Dokumentationsseite ans Ende; deshalb steht dort die Seite als eigenes Blatt vorn (Beispiele: `Seitenmuster/Wissensbeitrag`, `Marke/Brand Areas`). Bei einer Sektion mit nur einem Bauteil tritt das Problem nicht auf: Die Seite „Verwendung“ hängt per `<Meta of>` an den Stories des Bauteils, alle Kinder sind Blätter, und `storySort.order` legt ihre Reihenfolge fest. Eine zusätzliche Bauteil-Ebene wäre dort reiner Ballast.

**Bauteilnamen** sind Bindestrich-Komposita, kein PascalCase (`Stat-Card`, `Download-CTA`, `Logo-Carousel`, `Area-Tabs`, `Team-Voice`).

**Vier Eigenheiten der Seitenleiste**, die jede Umstellung trifft (alle in Storybook 10.6 im Browser gemessen, nicht aus der Doku übernommen):

- Blätter stehen immer vor Ordnern desselben Knotens, `storySort.order` sortiert nur innerhalb dieser beiden Klassen.
- Eine eigenständige MDX-Seite ohne `name` heißt in der Seitenleiste wörtlich „Docs“; `title` ist der Ordnerpfad, `name` der Blattname.
- Ein Schrägstrich im Sektionsnamen ist ein Pfadtrenner. Für ein näher bestimmendes Trennzeichen den Mittelpunkt `·` nehmen, wie in §11.
- Ein Titel aus nur einem Segment wird zur Wurzel und rutscht über alle benannten Gruppen, unabhängig von `storySort.order`. Deshalb behalten auch Gruppen mit nur einer Seite (Beispielseiten, Referenzen) ihren zweistufigen Pfad.

**Sektions-Icons.** Die Seitenleiste zeigt vor jeder Sektion dasselbe Icon wie die Dokumentationsstruktur, gerendert über `sidebar.renderLabel` im Manager (`apps/storybook/.storybook/manager.ts`), die Icons stammen aus Lucide. Wer eine Sektion ergänzt, ergänzt dort das Icon mit.

---

## 13. Visual-Regression (`apps/storybook/visual-snapshots`)

Jede Story wird zusätzlich als Bild gegen eine eingecheckte Baseline geprüft (Gate `VISUAL=1`, Vitests `toMatchScreenshot`, Opt-out je Story über `parameters.snapshot.skip`). Die Bilder liegen unter `apps/storybook/visual-snapshots/<story-id>.png`.

**Das Bild ist der Story-Inhalt, nicht das Fenster.** Fotografiert wird das Canvas-Element, in das die Story rendert (`apps/storybook/.storybook/vitest.setup.ts`), samt 1 rem Rand für Fokusringe und Schatten. Kleine Bauteile ergeben kleine Bilder, lange Stories werden vollständig aufgenommen. Ragen absolut positionierte Inhalte über das Canvas hinaus (offene Menüs, Popover, Tooltips), wächst der Rand automatisch um den gemessenen Überstand. Ein Opt-out je Story ist dafür nicht nötig.

**Baselines entstehen ausschließlich in der CI.** Sie sind pixelgenau an die Umgebung gebunden, in der sie aufgenommen wurden. Zwischen einer Entwicklermaschine und dem in `.github/workflows/visual.yml` gepinnten Playwright-Image unterscheiden sich Schriftrasterung *und* Glyphenbreiten — Beschriftungen wandern horizontal, die Bauteile mit ihnen. Lokal erzeugte Bilder sind deshalb lokal grün und in der CI rot, und zwar nicht an einzelnen Stories, sondern an fast allen.

**Der Ablauf**, wenn sich Snapshots berechtigt ändern:

```bash
gh workflow run visual.yml --ref <branch>
gh run download <run-id> -n visual-baselines -D apps/storybook/visual-snapshots
git add apps/storybook/visual-snapshots && git commit
```

**Lokal prüfen, ohne bestehende Baselines anzufassen:** `VISUAL=1 npm run test:vitest`, ohne `--update`, vergleicht gegen die eingecheckten Bilder und legt jede Abweichung als Ist- und Diff-Bild unter `visual-snapshots/__diff_output__/` ab. Das ist der Weg, um zu sehen, was sich geändert hat.

**Die Ausnahme: eine Story ohne Baseline.** Fehlt das Bild ganz, legt Vitest es auch ohne `--update` an, und zwar auf der lokalen Maschine. Es sieht nach einer regulär entstandenen Baseline aus, ist aber keine. Wer eine Story hinzufügt, holt deren Baseline wie jede andere aus dem CI-Artefakt und nimmt das lokal entstandene Bild vorher wieder aus dem Arbeitsverzeichnis. Der Guard greift hier nicht, der Visual-Job in der CI meldet es.

**`--update` verweigert lokal den Dienst.** `apps/storybook/visual-baseline-guard.mts` bricht ab, sobald `VISUAL=1` und `--update` zusammentreffen, ohne dass der Lauf sich als gepinnt ausweist (`VISUAL_BASELINES=pinned-ci`, gesetzt vom Erzeugungsschritt in `visual.yml`). Wer bewusst lokal erzeugen will, setzt `VISUAL_BASELINES=local-throwaway`; so entstandene Bilder gehören nicht in einen Commit.

**Toleranz:** höchstens 1 % der Bildpunkte *und* höchstens 150 Bildpunkte absolut, der strengere Wert gewinnt. Die Ratio allein ist zu locker, weil bei langen Stories 1 % schon eine ganze Zeile oder ein Farbfeld ist; Begründung im Kommentar in `vitest.config.mts`.

**Die Fehldeutung, die diesen Abschnitt veranlasst hat:** Wenn ein *lokaler* Lauf flächendeckend Abweichungen meldet, hat sich nicht die Render-Umgebung geändert — der Vergleich findet nur am falschen Ort statt. Bevor jemand Baselines neu setzt oder Schwellwerte anhebt, ist die Gegenprobe billig: ein Ist-Bild aus dem `visual-diffs`-Artefakt des fehlgeschlagenen CI-Laufs gegen die eingecheckte Baseline halten (`cmp`). Sind die beiden bytegleich, rendert die CI unverändert und die Ursache liegt woanders.

---

## 14. Commit-Konvention und Releases

Ein [Release](CONTEXT.md#release) entsteht ohne Handschritt aus den Commits auf `main` (siehe [ADR-0010](docs/adr/0010-release-ausloesung-und-versionsquelle.md)). Das CHANGELOG wird dafür **nicht mehr** von Hand ergänzt — an seine Stelle tritt der Commit selbst.

- **Nur [veröffentlichungsrelevante Commits](CONTEXT.md#veröffentlichungsrelevanter-pfad) zählen.** Ein Commit zählt, wenn er mindestens einen Pfad aus `tools/release/relevant-paths.mjs` berührt (ausgelieferter Inhalt beider Pakete plus dessen Build-Eingaben). Ein Commit, der nur Storybook, Beispielseiten, CI oder nicht ausgelieferte Doku (etwa ADRs) ändert, ist für Release und Commit-Konvention unsichtbar. Ausgelieferte Doku zählt dagegen: `README.md` und die README der Angular-Lib landen im Paket, ein Commit daran folgt der Konvention (`docs:` löst kein Release aus, `fix:` ein Patch).
- **Der Conventional-Commit-Typ entscheidet die Stufe** (nur für relevante Commits): `feat` → Minor, `fix`/`perf` → Patch, ein `!` am Typ oder ein `BREAKING CHANGE:`-Footer → Major, jeder andere Typ → kein Release. Scopes sind sonst frei — mit einer Ausnahme: bei `build` entscheidet der Scope `deps` (`build(deps)` → Patch, jeder andere `build`-Scope → kein Release). Die Regeln stehen an einer Stelle (`tools/release/compute-bump.mjs`, `BUMP_RULES`).
- **commitlint prüft das im PR hart, aber nur für relevante Commits** (`.github/workflows/commitlint.yml`, Konfiguration in `commitlint.config.mjs`, Basis `@commitlint/config-conventional` mit ausgeschaltetem `subject-case`, da deutsche Betreffe mit einem Nomen beginnen). Ein PR mit einem ungültigen, aber nicht relevanten Commit ist trotzdem grün. Die Job-Summary des PRs nennt Version und Stufe des ausgelösten Releases, oder „Kein Release“.
- **Merge-Commits zählen nie** — sie berühren selbst keine Datei. Es wird nicht gesquasht: jeder Commit eines PRs erscheint einzeln in den generierten Release-Notes.
- **Ein Angular-Update mit neuer Peer-Major-Range braucht `build(deps)!`** (Major), eine reine Versionsanhebung ohne API-Bruch `build(deps)` (Patch).

---

## 15. npm Trusted Publishing einrichten (einmalig, per Bootstrap VOR dem Merge)

Seit [ADR-0011](docs/adr/0011-veroeffentlichung-auf-npmjs.md) (CSS-Schicht, Angular-Lib)
und [ADR-0012](docs/adr/0012-mcp-server-fuer-consumer.md) (MCP-Server) veröffentlicht
`.github/workflows/publish.yml` alle drei Pakete zusätzlich auf npmjs.org, per **npm
Trusted Publishing (OIDC)** — kein `NPM_TOKEN`. npmjs.com erlaubt das Einrichten
eines Trusted Publisher aber nur für ein **bereits existierendes** Paket
(Bootstrap-Problem, siehe ADR-0011) — die folgende Checkliste löst das **vor** dem
Merge dieses Features, damit der erste echte Release über die Pipeline von Anfang
an grün durchläuft, statt beim npmjs-Schritt absichtlich rot zu laufen. Pro Paket
(auch für den MCP-Server) einmalig nötig, in dieser Reihenfolge:

1. **Bootstrap-Publish von Hand, aus einem sauber gebauten Stand dieses Branches**
   (nicht von main — main hat den Publish-Workflow für npmjs noch nicht):
   - Mit einem Account, der Publish-Recht in der npm-Org `conciso` hat, lokal
     `npm login` (oder ein bestehendes, kurzlebiges Access-Token verwenden).
   - `npm ci`, dann eine **Platzhalterversion** stempeln — bewusst nicht die
     nächste echte Version, damit sie als das erkennbar bleibt, was sie ist.
     `stamp-version.mjs` schreibt sie in alle drei `package.json` auf einmal
     (Lockstep, siehe ADR-0012); danach den MCP-Snapshot aus einem frischen
     Storybook-Build bauen, sonst bricht dessen `prepack`-Schritt gleich ab:
     ```bash
     node tools/release/stamp-version.mjs 0.0.0-bootstrap.0
     npm run build   # baut der Reihe nach CSS-Schicht, Angular-Lib, Storybook und den MCP-Snapshot
     ```
   - Veröffentlichen — **mit** `--access public` (gescopte Pakete sind sonst
     privat), unter dem Tag `bootstrap` statt `latest`, und **ohne** `--dry-run`:
     ```bash
     # CSS-Schicht aus packages/css/ heraus:
     cd packages/css && npm publish --access public --tag bootstrap --@conciso:registry=https://registry.npmjs.org
     # Angular-Lib aus packages/angular/dist heraus:
     cd packages/angular/dist && npm publish --access public --tag bootstrap --@conciso:registry=https://registry.npmjs.org
     # MCP-Server aus packages/mcp/ heraus (dessen eigener prepack-Schritt kopiert die
     # LICENSE und baut den Snapshot ohnehin erneut, aus dem oben schon gebauten Storybook):
     cd packages/mcp && npm publish --access public --tag bootstrap --@conciso:registry=https://registry.npmjs.org
     ```
   - **`latest`-Tag prüfen.** Ob ein allererster Publish mit `--tag bootstrap`
     zusätzlich `latest` setzt, ist in der npm-Doku nicht eindeutig geklärt
     (siehe ADR-0011, Kontext) — deshalb nachsehen statt annehmen:
     ```bash
     npm view @conciso/design-system dist-tags --@conciso:registry=https://registry.npmjs.org
     npm view @conciso/design-system-angular dist-tags --@conciso:registry=https://registry.npmjs.org
     npm view @conciso/design-system-mcp dist-tags --@conciso:registry=https://registry.npmjs.org
     ```
     Zeigt `latest` auf `0.0.0-bootstrap.0`, den Tag entfernen:
     ```bash
     npm dist-tag rm @conciso/design-system latest --@conciso:registry=https://registry.npmjs.org
     npm dist-tag rm @conciso/design-system-angular latest --@conciso:registry=https://registry.npmjs.org
     npm dist-tag rm @conciso/design-system-mcp latest --@conciso:registry=https://registry.npmjs.org
     ```
     Falls das nicht greift: kein Beinbruch, nur ein kurzes Zeitfenster mit
     falschem `latest` bis zum ersten echten Release (der setzt `latest`
     unabhängig davon neu, siehe ADR-0011) — aber je früher nach dem Bootstrap
     dieser erste echte Release folgt, desto kürzer das Fenster.
   - Die gestempelten `package.json`-Änderungen danach verwerfen
     (`git checkout -- packages/css/package.json packages/angular/package.json packages/mcp/package.json`)
     — sie dürfen nie committet werden (versionsfreies Repo, ADR-0010).
2. **Trusted Publisher pro Paket einrichten**, auf der jeweiligen Paketseite unter
   *Settings → Trusted publishing*:
   - Provider: **GitHub Actions**
   - Organization or user: `conciso`
   - Repository: `conciso-design-system`
   - Workflow filename: `publish.yml` (genau dieser Dateiname, ohne Pfad,
     case-sensitive, mit `.yml`-Endung)
   - Environment name: leer lassen — der `publish`-Job nutzt kein
     GitHub-Environment.
3. **Publishing access verschärfen.** Auf derselben Paketseite unter *Settings →
   Publishing access* „Require two-factor authentication and disallow tokens“
   wählen. Das blockiert **nicht** den automatisierten Publish: Trusted Publishing
   nutzt kurzlebige OIDC-Tokens, keine klassischen Access-Tokens, und ist von
   dieser Einstellung laut npm-Doku ausdrücklich ausgenommen (siehe ADR-0011,
   Quelle docs.npmjs.com/trusted-publishers).
4. **Danach das Bootstrap-Konto einschränken.** Das Token/den Account aus Schritt 1
   nicht für künftige Publishes weiterverwenden: kurzlebiges Token widerrufen bzw.
   löschen, und falls ein persönlicher Account genutzt wurde, dessen
   2FA/Publish-Berechtigung für diese Pakete auf das Nötige zurücksetzen. Ab hier
   läuft jeder weitere Publish über den Workflow und dessen OIDC-Token — niemand
   braucht danach noch ein npmjs-Token für den Regelbetrieb.
5. **Optional: Bootstrap-Version als solche kennzeichnen.**
   ```bash
   npm deprecate @conciso/design-system@0.0.0-bootstrap.0 "Bootstrap-Platzhalter zur Einrichtung von npm Trusted Publishing — kein echtes Release, nicht installieren." --@conciso:registry=https://registry.npmjs.org
   npm deprecate @conciso/design-system-angular@0.0.0-bootstrap.0 "Bootstrap-Platzhalter zur Einrichtung von npm Trusted Publishing — kein echtes Release, nicht installieren." --@conciso:registry=https://registry.npmjs.org
   npm deprecate @conciso/design-system-mcp@0.0.0-bootstrap.0 "Bootstrap-Platzhalter zur Einrichtung von npm Trusted Publishing — kein echtes Release, nicht installieren." --@conciso:registry=https://registry.npmjs.org
   ```

**Ergebnis:** Ist der Bootstrap für alle drei Pakete erledigt, läuft der erste echte
Release nach dem Merge (ausgelöst durch den nächsten veröffentlichungsrelevanten
`feat`/`fix`/`perf`/`build(deps)`-Commit auf `main`) **grün durch** — auch der
npmjs-Teil. Bis dahin liegt auf npmjs nur die Bootstrap-Platzhalterversion; die
npmjs-Installationsanleitung in README.md/GETTING-STARTED.md gilt erst danach.

**Ohne Bootstrap greift das bisher beschriebene Nachziehen als Rückfall:**
Schlägt beim ersten echten Release nur der npmjs-Teil fehl (Trusted Publisher noch
nicht eingerichtet), veröffentlicht GitHub Packages trotzdem erfolgreich — Tag und
GitHub-Release werden zurückgehalten, bis auch npmjs nachgezogen ist (siehe
`tools/release/decide.mjs`, Modus `nachziehen`). Funktional korrekt, aber ein
absichtlich roter erster Lauf ist kein guter Normalfall — deshalb Schritt 1–5 vorab.

---

## 16. Formatierung

- **Gilt nur für TypeScript und HTML** (`**/*.{ts,mts,cts,html}`, Konfiguration in `.prettierrc`, Ausschlüsse in `.prettierignore`). CSS, Tokens, Markdown & Co. haben ihren eigenen, etablierten Stil und werden bewusst **nicht** von Prettier angefasst (siehe Kommentar in `.prettierignore`).
- **Lokal formatieren:** `npm run format` schreibt die Dateien um. Vor dem Commit ausführen, wenn TS/HTML angefasst wurde.
- **Die CI prüft nur, sie formatiert nicht.** `.github/workflows/format.yml` läuft `npm run format:check` (`prettier --check`) bei PR und Push auf `main` und schlägt fehl, statt selbst zu schreiben oder zu committen.
- **`git blame` ohne die einmalige Formatierungs-Commit:** `git config blame.ignoreRevsFile .git-blame-ignore-revs` lokal einmal setzen; GitHub liest die Datei im Root automatisch, ohne weitere Einrichtung.

---

## 17. Keine Ticket-Referenzen in Kommentaren und Doku

Issues und Specs leben als lokale, gitignorete Markdown-Dateien außerhalb der Versionierung (siehe `AGENTS.md`, `docs/agents/issue-tracker.md`) — sie leben nicht mit dem Branch weiter. Ein Verweis auf eine solche Datei oder eine bloße Ticketnummer im Kommentar ist nach dem Merge für niemanden mehr auflösbar außer für den damaligen Bearbeiter, auch nicht für ein KI-Werkzeug, das später denselben Kommentar liest.

- **Trägt der Verweis eine Begründung, gehört die Begründung selbst in den Kommentar** (oder eine ADR), nicht ein Zeiger auf die Ticket-Datei: der Sachverhalt bleibt lesbar, auch wenn seine Quelle verschwindet.
- **Ausnahmen (Allowlist des Gates, `ALLOWLIST_EXACT`/`ALLOWLIST_PREFIXES` in `tools/checks/check-ticket-refs.mjs`):**
  - Echte GitHub-Referenzen (`#53`) — matchen ohnehin keins der Gate-Muster.
  - `AGENTS.md` und `docs/agents/issue-tracker.md` beschreiben die Tracker-Konvention selbst (Pfadschema, Name der Spec-Datei), nicht einen toten Verweis auf ein konkretes Ticket.
  - `.agents/` (vendored Skill-Pack) beschreibt dieselbe Konvention generisch, nicht projektspezifisch.
  - `docs/CHANGELOG-legacy.md` ist eingefroren und historisch (§ 14) — seine Ticket- und Spec-Datei-Zitate bleiben unangetastet.
  - `.gitignore` und `.prettierignore` brauchen den literalen Tracker-Pfadpräfix als Ignore-Muster, das ist keine Narration.
  - `tools/checks/check-ticket-refs.mjs` und `tools/checks/check-ticket-refs.test.mjs` schließen sich selbst aus: ihr Muster bzw. ihre Testfälle enthalten die gesuchten Zeichenketten zwangsläufig wörtlich.
- **Ziffernlose Formen** wie „das Ticket“ oder „der Ticket-Vorgabe“ werden von Hand umformuliert, wenn sie auffallen, aber bewusst **nicht** vom Gate geprüft — ohne Ziffer als Anker ist das Fehlalarmrisiko auf echtem Fließtext zu groß.
- **Gate:** `npm run check:ticket-refs` (`tools/checks/check-ticket-refs.mjs`, Stil wie `tools/checks/check-quotes.mjs`) findet neue Referenzen dieser Art außerhalb der Ausnahmen und bricht mit Exit 1 ab; läuft in CI im selben Job wie `check:quotes` (`.github/workflows/quotes.yml`), zusammen mit dessen eigenen Unit-Tests (`npm run test:ticket-refs`, `tools/checks/check-ticket-refs.test.mjs`, Stil wie `tools/release/*.test.mjs`).

---

## PR-Checkliste

- [ ] Nur Tokens verwendet (keine rohen Hex-/px-Werte ohne Begründung)
- [ ] Border/Trennlinien über `var(--bd)`, nicht rohes `-100`
- [ ] Typo aus der 16/14/12-Skala, keine Freihand-Größen
- [ ] In **Light und Dark** geprüft (Flächen-Stufen, Kontrast)
- [ ] Stufe A und AA erfüllt (Text 4,5:1 / UI 3:1), interaktive Elemente tastaturbedienbar; AAA optional und, wenn bewusst verfehlt, notiert
- [ ] `npm run check:contrast` und `npm run check:dark-states` grün; nach Layout-Änderungen den geänderten Bereich in **beiden Modi und zwei Breiten** ansehen (Kanten, Umbrüche, nicht nur Farbwerte)
- [ ] Deutsche Anführungszeichen, keine Gedankenstriche in Copy
- [ ] Doku in `index.html` ergänzt
- [ ] Nav-Eintrag gesetzt, kein Link ohne Ziel, keine Überschrift ohne Eintrag (§11)
- [ ] Geänderte Visual-Baselines stammen aus einem `visual-baselines`-Artefakt der CI, nicht aus einem lokalen `--update` (§13)
- [ ] Veröffentlichungsrelevante Commits folgen der Commit-Konvention (§14); nicht relevante sind frei

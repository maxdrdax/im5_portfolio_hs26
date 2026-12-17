# Portfolio Max Hutmacher – WordPress-Theme
> Eigenes WordPress-Theme für mein Portfolio als Multimedia Producer ([maxhutmacher.ch](https://maxhutmacher.ch)). Entstanden im Modul «Interaktive Medien 5» (FHGR, HS26) auf Basis des IM5-Starter-Themes.

## Kurzbeschreibung
Das Portfolio präsentiert meine Projekte aus Video, Animation und Fotografie. Alle Inhalte lassen sich im WordPress-Backend selbst verwalten, ohne den Code anzupassen:

- **Projekte** (Custom Post Type) mit Titelbild oder Titelvideo, Steckbrief, Projektbeschrieb, Rollenbeschrieb, Galerie (Bilder und Videos) und eingebettetem YouTube- oder Vimeo-Video.
- **Fotos** (Custom Post Type) als filterbares Raster.
- **Modulbaukasten** für alle Seiten: Hero mit Bild oder Video, Projekte als Karussell oder Directory, Fotogalerie, Logos, Profil, Erfahrung, Kontakt, Text.
- **Directory** mit Filter («Ausgewählte Projekte» als Standard, «Alle», Kategorien) und einer Hover-Vorschau, die dem Mauszeiger folgt.
- **Globale Einstellungen** für Logo, Copyright, E-Mail und Socials.

Das Inhaltsmodell ist im [CMS-Konzept](docs/cms-konzept.md) festgehalten.

## Screenshots
Links die Website, rechts die Pflege der Inhalte im WordPress-Backend.

### Startseite
Hero Bild → Projekte (Karussell «Highlights») → Logos

| Website | Backend |
|---|---|
| <img src="docs/screenshots/06.1_startseite_highlights_website.jpg" alt="Startseite: Hero, Highlights mit offenem Projekt in der Mitte, Cursor-Label als grüne Pille und Zähler, Logo-Laufschrift" width="400"> | <img src="docs/screenshots/06.13_hero-position-wordpress.jpg" alt="Backend: Modul Hero Bild mit Auswahlfeld «Position des Titels»" width="400"><br><img src="docs/screenshots/02.6_startseite2-wordpress.jpg" alt="Backend: Modul Projekte als Karussell" width="400"><br><img src="docs/screenshots/02.6_startseite3-wordpress.jpg" alt="Backend: Modul Logos" width="400"> |

Highlights: Mausrad/Trackpad blättert durch die Projekte, das offene Projekt gleitet in die Bildschirmmitte. Die grüne Pille am Mauszeiger zeigt beim ersten Mal «Scrollen ↓», danach «Ansehen»; der Zähler «01 / 05» zeigt die Position.

### Projektseite
Hero (Titelbild/-video) → Eckdaten und Projektbeschrieb → Rolle und Teamabgrenzung → Video → Galerie. Alle Angaben kommen aus dem Post Type Projekt.

| Website | Backend |
|---|---|
| <img src="docs/screenshots/06.3_projekt_inhalt_website.jpg" alt="Projektseite: Hero, Eckdaten, Projektbeschrieb und grüne Fläche Rolle und Team" width="400"><br><img src="docs/screenshots/06.4_projekt_galerie_website.jpg" alt="Galerie als horizontales Akkordeon mit offenem Bild und Zähler" width="400"> | <img src="docs/screenshots/06.10_projekt-wordpress.jpg" alt="Backend: Projekt bearbeiten mit Titelbild, Eckdaten, Rolle, Galerie und Video-Link" width="400"> |

### Projekte (Directory)
Hero Text → Projekte (Liste) mit Filter «Ausgewählte Projekte» und Hover-Vorschau

| Website | Backend |
|---|---|
| <img src="docs/screenshots/02.4_projektdirectory_website.jpg" alt="Projekt-Directory mit Filter und Hover-Vorschau" width="400"> | <img src="docs/screenshots/02.5_projektedirectory-wordpress.jpg" alt="Backend: Seite Projekte mit Modulen" width="400"> |

### Fotos
Fotogalerie mit Filter nach Fotokategorie; das Raster ergibt sich aus dem Bildformat

| Website | Backend |
|---|---|
| <img src="docs/screenshots/02.2_fotos_website.jpg" alt="Fotogalerie mit Filter" width="400"> | <img src="docs/screenshots/02.2_fotos-wordpress.jpg" alt="Backend: Seite Fotos mit Modul Fotogalerie" width="400"><br><img src="docs/screenshots/06.11_foto-wordpress.jpg" alt="Backend: Foto bearbeiten mit Grösse im Raster und Bildausschnitt" width="400"> |

### Über mich
Hero Bild → Profil → Erfahrung

| Website | Backend |
|---|---|
| <img src="docs/screenshots/02.7_ueber_mich_website.jpg" alt="Über mich: Hero, Profil mit Skills, Erfahrung mit Stationen" width="400"> | <img src="docs/screenshots/02.7_ueber_mich-wordpress.jpg" alt="Backend: Modul Erfahrung mit Stationen" width="400"> |

### Kontakt
Hero Text mit kursivem Akzent (`*Kontakt*`) → Kontakt (E-Mail und Socials aus den Globals)

| Website | Backend |
|---|---|
| <img src="docs/screenshots/02.4_kontakt_website.jpg" alt="Kontaktseite" width="400"> | <img src="docs/screenshots/02.4_kontakt-wordpress.jpg" alt="Backend: Seite Kontakt" width="400"> |

### Navigation (Overlay-Menü)
Vollbild-Menü mit Hintergrund (gemeinsam oder pro Menüpunkt); Hover: Wort kursiv mit Text-Scramble, die anderen Punkte treten zurück

| Website | Backend |
|---|---|
| <img src="docs/screenshots/05.1_navigation_website.jpg" alt="Offenes Overlay-Menü mit Hintergrundbild, Hover auf «Projekte»" width="400"> | <img src="docs/screenshots/05.2_navigation_wordpress.jpg" alt="Backend: Design > Menüs mit Button «Alle aufklappen», Hintergrundbild und -video nebeneinander" width="400"> |

### Mobile
Header mit Signet, Menü-Symbol und Kontakt-Button (Milchglas); Highlights alle offen; Projektliste als Karten; Galerie zum Wischen mit angeschnittenem nächstem Bild und Punkten.

| Startseite | Menü | Projekte | Galerie |
|---|---|---|---|
| <img src="docs/screenshots/06.6_startseite_mobile.jpg" alt="Startseite auf dem Handy" width="180"> | <img src="docs/screenshots/06.7_menu_mobile.jpg" alt="Offenes Overlay-Menü auf dem Handy mit Start als erstem Punkt" width="180"> | <img src="docs/screenshots/06.8_projekte_mobile.jpg" alt="Projektliste auf dem Handy als Karten mit Vorschaubild 1:1" width="180"> | <img src="docs/screenshots/06.9_galerie_mobile.jpg" alt="Galerie auf dem Handy mit angeschnittenem nächstem Bild und Punkten" width="180"> |

### Backend: Struktur
| Admin-Menü | Seitenübersicht | Impressum (Modul Text) |
|---|---|---|
| <img src="docs/screenshots/02_neue-reiter-wordpress.jpg" alt="Admin-Menü mit Projekte, Fotos und Globales" width="120"> | <img src="docs/screenshots/02.1_neue-seiten-wordpress.jpg" alt="Alle Seiten im Backend" width="320"> | <img src="docs/screenshots/02.3_impressum-wordpress.jpg" alt="Backend: Impressum mit Modul Text" width="320"> |

### Backend: Globales
Website nur für angemeldete Benutzer (`site_private`), Logo und Signet, Copyright, E-Mail, Socials, gemeinsamer Menü-Hintergrund.

<img src="docs/screenshots/06.12_globales-wordpress.jpg" alt="Backend: Globale Einstellungen" width="500">

### Vorher: Stand mit dem Starter-Theme
Zum Vergleich der Stand vor der Umsetzung des CMS-Konzepts (Beispielmodule des Starter-Themes).

| Website | Backend |
|---|---|
| <img src="docs/screenshots/01_landing-page.jpg" alt="Startseite mit Starter-Modulen" width="400"> | <img src="docs/screenshots/01_modules-wordpress.jpg" alt="Backend: Starter-Module" width="400"> |

### Zwischenstände Startseite
Entwicklung der Startseite: erste Umsetzung der Module, danach angepasst an das Screendesign (Figma), heute mit Overlay-Menü, Zentrieren und Cursor-Label (siehe oben).

| Erste Umsetzung | Nach Figma | Backend damals (Hero Bild ohne Titelposition) |
|---|---|---|
| <img src="docs/screenshots/02.6_startseite_website.jpg" alt="Erste Umsetzung der Startseite: Hero, Highlights-Karussell und Logos" width="260"> | <img src="docs/screenshots/03.1_startseite_website.jpg" alt="Startseite nach Figma: Hero, Highlights-Akkordeon und Logo-Laufschrift" width="260"> | <img src="docs/screenshots/02.6_startseite1-wordpress.jpg" alt="Backend: Modul Hero Bild (früherer Stand)" width="260"> |

## Technische Umsetzung

### Aufbau
| Ordner | Inhalt |
|---|---|
| `backend/cpt/` | Custom Post Types `project` und `photo` |
| `backend/tax/` | Taxonomien `project_category` und `photo_category`, Begriffe werden einmalig automatisch angelegt |
| `backend/carbonfields/` | Inhaltsfelder (Carbon Fields) für Module, Projekte, Fotos und Globals |
| `backend/getter/` | Getter-Funktionen: Die Templates erhalten ihre Daten nur über diese Funktionen |
| `backend/helpers/` | Hilfsfunktionen (Medien, Videos, Rich Text, Titel-Akzent, Taxonomien) |
| `backend/init/` | Theme-Setup, Laden von Styles und Scripts (`wp_enqueue_*`) |
| `backend/admin/` | Anpassungen im WordPress-Backend, z. B. Vorschaubild und QuickEdit in der Fotoliste, Vorschaubilder und «Alle aufklappen» unter Design > Menüs |
| `frontend/views/` | Templates für Layout, Seiten, Module und wiederverwendbare Teile (z. B. `teaser/video.php`) |
| `frontend/scripts/main.js` | Filter, Videosteuerung, Hover-Vorschau im Directory |
| `docs/` | CMS-Konzept und Screenshots |

### Eingesetzte Technologien
- **Eigenes WordPress-Theme** (PHP) mit Custom Post Types, Taxonomien und Template-Hierarchie (`single-project.php`)
- **Carbon Fields** für die Inhaltsfelder und den Modulbaukasten
- **WP_Query / get_posts** für Projekte und Fotos, inkl. manueller Reihenfolge über ein Association-Feld
- **oEmbed** (WordPress-API) für YouTube und Vimeo, zwischengespeichert als Transient (1 Woche)
- **Vanilla JavaScript** (ES-Modul): IntersectionObserver für Videos, `requestAnimationFrame` für die Hover-Vorschau
- **CSS** mit Nesting, Grid, Scroll-Snap (Karussell), `aspect-ratio`, `:has()` und `clip-path`
- **View Transitions API** (`@view-transition`) für weiche Seitenwechsel
- **WebGL** (eigene GLSL-Shader, ohne Bibliothek): Verflüssigen-Effekt im Hero und fliessender Farbverlauf im Overlay-Menü

### Sicherheit, Performance und Barrierefreiheit
- Jede Ausgabe wird escaped (`esc_html()`, `esc_attr()`, `esc_url()`, `wp_kses_post()`); Video-Embeds werden mit `wp_kses()` auf ein `<iframe>` beschränkt.
- Bilder und Iframes mit Lazy Loading, Hero-Bilder mit `fetchpriority="high"`, Breite/Höhe gegen Layout-Sprünge.
- Videos laden erst bei Bedarf (`preload="none"`) und laufen nur, solange sie sichtbar sind.
- YouTube wird über `youtube-nocookie.com` eingebunden.
- Schriften (Geist, Playfair Display) sind lokal eingebunden: keine Verbindung zu Google Fonts, WOFF2 als variable Fonts, `font-display: swap`, Preload der sofort sichtbaren Schriften.
- Mit «Bewegung reduzieren» (`prefers-reduced-motion`) und auf Touch-Geräten wird statt Hover-Videos das Titelbild gezeigt.
- Filter-Buttons mit `aria-pressed`, unsichtbare H1 für Screenreader, wo der Titel Teil des Bildes ist.
- Sicherheits-Header über das Theme (`backend/init/_security.php`): Clickjacking-Schutz, schlanke Content Security Policy, `nosniff`, `Referrer-Policy`, `Permissions-Policy` und HSTS.
- Bilder und Videos ohne Rechtsklick-Menü und nicht ziehbar (Hürde gegen schnelles Kopieren), Hotlink-Schutz über AIOS.

## Setup
1. WordPress installieren (bei mir: Hostpoint).
2. Plugin **Carbon Fields** installieren und aktivieren.
3. Dieses Repository in `wp-content/themes/` ablegen (bei mir per FTP mit der VS-Code-Extension SFTP) und das Theme unter **Design > Themes** aktivieren.
4. **Einstellungen > Permalinks** einmal speichern, damit die Projekt-URLs (`/projekt/name/`) funktionieren.
5. **Einstellungen > Lesen**: «Eine statische Seite» wählen und die Startseite festlegen.
6. Unter **Globales** Logo, Copyright, E-Mail und Socials erfassen.
7. Seiten mit Modulen aufbauen (Reihenfolge siehe [CMS-Konzept](docs/cms-konzept.md), Abschnitt «Module pro Seite»).
8. Unter **Design > Menüs** die Menüs «Hauptnavigation» und «Rechtliches» anlegen und zuweisen.

> Zugangsdaten (`wp-config.php`, FTP) sind nicht im Repository. `.vscode/` ist in der `.gitignore`.

## Entwicklungsverlauf
| Datum | Schritt |
|---|---|
| 03.11.2026 | CMS-Konzept erstellt (Post Types, Taxonomien, Module, Menus, Globals) |
| 03.11.2026 | Grundstruktur nach Konzept: Post Types, Taxonomien, Felder, Getter, 9 Module, Projekt-Detailseite, Filter |
| 03.11.2026 | Projekt: YouTube/Vimeo-Embed (`video_url`) und Filter «Ausgewählte Projekte» (`featured`) |
| 04.11.2026 | Videos an allen Stellen: Hero, Karussell-Hover, Directory-Vorschau, Galerie |
| 04.11.2026 | Inhalte aller Seiten erfasst, README mit Screenshots |
| 04.11.2026 | Bugfix Carbon Fields: `value` ist reserviert, Steckbrief-Feld heisst neu `detail`; dunkler Seitenhintergrund und Footer immer am unteren Rand |
| 04.11.2026 | Design nach Figma (Startseite): Design-Tokens, Header/Footer, Hero, Highlights als Akkordeon (Hover), Farbumkehr des Hero-Texts über Video (`mix-blend-mode: difference`), Logo-Laufschrift (Endlos-Marquee) |
| 04.11.2026 | Cursor-Punkt (folgt der Maus, invertiert, grösser über Links), Hero immer bildschirmfüllend (inkl. Admin-Leiste), Scroll-Pfeil berechnet die Zielposition exakt |
| 04.11.2026 | Design nach Figma (Projekte): Directory zweispaltig (Filter links, Tabelle rechts), ganze Zeile anklickbar, grüner Hover, Vorschau 16:9 abgerundet; Active State für Navigation und Filter (`aria-current`, `aria-pressed`); Hero-Text-Titel grün, auf Kontakt weiss (`:has()`) |
| 04.11.2026 | Design nach Figma (Fotos): Raster mit 3 Spalten und fester Zeilenhöhe (Container-Query-Einheiten), Kachelgrösse und Bildausschnitt pro Foto wählbar (`grid_size`, `focus`), `srcset`/`sizes`; Backend-Liste mit Vorschaubild, Spalten für Grösse/Ausschnitt und QuickEdit |
| 04.11.2026 | Design nach Figma (Über mich): Profil und Erfahrung im gemeinsamen Raster (4 : 8 Spalten), Stationen zweispaltig, Steckbrief mit rechtsbündigen Werten, grüner Button; Oberkanten von Titel und Name bündig (`text-box-trim` mit Fallback über `cap`/`lh`) |
| 04.11.2026 | Design nach Figma (Projektseite): Titel und Eckdaten sichtbar unter dem Hero (ausblendbar mit `hide_title`), Projektbeschrieb zweispaltig (CSS `columns`), grüne Fläche für Rolle und Team, Galerie als horizontales Akkordeon (öffnet bei Hover im Format 3:2, Handy: Wischen mit Scroll-Snap) |
| 04.11.2026 | Impressum und Datenschutz (Vorlagen nach Schweizer DSG) im Stil der Seiten: Titel grün, Text max. 780 px, Zwischentitel H3 und H4 (Geist Bold), Links und Listen im Fliesstext |
| 07.11.2026 | Highlights per Mausrad/Trackpad: Scrollweg wird gesammelt (300 px pro Projekt, Mindestpause zwischen Schritten), erstes Projekt beim Laden offen, Video startet nach der Animation, Messung nur beim Laden (kein Ruckeln), `contain: layout paint`; Steckbrief: Werte mit Komma stehen untereinander |
| 07.11.2026 | Google Fonts lokal eingebunden (Datenschutz): 6 WOFF2-Dateien in `frontend/assets/fonts/`, `@font-face` mit `unicode-range`, Preload für Geist und Playfair Italic |
| 07.11.2026 | Neue Navigation (CMS-Konzept v04, Prototyp in `docs/prototypes/`): Header mit «Kontakt» und Menü-Button (`aria-expanded`, Striche werden zum X), Vollbild-Overlay mit `clip-path`, Menüpunkte mit Text-Scramble, Einrücken und Abdunkeln der anderen Punkte (`:has()`), Hintergrund pro Menüpunkt oder gemeinsam (Bild/Video, Felder am Menüeintrag `nav_menu_item` und in Globals), Bilder laden erst beim ersten Öffnen; Fokus-Steuerung mit `inert`, Esc, Scroll-Lock mit `scrollbar-gutter`; Backend «Design > Menüs» mit Vorschaubildern und «Alle aufklappen» |
| 07.11.2026 | Weiche Übergänge: Seitenwechsel per View Transitions API (Menü bleibt beim Klick offen, neue Seite blendet darüber), Inhalte blenden beim Scrollen ein (IntersectionObserver, gestaffelt) |
| 08.11.2026 | Header neu: fix auf allen Seiten, ohne Hintergrund, weicher Verlauf oben im Hero für die Lesbarkeit; blendet ab einer Bildschirmhöhe beim Runterscrollen aus und beim Hochscrollen wieder ein (gleiche Distanz auf allen Seiten, Scroll-Events per `requestAnimationFrame` gedrosselt). Ausprobiert und verworfen: Streifen-Hero aus dem Prototyp (doppelt die Navigation), Glas-Effekt über die ganze Breite, Farbumkehr (`mix-blend-mode`), Milchglas |
| 08.11.2026 | Filter (Projekte, Fotos) wechseln weich per View Transition innerhalb der Seite (Einträge gleiten an den neuen Platz); nachgeladene Bilder blenden nach dem Laden ein |
| 08.11.2026 | Hero Bild: Position des Titels im Backend wählbar (`title_position`, Raster 3 × 3 ohne «Unten Mitte», Standard «Mitte links»), weicher Verlauf oben im Hero |
| 08.11.2026 | Responsive: Projektliste auf dem Handy zweispaltig (Kategorie unter dem Titel), Hover nur mit Maus (`@media (hover: hover)`), Touch-Ziele 44 px (`pointer: coarse`), Header 72 px auf dem Handy, H1-Zwischengrösse fürs Tablet; Header mit Milchglas nach dem Hero (auf Tablet/Handy immer), Logo und Navigation optisch eingemittet (`text-box`); Ausblenden beim Scrollen wieder verworfen |
| 08.11.2026 | Tablet/Handy (bis 1024 px): Highlights alle aufgeklappt mit Infos, Galerie zum Wischen statt Akkordeon (`matchMedia`); Menü-Overlay ohne `visibility` (Safari); Signet statt Schriftzug auf dem Handy (`logo_signet` in Globals, SVG als `<img>`) |
| 08.11.2026 | Header auf Tablet/Handy: Signet links, Menü-Symbol in der Mitte, «Kontakt» als umrandeter Button rechts (Raster `1fr auto 1fr`, `display: contents`); neues Menü-Symbol mit drei unterschiedlich langen Strichen, Animation zum X |
| 08.11.2026 | Typografie (kleinste Schrift 14 px, H1 mobil 40 px), Eckdaten als Datenblatt mit Linien; eigene Icon-Bibliothek (`frontend/assets/icons/`, `get_icon()`, Pfeile als abgerundete Flächen, Scroll-Pfeil mit Kontur → Füllung beim Hover); Galerie auf Tablet/Handy in voller Breite mit Punkten; aktiver Kontakt-Button ausgefüllt; Logos auf dem Handy grösser |
| 08.11.2026 | Hover nur mit Maus (keine hängenden Zustände auf Touch), Datenblatt-Stil auch für den Steckbrief, Logos mit gleicher Fläche (Höhe = Grösse ÷ √Seitenverhältnis), Projektliste auf dem Handy als Karten mit Vorschaubild 1:1; Galerie per Mausrad und Pfeiltasten blättern (wie Highlights); Bildformate auf dem Handy: Hochformat 4:5, Fotos einspaltig (1:1 / 4:5 / 3:2), `sizes` angepasst |
| 08.11.2026 | Vor dem Livegang: Website nur für angemeldete Benutzer (Schalter `site_private` in Globales, `template_redirect` + `auth_redirect()`, REST-API für Gäste gesperrt), Anwendungspasswörter abgeschaltet; Testzugang mit Rolle «Abonnent» |
| 08.11.2026 | Typografie und Abstände überarbeitet: Type-Scale (ca. 1.25) mit `clamp()`, neue Ebene H3, Zeilenlänge 68ch, Grossbuchstaben gesperrt; semantische Abstands-Tokens (`--space-stack-xs/s/m`, `--space-section`), Seitenrand fliessend; Kategorie-Pillen Schwarz auf Grün (WCAG AA); Highlights: Mausrad blättert ohne Seitenscrollen |
| 08.11.2026 | Admin-Leiste auf dem Handy fixiert (keine Lücke über dem Header), keine Admin-Leiste für Testzugänge; Markierfarbe im Akzent-Grün (`::selection`); Vimeo-Einbettungen mit `dnt=1` (keine Tracking-Cookies) |
| 08.11.2026 | Markierfarbe halbtransparent (`color-mix()`, 50 % Grün wie das Standard-Blau der Browser), auf der grünen Rollen-Fläche halbtransparentes Schwarz |
| 08.11.2026 | Overlay-Menü: «Start» als erster Punkt (in Design > Menüs), Schrift verkleinert sich automatisch bei vielen Punkten oder niedrigem Fenster (`--menu-count`, `min()` aus Breite und Höhe), gestaffelte Animation über `--i` statt fester `nth-child`-Regeln |
| 09.11.2026 | Highlights: offenes Projekt wird in die Mitte gescrollt, eigene Scroll-Animation mit `requestAnimationFrame` und derselben Kurve wie das Aufklappen (`cubic-bezier` in JS nachgebaut); Trackpad-Nachlauf (Momentum) erkannt, ein Wischer = ein Schritt; Cursor-Label als grüne Pille («Scrollen ↓» bis zum ersten Blättern, danach «Ansehen»; `sessionStorage`) und Zähler «01 / 05» mit Fortschrittslinie |
| 09.11.2026 | Galerie: gleiches Cursor-Label und Zähler (eingeblendet nur bei offenem Bild), Bilder ohne Zoom beim Aufklappen (feste Bildgrösse, Streifen deckt auf), Cursor-Punkt gross über interaktiven Elementen (`tabindex="0"`); Handy/Tablet: nächstes Bild angeschnitten (88 %) und Anleitung «← Wischen →» bis zum ersten Wischen |
| 09.11.2026 | Galerie: beim Aufklappen gleitet die ganze Galerie in die Bildschirmmitte (gleiche Dauer und Kurve wie das Aufklappen, `animateScrollTo`), «Maus hat verlassen» durch Scrollen wird ignoriert |
| 09.11.2026 | Handy/Tablet: Projekt in der Bildschirmmitte hervorheben (Projektliste und Highlights, gemeinsame Funktion `initScrollHighlight`), grüne Zeile beim Hover nur noch bei breitem Fenster; Einblenden beim Scrollen räumt nach der Animation auf (sonst überstimmt `fill-mode` andere Regeln) |
| 09.11.2026 | Neues Modul `intro` (Startseite nach dem Hero): kurze Vorstellung in grosser Schrift, färbt sich beim Scrollen Wort für Wort ein (Wörter per `TreeWalker` in `<span>`, Fortschritt pro Wort als CSS-Variable `--lit`); Ursache «leere Startseite»: doppelte Seite «Startseite» unter Einstellungen > Lesen |
| 09.11.2026 | Intro: Schrift als eigene Stufe zwischen H3 und H2 (`--font-lead`, konkurriert nicht mit den Titeln), mehr Luft, mittig mit linksbündigem Text; Markierung mit `**doppelten Sternchen**` (`<mark>`), wird beim Scrollen von links nach rechts gezogen (Breite des Hintergrunds = `--lit`) |
| 09.11.2026 | Hero: flüssige Verzerrung unter der Maus mit leichtem Farbsaum (WebGL, eigene Shader, zwei Feld-Texturen im Wechsel «Ping-Pong»), auch mit Video; rechnet nur, solange sich die Maus bewegt; ohne Maus, WebGL oder bei «Bewegung reduzieren» unverändert |
| 09.11.2026 | Projektseite überarbeitet: Projektbeschrieb und «Meine Rolle» im gleichen Raster (Titel links, Text rechts in einer Spalte statt zwei, ohne grüne Fläche), Zwischentitel für Video und Galerie («Einblicke»), alle Zwischentitel anpassbar (Standard in den Globals, pro Projekt überschreibbar: Fallback-Kette im Getter); einheitliche Sektionsabstände, Linien nur auf dem Desktop |
| 09.11.2026 | Neue Sektion «Weiterführende Informationen» (Linkliste im Stil der Projektliste) mit Hover-Vorschau: eigenes Bild, sonst Logo der Plattform (Social Media, aus den Globals), sonst Vorschaubild der Website (Open Graph `og:image`, beim Speichern serverseitig mit `wp_safe_remote_get` geholt und in die Mediathek geladen) |
| 09.11.2026 | Galerie: Blättern strikt nach Mausposition (Scroll-Latching der Browser umgangen), Nachlauf nach dem Verlassen wird geschluckt, kein Aufklappen beim Scrollen unter stillstehender Maus; gleiche Dauer, Kurve und Hover-Verzögerung wie die Highlights |
| 09.11.2026 | Backend: Mediathek zeigt die Dateigrösse (Spalte in der Liste, Checkbox «Dateigrösse anzeigen» in der Kachelansicht per `wp_prepare_attachment_for_js` und `MutationObserver`) und markiert zu grosse Dateien rot (Bilder über 1 MB, Videos über 5 MB); Favicon als eigenes Feld in den Globals (PNG auch als Homescreen-Symbol); animierte WebP/GIF verwenden die Originaldatei (verkleinerte Bildgrössen verlieren die Animation), auch im Verflüssigen-Effekt |
| 10.11.2026 | SEO mit Yoast: Projekte geben Titelbild (`og:image`) und Anfang des Projektbeschriebs (Meta-Beschreibung) an Yoast weiter, weil Yoast Carbon Fields nicht liest (Filter `wpseo_metadesc`, `wpseo_opengraph_desc`, Action `wpseo_add_opengraph_images`); Sitemaps gesperrt, solange die Website privat ist (`parse_request`, läuft vor Yoast); Favicon-Feld in den Globals entfernt, stattdessen WordPress-Standard «Website-Icon» (erzeugt alle Grössen selbst) |
| 10.11.2026 | Gelöschte Medien: Galerie-Feld speichert nur IDs, gelöschte Dateien hinterliessen leere Kacheln im Backend und leere Streifen auf der Website. `get_media_by_id()` prüft, ob die Datei noch existiert; Getter filtert fehlende Einträge; IDs werden beim Löschen einer Datei (`delete_attachment`) und beim Speichern eines Projekts (`carbon_fields_post_meta_container_saved`) aus den Galerien entfernt |
| 10.11.2026 | Projektseite mit Modulen (`project_modules`): Projektbeschrieb, Meine Rolle, Video, Galerie und Weiterführende Informationen pro Projekt verschieben, weglassen, ergänzen (auch mehrfach); neues Projekt startet mit Standardaufbau (`set_default_value`); feste Angaben (Titelbild, Jahr usw.) bleiben für Highlights und Liste. Eigener Feldname, weil Carbon Fields gleichnamige Felder über Container hinweg verwechselt; Whitelist der Modultypen im Getter; einmaliges Umzugs-Script für bestehende Inhalte (danach entfernt); SEO, Link-Vorschauen und Galerie-Aufräumen lesen aus den Modulen |
| 11.11.2026 | UX-Upgrades (Branch `feature/ux-upgrades`): Anzahl im Filter («Video 2», in PHP gezählt, Screenreader «Video, 2 Projekte»); Projektliste als `<ul>` statt Tabelle, Klick auf eine Zeile klappt Vorschau mit Titelbild/-video und «Projekt ansehen ↗» auf (`aria-expanded`, `inert`, `grid-template-rows`); Link «Mehr über mich» grün mit Pfeil; Zeitlinie im Modul «Erfahrung» füllt sich beim Scrollen (`--progress`, `scaleY`, `.is-reached`) |
| 11.11.2026 | Filter als umrandete Pillen («Chips»): aktiv grün ausgefüllt mit schwarzem Text, Hover weisser Rahmen, Fokusring; aus der gemeinsamen Unterstreichungs-Regel der Navigation herausgelöst, alte Overrides (Grossbuchstaben, Sperrung) entfernt |
| 11.11.2026 | Aufklappbare Vorschau in der Projektliste wieder entfernt (zwei Klicks bis zum Projekt, Bild doppelt zur Hover-Vorschau): zurück zur Tabelle mit ganzer Zeile als Link; Zähler und Chips im Filter bleiben |
| 11.11.2026 | Über mich: Zeitlinie läuft bis zur Unterkante der letzten Station und ist unten immer ganz grün (nach dem letzten Punkt füllt sich das Reststück bis zum Seitenende); Lücke zwischen Profil und Erfahrung behoben (linke Spalte ohne Höhe im Raster, `height: 0` + `overflow: visible`), Abstand 64 px |
| 11.11.2026 | Hervorheben beim Scrollen auf Handy/Tablet entfernt (Projektliste und Highlights): Abdunkeln der anderen Projekte erschwerte das Überfliegen, und nach dem Einblenden fielen Einträge sichtbar auf 40 % zurück; grüne Zeile beim Hover gilt jetzt mit Maus in jeder Fensterbreite |
| 12.11.2026 | Neues Projektmodul «Figma-Prototyp» (`prototype`): ein oder zwei Prototypen (z. B. Mobile und Web) mit Beschriftung, Vorschaubild und Format (16:10 / 9:16); zwei stehen nebeneinander gleich hoch (`flex-grow` = Seitenverhältnis), auf dem Handy untereinander mit Button unter dem Bild. Figma-Link wird per Whitelist geprüft (nur `https`, Figma-Host, Pfad `/proto/` oder `/design/`, Tracking-Parameter entfernt). Einbettung per iframe mit Click-to-load und Vollbild ausprobiert und verworfen (fixe Navigation abgeschnitten, Buttons auf dem Handy nicht bedienbar): Der Button öffnet den Prototyp jetzt in Figma im neuen Tab |
| 12.11.2026 | Externe Links öffnen überall im neuen Tab (`is_external_url()`): auch in Menüs und Rich Text (`WP_HTML_Tag_Processor` setzt `target` und `rel="noopener"`); Hinweis «öffnet in neuem Tab» für Screenreader bei Socials und Logos. Mauszeiger ausgeblendet, solange der Cursor-Punkt aktiv ist (nur mit Maus, nicht bei «Bewegung reduzieren»); über iframes (Vimeo/YouTube) blendet der Punkt aus. Globaler `.button` auch für `<button>` (ohne Browser-Rahmen) |
| 12.11.2026 | Galerie: pro Bild «Füllen» (Standard) oder «Einpassen» (ganzes Bild, z. B. Moodboard) über ein eigenes Feld in der Mediathek (`attachment_fields_to_edit` / `attachment_fields_to_save`), weil `media_gallery` nur IDs speichert. Zweites Feld «Einpassen» im Modul ausprobiert und verworfen (Bild musste doppelt ausgewählt werden) |
| 16.11.2026 | Cursor-Punkt und Cursor-Label folgen der Maus jetzt ohne Verzögerung: Das weiche Nachziehen (Easing 0.18 bzw. 0.25 pro Frame) wirkte bei ausgeblendetem Mauszeiger wie Lag. Die Position wird direkt bei `mousemove` gesetzt, nur Deckkraft und Grösse animiert das CSS |
| 16.11.2026 | Galerie (CMS-Konzept v07/v08): Checkbox `gallery_contain` («Alle Bilder einpassen») für die ganze Galerie und neue Darstellung `gallery_layout` («Streifen» oder «Raster»). Das Streifen-Akkordeon ist für 3 bis 8 Bilder gebaut, bei 16 Stills waren die Streifen zu schmal. Das Raster nutzt das Prinzip des Foto-Rasters (3 Spalten, Handy 2, feste Zeilenhöhe); die Kachelgrösse kommt im Getter aus dem Bildformat (quer = breit, hoch = hoch). Bewusst als Option im bestehenden Modul statt als zweites Modul: ein Feld für die Bilder, nichts doppelt zu pflegen |
| 16.11.2026 | Weiterführende Informationen (v09): Feld `preview_format` pro Link (Querformat 16:9, Quadrat 1:1, Hochformat 9:16) für die Hover-Vorschau, z. B. für Reels. Wert nur aus einer Whitelist, Standard Querformat |
| 18.11.2026 | Overlay-Menü (CMS-Konzept v10): Ohne Bild/Video zeigt das Menü einen animierten Farbverlauf in den Theme-Farben (Vorlage: ein Pinterest-Clip mit fliessenden, seidigen Bändern). Zuerst als CSS ausprobiert (Mausfolgen, dann driftende Wellenbänder): wirkte wie Farbwolken statt Strömung, und Keyframes mit `ease-in-out` bremsten an jedem Schritt. Jetzt ein WebGL-Shader mit Domain Warping (Rauschen wird zweimal mit sich selbst verzerrt), halbe Auflösung, läuft nur bei offenem Menü; Standbild bei «Bewegung reduzieren», CSS-Bänder als Fallback ohne WebGL |
| 18.11.2026 | Menü-Verlauf überarbeitet: `highp` und Zufallswert ohne `sin()` (keine Blöcke auf Handy-GPUs), Dithering gegen Farbstufen, Auflösung nach Pixeldichte mit Obergrenze (1,2 Mio. Pixel), läuft bis der Vorhang ganz zu ist, Fallback auf CSS bei verlorenem WebGL-Kontext. Grundfarbe direkt aus `--color-black` (Verlauf läuft nahtlos in den Seitenhintergrund), rund zwei Drittel dunkel, helle Stellen nur an den dichtesten Bändern; Nummern im Menü weiss statt grau (Lesbarkeit) |
| 18.11.2026 | Punkteraster im Hintergrund jeder Seite (reines CSS, Referenz: Aceternity «Background with Dots»): Layout-Raster als Variablen (`--grid-columns` 12, Handy 4; `--grid-gutter`), Punktabstand = (Wrapper + Gutter) / Spalten / `--dot-divisions` (2) → jeder 2. Punkt auf einem Spaltenanfang (Desktop 54.33 px). Fixe Ebene `.page-dots` mit `container-type: inline-size` (`cqi` statt `vw`, ohne Scrollbar), Fade in der Bildschirmmitte, `contain: strict`; Module ohne eigenen Hintergrund. Zuerst zu schwach (1 px, 12 %, grosser Fade) und nur ab Wrapper-Rand: jetzt 2 px Grau, kleiner Fade, über die ganze Breite am Raster ausgerichtet |
| 19.11.2026 | Menü-Verlauf reagiert auf die Maus (CMS-Konzept v11): Rund um den Mauszeiger werden die Bänder verwirbelt und in Bewegungsrichtung mitgezogen; Position, Geschwindigkeit und Stärke gehen als Uniforms (`u_mouse`, `u_vel`, `u_hover`) in den Shader und verzerren die Koordinaten vor dem Muster. Glättung abhängig von der Bildrate (`dt`), gleich schnell auf 60 und 120 Hz; nur Desktop mit Maus. Neue Globals `menu_flow_off` und `menu_scramble_off`: Maus-Strömung und Text-Scramble einzeln ausschalten (Checkbox → Getter → HTML-Attribut → JS) |
| 19.11.2026 | Menü-Button: drei gleich lange Striche (statt Trichter), auf Tablet/Handy mit Beschriftung «Menü» rechts wie auf dem Desktop; Kontakt-Button im Header nur noch auf dem Desktop (zwei Buttons im schmalen Header wirkten unruhig, Kontakt steht im Menü und im Footer). Striche an der Schrift ausgerichtet: `inline-grid` mit `align-items: baseline`, Block so hoch wie die Grossbuchstaben (`1cap`), damit Logo, Kontakt und Menü auf einer Höhe bleiben. Ungleiche Abstände auf dem Handy: `top` wird pro Strich auf ganze Bildschirmpixel gerundet, jetzt gemeinsame Mitte und `translate` (wird nicht gerundet) |
| 19.11.2026 | Benutzerführung (CMS-Konzept v12) nach einem Test: Eine Person hat auf dem Handy nicht erkannt, dass die Highlight-Karten klickbar sind. Ursachen: weisser Pfeil ging im Bild unter; auf dem Desktop zeigte das Label über den Karten zuerst «Scrollen ↓» statt «Ansehen». Lösung: Pfeil stupst zweimal, wenn die Karte aufklappt (Desktop) bzw. zu 60 % sichtbar ist (Handy, `IntersectionObserver`); Hover/Fokus zoomt das Bild; Antippen gibt nach (`:active`). Label immer «Ansehen ↗», Anleitung «Scrollen ↓» in den Zähler verschoben. Scroll-Pfeil im Hero wippt dreimal. Neuer Link «Alle Projekte» unter den Highlights (Felder `link_text`, `link`, nur bei Karussell per `set_conditional_logic`); Stil des Intro-Links als gemeinsame Klasse `.arrow-link`. Bewusst keine Dauerbewegung (wirkt wie Werbung). Ausprobiert und verworfen: Pfeil im grünen Kreis (zu dominant, Pfeil wieder weiss ohne Kreis) |
| 26.11.2026 | Fotos effizienter verwalten (CMS-Konzept v13): Mehrfachaktion in der Mediathek «Als Fotos anlegen» mit Kategorie-Auswahl (`bulk_actions-upload` mit optgroup pro `photo_category`, `handle_bulk_actions-upload`; Titel aus dem Alt-Text, Doppelte werden übersprungen). Neue Seite «Alle Fotos» (`add_submenu_page`, Speichern über `admin-post.php` mit Nonce, nur geänderte Werte): alle Fotos mit Vorschaubild, Titel, Kategorien, Grösse und Ausschnitt auf einer Seite, Filter «Ohne Kategorie»; Klick auf «Fotos» öffnet sie direkt, die bisherige Liste heisst «Liste». Schnellbearbeitung zeigt das Vorschaubild. Verworfen: alle Schnellbearbeitungen gleichzeitig aufklappen (WordPress öffnet nur eine Zeile) |
| 26.11.2026 | Foto-Raster und Galerie «Raster» ohne Löcher: `grid-auto-flow: dense` füllt eine Lücke nur, wenn eine passende Kachel übrig ist. Erster Versuch (Nachbarkachel nachträglich vergrössern) scheiterte, wenn alle Nachbarn in belegte Zellen ragten. Jetzt platziert ein Script die Kacheln selbst (feste Zeile/Spalte): immer die erste freie Zelle füllen, sonst die nächste Kachel verkleinern; in der letzten Zeile teilen sich die Kacheln die Breite. Mit 3000 Zufallsrastern getestet; `sizes` wird bei breiteren Kacheln angepasst. «Grösse im Raster» ist damit eine Wunschgrösse |
| 26.11.2026 | Reihenfolge der Fotokategorien per Drag-and-Drop in Fotos > Kategorien: Griff links an jeder Zeile, speichert sofort per AJAX (`wp_ajax_term_order`, Nonce, Recht `edit_terms`) als Term Meta `sort_order`; `jquery-ui-sortable` ist in WordPress enthalten (kein Plugin). Filter auf der Website, Mehrfachaktion und «Alle Fotos» folgen dieser Reihenfolge, neue Kategorien kommen ans Ende. Zuerst als Zahlenfeld pro Kategorie (Carbon Fields `term_meta`) umgesetzt und wieder ersetzt: jede Kategorie einzeln öffnen war umständlich. Leere Kategorien erscheinen schon automatisch nicht als Filter |
| 26.11.2026 | Unscharfe Fotos im Raster: `sizes` meldete die Kachelbreite, mit `object-fit: cover` wird ein Querformat in einer hohen oder grossen Kachel aber nach der Höhe skaliert und ist breiter (z. B. 845 px Kachel, nötig 1350 px). Jetzt rechnet das Script die nötige Breite pro Bild aus (cover: grösserer Wert aus Kachelbreite und Kachelhöhe × Bildformat, contain: kleinerer) und setzt `sizes`; Retina rechnet der Browser dazu. `max_srcset_image_width` von 2048 auf 2560 px erhöht |
| 26.11.2026 | Bilder und Videos schützen (Hürde, kein echter Schutz): kein Rechtsklick-Menü und kein Herausziehen per Event Delegation (ein Listener für `contextmenu` und `dragstart` auf dem ganzen Dokument), auf iOS kein «Bild sichern» (`-webkit-touch-callout: none`); Bilder in Links ausgenommen, damit «Link in neuem Tab öffnen» funktioniert. Hotlink-Schutz über AIOS. Raster: letzte Reihe wird nicht mehr auf die ganze Breite gestreckt (schnitt einzelne Fotos in kleinen Filtern zu stark zu), Lücken nur noch in der letzten Reihe |
| 26.11.2026 | Foto-Raster: automatisches Layout pro Filter. Problem: Die Kachelgrösse pro Foto galt in jedem Filter, in kleinen Filtern entstanden Lücken oder stark zugeschnittene Fotos. Ausprobiert und verworfen: Blocksatz (Justified Rows, reines CSS mit `flex-grow` nach Bildformat; Hochformate zu klein) und feste Spalten wie Unsplash/Pexels (Masonry, zuerst mit 1-px-Rasterzeilen, wegen der Zeilengrenze in Firefox mit absoluter Position; wirkte zu wenig gestaltet). Jetzt wählt eine Strahlsuche (Beam Search) die Kachelgrössen für die sichtbaren Fotos neu: erlaubte Grössen nach Format (Querformat breit/Panorama/gross/klein, Hochformat hoch/klein), Bewertung mit Bonus für grosse Kacheln, Abzug für Zuschnitt, höchstens etwa jedes fünfte Foto gross, volle letzte Reihe bei wenigen Fotos wichtiger; die besten 40 Zwischenstände werden weiterverfolgt. «Grösse im Raster» ist nur noch ein Wunsch (`data-wish`). Als reine Funktion ohne DOM mit 2000 Zufallsrastern getestet (keine Löcher in der Mitte, max. 29 ms). Hochformate zeigen mit «Mitte» das obere Drittel (`object-position: center 30%`), damit Köpfe nicht abgeschnitten werden. Bildmittelpunkt per Klick vorerst verworfen (erst bei Bedarf) |
| 26.11.2026 | SEO und Sicherheit nach dem Website-Check (Site Spark): Meta-Beschreibungen, Fokus-Keyphrases und SEO-Titel in Yoast für alle Seiten (Keyphrase vorne, Bausteine für den Website-Titel behalten), Website-Titel «Max Hutmacher», öffentlicher Name statt Spitzname, Autorenarchive aus, User Enumeration gesperrt (AIOS). Sicherheits-Header im Theme (`send_headers`): `X-Frame-Options` und CSP `frame-ancestors` gegen Clickjacking, schlanke CSP (`object-src`, `base-uri`, `form-action`), `nosniff`, `Referrer-Policy`, `Permissions-Policy`, HSTS vorerst 1 Tag. Bewusst keine strenge CSP mit `script-src` (würde YouTube/Vimeo, Import-Map und Inline-Styles blockieren). Erstes Highlight-Bild jetzt lazy. Nicht umgesetzt: Hinweise, die nur eingeloggt auftreten (Admin-Leiste), und Logo-Masse (Grösse kommt aus dem CSS, CLS 0). Eine CSP-Meldung zu `eval` stammte von einer Browser-Erweiterung (`chrome-extension://`) |
| 17.12.2026 | Logos: SVG-Logos wirkten ungleich gross, weil WordPress bei SVG keine Masse kennt und der Code dann 2 : 1 annahm. `get_svg_size()` liest Breite und Höhe aus dem `viewBox` (nur die ersten 4 KB, nur Zahlen); Logos aus Illustrator mit Zeichenfläche eng am Logo exportiert. Logos grösser (180 px Grundgrösse, Handy 160 px) und doppelter Abstand. FTP-Login scheiterte nach mehreren Fehlversuchen auch mit richtigem Passwort: IP vom Hoster gesperrt, über den Handy-Hotspot ging es |
| 17.12.2026 | Galerie «Raster»: Eine volle letzte Reihe aus Hochformaten wurde auf eine Zeile gekürzt (Bilder kleiner als die Reihe darüber). Ursache: Als «letzte Zeile» galt die Startzeile der letzten Kachel. Jetzt wird nur gekürzt, wenn die Zeilen darunter nicht ganz gefüllt sind |
| 17.12.2026 | Galerie «Streifen» klappte je nach Anzahl Bilder unterschiedlich schnell auf (gleiches Modul, gleiche Dauer). Ursache: Animiert wurde `flex` (grow und basis gleichzeitig), die Breite in jedem Moment rechnet der Browser aus allen Streifen; bei vielen Bildern stiessen die Streifen früh an die Mindestbreite und das offene Bild stand vor Ende der Animation still. Jetzt feste Breiten (`--strip-closed`, `--strip-open`, `--strip-rest` aus `--count`), animiert wird nur `flex-basis`: jede Galerie folgt genau der Kurve über 900 ms. Server-Cache lieferte danach eine alte Seite ohne `--count` (Test mit `?test=1`); `--count` setzt darum zusätzlich das Script |
| 17.12.2026 | Galerie «Streifen» leichter zu treffen und ruhiger: Die Lücke zwischen den Streifen zählt beim Hover zum nächstgelegenen geschlossenen Streifen (Trefferfläche 72 statt 48 px, optisch unverändert; die Lücke neben dem offenen Bild gehört immer zum Streifen). Breitere Streifen verworfen (offenes Bild bei 7 Bildern zu klein). Eigene Dauer `--strip-duration` 1300 ms statt 900 ms wie die Highlights, weil das offene Bild rund 1000 px Weg macht; Zentrieren der Galerie läuft mit derselben Dauer |

## Learnings
<!-- In eigenen Worten ergänzen -->
Wo soll ich anfangen? Da gibt es unzählige:

- Was sich mit KI echt bewährt hat sind:
    - Claude.MD-File mit globalen Anweisungen (Ausgangssituation, immer in Manuals nachschauen, Gegenfragen etc.)
    - Das Figma half sehr um festzulegen wie ich mir meine Webseite vorstelle. Klar wurden dann Dinge weggelassen oder hinzugefügt aber im Grundsatz basiert das Endprodukt immernoch auf dem Figma.
    - Eigenes CMS Konzept bereitstellen und dann laufend überarbeiten falls Strukturen/Module auf der Website angepasst werden.
    - One-Shots sind zwar möglich nit KI, um es aber nach meinem Gusto für die Portfolio zu gestalten hatte ich auch mit Vibecoden unzählige Iterationen, Fails und AHA-Momente
    - Das Abfüllen verschiedener Projekte ist essenziell um Fehler und Needs zu finden: Speziell im Backend habe ich gemerkt, dass das hochladen und hinzufügen von neuen Inhalten mir sehr wichtig ist, denn ich möchte die Webseite später mit neuen Inhalten mit möglichst wenig Aufwand updaten können.
    - Manchmal konnte ich leider fast nicht aufhören XD: Ja ich kann mittlerweile sagen, dass Vibecoden wirklich süchtig machen kann. Es ist nie perfekt und irgendwann muss man sich mit der Website zufrieden geben. Das Projekt war für mich eines der wichtigsten des Studiums, da ich all die Arbeit die ich in meine Projekte hineingesteckt habe mit dieser Website würdigen kann. Die Projekte bekommen den verdienten Platz und Abbildung. Das war unteranderem einer der Hauptmotivationen.
    - Eine Fotoshop Automation hat sich sehr ausgezahlt um verschiedene Bildergrössen aus Photoshop in WebP zu exportieren. Ich kann somit jetzt auch X Fotos in Kürze für Web exportieren ohne mir Sorgen zu machen, dass die Ladezeit der Webseite leidet.
<!-- Vorschlag (Typografie und Abstände): «Mit einer Type-Scale (Verhältnis ca. 1.25) und clamp() wachsen Schriften und Abstände fliessend mit der Bildschirmbreite, statt an Breakpoints zu springen. Semantische Abstands-Tokens (stack-xs/s/m, section) setzen das Gesetz der Nähe konsequent um: Was zusammengehört, steht näher beieinander. Der Kontrast-Check nach WCAG hat gezeigt, dass Weiss auf Grün (3.2 : 1) nicht reicht.» -->
<!-- Vorschlag (Bildformate Mobile): «Auf dem Handy wirken Hochformate (4:5) grösser als Querformate. Mit aspect-ratio und object-fit: cover lässt sich das Format pro Bildschirmgrösse festlegen, ohne andere Bilder hochzuladen; das Feld focus bestimmt per object-position den Ausschnitt. Wichtig: sizes im srcset an die neue Breite anpassen, sonst lädt der Browser zu kleine Bilder.» -->
<!-- Vorschlag (CSS-Grenzen): «Für den fliessenden Menü-Hintergrund habe ich zuerst CSS versucht. CSS kann Flächen verschieben und drehen, aber nicht organisch verbiegen; es sah nach Farbwolken aus. Erst ein WebGL-Shader mit Domain Warping (Rauschen, das mit sich selbst verzerrt wird) ergab die seidigen Bänder der Vorlage. Ausserdem: Keyframes mit ease-in-out bremsen an jedem Schritt, für eine durchgehende Bewegung braucht es linear.» -->
- **Nicht jede Idee aus einer Demo passt:** Die aufklappbare Vorschau in der Projektliste war technisch sauber (`<button>` mit `aria-expanded`, `inert`, `grid-template-rows` 0fr → 1fr), machte die Liste aber umständlicher: zwei Klicks bis zum Projekt statt einem, und das Bild doppelt zur Hover-Vorschau. Ich habe sie nach dem Test wieder entfernt. Behalten habe ich die Zähler im Filter, weil sie ohne Mehraufwand für den Besucher informieren.
- **Scroll-Animationen sparsam rechnen:** Die Zeitlinie füllt sich über eine CSS-Variable (`--progress`) und `transform: scaleY()` statt `height`. So muss der Browser die Seite nicht neu anordnen. `requestAnimationFrame` mit passivem Scroll-Listener rechnet höchstens einmal pro Bild.

## Schwierigkeiten
<!-- In eigenen Worten ergänzen -->
<!-- Vorschlag (Figma-Einbettung): «Den Figma-Prototyp wollte ich zuerst direkt einbetten (iframe mit Click-to-load, damit erst beim Klick etwas von Figma geladen wird). Im Test zeigte sich: Was im iframe passiert, bestimmt Figma. Die fixe Navigation war je nach Einstellung (scaling) abgeschnitten oder alles winzig, und auf dem Handy reagierten die Buttons im Prototyp nicht. Ich habe die Einbettung deshalb wieder entfernt. Jetzt öffnet ein Button den Prototyp in Figma, das ist einfacher und hat weniger Fehlerquellen.» -->
<!-- Vorschlag (Einstellung pro Bild): «Für das Einpassen einzelner Galeriebilder habe ich drei Wege ausprobiert. Ein zweites Feld im Modul war technisch sauber, im Alltag aber verwirrend, weil man das Bild doppelt auswählen musste. Gewonnen hat die einfachste Lösung: ein Feld direkt am Bild in der Mediathek.» -->
<!-- Vorschlag (Löcher im Raster): «CSS Grid mit dense sieht nach einer fertigen Lösung aus, schliesst aber nur Lücken, für die noch eine passende Kachel übrig ist. Mein erster Fix hat Nachbarkacheln vergrössert und ist an einem echten Fall gescheitert. Gelernt: Lieber das Problem an der Wurzel lösen (Kacheln selbst platzieren) als Symptome flicken, und den Algorithmus mit vielen Zufallsfällen testen statt nur mit einem Screenshot.» -->
- _Folgt._

## Ressourcen
- IM5-Starter-Theme (Boilerplate, FHGR) und Anleitungen in [`manuals/`](manuals/)
- [WordPress Developer Resources](https://developer.wordpress.org/)
- [Carbon Fields Dokumentation](https://docs.carbonfields.net/)
- [MDN Web Docs](https://developer.mozilla.org/) (IntersectionObserver, `<video>`, CSS)
- [HandBrake](https://handbrake.fr/) zum Komprimieren der Videos
- Schriften [Geist](https://fonts.google.com/specimen/Geist) und [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) von Google Fonts, Lizenz [SIL Open Font License 1.1](https://openfontlicense.org/)
- Referenz für das Directory: [houmahani.com/directory](https://houmahani.com/directory)
- KI-Unterstützung: Claude Code (Anthropic) als Coach und Pair-Programmer

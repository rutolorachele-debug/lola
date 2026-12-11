---
titulo: Pagina link — estado
tipo: estado
creado: 2026-12-11
actualizado: 2026-12-11
estado: ABIERTO
---

# Pagina link · la pagina di link personale di Rachele (tipo Linktree), sua e senza piattaforme

**Para qué existe** (2026-12-11): una pagina di link propria, con lo stesso
aspetto del portfolio Otro Rumbo, per chi arriva da Instagram sul telefono.
Progetto separato dal portfolio: repo privato suo e indirizzo Vercel suo.

- En vivo / dónde se ve: aún nada
- Código: repo privato nuovo (da creare, lo crea Rachele); il portfolio
  `rutolorachele-debug/otro-rumbo` si legge e non si modifica

## Dónde retomar (2026-12-11)

Prima versione costruita in locale (HTML e CSS statici, fuori da questo
repo) e provata a 390 × 844 e 1440 × 900. Siguiente: Rachele guarda gli
screenshot, poi crea il repo privato (Lola spiega i passi).

## Decisiones de este frente

- **2026-12-11 · brief di Rachele** — contenuto, dall'alto: logo grande,
  riga «Product Designer · UX/UI · AI-native», 6 bottoni (portfolio, LinkedIn,
  Behance, Book a call, email, Instagram). In inglese, niente foto, niente
  animazione di apertura né loader. Mobile prima (390 × 844). · Intención:
  stessa identità del portfolio, nessun valore inventato.
- **2026-12-11 · aspetto dal portfolio** — sfondo video spiaggia, bottoni in
  vetro (blur 12px) con hover e pressed del portfolio, icone Hugeicons stroke
  arrotondata 24px colore primario, tipografia e scala del portfolio. Margine
  16px mobile, 24px desktop, colonna stretta anche su desktop. Se un'icona di
  piattaforma non esiste in Hugeicons: fermarsi e chiedere.
- **2026-12-11 · fuori pagina** — favicon: sole statico (un fotogramma del
  logo animato); titolo e anteprima come nel portfolio; link nella stessa
  scheda su mobile.

- **2026-12-11 · risposte di Rachele** — logo: la scritta «otrorumbo» del
  sito, stesse misure (24px mobile e desktop); la copertina e il marchio con
  sole sono vecchi, la copertina nuova arriva dopo. Icone: le stesse del
  portfolio (prenota = mail-love-01, email = at). Bottoni: come i bottoni in
  vetro (vetro-card, raggio 12) più l'icona. Font: quelli del sito, i
  documenti sono indietro. Link nella stessa scheda anche su desktop.

## Fonti trovate nel portfolio (commit c5d3f80)

- Colori, raggi, spazi, scala tipografica, vetro, stati: `app/globals.css`
- Font: Funnel Sans (Google, 300/400/500/600) e `app/fonts/Redaction50-Italic.ttf`
  (+ licenza `Redaction-OFL.txt`). `docs/brief-build.md` dice Figtree e
  Funnel Display: è vecchio, il sito in linea usa Funnel Sans e Redaction.
- Sfondo: `public/background-blur.mp4` (295 KB, già sfocato nel file)
- Sole: `public/favicon.png` (accento, trasparente) e `public/logo.png`
  (nero, trasparente); 2732 × 2048
- Icone: `app/components/Icon.tsx` (Instagram, LinkedIn-01, Behance-02);
  calendario e mail non ci sono, esistono in Hugeicons free (verificato)
- Anteprima: `app/layout.tsx` (titolo «Otro Rumbo · UX Design», testo in
  spagnolo) e `public/copertina.png` (5760 × 3600, 10,9 MB)
- Link: portfolio https://otro-rumbo.vercel.app, chiamata
  https://cal.com/rachele-rutolo-2exswi/30min

## Cola

1. Rachele guarda gli screenshot della prima versione
2. Rachele crea il repo privato su GitHub (Lola spiega i passi)
3. Lola costruisce la pagina e la prova a 390 × 844 e su desktop
4. Rachele collega il repo a Vercel (Lola spiega i passi) e controlla dal telefono
5. Copertina nuova (Rachele) e Lola la aggiunge all'anteprima
6. Link nella bio di Instagram (Rachele)

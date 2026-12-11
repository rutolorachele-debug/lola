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

Versione 2 costruita in locale (`/home/user/pagina-link`, HTML e CSS
statici, fuori da questo repo) con le correzioni di Rachele, provata a
390 × 844, 360 × 640 e 1440 × 900. Email = «Email me» (approvato, tutti
i bottoni alti 48). CTA «Talk to my portfolio» approvata. Versione 4 in
prova: grande, due, uno, due (vedi decisioni). Siguiente: Rachele guarda la
versione 7 (vetro più trasparente), poi crea il repo
privato.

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
- **2026-12-11 · correzioni di Rachele** — logo 30px, riga sotto più
  piccola (12px). Portfolio come CTA «come i tag» (colori chip accento) e
  alto circa due bottoni (108px); nome proposto da Lola «Chat with my AI
  portfolio» bocciato (niente "AI"), sottotitolo «Ask it anything about my
  work» approvato. Sotto,
  Book a call ed «Email me» affiancati a metà larghezza; poi «See more on
  Behance», «Follow me on LinkedIn», «Follow me on Instagram». Criterio di
  Lola: CTA con raggio 12 (non pillola) per coerenza con la pila.
- **2026-12-11 · composizione** — CTA «Talk to my portfolio» (genera
  curiosità, approvata). Sotto: call ed email affiancati, Behance a
  larghezza piena («See more on Behance», è l'unico link sul lavoro),
  LinkedIn e Instagram affiancati con il solo nome («Follow me on…» non sta
  in mezzo bottone). · Intención: ritmo alternato invece di una lista.
- **2026-12-11 · calendario ed email più alti** — restano affiancati ma
  «un po' più di spazio verticale» (Rachele): 72px (padding 24, token del
  portfolio). Criterio di Lola: tre livelli, CTA 108 > lavoro 72 > social 48.
- **2026-12-11 · social tutti uguali** — Rachele: i social devono essere
  uguali tra loro. Tornano uno per riga a larghezza piena con «See more on
  Behance», «Follow me on LinkedIn», «Follow me on Instagram»; calendario
  ed email restano affiancati a 72px.
- **2026-12-11 · vetro più trasparente (in prova)** — bottoni (non la CTA)
  con `--vetro-sidebar` del portfolio (bianco 34%) invece di `--vetro-card`
  (rosato 50%). Da confermare da Rachele.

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

1. Rachele guarda la versione 7 e decide quale vetro tenere
2. Rachele crea il repo privato su GitHub (Lola spiega i passi)
3. Lola costruisce la pagina e la prova a 390 × 844 e su desktop
4. Rachele collega il repo a Vercel (Lola spiega i passi) e controlla dal telefono
5. Copertina nuova (Rachele) e Lola la aggiunge all'anteprima
6. Link nella bio di Instagram (Rachele)

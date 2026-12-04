# Kantinescherm VC Peelpush: beheerpagina

## Eenmalig installeren
1. Upload deze drie bestanden naar de GitHub-repository van het kantinescherm, in dezelfde map als nu (de hoofdmap):
   - `index.html`: vervangt de huidige versie
   - `admin.html`: nieuw, dit is de beheerpagina
   - `slides.js`: nieuw, hierin staat de inhoud van alle slides
   De map `images/` en `cloudflare-worker.js` blijven zoals ze zijn.
2. Open `https://<account>.github.io/<repository>/admin.html`.
3. Klik op **⚙ Instellingen → Koppeling met GitHub**, maak een token aan zoals daar beschreven
   (*Fine-grained token*, alleen deze repository, *Contents: Read and write*) en klik op **Verbinding testen**.
   Dit doe je één keer per computer.

Let op: het kantinescherm laadt na de installatie één keer opnieuw. Daarna haalt het nieuwe slides zelf op.

## Dagelijks gebruik
- **＋ Nieuwe slide**: kies een opmaak. De nieuwe slide komt na de geselecteerde slide.
- **Links**: klik op een slide om hem te bewerken. Sleep een slide om de volgorde te wijzigen.
- **Rechts**: pas tekst en afbeeldingen aan. Je kunt een afbeelding ook op het vak slepen of plakken met Ctrl+V.
  Onder **Weergave** zet je een slide aan of uit en stel je een eigen speelduur of een periode in (bijvoorbeeld "tonen tot en met 30 december").
- **Midden**: hier zie je de slide precies zoals hij op de tv komt.
- **Vrij indelen zoals in PowerPoint**: gebruik de knoppen **Tekst** en **Afbeelding** boven het voorbeeld. Daarmee zet je op elke slide extra tekstvakken en afbeeldingen.
  - Slepen = verplaatsen. Je kunt ook de pijltjestoetsen gebruiken; met Shift gaat het sneller.
  - Trek aan de witte hoekjes om groter of kleiner te maken.
  - Dubbelklik op tekst om direct op de slide te typen.
  - Rechts stel je de kleur, lettergrootte, uitlijning en een achtergrondvlak in.
  - Met **Lege slide** begin je met een lege achtergrond en deel je alles zelf in.
- **Sponsors**: gebruik **Sponsor** voor één logo. Zet "Logo op een wit vlak" aan bij logo's met donkere letters. Gebruik **Logowand** als je meerdere logo's samen op één slide wilt; je kunt er meerdere bestanden tegelijk naartoe slepen.
- **▶ Afspelen**: speelt de hele slideshow af, ook de wijzigingen die je nog niet hebt gepubliceerd.
- **Publiceren**: zet alles in één keer online. Na 2 tot 5 minuten wisselt het scherm vanzelf naar de nieuwe versie.
- **Ctrl+Z / Ctrl+Y**: wijziging ongedaan maken of opnieuw doen. Je werk wordt automatisch in de browser bewaard.

## Bediening op het kantinescherm (toetsenbord)
- → / ← : volgende of vorige slide
- spatie : pauzeren

## Lokaal uitproberen
Open `admin.html` direct vanaf je computer, bijvoorbeeld door erop te dubbelklikken. Zonder GitHub-koppeling kun je bij **Publiceren** de bestanden downloaden en zelf uploaden.

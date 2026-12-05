# Ändringslogg

Alla märkbara ändringar i Processkartan Skill. Formatet följer [Keep a Changelog](https://keepachangelog.com/sv/1.1.0/) och versionerna är [semantiska](https://semver.org/lang/sv/). Versionen står i `processkartan/SKILL.md` och en release tas fram genom att tagga `v<version>`.

## [1.4.3] - 2026-12-05

### Ändrat
- Tar bort det valfria externa malluppslaget. Skillen använder underlaget och det medföljande metodstödet. Kartformatet, valideringen och importen är oförändrade.

## [1.4.2] - 2026-12-05

### Rättat
- Citattecken runt skillens beskrivning gör att npx-installationen kan läsa YAML. Arbetssättet och filformatet ändras inte.

## [1.4.1] - 2026-11-15

### Ändrat
- Verktyget heter **ProcessMap** på engelska (Processkartan på svenska). Den engelska överlämningen säger "Your process map is ready ... paste it straight into ProcessMap" och länkar med [Open ProcessMap](https://processkartan.promptbanken.se/en). Adressen, filändelsen `.processkartan.json` och `format: "processkartan"` är oförändrade.
- `agents/openai.yaml` visar namnet ProcessMap, och beskrivningen nämner båda namnen så att skillen hittas med båda.

## [1.4.0] - 2026-11-15

### Nytt
- Skillen fungerar för internationella användare. Beskrivningen (det agenten läser för att välja skill) är på engelska med svenska nyckelord, så att den hittas i både engelska och svenska samtal.
- Nytt avsnitt *Språk* i `SKILL.md`: processen och hela svaret skrivs på användarens språk, med engelsk överlämningsmening och länken till den engelska versionen av Processkartan (https://processkartan.promptbanken.se/en). Formatet är detsamma på alla språk.
- `agents/openai.yaml` har engelsk kort beskrivning och exempelprompt.
- README har en engelsk del.

## [1.3.0] - 2026-10-04

### Nytt
- Överlämningen innehåller nu ett enda komplett JSON-kodblock med exakt samma data som filen, efter meningen "Processkartan är klar. Du kan antingen använda filen eller kopiera JSON-innehållet nedan och klistra in det direkt i Processkartan." Användaren kopierar blocket och trycker Ctrl+V (Cmd+V på Mac) i Processkartan, utan fil. Filen skapas som förut.
- Kan agenten inte spara filer räcker kodblocket.
- Skillen kopierar aldrig till urklipp åt användaren (inga `pbcopy`, `clip` eller `xclip`): kopieringen görs av användaren, så att den fungerar i ChatGPT, Codex, Claude och Claude Code.
- `references/format.md` beskriver vad som gäller när något klistras in och de två nya felmeddelandena.

### Ändrat
- Gränserna säger inte längre att lodrät layout saknas. Processkartan kan visa kartan stående, och det påverkar inte filen.

## [1.2.0] - 2026-10-04

### Nytt
- Skillen är MCP-medveten, men bara som ett tillägg. Har agenten Promptbankens verktyg `search_templates` och `get_template` och underlaget är rått, långt eller motsägelsefullt kan den hämta mallen *Från samtal till processflöde* eller *Kartlägg ett verksamhetsflöde* som metodstöd. Skillen fungerar fullt ut utan dem och får aldrig kräva dem.
- Din text skickas aldrig till Promptbankens verktyg, bara allmänna sökord om typen av uppgift.
- `references/metodik.md`: skillens egen arbetsmetod för rått underlag (nuläge och önskat läge, inga påhittade ansvar, osäkerheter i antagandena, kontroll av beslutspunkter).

## [1.1.0] - 2026-10-04

### Nytt
- Överlämningen har tre delar som aldrig får kortas bort: filen, en klickbar länk till Processkartan och nästa steg. Ett exempel på slutsvar och en punkt i checklistan kräver länken.
- Promptbankens märke och appikon följer med, tillsammans med `agents/openai.yaml` (namn, beskrivning, ikoner och märkesfärg) som Codex och ChatGPT visar i sina listor.

### Ändrat
- Reservprompterna kräver också länken till tjänsten.

## [1.0.0] - 2026-10-04

### Nytt
- Första versionen. Gör processkartor (swimlane-flödesscheman) av processbeskrivningar och skriver dem som `.processkartan.json` för import i Processkartan.
- Formatbeskrivning, råd om modellering och två exempelfiler.
- `scripts/validate.mjs` kontrollerar en fil på samma sätt som Processkartans import.

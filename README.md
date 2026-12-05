# Processkartan Skill

En skill som låter ChatGPT (och Codex och Claude Code) göra processkartor åt dig. Den omvandlar en processbeskrivning, mötesanteckningar eller en idé till Processkartans format och skapar en fil som slutar på `.processkartan.json`. Filen drar du direkt till [processkartan.promptbanken.se](https://processkartan.promptbanken.se), som ritar kartan automatiskt med en rad per roll, beslut och slingor.

Processkartan är en del av [Promptbanken](https://app.promptbanken.se).

## Installera Processkartan Skill

### Claude Code och Codex (npx)

Du behöver Node.js **22.20.0 eller senare** och npm. Kontrollera med `node -v`. Öppna en terminal i projektmappen.

**Codex**

```bash
npx skills add Pwenstrom/processkartan-skill --skill processkartan -a codex --copy
```

Starta en ny Codex-session i samma mapp och skriv `$processkartan`.

**Claude Code**

```bash
npx skills add Pwenstrom/processkartan-skill --skill processkartan -a claude-code --copy
```

Starta en ny Claude Code-session i samma mapp och skriv `/processkartan`.

Kommandona installerar den aktuella versionen från det här publika GitHub-repot, bara i projektet du står i. Vill du installera för alla dina projekt, lägg till `-g`.

### ChatGPT eller manuell ZIP-installation

1. Bygg **`skill.zip`** från det här repot med `npm run build` (se nedan). Filen hamnar i `dist/skill.zip`. Processkartans webbpaket uppdateras separat.
2. Öppna ChatGPT.
3. Öppna Skills/Plugins och skapa eller ladda upp en Skill.
4. Välj `skill.zip`.
5. Testa, till exempel:

   > Gör en processkarta av den här processbeskrivningen.

Packa inte upp filen. ChatGPT vill ha själva `skill.zip`, som har en enda toppmapp (`processkartan/`).

Menyernas namn och vilka abonnemang som kan använda skills bestäms av OpenAI och kan ändras. Stämmer stegen ovan inte, följ [OpenAI:s hjälpartikel om skills i ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

För Claude Code och Codex: packa upp zippen och lägg mappen `processkartan` i `~/.claude/skills/` respektive `~/.agents/skills/` (eller `.claude/skills/` och `.agents/skills/` i ett enskilt projekt).

## Så använder du den

1. Ge agenten ditt **avidentifierade** underlag och be om en processkarta.
2. Agenten skriver en fil som slutar på `.processkartan.json`, kontrollerar den och ger dig den.
3. Öppna [Processkartan](https://processkartan.promptbanken.se) och **dra filen** till fönstret, eller välj **Importera**.
4. Titta i Snabbkontroll och rätta i listan. Roller som underlaget inte nämnde lämnas tomma med flit.

Skillen använder metodstödet i det installerade paketet och hämtar inte externa mallar. Processkartan har ingen egen AI. Klistra inte in personuppgifter eller sekretessbelagd information i externa AI-verktyg.

## Prova med en fiktiv ansökan

**Före:** En medarbetare skickar en ansökan om utrustning. Chefen kontrollerar om ansökan är komplett. Om den saknar uppgifter ber chefen om komplettering, och medarbetaren skickar in igen. Om den är komplett fattar chefen beslut.

**Efter:** Kartan visar två roller, vad som händer vid ja respektive nej och slingan tillbaka till inskickningen. [Ladda ner exempelkartan](processkartan/assets/exempel-ansokan.processkartan.json) och importera den på [Processkartan](https://processkartan.promptbanken.se) för att se hur den blir.

## Kontrollera en nedladdning från GitHub Releases (frivilligt)

Det här är inget krav för att installera. Det är för dig som vill vara säker på att filen är orörd. Varje release har en fil, `SHA256SUMS`, med kontrollsumman för `skill.zip`.

```bash
sha256sum -c SHA256SUMS      # Linux och Git Bash
shasum -a 256 -c SHA256SUMS  # macOS
```

I PowerShell: `(Get-FileHash skill.zip -Algorithm SHA256).Hash` ska vara samma som i `SHA256SUMS`.

Filen byggs reproducerbart: samma källkod ger exakt samma `skill.zip`, så du kan också bygga den själv (se nedan) och jämföra.

## Innehåll

```
processkartan/
  SKILL.md              instruktionerna till agenten
  agents/openai.yaml    namn, beskrivning och ikoner som ChatGPT och Codex visar
  references/           formatet, råd om modellering och arbetsmetod
  scripts/validate.mjs  kontrollerar en processfil (kräver Node 18 eller senare)
  assets/               exempelfiler och Promptbankens logotyp
tools/                  verktyg för att bygga och släppa skillen (ingår inte i skill.zip)
```

## Bygga och släppa

Kräver Node 20 eller senare. Inga beroenden.

```bash
npm run validate      # kontrollerar skillen
npm run build         # skriver dist/skill.zip och dist/SHA256SUMS
npm run release:dry   # torrkörning av hela releaseflödet, publicerar ingenting
```

En release görs genom att höja `version` i `processkartan/SKILL.md`, lägga ett avsnitt för versionen överst i `CHANGELOG.md` och sedan tagga:

```bash
git tag vX.Y.Z && git push origin vX.Y.Z  # ersätt X.Y.Z med versionen
```

GitHub Actions ([`.github/workflows/release.yml`](.github/workflows/release.yml)) validerar skillen, bygger `skill.zip`, räknar SHA-256, skapar `SHA256SUMS` och lägger båda på en GitHub Release med texten ur `CHANGELOG.md`. Taggen måste vara samma som versionen i `SKILL.md`, annars stannar flödet. Länken `…/releases/latest/download/skill.zip` pekar alltid på senaste releasen, så ingen länk behöver ändras.

## Licens

Skillens text och skript är under [MIT-licensen](LICENSE). Namnet Promptbanken och Promptbankens logotyp (`processkartan/assets/promptbanken-*.png`) ingår inte i licensen och får inte användas för att antyda att en ändrad version kommer från Promptbanken. Se [NOTICE.md](NOTICE.md).

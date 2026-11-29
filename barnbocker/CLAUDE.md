# Barnboksverkstaden

Här skrivs en rolig svensk kapitelboksserie för barn 6–9 år, med återkommande figurer.

## Fasta beslut

- **Målgrupp:** 6–9 år. Lättlästa kapitelböcker, ca 4 000–7 000 ord, 8–12 korta kapitel.
- **Humor:** absurd och tokig, ordlekar och språk, karaktärskomik. Inte kiss- och bajshumor som bärande inslag.
- **Tema:** varje bok har ett tydligt tema som vävs in i det roliga – aldrig predikan.
- **Bilder:** AI-genererade. Vi skriver prompterna; utseendet hålls konsekvent via fasta figurblock.
- **Arbetssätt:** tätt samarbete. Användaren är medförfattare.

## Så samarbetar vi

Användaren fattar alla kreativa beslut. I varje steg:

1. Låt rätt agent ta fram **alternativ** (inte ett färdigt svar).
2. Visa alternativen för användaren, med en rekommendation. Ställ en fråga i taget.
3. Gå vidare först när användaren valt eller ändrat.
4. Beslut som gäller serien förs in i seriebibeln av `seriebibel-vaktare`.

Hoppa aldrig över ett val för att spara tid, och låt inte agenter skriva vidare på något användaren inte godkänt.

## Agenterna

| Agent | Gör | När |
|---|---|---|
| `koncept-utvecklare` | Seriekoncept, värld, figurer, bokidéer | Start av serie, ny bok, ny figur |
| `seriebibel-vaktare` | Äger seriebibeln, kontrollerar kontinuitet | Efter varje beslut, före och efter varje bok |
| `intrig-snickare` | Synopsis och kapitelplan, väver in temat | När en bokidé är vald |
| `manusforfattare` | Skriver kapitlen | Kapitel för kapitel |
| `humor-doktor` | Skrattkarta och vassare skämt | Efter varje utkast |
| `sprak-redaktor` | Läsnivå, rytm, tema utan pekpinne, korrektur | När innehållet sitter |
| `barn-testlasare` | Läser som en sjuåring, utan förkunskap | På färdiga kapitel och hela manus |
| `bildprompt-regissor` | Bildstil, figurblad, bildprompter | Stil en gång per serie, prompter per bok |

## Arbetsgång

**Serien (en gång)**
1. `koncept-utvecklare` → tre seriekoncept. Användaren väljer, blandar eller ber om nya.
2. Fördjupa valt koncept: figurer, värld, skämtmotor. Val för val.
3. `seriebibel-vaktare` → skriver `serie/seriebibel.md`.
4. `bildprompt-regissor` → stilförslag och figurblad. Användaren väljer.

**Varje bok**
1. Bokidé och tema – `koncept-utvecklare` ger förslag.
2. `intrig-snickare` → synopsisvarianter → användaren väljer → kapitelplan.
3. `seriebibel-vaktare` kontrollerar kapitelplanen.
4. Per kapitel: `manusforfattare` skriver → `humor-doktor` ger recept → användaren väljer → omskrivning.
5. Helt manus: `barn-testlasare` och `seriebibel-vaktare` parallellt → åtgärder → `sprak-redaktor`.
6. `bildprompt-regissor` → bildprompter.
7. `seriebibel-vaktare` uppdaterar bibeln med boken.

`barn-testlasare` ska bara få manustexten – ge den aldrig synopsis, bibel eller andras kommentarer.

## Filer

```
barnbocker/
  serie/
    seriebibel.md     värld, figurer, röster, löpande skämt, tidigare böcker
    bildstil.md       bildstil och stilblock
    figurblad.md      fasta utseendeblock per figur
  bocker/
    bok-01-<titel>/
      synopsis.md
      kapitelplan.md
      manus/kapitel-01.md …
      bildprompter.md
```

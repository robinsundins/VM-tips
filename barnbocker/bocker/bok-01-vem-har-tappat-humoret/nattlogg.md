# Nattlogg – val som gjordes medan du sov

Du bad mig jobba vidare till kl. 06.00. Här står varje kreativt val jag tog åt dig, så att du kan ändra dem. Inget av detta är infört i seriebibeln som "beslutat av dig" förrän du sagt ja.

## Kapitelplanen

| Val | Jag valde | Alternativet |
|---|---|---|
| Hur bullen hamnar i Ibbes mun (kap 8) | Ibbe börjar säga "Men du som alltid är så ..." och Majken trycker in en bulle i munnen på honom. Hon har satt streck hela dagen för varje gång någon sagt det. | Ibbe tar bullen själv. |
| Den enda runda bullen på festen (kap 9) | Den rullar nerför hela Snubbelbacken, Bullan skrattar och Knut får något att sopa. | Den nämns inte. |
| Majken tackar nej till Stora Stämpeln (kap 6) | Utan förklaring: händerna bakom ryggen, "Nej tack. Inte i dag." | En förklarande replik. |
| Ibbes eget "plopp" | Vänstervanten (hämtas i kap 1, tappas igen i kap 9). | Att han tappar räkningen. |
| Knut har jagat saken över torget i tre dagar | Med. | Stryks. |
| Sture hittar den inbakade Blankett 12 i sin bulle på festen | Med, men stryks först om kap 9 blir för fullt. | Stryks. |

## Efter kontrollen mot seriebibeln

`seriebibel-vaktare` hittade luckor i kapitelplanen. Jag valde lösningarna nedan; de står också sist i `kapitelplan.md`.

| Lucka | Jag valde |
|---|---|
| Nuda presenterades aldrig för en ny läsare | Nuda presenteras i kap 2 och åker i Majkens förklädesficka. På Nudas blankett står "Ägare: S.S.?" med blyerts. |
| Humöret studsade av Olga men fastnade på kioskkunderna | Det fastnar på Olga också, och hon blir glad på bagarvis. Det studsar bara av Bullan. |
| Stora Stämpeln dök upp först i kap 6 | Den planteras i kap 2: Majken har bara lilla stämpeln och en bild av den stora på väggen. |
| Majken stämplar "Det var stämpeln" | Flyttat från festen till kap 8, i samma ögonblick som humöret hoppar hem. |
| Bullans utseende (nytt) | Mjölvit bagarmössa och kanelbrun hårknut som en snurra. Knuten hänger rak när hon är sur. |
| Sista ploppet | Hörs i vimlet på festen, inte inifrån bageriet. |
| Nya fakta | Torget högst upp i Snubbelbacken, Olgas vita hår, Huberts mustasch. |

## Förstautkastet och granskningarna

Förstautkastet (9 kapitel, ca 5 400 ord med bildbeskrivningar) finns orört i git-historiken som commit `697236e`. Allt nedan gäller version 2, som skrivs ovanpå. Vill du jämföra eller backa: `git diff 697236e -- barnbocker/bocker/bok-01-vem-har-tappat-humoret/manus`.

**Testläsaren (som sjuåring):** Roligt 4/5, spännande 3/5, lätt att hänga med 3/5. Skrattade mest åt Olgas haka, Ibbes "Jag har aldrig tappat något", hunden som blev godkänd och bullen på tvären i Ibbes mun ("Du ser ut som en brevlåda"). Fattade inte: varför humöret till slut hoppar hem (skrattet eller stämpeln?), vems Nuda är ("S.S.?"), vad ett tålamod är, varför Majken tackar nej till Stora Stämpeln, och vad de 39 strecken räknar.

**Humor-doktorn:** Inget kapitel är oroligt. Svagast är sista tredjedelen av kap 4. Fem skämt får inte strykas: den godkända hunden, Blankett 12, "Den är trasig", "Upp med humöret!" och Olgas haka. Elva recept.

**Seriebibel-väktaren:** Röster och siffror håller. Största felet: humöret gör vissa glada (Olga, Sture) men inte andra som rör vid det (Hubert, Ibbe, Fiffi).

### Val jag tog inför version 2

| Fråga | Jag valde |
|---|---|
| Varför hoppar humöret hem? | Det ska framgå att det var skrattet. Ordningen blir: Bullan skrattar, humöret hoppar hem, och *sedan* landar Majkens stämpel. I kap 5 studsar det av för att "det fanns ingen plats". |
| Vems är Nuda? | Barnen säger det rakt ut i kap 2: "Det är Sture Stämpels." "Alla vet det utom Sture." Tålamod förklaras som "det man har när man kan vänta". |
| Grundidén för en ny läsare | Ibbe säger i kap 2: "Den som tappar humöret blir sur. Det vet väl alla." För en gångs skull har han rätt. |
| Majkens nej till Stora Stämpeln | Fortfarande utan att hon förklarar sig, men med en rad från berättaren om att den riktiga Sture aldrig skulle ge bort stämpeln. |
| När gör humöret någon glad? | Bara när det får sätta sig på huvud eller axlar. Händer och korta studsar räknas inte. Fiffi bär det i en burk. |
| Nuda i slutet | Majken stoppar tillbaka Nuda i fickan. Sture säger "Nå? Nu då?" |
| Vem kommer på att stapla jättebullen? | Barnen (Ibbes torn, Majken räknar), inte Bullan. |
| "Det var min min" | Byts till "Det var min brevlåda". |
| Ibbes första vits | Byts till "Vilken bulle är smartast? Vetebullen! Den vet!" |
| Stämpelraden i kap 9 | Byts till: "Stora Stämpeln hade godkänt en hund. Lilla stämpeln hade lämnat tillbaka ett humör. Det tyckte i alla fall Majken." |
| Blankett 12 | Byter namn från "Begäran om skratt" till "Beställning av skratt" (enklare ord). |
| Svåra uttryck | Förenklas: "anmäla sig själv", "som en lånad mössa", "mungiporna hittade hem". |
| Behålls trots tvekan | "Ppolp" med förklaringsraden, Bullans "Inte än.", det stilla humöret i kap 8, antydan om ett nytt humör i sista bilden. |

## Version 2 och 3

Version 2 (efter de tre granskningarna och språkrättning) finns i git som commit `1160d2b`. Version 3 är den som ligger i `manus/` nu.

**Andra testläsningen (ny sjuåring, version 2):** Roligt 4/5, spännande 3/5, lätt att hänga med 3/5. Barnet kunde nu förklara vad det är att tappa humöret, varför bullarna är fyrkantiga, vems Nuda är, vad strecken räknar, och att det var skrattet och inte stämpeln som fick hem humöret. Kvar: Nuda och Sture slutade i ingenting, Majkens nej till Stora Stämpeln gick inte fram, kapitel 2 var segt och "blankett" förklarades aldrig.

**Språkredaktören:** Inga stavfel eller formatfel. Bedömning av läsnivån: i första hand en högläsningsbok för 6–7-åringar och en läsa-själv-bok från ungefär 8 år.

### Val jag tog inför version 3

| Fråga | Jag valde |
|---|---|
| Nuda och Sture i slutet | Ett "nästan": Sture väntar i fyra sekunder, Nuda spänner sig för att hoppa, sedan "Nå? Nu då?". Ibbe: "Fyra sekunder. Han behöver fem." Majken: "Nästa år kanske." Tråden löses fortfarande inte upp. |
| Majkens nej till Stora Stämpeln | Efteråt frågar Ibbe varför. Majken: "Det var inte Sture som gav mig den. Det var humöret." Ibbe: "Jag hade tagit den ändå." |
| "Blankett" | Förklaras i kap 1: "En blankett är ett papper med rutor. Majken tyckte om rutor." |
| Varför ett barn jobbar på kontoret | "Majken var åtta år och jobbade på hittegodskontoret. Ingen hade sagt nej." |
| Kapitel 2 | Kortat i stämpelstycket och vägningen. |
| Stora tal | Skrivs med siffror i berättartexten (212, 299, 43), med bokstäver i repliker där det långa ordet är skämtet. |
| Språkredaktörens övriga förslag | Alla 15 genomförda. |

## Tredje testläsningen (ny sjuåring, version 3)

Roligt 4/5, spännande 3/5, lätt att hänga med 3/5. Barnet kunde nu förklara vad en blankett är, varför Majken tackade nej till stämpeln och varför humöret hoppade hem. Bullen på tvären i Ibbes mun är fortfarande bokens största skratt.

**Kvar att lösa – det här är din fråga, inte min:** tråden med Nuda och Sture. Barnet förstår inte varför ingen bara säger till Sture att tålamodet är hans, och tycker att slutet blir snopet när Nuda inte hoppar hem. Det följer av beslutet att tråden aldrig ska lösas upp. Jag gjorde två små tillägg för att mildra det:

- Kap 2: "Hon hade försökt säga det till honom sju gånger. Han hade aldrig tid att höra klart."
- Kap 9: "– Fyra sekunder, sa Ibbe. Det är rekord. / – Han måste vänta klart, sa Majken. Det gör han aldrig. / – Nästa år kanske, sa Ibbe."

Om det inte räcker finns tre vägar: (1) tona ner Nuda i bok 1 så att läsaren inte väntar sig en upplösning, (2) låta Nuda hoppa hem en kort stund i slutet och trilla av igen, eller (3) ändra beslutet och låta tråden lösas upp längre fram i serien.

**Också kvar:** mitten av kapitel 2 är fortfarande bokens segaste ställe (Stora Stämpeln och Nuda presenteras efter varandra), och Fiffi Fynd är den figur som testläsarna bryr sig minst om.

## Version 4

Version 3 finns i git som commit `e709923`. Version 4 är den som ligger i `manus/` och i `hela-manuset.md` nu.

**Humor-doktorns slutkontroll (version 3):** inga skämt hade gått förlorade. Kapitel 2 var fortfarande bokens enda svacka. **Seriebibel-väktarens slutkontroll:** alla tio tidigare fel lösta, några nya småsaker.

### Val jag tog inför version 4

| Fråga | Jag valde |
|---|---|
| Kapitel 2 | Ombyggt kring bilden på väggen: humöret studsar i en bild av Sture med Stora Stämpeln, och Nuda tittar på mannen i hatten. Sture och Nuda presenteras i handling i stället för i två förklarande stycken. |
| Varför säger ingen till Sture? | Majken försöker i kap 6: "Det är inte ludd. Det är ditt tåla…" och han avbryter med "Nå? Nu då?". **Obs:** det går lite längre än "barnen pratar bakom hans rygg". Han fattar fortfarande ingenting. Säg till om det ska bort. |
| Majkens nej till Stora Stämpeln | Flyttat till början av kap 7 och i hennes egen röst: "Det var humöret som frågade. Det gäller inte. Enligt reglerna." Kap 6 slutar nu rent på hunden. |
| Nuda och Sture i slutet | Sture kryssar i "kort" på Blankett 12 och väntar på sitt skratt i fyra sekunder. Ibbe: "Hans rekord." Majken: "Så nära." Majken säger inte längre regeln rakt ut. |
| Fiffi Fynd | Får en penna bakom varje öra ("en för priser och en för högre priser"), säljer en blankett till Majken för en krona, och sätter prislapp på den enda runda bullen ("Elva. Den har varit med om saker."). Kiosken syns redan i kap 4. |
| Kap 8 | "Nu fanns det plats för något annat." struken – raden förklarade raden före. |

**Idé jag inte genomförde (kräver ditt beslut):** Fiffis kiosk har en låda med bara högervantar, som spegel till Vantberget.

## Fjärde testläsningen (ny sjuåring, version 4)

Roligt 4/5, spännande 3/5, lätt att hänga med 3/5 – samma betyg som de tre tidigare. Huvudhistorien går fram helt: barnet vet varför humöret hoppar hem och att Majken har fel om stämpeln. Favoritfigur i alla fyra läsningar: Ibbe.

**Fyra testläsare i rad pekar ut samma sak: Nuda-tråden.** Barnet förstår inte riktigt vad ett tålamod i en ficka är, eller vad som hade behövt hända för att Sture skulle få tillbaka det, och blir snopet i slutet. Tråden presenteras dessutom på det ställe i kap 2 där boken står still. Jag har inte gjort fler ändringar här, eftersom det inte går att putsa bort – det är en följd av beslutet att Nuda är med i varje bok och aldrig hoppar hem. Tre vägar:

1. **Tona ner Nuda i bok 1.** Nuda finns med som luddboll som säger "Nu?", men att det är Stures antyds bara i bilderna. Tråden får växa i senare böcker.
2. **Ge Nuda en egen liten seger i slutet.** Till exempel att Nuda för första gången orkar vänta i fem sekunder själv, så att slutet ger något även om Sture inte fattar.
3. **Behåll som det är** och lita på att högläsaren förklarar.

Mindre saker som också återkommer: Fiffi Fynd är rolig för vuxna men inte för barnet (pengaskämt), Hubert försvinner efter kap 3, och "Åh, jäst!" i kap 2 förstås först i kap 4.

## Småsaker som är kvar i version 4 (inte åtgärdade)

- Kap 9: Fiffi kallar Bullans nya bulle "stadens enda runda bulle", men hennes egen gamla runda bulle ramlade ur Stures kavaj i kap 7 och nämns inte mer. Det går att läsa som Fiffis säljsnack, eller rättas med en rad.
- Kap 6: glada Sture jublar över blanketter ("Så många! Så fina!"). Enligt regeln borde han vara glad på bagarvis, till exempel "Så tunna! Som smördeg!".
- Kap 8–9: jättebullen byggs med "fyra i botten", men 299 bullar går inte jämnt upp i fyra. Det kan bli ett skämt för Majken eller lämnas.
- Kap 6 mot kap 9: Sture är otålig som vanligt med Nuda på byxbenet i kap 6, men klarar fyra sekunder i kap 9.

## Version 5 – ditt beslut på morgonen

Du frågade om ett tappat tålamod är otåligt. Det ska det inte vara: regeln är att det som tappas är det goda. Du valde att byta namn från Nuda till **Snart** och göra tålamodet tålmodigt. Version 4 (med Nuda) finns i git som commit `e2b5…` – se `git log`. Snart säger bara "Snart.", och "Nu." en enda gång, i kap 8. Kap 8 heter nu "Snart".

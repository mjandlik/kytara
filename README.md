# Kytara

Stránky na GitHub Pages pro učení hmatníku kytary. Všechny jsou samostatné HTML soubory bez knihoven.

## Kytara – hmatník (rozcestník)

**Spuštění:** https://mjandlik.github.io/kytara/hmatnik.html

- úvodní stránka, ze které se spouští šest aplikací, které patří k sobě:
  - **Urči strunu** – `struna.html`
  - **Najdi tón** – `tony.html`
  - **Mapa boxů** – `mapa.html`
  - **Boxy a struny** – `boxy.html?app=struny`
  - **Urči základní tóny boxu** – `boxy.html`
  - **Přechody mezi boxy** – `prechody.html`
- pod nimi malý odkaz **Trenažér – není finální** (`index.html`); trenažér mezi aplikace rozcestníku nepatří
- z každé aplikace vede odkaz „← Kytara – hmatník" zpět: v kvízech nahoře na úvodní obrazovce a na obrazovce s výsledkem, v mapě pod tlačítkem Menu, v trenažéru v Nastavení
- stejný vzhled jako úvodní obrazovky kvízů; telefon na výšku i tablet na šířku
- stará adresa `kviz.html` přesměrovává na rozcestník (aby dál fungoval uložený odkaz a zástupce na ploše)

Verze: `hmatnik.html` je vždy aktuální, `hmatnik_vNN.html` jsou uložené jednotlivé verze.

## Trenažér – trénink stupnic (není finální)

Webová aplikace (PWA) pro Android tablet Galaxy Tab S11: hmatník kytary ve skutečné velikosti
(Schecter PT SLS Evil Twin – menzura 648 mm), na kterém se trénuje poloha tónů ve stupnicích.

**Spuštění:** https://mjandlik.github.io/kytara/

- tablet na šířku, texty čitelné od levé hrany (od brnkací oblasti)
- režim 1 ruka / 2 ruce, slide, pull-off, hammer-on
- moll pentatonika + blues, boxy E D C A G, obrys boxu přes krajní tóny
- mapa krku, metronom, nastavení ladění, menzury a kalibrace velikosti
- v Nastavení odkaz na rozcestník Kytara – hmatník
- rozpracovaná aplikace, není finální

Verze: `index.html` je vždy aktuální, `kytara_vNN.html` jsou uložené jednotlivé verze.

## Mapa boxů

Dřív „Mapa pentatoniky".

**Spuštění:** https://mjandlik.github.io/kytara/mapa.html

- jen zobrazení, bez zvuku; telefon nebo tablet na výšku
- celý krk 0–24, nultý pražec nahoře, krk uprostřed
- krk vpravo; vlevo nahoře tlačítka ve dvou sloupcích: tónina, boxy E D C A G (víc najednou), bluesové tóny zap/vyp, tóny všechny / jen v boxech, akord
- pod tlačítky teorie o intervalech (zobrazí se v režimu Akord 1 b3 5)
- základní tóny s písmenem, písmeno boxu vpravo od krku v barvě rámečku
- značky na hmatníku (3, 5, 7, 9, 12, 15, 17, 19, 21, 24) a čísla těchto pražců vlevo od krku
- tlačítko Akord (vyp / 1 b3 5 / názvy): tóny mollového akordu tóniny ve vybraných boxech jako kroužek v barvě boxu s popiskem vpravo nahoře; plný kroužek = hmat akordu (tvar Em, Dm, Cm, Am, Gm), čárkovaný = jiný tón akordu v boxu
- tlačítko Menu: název aplikace, odkaz zpět na rozcestník a číslo verze

Verze: `mapa.html` je vždy aktuální, `mapa_vNN.html` jsou uložené jednotlivé verze.

## Urči základní tóny boxu

**Spuštění:** https://mjandlik.github.io/kytara/boxy.html

Dřív režim „S hmatníkem" v Kvízu na boxy (`kviz.html`).

- kartičky na zkoušení boxů mollové pentatoniky (6 strun, bez bluesových tónů), tvary E D C A G
- box přes celou obrazovku: jen pražce daného boxu, stejně široké, bez čísel pražců a bez tóniny; tečky na všech tónech boxu ve stejné barvě
- telefon na výšku i tablet na šířku, všude stejný pohled: krk vodorovně, hlava vlevo, tlustá struna E dole
- na výšku má krk 60 % dostupné výšky a je svisle uprostřed, aby měl proporce kytary
- odpověď: ťuknout na tečky se základními tóny (reaguje tečka a úzký lem kolem ní) a vybrat tvar; Zkontrolovat ukáže správné řešení, tvar a základní tóny se hodnotí zvlášť
- kolo má 10 kartiček, v každém kole všech pět tvarů; tvary s chybami se vracejí častěji; pokrok se ukládá v zařízení
- kartičky jdou náhodně a nečíslují se (nahoře je jen počet správných); tlačítka s písmeny tvarů se u každé kartičky zamíchají
- tlačítko Ukázat odpověď odhalí tvar i základní tóny bez odpovídání, počítá se jako chyba
- od `boxy_v02` přepínač **Tečky** na úvodní obrazovce (Zobrazené / Skryté), volbu si stránka pamatuje
  - Skryté: zadání jmenuje box a hmatník je prázdný; výběr tvaru odpadá a ťuká se na místa základních tónů
  - výřez má vždy 5 pražců a box začíná na levém pražci
  - reaguje celé políčko struna × pražec; na struně je nejvýš jedna značka, ťuknutí na jiný pražec ji přesune, ťuknutí na značku ji zruší
  - po kontrole se ukáže celý box: správně označený základní tón zeleně, vynechaný zeleně čárkovaně, značka mimo základní tón červeně
  - vlastní statistika (v tabulce Úspěšnost je vidět ta, která patří ke zvolené poloze přepínače); Vymazat pokrok maže obě
- bez zvuku

## Boxy a struny

**Spuštění:** https://mjandlik.github.io/kytara/boxy.html?app=struny

Dřív režim „Bez hmatníku" v Kvízu na boxy (`kviz.html`).

- otázky jen textem, odpověď tlačítky; na úvodní obrazovce přepínač **Směr** se třemi polohami, zvolený směr si stránka pamatuje
  - Box → struny: na kterých strunách má box základní tóny (tlačítka E A D G H e, E = tlustá, e = tenká)
  - Struny → box: které boxy mají základní tón na uvedených strunách; otázka uvede náhodně 1 až všechny struny boxu a označují se všechny boxy, které sedí
  - Mix: oba směry se náhodně střídají
- tlačítka Ukázat box (bez základních tónů) a Box i základní tóny, obě se počítají jako chyba; po odpovědi se box ukáže vždy
- kolo má 10 otázek; úspěšnost se vede zvlášť pro oba směry
- bez zvuku

Obě aplikace jsou jeden soubor `boxy.html` (druhá se otevírá parametrem `?app=struny`) a sdílejí kreslení boxu.
Uložený pokrok je společný s dřívějším `kviz.html` (klíč `kviz-boxy`), takže se přechodem nic neztratilo;
Vymazat pokrok maže jen pokrok otevřené aplikace.

Verze: `boxy.html` je vždy aktuální, `boxy_vNN.html` jsou uložené jednotlivé verze (v01 navazuje na `kviz_v07`).
Staré verze kvízu zůstávají jako `kviz_v01.html` až `kviz_v07.html`; `kviz.html` už jen přesměrovává na rozcestník.

## Najdi tón

Dřív „Tóny na hmatníku".

**Spuštění:** https://mjandlik.github.io/kytara/tony.html

- kvíz na polohu tónů na krku: zadání je jeden tón, na krku se označí na všech šesti strunách (struna + pražec)
- všech 12 tónů, názvy jako v mapě: C, C#, D, Eb, E, F, F#, G, Ab, A, Hes, H (Hes = B, anglicky B♭)
- krk je jedna oktáva: pražce 1–12, bez prázdných strun; v tomto rozsahu je každý tón na každé struně právě jednou
- telefon na výšku: krk přes celou výšku, hlava nahoře, tělo dole, tlustá struna E vlevo; pražce se k tělu zužují jako na skutečném krku
- značky na hmatníku (3, 5, 7, 9, 12) a čísla těchto pražců vlevo od krku, názvy strun u hlavy
- vlevo od krku zadání (tón), nad ním menu, celá obrazovka a počet správných, pod ním tlačítka Ukázat odpověď a Zkontrolovat
- dotyk: reaguje celé políčko struna × pražec; na struně je nejvýš jedna značka, ťuknutí na jiný pražec ji přesune, ťuknutí na značku ji zruší
- Zkontrolovat jde dát kdykoli (stačí jedna značka); neoznačená nebo špatně označená struna je chyba; po kontrole se ukáže správné řešení
- tlačítko Ukázat odpověď odhalí polohy bez odpovídání, počítá se jako chyba
- kolo: všech 12 tónů v náhodném pořadí; tón určený špatně se v kole vrátí znovu (nejdřív po dvou jiných otázkách, nejvýš dvakrát)
- otázky se nečíslují (je vidět jen počet správných); menu se statistikou po tónech, výsledek kola, pokrok se ukládá v zařízení
- v menu odkaz zpět na rozcestník a číslo verze
- bez zvuku

Verze: `tony.html` je vždy aktuální, `tony_vNN.html` jsou uložené jednotlivé verze.

## Urči strunu

**Spuštění:** https://mjandlik.github.io/kytara/struna.html

- kvíz na názvy strun E A D G H e (E = tlustá, e = tenká); na krku nejsou popisky strun, ukážou se až po odpovědi
- stejný pohled jako Urči základní tóny boxu: krk vodorovně, hlava vlevo, tlustá struna E dole; na výšku má krk 60 % dostupné výšky
- na krku je nultý pražec a prvních pět pražců se značkami na 3. a 5. pražci, žádný box
- na úvodní obrazovce přepínač **Směr** se třemi polohami, zvolený směr si stránka pamatuje
  - Struna → název: jedna struna je zvýrazněná, název se vybere jedním ze šesti tlačítek; tlačítka se u každé otázky zamíchají (nikdy nejsou po řadě)
  - Název → struna: zadaný je název a na krku se ťukne na strunu; reaguje celý pás struny po celé délce krku
  - Mix: oba směry se střídají, každá struna přijde jednou v každém směru
- odpověď se vyhodnotí hned po ťuknutí (od v02 bez tlačítek Zkontrolovat a Další) a další otázka nebo výsledek přijde sám: po správné odpovědi za 1 s, po chybě a po Ukázat odpověď za 2 s
- Ukázat odpověď odhalí řešení bez odpovídání a počítá se jako chyba
- kolo má 12 otázek, každá struna dvakrát, stejná struna nejde dvakrát po sobě; struna určená špatně se v kole vrátí znovu (nejdřív po dvou jiných otázkách, nejvýš dvakrát)
- od v04 se měří čas odpovědi (od zobrazení otázky do ťuknutí, jen u správných odpovědí; když stránka během otázky zmizí z obrazovky, čas se nepočítá)
  - obvyklý čas se vede zvlášť pro každý směr: průměr z průměrných časů jednotlivých strun (klouzavý průměr, nová odpověď má váhu 0,3); hodnotí se až od 6 změřených odpovědí
  - správná odpověď delší než 1,5× obvyklý čas je „pomalu": počítá se jako správná, ale struna se v kole vrátí stejně jako po chybě
  - struna s průměrným časem nad 1,25× obvyklého času dostane v dalším kole otázku navíc (nejvýš 2 struny na směr); počet otázek je na tlačítku Start
  - časy jsou v tabulce úspěšnosti (pomalé struny oranžově) a na obrazovce s výsledkem
- otázky se nečíslují (je vidět jen počet správných); úspěšnost se vede po strunách zvlášť pro oba směry, pokrok se ukládá v zařízení (klíč `kviz-struna`)
- v menu a na obrazovce s výsledkem odkaz zpět na rozcestník, v menu číslo verze
- od v03 je popis na úvodní obrazovce menším písmem (13 px) a s menšími mezerami, aby bylo tlačítko Start na telefonu vidět bez posouvání
- bez zvuku

Verze: `struna.html` je vždy aktuální, `struna_vNN.html` jsou uložené jednotlivé verze.

## Přechody mezi boxy

**Spuštění:** https://mjandlik.github.io/kytara/prechody.html

- kvíz na přechod mezi třemi sousedními boxy mollové pentatoniky (6 strun, bez bluesových tónů), boxy E D C A G
- zadání: výchozí box a dvě různé struny přechodu (kterékoli ze šesti, i krajní E a e), například „Začni v boxu E, přejdi na strunách A + G"
- rozklad jde od tlusté struny E po tenkou e: na každé struně 2 tóny, na struně přechodu 3 (třetí je horní tón sousedního boxu směrem k tělu); po prvním přechodu se pokračuje v prostředním boxu, po druhém v pravém; celkem 14 tónů
  - příklad E, A + G: E 1, 4; A 1, 3, 6; D 3, 6; G 3, 5, 8; H 6, 9; e 6, 8
- výchozí box začíná na 1. pražci, takže první tón na struně E je na 1. pražci (boxy E, A) nebo na 2. pražci (boxy D, C, G); celý rozklad se vejde do pražců 1–9
- telefon na výšku: krk přes celou výšku, hlava nahoře, tělo dole, tlustá struna E vlevo; 15 pražců, které se k tělu zužují
- na krku nejsou orientační tečky, čísla pražců ani názvy strun
- od v02 jsou zadání (box a struny) a zpráva s výsledkem otočené o 90° po směru hodinových ručiček: stránka zůstává na výšku (otáčení obrazovky nemusí být zapnuté) a telefon se drží na šířku s hlavou krku vlevo a tlustou strunou E dole; stejně je otočená fajfka ve správně označených tónech; tlačítka, počítadlo, menu a výsledek kola zůstávají na výšku
- dotyk: reaguje celé políčko struna × pražec; ťuknutí přidá značku, ťuknutí na značku ji zruší; na pořadí ťukání nezáleží a počet značek na struně není omezený
- Zkontrolovat jde dát kdykoli (stačí jedna značka); po kontrole se ukáže celý rozklad se zelenou čárou, kudy prochází: správně označený tón zeleně, vynechaný zeleně čárkovaně, značka mimo rozklad červeně; pod zadáním se vypíšou tři boxy, kterými rozklad vede
- od v03 se po kontrole (i po Ukázat odpověď) ukážou všechny tóny tří boxů, kterými rozklad vede: tóny mimo rozklad jako menší šedé tečky
- tlačítko Ukázat odpověď odhalí rozklad bez odpovídání, počítá se jako chyba
- kolo má 10 úloh: každý výchozí box dvakrát (nikdy dvakrát po sobě), u každé úlohy jiná dvojice strun; úloha vyřešená špatně se v kole vrátí znovu (nejdřív po dvou jiných úlohách, nejvýš dvakrát)
- úlohy se nečíslují (je vidět jen počet správných); statistika po výchozích boxech, výsledek kola, pokrok se ukládá v zařízení (klíč `kviz-prechody`)
- v menu a na obrazovce s výsledkem odkaz zpět na rozcestník, v menu číslo verze
- od v04 jsou na úvodní obrazovce volby, které si stránka pamatuje; úspěšnost je pro všechny volby společná
  - **Zadání**: Struny přechodu (jako dřív) / Volně – zadaný je jen výchozí box od 1. pražce a správně je každý tón pentatoniky kdekoli na krku (pražce 1–15), v libovolném pořadí a počtu; kolo má 5 úloh, každý výchozí box jednou
  - **Značky**: Všechny (jako dřív, hodnotí se po Zkontrolovat) / 2 prsty – vidět jsou jen poslední dvě správně zahraná místa a každé ťuknutí se hodnotí hned; značky nejdou rušit
    - správně je každý tón rozkladu (ve volném zadání každý tón pentatoniky), i ten, který už zazněl; na pořadí nezáleží
    - chyba se rozsvítí červeně, po 0,7 s zmizí a hraje se dál; správné řešení se při chybě neukazuje
    - se strunami přechodu úloha skončí sama, když zazní všech 14 tónů; ve volném zadání ji ukončí tlačítko Hotovo
    - úloha je správně, když v ní nebyla žádná chyba
  - **Zvuk**: Vypnutý / Zapnutý – ťuknutí zahraje tón políčka dlouhý půl vteřiny (stejný syntetický zvuk jako trenažér), i když do pentatoniky nepatří; zrušení značky nehraje
  - **Tónina** (jen při zapnutém zvuku, 12 tónin, výchozí A): mění jen zvuk – tóny se posunou tak, aby základní tón boxů zněl ve zvolené tónině (nejkratším posunem, o 6 půltónů dolů až 5 nahoru); poloha boxů na krku se nemění
  - po vyhodnocení volného zadání je na krku šedě celá pentatonika, zahrané nebo označené tóny zeleně a chyby červeně; Ukázat odpověď ukáže celou pentatoniku

Verze: `prechody.html` je vždy aktuální, `prechody_vNN.html` jsou uložené jednotlivé verze.

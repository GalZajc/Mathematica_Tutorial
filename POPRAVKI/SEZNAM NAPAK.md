# Seznam napak in popravkov

Tutorial je bil pregledan tako, da so bile vse naloge najprej rešene brez gledanja uradnih rešitev, nato pa so bili prebrani vsi zvezki in pognana koda iz poglavij (Mathematica 15.0.1).

**Najpomembneje:** uradne rešitve nalog **3, 7 in 10** so bile napačne. Ker je UGANKA zaklenjena z rešitvami vseh nalog, je je bilo treba na novo zakleniti s pravilnimi.

## Kako uporabljati to mapo

- Mapa `POPRAVKI` ima enako zgradbo kot repozitorij. Vsebuje samo spremenjene datoteke, ki jih lahko skopiraš čez izvirne.
- Zvezki rabijo svoje podatke (`polinomi.mx`, `SSKJ.txt` ...), zato jih poganjaj na izvirnem mestu in ne iz te mape.
- Spremenjene celice so **svetlo rumene** in imajo oznako `POPRAVEK`. Vse naenkrat izbereš z `NotebookFind[EvaluationNotebook[], "POPRAVEK", All, CellTags]`. Popravljeni izpisi (Output) niso obarvani.
- Pri uganki skopiraj novo datoteko `.mx` hkrati s popravljenimi rešitvami, ker z izvirno delujejo samo stare številke.

## 1. Naloge: primerjava rešitev

| Naloga | Neodvisna rešitev | Uradna rešitev | |
|---|---|---|---|
| 1 | 262.138 | 262.138 | ✓ |
| 2 | 0.0371202 | 0.0371201 | ✓ |
| **3** | **39.7492** | **34.7994** | **uradna je napačna** |
| 4 | 2 | 2 | ✓ |
| 5 | 500 | 500 | ✓ (besedilo je bilo dvoumno) |
| 6 | 57 | 57 | ✓ |
| **7** | **4147** | **4601** | **uradna je napačna** |
| 8 | 4730 | 4730 | ✓ (v predlogi je manjkal `nreš`) |
| 9 | 1785 | 1785 | ✓ |
| **10** | **1833** | **1393** | **uradna je napačna** |
| 11 | 30 | 30 | ✓ (besedilo je bilo dvoumno) |
| 12 | 300 | 300 | ✓ (enačbe imajo še eno rešitev) |
| 13 | 510.958 | 510.958 | ✓ |
| 14 | 5000 | 5000 | ✓ |
| 15 | 30 | 30 | ✓ |
| 16 | 410 | 410 | ✓ |

### Naloga 3, osnovne parabole: 34.7994 → 39.7492

Štiri napake v `3. rešitev.nb`:

1. Konstanta je bila zapisana kot `k4_?NumericQ[k4]`, kar se nikoli ne ujame. Parabole s konstantnim členom so bile zato izpuščene. Pravilno je `k4_?NumericQ`.
2. Vzorec `x^2 + x` je veljal za parabolo, ker se različni imeni `sim1` in `sim2` lahko ujameta z istim simbolom. Dodan je pogoj `/; sim1 =!= sim2`.
3. Funkcija `ParabolaQ`, ki bi to preprečila, je bila napisana, a nikoli uporabljena. Zdaj je tu `OsnovnaParabolaQ`, ki se tudi uporabi.
4. Smer parabole se je določala samo po predznaku pri kvadratnem členu. Iz `k1 s² + k2 t + ... = 0` sledi `t = -k1/k2 s² + ...`, zato odloča predznak `-k1/k2`.

Pravilna števila po smereh so 23, 21, 21 in 13, skupaj 78 parabol. Stara rešitev jih je našla 69: 35 pravih je izpustila, 26 jih je štela po krivem.

### Naloga 7, piramide iz palčk: 4601 → 4147

Uradna rešitev je preverila samo, ali so vse 4 ploskve veljavni trikotniki. To ni dovolj, saj se morajo ploskve tudi zapreti v prostoru. Dodan je pogoj, da je Cayley-Mengerjeva determinanta (288 V²) pozitivna. Primer kompleta, kjer obstajajo sami veljavni trikotniki, piramide pa ni, je 19. komplet. Takih kompletov je 454; na dnu `7. rešitev.nb` je dodana celica, ki jih nekaj nariše in pokaže, za koliko je zadnja palčka prekratka ali predolga.

Preverjeno še drugače: pogoj z Gramovo matriko v Pythonu da prav tako 4147, samo s trikotniki pa starih 4601.

### Naloga 10, poišči besede: 1393 → 1833

Števec stolpcev je tekel do števila vrstic, `{i2, dimpč[[1]]}` namesto `{i2, dimpč[[2]]}`. Tabela ima približno 100 vrstic in 200 stolpcev, zato so manjkale vse besede, ki se začnejo v desni polovici.

Uradna rešitev za besedo vzame prvi niz v vrstici SSKJ do presledka. Če bi vzel celotno geslo, dobiš 1822. Popravek ohranja prvotno razumevanje.

### Popravki besedil

| Datoteka | Prej | Zdaj |
|---|---|---|
| `5. naloga` | kot iz `{-Δφmax, Δφmax}` (bere se kot samo dve možnosti) | kot z intervala `[-Δφmax, Δφmax]`, enakomerno porazdeljen |
| `8. naloga` | `nreš` v predlogi ni bil definiran; »pooti«, »PZOORNA« | dodano `nreš=Length@nepos`; popravljena zatipka |
| `11. naloga`, `11. rešitev` | »število stranic« (ikozaeder ima 20 ploskev in 30 robov, rešitev je 30) | »število robov« |
| `11. naloga` | ni pisalo, da je treba zip najprej odzipati | dodano, skupaj z opozorilom o dolgih poteh |
| `12. naloga` | enačbe imajo dve rešitvi, tudi z ≈ -12.5 pod zubati | dodano, da je z > 0 |

Opozorilo pri nalogi 11 je resno: če je mapa globoko v drugih mapah, je pot na Windowsih predolga in `FileNames` nekatere datoteke izpusti brez opozorila. Pri pregledu je tako manjkalo 117 od 1234 zipov.

### UGANKA

`ZAKLENJENA UGANKA.mx` je na novo zaklenjena s pravilnimi rešitvami nalog 3, 7 in 10. Odklenjena slika je enaka prejšnji, tudi če vpišeš zaokrožene rešitve. `UGANKA.nb` ni spremenjen.

## 2. Poglavja: napake v kodi

| Poglavje | Napaka | Popravek |
|---|---|---|
| 01 | Naključni polinom: definiran je `st`, uporabljen pa `St`, zato `Table` javi napako. | `St=3` |
| 01 | Vzmet: komentar pravi, da računamo 10 s, `t1` pa je 100. | komentar 100 s |
| 04 POSODOBLJENO | `x^2+x` se ujame z `s1_Symbol^2 + s2_Symbol`, čeprav sta imeni različni. | dodana razlaga in primeri z `/; s1=!=s2` |
| 05 | Graf s paralelnim računanjem: korak v `Part` ni celo število, zato dela samo pri nekaterih številih jeder (pri 8 da, pri 7 in 12 ne). | dodan `Round` |
| 05 | `ProbabilityDistribution[E^x,{x,0,5}]` ni normirana in da napačna naključna števila (povprečje 0.75 namesto 4.03). | `Method->"Normalize"`, nov izpis |
| 05 | `BinIndices1D` vrne napačne indekse, če so kakšne vrednosti pod spodnjo mejo. | dodan zamik `podMejo`; ujema se z `BinLists` |
| 05 | Fourierjevi krogi: koeficienti in sestavljanje nazaj imajo isti predznak v eksponentu, zato je krivulja prehojena v obratni smeri. | `E^(+...)` pri sestavljanju |
| 05 | `furier` je imel `E^(iωt)`, drugje je `E^(-iωt)`. Na absolutno vrednost ne vpliva. | `E^(-iωt)` |
| 05 | Spekter: na osi x je zaporedna številka točke in ne ω. | `DataRange->{0,3}`, nov graf |
| 06 | Slovar v `Table`: števec `i` je hkrati eden od ključev, zato ključ `i` postane 10. | števec `ind`, popravljen izpis |
| 06 | Primerjava hitrosti išče enkrat 1246 in drugič 12456. | obakrat 12456 |
| 08 | `Import` z absolutno potjo, ki obstaja samo na avtorjevem računalniku. | pot glede na `NotebookDirectory[]` |
| 08 | `Export[pot, Audio@%]` povozi originalni mp3 iz tutoriala. | shrani v `kopija.mp3` |
| 11 | `PlotajKot2D`: kot, ki prečka negativno os x, se nariše narobe (npr. 1.6π namesto 0.4π). Argument `DebObr` ni bil uporabljen. | razlika kotov z `Mod`, dodan `Thickness@DebObr` |
| 11 | Tekstura kocke: 6 koordinatnih naborov za 5 ploskev. | `{5}` |
| 11 | `Kamera`: `ViewPoint` je relativen na velikost škatle, zato pogled ni tak, kot ga nastaviš (odmik do okoli 13 pikslov). | `ViewVector` in pravilen `ViewAngle`; odmik okoli 1 piksel |
| 12 | Shranjen izpis je 1, koda pa vrne 123. | 123 |

## 3. Poglavja: napačne ali pomanjkljive razlage

| Poglavje | Prej | Zdaj |
|---|---|---|
| 01 | `FromPolarCoordinates` s 3 argumenti brez pojasnila | opozorilo, da to niso običajne sferične koordinate |
| 02 | Python naj ne bi imel `If`, ki vrne vrednost | ima ga: `a = 1 if pogoj else 0` |
| 03 | razlaga globalnih spremenljivk v primerjavi s Pythonom ni držala | Python globalne vrednosti prav tako vidi; razlika je, da v Mathematici tudi vse, kar nastane v funkciji, postane globalno |
| 03 | tipi v `Compile`: Integer, Real, Complex, Boole | `_Integer`, `_Real`, `_Complex`, `True\|False`; `Boole` javi napako |
| 03 | `CompilationTarget->"C"` in `Parallelization` brez pojasnila | dodano, kdaj sploh delujeta |
| 04 (obe verziji) | nejasen komentar pri pogoju `/;` | pogoj lahko uporablja poimenovane dele vzorca |
| 05 | array oblike d₁ × ... × d₂ | d₁ × ... × dₙ |
| 07 | ni razloženo, zakaj pri razrezu niza manjka zadnja »9« | nepopolni kos odpade; pomaga `UpTo[3]` |
| 08 | `.mx` predstavljen kot najbolj splošen format | dodano, da ni prenosljiv med sistemi in vedno med verzijami |
| 11 | »premakne napis navzven« | navznoter (3 mesta) |
| 11 | »namesto Axes... imamo lahko tudi Axes...« | Frame |
| 01, 05, 08 | predloge brez pravih podatkov ob zagonu javijo napake | označene kot PREDLOGA in neizvedljive |

### Tabele kratkih oznak

- `a = 1` je `Set[a,1]`, ne `Set[a,3]`.
- `=.` je `Unset`, ne `Remove`.
- `!=` je `Unequal` in `=!=` je `UnsameQ`.
- Vzorec za zaporedje kompleksnih števil je `a_Complex...`; lahko je tudi prazno.
- Primer za `?` je uporabljal `EvenQ` na realnem številu, kar je vedno `False`. Zamenjan je z `NumericQ`.
- Pogoj je `/;`, ne `;`.
- `x++` vrne staro vrednost, `++x` novo.
- `CudaTable` ne obstaja, primer je zdaj `CUDADot`.
- »faktorsko« → »fakulteta«, »Trueor« → »True«.

### Zatipki

- 01: »Vgravene« → »Vgrajene«
- 08: »Mat6hematico« → »Mathematico«
- 05: odstranjen pozabljen zapis »ZGLED TUKI PRIDE ŠTEVILKA VIDEA!!!!«

## 4. Opaženo, a nespremenjeno

- **2. naloga:** celica »Ali video:« odpre samo nadrejeno mapo, videa v repozitoriju ni.
- **01, vzmet:** izraz `(Norm@r - l0)` pomeni, da vzmet tudi odriva, ko je krajša od `l0`. Za vzmet je to prav, za elastiko pa ne.
- **06:** `"Minecraft, KSP"` je en sam niz; verjetno sta bila mišljena dva.
- **UGANKA:** v namigih sta zatipka »zelemi« in »zglega«.
- **Verzije:** ime `MapApply` obstaja od verzije 13.1 naprej; v starejših uporabi `@@@`.
- **05:** sporočilo `RollPitchYawAngles::rotm` je namerno, ker prikazuje, kaj se zgodi z nenatančno matriko.

V poglavjih 00, 09, 10 in 13 ni bilo najdenih pomembnih napak.

## 5. Kaj ni bilo preverjeno

- Ukazi, ki odpirajo druge programe ali rabijo splet, zvočnike in Wolfram|Alpha, niso bili pognani, ampak samo prebrani.
- Na računalniku ni bilo paketa MaTeX in C prevajalnika, zato so bili ti deli preverjeni brez njiju.
- Najdaljši primeri so bili ustavljeni po 10 sekundah, zato njihovi končni rezultati niso preverjeni.

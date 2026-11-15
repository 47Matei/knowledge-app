# OpenMind - recenzie strictă, dezbatere pe funcții și comparație cu 10 aplicații de învățare

- **Data:** 15 noiembrie 2026
- **Autor:** Claude, într-o sesiune Claude Code
- **Versiunea analizată:** `main` la commitul `ee9bc06`, cu 22 de domenii și 4.165 de carduri
- **Pentru:** Ciprian, care decide, și agenții (Codex, Claude) care lucrează la proiect

**Contextul primit de la Ciprian:**
- Matei are 17-18 ani.
- Folosește aplicația zilnic pe Android, 30-45 de minute.
- O folosește pentru pasiunile lui (mașini, ceasuri, tehnologie) și pentru cultură generală, nu pentru școală.

**Ce face și ce nu face acest raport:**
- Nu modifică aplicația; doar notează problemele, cu dovezi.
- Ce reparăm și în ce ordine decide Ciprian (secțiunea 7).
- Fiecare problemă are un cod (Î1, C2, U3...) ca să poată fi cerută direct unui agent.

## Cuprins

1. Verdictul pe scurt
2. Cum am lucrat
3. Recenzia strictă, pe criterii
4. Dezbaterea pro și contra, funcție cu funcție
5. Cele 10 aplicații: pe ce se bazează, ce merge, ce nu
6. Ce reparăm și ce adăugăm, în ordine
7. Decizii pentru Ciprian
8. Surse

---

## 1. Verdictul pe scurt

**Nota generală: 7 din 10.** E o aplicație foarte bună pentru un proiect personal. Are lucruri pe care nici aplicațiile mari nu le au:
- un verificator de răspunsuri scrise tolerant;
- un mod de comparare a confuziilor;
- hărți bune pe telefon;
- conținut verificat, în română, pe pasiunile utilizatorului.

Nu e încă o aplicație de nota 9, din trei motive:
- setările implicite pot îngropa utilizatorul în repetări;
- recompensele încurajează autoevaluarea prea generoasă;
- progresul din aplicația instalată poate fi pierdut ușor.

| Criteriu | Notă | De ce |
|---|---|---|
| Știința învățării | 7 | Fundația e corectă: FSRS, testare activă, amestec de domenii, comparații. Dar limita de carduri noi e pe domeniu, nu globală, iar XP-ul răsplătește nota pe care ți-o dai singur. |
| Conținut | 8 | Faptele sunt corecte și la zi în tot eșantionul verificat. Lipsesc însă explicațiile la 27% din carduri, iar o treime din domeniul de psihologie e un model popular fără bază științifică solidă. |
| Interfață și experiență | 7,5 | Curată, rapidă, fără erori. Ecranul principal e însă un zid de 22 de plăci identice, iar câteva detalii încurcă (testul cu imagini, cardul zilei, exportul). |
| Motivație | 6,5 | Seria cu protecții e bine gândită. XP-ul, nivelurile și cele aproximativ 105 insigne contează puțin la 18 ani, iar reamintirile nu există. |
| Tehnic (cod, teste, viteză, securitate) | 7 | Teste foarte bune și nicio eroare la rulare. Codul e însă foarte dens, testele nu rulează automat la fiecare PR, pachetele de poze sunt grele și nu există CSP. |
| Date și platformă | 5,5 | Există două copii ale aplicației, cu progres separat. În aplicația instalată progresul stă doar pe telefon, iar copia de siguranță e un text lipit de mână. |
| Proces și documentație | 8 | AGENTS.md e excelent, dar a rămas în urma codului. Repo-ul public nu are licență. |

### Cele mai bune 5 lucruri (de păstrat cu orice preț)

1. **Verificatorul de răspunsuri scrise.** Acceptă greșeli mici, ordine diferită, diacritice lipsă și sinonime, dar refuză „Austria" când răspunsul e „Australia". Am rulat testele lui: 53 de cazuri trec, iar toate cele 5.491 de răspunsuri din carduri se acceptă pe ele însele. Nicio aplicație comparată nu face asta atât de bine în română.
2. **Modul Compară, cu confuziile tale.** Are 302 perechi alese de mână și notează automat ce ai încurcat la teste. Mesajul „Nu confunda cu..." de pe spatele cardului învață diferențele, nu doar faptele.
3. **Hărțile.** Merg bine pe telefon (zoom cu două degete, atingere precisă pe țări mici). Au trei moduri (explorezi, găsești, scrii) și straturi separate pentru județe, orașe, râuri și munți.
4. **Conținutul.** E verificat, la zi (noiembrie 2026) și în română, construit pe ce îl pasionează pe Matei. Pozele sunt auditate una câte una și au licența trecută.
5. **Disciplina de proiect.** Există teste pentru date, răspunsuri, sesiuni, PWA și tastatură, instrucțiuni pentru agenți și deciziile notate cu dată.

### Cele mai grave 7 probleme

1. **Î1 - Prea multe carduri noi.** Implicit intră 30 de carduri noi pe zi în fiecare domeniu, fără limită globală. Simularea mea arată că la 60 de carduri noi pe zi ajungi la circa 80 de minute de repetări zilnice după 3 luni. Matei are 30-45 de minute.
2. **Î2 - XP pe nota proprie.** XP-ul crește cu nota pe care și-o dă singur: „Ușor" aduce 10 XP, „Greșit" doar 2. Asta împinge spre note prea bune, care strică programarea repetițiilor.
3. **D1 - Progresul poate fi pierdut.** În aplicația instalată progresul stă doar pe telefon. Copia de siguranță e un text JSON foarte lung, copiat de mână.
4. **C1 și Î5 - Explicații lipsă și carduri într-o singură direcție.** 27% din carduri n-au explicație. Vocabularul n-are propoziții-exemplu și se învață doar din engleză în română.
5. **Planul „Domeniu nou cu AI" (10.2) contrazice regula 2 a proiectului** („nu inventa fapte"). Problema apare dacă generarea nu are un pas de verificare.
6. **Lipsește „Raportează o eroare".** Erorile din carduri nu au cum să ajungă la Ciprian din aplicație.
7. **U1 - Ecranul principal e greu de parcurs.** Are 22 de plăci identice, de aproape 2.700 de pixeli pe înălțime, fără grupare și fără căutare.

**Recomandarea în 3 fraze:**
- Mai întâi reparăm ce strică învățarea: limita globală de carduri noi, XP-ul independent de notă și exportul ca fișier.
- Apoi adâncim domeniile existente în loc să adăugăm altele: explicații, propoziții-exemplu, carduri inverse și „Raportează o eroare".
- Generarea de domenii cu AI vine abia după ce există raportarea erorilor și un pas de verificare a faptelor.

---

## 2. Cum am lucrat

- **Codul:** am citit integral `app.js` (2.075 de linii), `index.html`, `sw.js`, manifestul și testele.
- **Testele:**
  - `npm --prefix tools test` dă 226 de verificări, plus regresia pe 5.491 de răspunsuri.
  - Testele de interfață dau 50 de verificări în Chromium.
  - **Toate au trecut.**
- **Folosirea aplicației:** am parcurs-o în Chromium, pe un ecran de Pixel 7 (412 × 839), în tema luminoasă și în cea întunecată. Am făcut 22 de capturi și nu a apărut nicio eroare JavaScript.
- **Rețeaua:** am măsurat ce se descarcă la pornire și la testul cu imagini.
- **Datele:** am rulat scripturi peste toate cele 4.165 de carduri. Am verificat câmpurile lipsă, lungimile, duplicatele, diacriticele, liniuțele lungi și cardurile care depind de dată.
- **Faptele:** am verificat un eșantion aleator de 120 de carduri (6 din fiecare domeniu, fără localizare și steaguri). Faptele recente sau discutabile le-am verificat pe web: capitala Guineei Ecuatoriale și modelul DISC.
- **Simularea:** am rulat chiar codul FSRS din `app.js` pe 180 de zile, ca să estimez câte repetări pe zi produce fiecare ritm de carduri noi.
- **Cercetarea:** am studiat cele 10 aplicații și studiile de bază despre învățare (sursele sunt în secțiunea 8).
  - Câteva pagini nu s-au putut deschide direct din sesiune, din cauza restricțiilor de rețea: forumul Anki, TechCrunch, Substack, GitHub Pages.
  - Pentru ele am folosit rezumatele motorului de căutare și am marcat asta în text.

**Ce nu am făcut:**
- **Progresul lui Matei:** nu l-am citit din baza de date a artifactului. E o informație privată; o pot face doar cu acordul vostru (decizia D8).
- **GitHub Pages:** nu am putut verifica dacă e activ, pentru că rețeaua sesiunii nu ajunge la `github.io`.

---

## 3. Recenzia strictă, pe criterii

Gravitatea fiecărei probleme: **mare** (strică învățarea sau datele), **medie** (scade calitatea), **mică** (detaliu).

### 3.1 Știința învățării - 7/10

**Ce e bine:**
- **Testare activă peste tot.** Testarea activă (recuperarea din memorie) și repetiția spațiată sunt cele două tehnici cotate cu „utilitate mare" în cea mai citată sinteză despre tehnicile de studiu (Dunlosky și colaboratorii, 2013). Meta-analizele găsesc efecte solide ale testării față de recitire: g = 0,50 la Rowland (2014) și g = 0,61 la Adesope și colaboratorii (2017).
- **FSRS 4.5 e implementat corect.** Am verificat formulele (stabilitate, dificultate, curba de uitare) și cele 17 ponderi implicite. Intervalele corespund unei rețineri de 90%.
- **Testele nu umflă programarea.** Un răspuns corect la grilă nu atinge FSRS; doar o greșeală aduce cardul înapoi la repetat. E corect: recunoașterea dintre 4 variante e mai ușoară decât reamintirea și ar umfla stabilitatea.
- **Amestec între domenii.** Sesiunea rapidă și Amestecul intercalează cardurile din mai multe domenii, ceea ce întărește memoria.
- **Învățarea diferențelor.** Perechile de confuzii și compararea lor sunt rare în aplicațiile de carduri.

**Probleme:**

**Î1. Prea multe carduri noi, deci prea multe repetări peste câteva luni (gravitate mare).**
- **Setarea:** „Carduri noi pe zi, în fiecare domeniu" are implicit 30 (`app.js`, `DEFAULTS.newPerDay`).
- **Nu există o limită globală.** Cu 22 de domenii, dacă Matei apasă „Continuă" în 2-3 domenii pe zi, pot intra 60-90 de carduri noi zilnic.
- Am simulat cu codul FSRS al aplicației:

| Carduri noi pe zi (total) | Repetări pe zi după 30 / 90 / 180 de zile | Minute pe zi după 30 / 90 / 180 de zile |
|---|---|---|
| 15 | 68 / 104 / 115 | 15 / 20 / 22 |
| 25 | 105 / 173 / 195 | 23 / 33 / 37 |
| 40 | 173 / 236 / 291 | 38 / 47 / 56 |
| 60 | 249 / 396 / 445 | 55 / 77 / 85 |
| 90 | 369 / 593 / 657 | 82 / 116 / 126 |

- **Ipotezele simulării:**
  - memoria se comportă exact cum prezice FSRS;
  - 55% din cardurile noi sunt știute la prima vedere;
  - o repetare durează 9 secunde, un card nou 18 secunde.
- E o estimare, nu o măsurătoare.
- **Concluzia:** pentru 30-45 de minute pe zi, totalul de carduri noi ar trebui să stea în jur de 20-25 pe zi, pentru toate domeniile la un loc.
- **Lipsește și avertizarea.** Aplicația arată prognoza pe 7 zile doar în statisticile fiecărui domeniu; nu există o prognoză globală sau un avertisment.
- **Datoria de repetări** (repetările se adună până nu le mai faci față) e motivul clasic pentru care oamenii abandonează aplicațiile cu repetiție spațiată.

**Cum verifici pe telefon:**
- Setări → „Carduri noi pe zi, în fiecare domeniu";
- Statistici: nu există o prognoză pentru toate domeniile.

**Î2. XP-ul depinde de nota pe care și-o dă singur (gravitate mare).**
- **Cât XP dă fiecare notă:** la fiecare card, XP-ul este 2 / 5 / 8 / 10 pentru Greșit / Greu / Bine / Ușor, plus 3 la un card nou (funcția `rate`).
- **De ce contează:** FSRS funcționează doar dacă notele sunt cinstite. „Ușor" la un card nou dă o stabilitate de 13,8 zile; „Bine" dă 3,7 zile.
- **Ce se întâmplă:** cine apasă „Ușor" ca să ia mai mult XP își programează cardurile prea rar. Le uită și vede statistici mai bune decât realitatea.
- **Chiar și cu răspunsul scris greșit**, poți apăsa „Ușor" și primești 10 XP.
- **Reparația:** XP egal pe card, indiferent de notă, plus bonus doar pentru răspunsuri verificate (scrise corect sau corecte la teste).

**Î3. FSRS 4.5 e cu două generații în urmă (gravitate medie).**
- **Contextul:** proiectul open-spaced-repetition a publicat FSRS-5 și FSRS-6. Anki folosește FSRS-6 din 2025, conform surselor secundare.
- **Benchmarkul oficial** (aproape 10.000 de colecții Anki; „log loss" și „RMSE" sunt erori de predicție, mai mic e mai bine):

| Algoritm | Fără repetări în aceeași zi: log loss / RMSE | Cu repetări în aceeași zi: log loss / RMSE |
|---|---|---|
| FSRS-4.5 (folosit acum) | 0,3625 / 0,0764 | 0,4286 / 0,1033 |
| FSRS-6 | 0,3460 / 0,0653 | 0,3842 / 0,0985 |

- **De ce contează aici:** aplicația produce exact repetări în aceeași zi (Greșit = revine după o oră), cazul în care FSRS-4.5 e mai slab.
- **Ce mai lipsește:**
  - retenția dorită e fixă la 90% și nu se poate alege;
  - nu există un jurnal al repetărilor (revlog), deci parametrii nu vor putea fi personalizați pentru Matei.
- **Reparația:**
  - jurnalul de repetări se poate adăuga acum, ieftin;
  - trecerea la FSRS-6 poate veni mai târziu.

**Î4. Testul de plasare marchează prea ușor un card ca „știut" (gravitate medie).**
- **Ce se întâmplă acum:** un singur răspuns corect la grilă îl marchează ca știut, deși la 4 variante ghicești în 25% din cazuri. Cardul primește stabilitatea de la „Ușor" (13,8 zile) și revine abia peste 7-30 de zile.
- **Subcategorii întregi:** pot fi marcate „știute" după numai 2 răspunsuri corecte.
- **Reparația:**
  - la cardurile care se pot scrie, cere răspunsul scris;
  - altfel folosește stabilitatea de la „Bine".

**Î5. Cardurile merg într-o singură direcție (gravitate medie).**
- **Vocabularul:** se învață doar din engleză în română, adică recunoaștere. Tu nu exersezi să produci cuvântul englezesc, care e partea grea.
- **Capitalele:** se învață doar țară → capitală. Nu exersezi „Tirana → ce țară?".
- **Reparația:** carduri inverse generate la încărcare (de exemplu, cu id-ul `<id>~r`), doar pentru domeniile unde au sens.

**Î6. Cardurile noi sunt testate înainte să fie predate (gravitate mică, de discutat).**
- E modelul Anki. Lecțiile de început ajută.
- **Varianta Quizlet:** modul „Learn" începe cu variante și trece la răspuns scris pe măsură ce știi. Ar face primele contacte mai puțin frustrante.

**Î7. „Exersează cardurile cele mai slabe" reprogramează și cardurile care nu erau de repetat (gravitate mică).**
- E acceptabil (FSRS tratează și repetările făcute mai devreme), dar ar trebui spus pe ecran.

### 3.2 Conținut - 8/10

**Ce e bine:**
- **Eșantionul verificat:** în cele 120 de carduri nu am găsit nicio greșeală de fapt.
- **Faptele sunt la zi:**
  - capitala Guineei Ecuatoriale mutată la Ciudad de la Paz (ianuarie 2026, confirmat);
  - TVA 21% din august 2025;
  - Bulgaria în zona euro din 2026;
  - alegerile din 2025.
- **Sursele:** fiecare domeniu are sursa scrisă.
- **Pozele:** 652 de poze, auditate, cu licențe.
- **Perechile:** 302 perechi de confuzii.

**Probleme:**

**C1. 1.110 carduri (27%) nu au explicație, câmpul `d` (gravitate medie).**
- **De ce contează:** pentru cultură generală, explicația („de ce", contextul) transformă o informație izolată în cultură, și ajută memoria.

| Domeniu | Carduri fără explicație |
|---|---|
| Arhitectură | 137 din 186 |
| Vocabular englez | 131 din 176 (fără nicio propoziție-exemplu) |
| Erori de gândire | 105 din 157 |
| Educație financiară | 100 din 155 |
| Corpul uman | 90 din 162 |
| Istoria României | 83 din 153 |

**C2. O treime din „Psihologie și comportament" e modelul DISC al culorilor (gravitate medie).**
- **Proporția:** 56 din 168 de carduri sunt despre culorile din cartea „Surrounded by Idiots" (Thomas Erikson). Big Five, modelul cu cel mai bun suport științific, are doar 10 carduri.
- **Ce spune deja deck-ul:** un card recunoaște că modelul culorilor are „validare științifică limitată".
- **Ce spun criticii:**
  - în 2018, asociația suedeză a scepticilor Vetenskap och Folkbildning i-a dat lui Erikson titlul ironic „Årets förvillare" (aproximativ „cel care a indus cel mai mult în eroare anul acesta");
  - motivul: răspândirea unei pseudoștiințe.
- **Problema:** 56 de carduri care te învață să pui oamenilor etichete de culoare contrazic chiar domeniul „Erori de gândire" (efectul Barnum, eroarea fundamentală de atribuire).
- **Reparația:**
  - DISC redus la circa 15 carduri, încadrate ca „model popular, cu sprijin științific slab";
  - Big Five extins.

**C3. 112 carduri au răspunsul în întrebare (gravitate medie).**
- **Exemple:** „Dacia Nova → Dacia", „Polestar 2 → Polestar", „LaFerrari → Ferrari", „MoonSwatch → Swatch", „Seiko 5 → Seiko".
- **De ce e o problemă:** în modul Învață sunt puncte gratuite. Valoarea lor reală e poza, care apare abia pe spate.
- **Reparația:** la aceste carduri, poza pe față și întrebarea „Ce model e?".

**C4. 109 carduri depind de dată (gravitate medie).**
- **Ce fel de carduri:** grupurile auto, AI, taxele, președinții, „cel mai nou...".
- Nu au o dată de valabilitate, așa că vor îmbătrâni pe tăcute.
- Un card despre AI Act are deja „(de verificat data exactă)" în explicație.
- **Reparația:**
  - un câmp `asOf` (de exemplu, „2026-11");
  - un test care listează cardurile mai vechi de 12 luni, pentru o verificare anuală.

**C5. Cele 5 domenii tehnice noi sunt mai sărace (gravitate medie).**
- **Domeniile:** AI, securitate, tehnologie, programare, date și statistică.
- **Ce le lipsește:** lecția de început, pozele și trucurile de memorare.
- Sunt și domenii de concepte, pentru care cardurile singure sunt cel mai slab instrument (vezi Brilliant, în secțiunea 5).

**C6. Detalii mărunte (gravitate mică):**
- 9 nume englezești scrise cu liniuță lungă în câmpul `en` (regula 4 cere cratimă), de exemplu numele sondei Cassini-Huygens.
- Un „s" cu sedilă în loc de „ș" cu virgulă, în cardul `masi-ktm`.
- Setări afișează „Versiunea conținutului: 2026-10-25" (câmpul `built` din `data/index.json`), deși conținutul s-a schimbat de atunci.
- README-ul spune „17 domenii".
- La testul cu imagini, poza Maserati GranTurismo pare să fie generația a doua (din 2022), iar textul spune „lansat în 2007" (de verificat).

**C7. În afara scopului ales, ca opțiune:** Matei are Bacalaureatul în față. Un domeniu opțional pentru Bac (de exemplu literatura română: opere, autori, curente) ar fi ieftin de făcut cu fluxul actual. Îl notez doar ca idee; decizia e a voastră (D9).

### 3.3 Interfață și experiență - 7,5/10

**Ce e bine:**
- Designul e unitar și curat.
- Butoanele de notare stau fixate jos și culorile verde/roșu sunt consecvente.
- Câmpul de răspuns se comportă bine cu tastatura.
- Tema întunecată e reușită.
- Nicio eroare JavaScript în toată explorarea.

**Probleme:**

**U1. Ecranul principal e un zid de 22 de plăci identice (gravitate medie).**
- Toate plăcile au același degradeu Morlet, deci domeniile se deosebesc doar după iconiță.
- Pagina are aproape 2.700 de pixeli pe înălțime, fără grupare și fără căutare.
- **Reparația:** titluri de categorie, fără să schimbăm culorile:
  - Pasiuni: mașini, ceasuri, aviație;
  - Lumea: capitale, localizare, steaguri, monumente, arhitectură;
  - România: județe, istorie;
  - Știință: elemente, astronomie, corp;
  - Minte și bani: psihologie, erori de gândire, finanțe;
  - Tehnologie: AI, securitate, tehnologie, programare, date;
  - Limbă: vocabular.
- În plus, o căutare globală.

**U2. Testul „Recunoaște după imagine" afișează marca în loc de model (gravitate medie, bug).**
- **Ce vezi:** întrebarea e „Ce model Maserati este?", iar răspunsul mare, roșu, de pe card e „Maserati". Modelul corect („GranTurismo") apare doar în rândul „EN · Maserati GranTurismo".
- **Cauza:** `answerEl` afișează `c.a` (marca).
- **Cum verifici pe telefon:** Mașini → Testează → Recunoaște după imagine → alege un răspuns greșit.

**U3. „Cardul zilei" de pe ecranul principal arată doar „CND", fără întrebare (gravitate mică, bug).**
- Pe placă apare numai textul cardului, nu și întrebarea („Ce aeroport are acest cod?").
- **Cum verifici:** azi, 15 noiembrie, cardul zilei este chiar „CND". Problema apare la toate cardurile la care întrebarea e doar în enunțul general (coduri de aeroport, simboluri chimice, indicative auto).

**U4. Setarea „Reamintire zilnică" nu face nimic (gravitate medie).**
- Comutatorul și ora se salvează, dar notificările nu există („vor veni într-o versiune viitoare").
- O setare care nu funcționează strică încrederea în celelalte.
- **Reparația:** o scoatem până există notificări reale (vezi R21).

**U5. Exportul și importul sunt incomode (gravitate medie).**
- **Exportul:** e un text JSON lung, care trebuie copiat și trimis cuiva „într-un mesaj către tine".
- **În aplicația instalată ar merge mai bine:**
  - un fișier descărcat;
  - sau butonul de partajare Android, către Drive sau WhatsApp.
- **Importul:** înlocuiește tot progresul și nu are varianta „combină", deși codul de combinare (`mergeInto`) există deja.

**U6. „Găsește intrusul" spune categoria (gravitate mică, de discutat).**
- Ecranul scrie „Trei au ceva în comun: «Semimetale»", deci trebuie doar să găsești ce nu e semimetal.
- **Varianta mai grea, de antrenat:** categoria ascunsă, iar ghicirea ei face parte din exercițiu.

**U7. Accesibilitate (gravitate mică pentru Matei):**
- tot conținutul aplicației e o zonă „aria-live", așa că un cititor de ecran ar citi tot ecranul la fiecare schimbare;
- câteva etichete au 8-11 pixeli.

**U8. Textul insignei „Fără greșeală" e învechit (gravitate mică).**
- Spune „Un test de 10 din 10", deși testele au acum implicit 25 de întrebări.

### 3.4 Motivație și gamificare - 6,5/10

**Ce e bine:**
- **Seria se păstrează cu cel puțin 10 răspunsuri pe zi.** Primești o protecție la fiecare 7 zile de serie, maximum 2.
- **Datele Duolingo:**
  - cei care ajung la o serie de 7 zile au de 2,4 ori mai multe șanse să revină a doua zi;
  - când pragul seriei a fost coborât, cu peste 40% mai mulți utilizatori au ajuns la 7 zile.
- Aplicația face deja ambele lucruri bine.

**Probleme:**

**M1. XP-ul răsplătește nota proprie (vezi Î2).**

**M2. La 18 ani, XP-ul și insignele sunt motivații slabe (gravitate medie).**
- **Ce spun studiile:**
  - meta-analiza Sailer și Homner (2020) găsește efecte mici, dar reale, ale gamificării: g = 0,49 pe învățare, g = 0,36 pe motivație, g = 0,25 pe comportament;
  - recompensele „tangibile, așteptate" pot scădea motivația interioară (Deci, Koestner și Ryan, 1999).
- **Ce contează mai mult la un tânăr de 18 ani:**
  - **competența vizibilă:** „știi 812 carduri; peste 30 de zile îți vei aminti aproximativ X";
  - **autonomia:** își alege domeniile și ritmul;
  - **relațiile cu ceilalți:** un duel cu tatăl lui sau cu un prieten.

**M3. Nu există nicio reamintire (gravitate medie).**
- Notificările sunt motorul principal al obiceiului la Duolingo. În aplicația instalată, ele ar cere un mic server (vezi R21).
- Până atunci, o alarmă zilnică pe telefon face aceeași treabă.

**M4. Prea multe insigne (gravitate mică).**
- Sunt aproximativ 105 insigne, dintre care 88 pe domenii (bronz, argint, aur, diamant × 22). Când sunt atât de multe, fiecare contează mai puțin.

### 3.5 Tehnic: cod, teste, viteză, securitate - 7/10

**Ce e bine:**
- Nicio dependență și niciun pas de build.
- Setările de repetiție stau într-un singur loc.
- Funcția `esc()` e folosită consecvent pentru textul cardurilor.
- Service workerul are strategii potrivite (rețea întâi pentru aplicație, cache actualizat în fundal pentru date).
- Testele sunt rapide: 3 secunde pentru tot ce nu e interfață.

**Probleme:**

**T1. Codul e foarte dens (gravitate medie).**
- Totul e într-un singur fișier de 165 KB, cu rânduri de până la 488 de caractere.
- Pentru agenți nu e o problemă. Pentru Matei, care învață programare și ar putea deveni coautor, e o barieră.
- **Reparația:** împărțire treptată în module (`srs.js`, `answers.js`, `maps.js`, `views/...`). Limita de fișiere a artifactului permite asta: acum sunt folosite 455 din 512.

**T2. Testele nu rulează automat (gravitate medie).**
- Nu există GitHub Actions, iar testele depind de cine își amintește să le ruleze.
- Pentru repo-urile publice, rularea automată e gratuită.

**T3. Pozele sunt grele (gravitate medie, mai ales pe date mobile).**
- Ca să afișeze prima poză din testul cu mașini, aplicația descarcă `img/pack-masini-2.json`, adică 1,55 MB (40 de poze în base64).
- Toate pachetele au împreună 8,4 MB.
- Pachetele există pentru limita de 512 fișiere a artifactului. Pe GitHub Pages, pozele ar putea fi fișiere separate (eventual WebP).
- **Pornirea aplicației, pentru comparație:** 8 cereri, aproximativ 490 KB necomprimate (pe localhost, 0,8 secunde; pe rețea mobilă va dura mai mult).

**T4. Fontul vine de la Google (gravitate mică).**
- Asta trimite o cerere la Google la fiecare pornire nouă și face ca prima pornire fără internet să nu aibă fontul.
- **Reparația:** fontul Inter găzduit local, cu licența OFL.

**T5. Nu există CSP, iar interfața e construită cu `innerHTML` (gravitate mică azi, medie înainte de 10.2).**
- Câteva câmpuri nu trec prin `esc()`: steagul (`c.flag`) și unele numere din progresul importat.
- Azi riscul e mic, pentru că datele vin din repo. Cu domeniile generate de AI și cu cheia APP_KEY în localStorage (planul 10.2), devine important.
- **Reparația:** o regulă CSP în `<meta>` și toate câmpurile escapate.

**T6. Cod mort (gravitate mică):**
- funcția `lev()` nu e folosită nicăieri;
- ramura „încercarea X/3" din jocul pe hartă nu se mai poate atinge.

**T7. Repo-ul public nu are licență (gravitate medie).**
- Fără licență, legal „toate drepturile sunt rezervate": ceilalți pot vedea codul, dar nu au dreptul să-l refolosească.
- Decizia e a lui Ciprian (D5).

**T8. Documentația a rămas în urmă (gravitate medie, pentru agenți):**
- AGENTS.md spune „17 domenii, aproximativ 4.300 de carduri";
- tabelul de toleranță din AGENTS.md (0/1/2 greșeli) nu mai corespunde codului (0/1/2/3, după alte praguri);
- README-ul spune „17 domenii".
- Agenții care citesc documentația pornesc de la premise greșite.

### 3.6 Date și platformă - 5,5/10

**D1. Două copii ale aplicației, cu progres separat (gravitate mare).**

| | Artifactul Claude | Aplicația instalată (GitHub Pages) |
|---|---|---|
| Progresul | Sincronizat în contul Claude | Doar pe telefon |
| Fără internet | Nu | Da |
| Instalare pe ecranul telefonului | Nu | Da |
| Limite | 512 fișiere, fără service worker, funcții înghețate | Fără sincronizare |

- **Situația:** Matei trebuie să mute progresul de mână. Dacă pierde telefonul, pierde tot ce n-a exportat.
- **Direcția recomandată:** Workerul Cloudflare din planul 10.2 poate primi și sincronizarea (KV sau D1). Atunci aplicația instalată devine mai bună decât artifactul în toate privințele, iar artifactul poate fi oprit.

**D2. Copia de siguranță depinde de disciplină (gravitate medie).**
- Mementoul lunar e bun.
- Copierea manuală a unui text de sute de KB e însă fragilă (vezi U5).

**D3. Ciprian nu vede progresul din aplicația instalată (gravitate mică).**
- **Reparația ieftină:** un „Raport săptămânal" copiabil, cu minute, carduri, retenție și puncte slabe.

### 3.7 Proces și documentație - 8/10

**Ce e bine:**
- AGENTS.md e un document de predare excelent: complet, precis și cu deciziile datate.
- Fiecare rundă are teste și decizii datate, iar munca trece prin PR-uri.

**Probleme:**
- documentația a rămas în urmă (T8);
- repo-ul nu are licență (T7);
- testele nu rulează automat (T2);
- pe GitHub sunt 13 ramuri, multe deja unite în `main`, care pot fi șterse.

### 3.8 Planul Etapei 3, judecat strict

- **10.1 Aplicația instalată:** e construită.
  - Rămân deschise activarea GitHub Pages și mutarea progresului; nu le-am putut verifica.
  - Lipsa sincronizării (D1) e prețul plătit.
- **10.2 „Domeniu nou" generat cu AI** este cea mai riscantă idee din plan, pentru că intră în conflict cu regulile 2 și 3 ale proiectului („nu inventa fapte", „mai bine fără poză decât cu una greșită").
  - **Problema de fond:** repetiția spațiată e făcută ca să țină informația minte ani de zile, deci o greșeală învățat-o prin repetiție e cel mai greu de scos din memorie.
  - **Eticheta nu ajunge:** un tânăr de 18 ani nu are cum să verifice 100 de carduri despre un subiect nou.
  - **Reproiectarea propusă:**
    1. **Ordinea:** întâi 10.3 („Raportează o eroare"), apoi 10.2.
    2. **JSON garantat:** generarea cu „structured outputs" (`output_config.format` cu schema JSON a cardurilor). JSON-ul invalid dispare, deci reîncercarea „o dată la JSON invalid" devine doar o plasă de siguranță. Validarea (duplicate, număr de carduri, iconiță) rămâne.
    3. **Un al doilea pas de verificare:** cu instrumentul de căutare web al API-ului (`web_search_20260209`, disponibil pentru Sonnet 5.5). Verifică fiecare card și întoarce „ok / corectează / elimină", cu sursa.
    4. **Matei aprobă cardurile, unul câte unul,** înainte să intre în repetiție. Asta e și învățare: e efectul de generare, pe care domeniul „Erori de gândire" îl are chiar ca card.
    5. **Promptul de sistem poate fi „potrivit pentru un elev de liceu"**, nu „pentru un copil".
  - **Costul:**
    - Sonnet 5.5 costă 2 USD pe milionul de tokeni la intrare și 10 USD la ieșire.
    - Haiku 5.5 costă 0,10 USD la intrare și 0,50 USD la ieșire (pentru prompturi de până la 100.000 de tokeni).
    - Un domeniu de 100 de carduri are aproximativ 10.000-20.000 de tokeni la ieșire, deci în jur de 0,10-0,20 USD cu Sonnet 5.5, la care se adaugă pasul de verificare. Estimarea din AGENTS.md rămâne plauzibilă.
  - **Alternativa:** fluxul de azi (Ciprian cere un domeniu într-o sesiune Claude, cu fapte verificate) a produs 5 domenii bune într-o singură zi (8 noiembrie 2026). Generarea în aplicație aduce autonomie lui Matei, nu calitate.
- **10.3 „Raportează o eroare":** ar trebui să fie următorul lucru construit. Costă puțin și protejează calitatea, mai ales înainte de 10.2.
- **10.4 Ghidul pentru Matei:** e foarte bun la 18 ani.
  - Merge mai departe: Matei poate deveni coautor (carduri noi prin PR, reparații din rapoartele lui). Asta e „funcția" cu cel mai mare efect de învățare din tot proiectul, pentru că a crea carduri și cod fixează mai bine decât a le consuma.

---

## 4. Dezbaterea pro și contra, funcție cu funcție

Pentru fiecare funcție apar trei voci:
- **Avocatul** o apără;
- **Procurorul** o atacă;
- **Verdictul** spune ce facem, cu una din etichetele: **PĂSTREAZĂ**, **REPARĂ**, **SCHIMBĂ**, **AMÂNĂ**, **SCOATE**.

### 4.A Funcțiile care există

**4.1 Repetiția spațiată (FSRS)**
- *Avocatul:* E inima aplicației și e implementată corect. E motivul pentru care 30 de minute pe zi se adună în cunoștințe care rămân luni de zile.
- *Procurorul:* E versiunea din 2023, iar benchmarkul arată că FSRS-6 prezice mai bine, mai ales la repetările din aceeași zi pe care aplicația le produce. Nu există nici jurnal de repetări, deci aplicația nu va învăța niciodată memoria lui Matei.
- **Verdict: PĂSTREAZĂ**, cu jurnal de repetări acum și FSRS-6 mai târziu (R15).

**4.2 Notarea în patru trepte (Greșit / Greu / Bine / Ușor)**
- *Avocatul:* FSRS are nevoie de ea. Intervalele scrise pe butoane („1 oră", „4 z") arată consecința fiecărei note.
- *Procurorul:* Nota e autoevaluare, iar XP-ul o face interesată. Și când răspunsul scris e greșit, poți apăsa „Ușor".
- **Verdict: REPARĂ.** Păstrăm cele patru trepte, dar XP-ul nu mai depinde de notă (R2). La un răspuns scris greșit, „Bine" și „Ușor" cer o confirmare.

**4.3 „Greșit" = revine după o oră, cu cel puțin 10 carduri între ele**
- *Avocatul:* Pauza face reamintirea mai grea, deci mai eficientă. Matei a cerut asta explicit: nu voia aceeași greșeală înapoi după 2 minute.
- *Procurorul:* În sesiunea rapidă, un card greșit nu mai e reîncercat deloc în sesiune. O reîncercare la final, după feedback, întărește corectura.
- **Verdict: PĂSTREAZĂ** (e decizia utilizatorului). Doar ca opțiune: în lecțiile lungi, cardurile greșite pot reveni la final.

**4.4 Limita de carduri noi „pe domeniu"**
- *Avocatul:* Îi lasă libertate: poate învăța mult într-un domeniu nou care îl pasionează.
- *Procurorul:* Cu 22 de domenii, „pe domeniu" înseamnă practic fără limită. Simularea arată 80-120 de minute de repetări pe zi după 3 luni la ritmuri de 60-90 de carduri noi pe zi.
- **Verdict: SCHIMBĂ.** Limită globală (implicit 20), cu opțiunea „pe domeniu" ca limită secundară, prognoză globală și avertisment (R1).

**4.5 Răspunsul scris, cu verificare tolerantă**
- *Avocatul:* E cea mai bună funcție tehnică din aplicație. Reamintirea scrisă e mai puternică decât alegerea dintre variante, iar verificatorul e suficient de tolerant ca să nu frustreze.
- *Procurorul:* În modul Învață e opțional, deci se poate sări mereu. Pe telefon, scrisul e lent.
- **Verdict: PĂSTREAZĂ**, cu bonus de XP pentru răspunsul scris corect și nota propusă automat (cu posibilitate de schimbare).

**4.6 Testul cu variante (grilă)**
- *Avocatul:* E rapid, bun ca încălzire. Variantele vin din aceeași subcategorie și din confuziile tale, deci nu sunt evidente.
- *Procurorul:* Recunoașterea nu e reamintire și poți ghici.
- **Verdict: PĂSTREAZĂ** (corect că nu umflă FSRS).

**4.7 Testul cronometrat (60 de secunde)**
- *Avocatul:* E distractiv și dă un record de bătut.
- *Procurorul:* Viteza răsplătește ghicitul, nu gândirea. Studiile despre Kahoot! arată că efectele jocurilor-quiz variază mult, iar unele studii nu găsesc niciun efect.
- **Verdict: PĂSTREAZĂ** ca joc, fără să-l transformăm în centrul aplicației.

**4.8 „Găsește intrusul"**
- *Avocatul:* Antrenează clasificarea, adică harta mentală a domeniului.
- *Procurorul:* Categoria e scrisă pe ecran, deci exercițiul e mai ușor decât pare.
- **Verdict: PĂSTREAZĂ**, cu un „mod greu" în care categoria e ascunsă (U6).

**4.9 „Recunoaște după imagine" (mașini și ceasuri)**
- *Avocatul:*
  - E cea mai potrivită funcție pentru pasiunile lui Matei.
  - Variantele sunt modele ale aceleiași mărci, deci sigla nu ajută.
  - Studiile despre intercalare (Kornell și Bjork, 2008) arată că recunoașterea stilurilor se învață mai bine cu exemple amestecate. Aproape 80% dintre participanți au crezut greșit contrariul.
- *Procurorul:* Afișează marca în loc de model (U2). Multe mărci au prea puține poze ca să intre în test. Pachetele de poze sunt grele.
- **Verdict: REPARĂ** (U2), apoi extinde cu poze noi și cu „Recunoaște stilul" la arhitectură, intercalat.

**4.10 Compară și confuziile tale**
- *Avocatul:* E unic. Nicio aplicație comparată nu are o pagină dedicată perechilor încurcate, cu diferențele evidențiate și un test pe pereche.
- *Procurorul:* E greu de găsit (al treilea buton pe pagina domeniului), iar confuziile apar doar din teste.
- **Verdict: PĂSTREAZĂ** și scoate-l mai în față: „Ai 3 confuzii noi" pe ecranul principal.

**4.11 Hărțile interactive**
- *Avocatul:* Sunt de calitate Seterra, pe telefon, și în plus au râuri, munți și orașe din România.
- *Procurorul:* Lipsește motivul de a reveni: nu există record pe timp și nici „toate țările din Europa până la 100%".
- **Verdict: PĂSTREAZĂ**, plus modul contra cronometru cu recorduri (R18).

**4.12 Lecția de început**
- *Avocatul:* Dă o hartă a domeniului înainte de detalii. Durează 5 minute și se poate sări.
- *Procurorul:* Lipsește la 5 domenii, iar la 18 ani poate părea școlărească.
- **Verdict: PĂSTREAZĂ** și completează pentru cele 5 domenii tehnice (R20).

**4.13 Testul de plasare**
- *Avocatul:* Te scutește de carduri pe care le știi deja.
- *Procurorul:* Un răspuns ghicit la grilă îl marchează „știut" pentru câteva săptămâni, iar subcategorii întregi se pot marca după 2 răspunsuri.
- **Verdict: SCHIMBĂ** (R19).

**4.14 Sesiunea rapidă de 5 minute**
- *Avocatul:* E poarta cea mai ușoară spre obiceiul zilnic. Amestecă domeniile, ceea ce e bine pentru memorie.
- *Procurorul:* Nimic serios.
- **Verdict: PĂSTREAZĂ.**

**4.15 Amestecul între domenii**
- *Avocatul:* E intercalare aplicată corect.
- *Procurorul:* E greu de explicat de ce e mai bun. Ca la Kornell și Bjork, oamenii cred că învață mai bine pe blocuri.
- **Verdict: PĂSTREAZĂ**, cu o frază scurtă care explică de ce merge.

**4.16 Cardul zilei**
- *Avocatul:* E ieftin și stârnește curiozitatea, uneori dintr-un domeniu neînceput.
- *Procurorul:* Pe ecranul principal apare fără întrebare (U3).
- **Verdict: REPARĂ** (R4).

**4.17 XP și niveluri**
- *Avocatul:* Dau un sentiment de progres zilnic.
- *Procurorul:* Răsplătesc nota, nu efortul (Î2). Iar la 18 ani contează mai puțin decât competența vizibilă.
- **Verdict: SCHIMBĂ** (R2) și pune alături competența vizibilă („știi X carduri").

**4.18 Seria și protecțiile**
- *Avocatul:* Funcționează: Matei învață zilnic. Pragul de 10 răspunsuri e rezonabil, iar protecțiile scot presiunea.
- *Procurorul:* Seria poate deveni scopul în locul învățării.
- **Verdict: PĂSTREAZĂ.**

**4.19 Insignele (aproximativ 105)**
- *Avocatul:* Insignele pe domenii (bronz-diamant) sunt obiective pe termen lung.
- *Procurorul:* Sunt prea multe, deci fiecare contează puțin, iar „Diamant 100%" e practic de neatins.
- **Verdict: PĂSTREAZĂ**, dar nu mai adăuga altele. Insignele pe domenii pot sta după o atingere, nu toate pe ecran.

**4.20 Statisticile și prognoza de reținere**
- *Avocatul:* Calendarul, minutele, punctele slabe și „cât îți vei aminti peste 30 de zile" sunt mai bune decât în multe aplicații.
- *Procurorul:* Nu există prognoza globală a repetărilor și nici retenția reală măsurată.
- **Verdict: PĂSTREAZĂ** și completează (R1, R15).

**4.21 Domeniile fixate sus (pin)**
- *Avocatul:* Costă puțin și ajută.
- *Procurorul:* Nimic.
- **Verdict: PĂSTREAZĂ.**

**4.22 Răsfoiește**
- *Avocatul:* E util ca dicționar.
- *Procurorul:* Caută doar într-un domeniu.
- **Verdict: PĂSTREAZĂ**, plus căutare globală (R16).

**4.23 Exportul și importul**
- *Avocatul:* E singura plasă de siguranță în aplicația instalată.
- *Procurorul:* Copierea manuală a unui text uriaș e o plasă cu găuri.
- **Verdict: SCHIMBĂ:** fișier sau partajare, plus import cu „combină" (R6).

**4.24 Sincronizarea în artifactul Claude**
- *Avocatul:* E singura sincronizare care există și e gratuită.
- *Procurorul:* Te ține într-o platformă cu limite: 512 fișiere, fără mod offline, funcții înghețate.
- **Verdict: PĂSTREAZĂ** până când aplicația instalată are sincronizare proprie, apoi oprește artifactul (D4).

**4.25 Aplicația instalată (PWA)**
- *Avocatul:* Merge fără internet, e pe ecranul principal și nu depinde de Claude.
- *Procurorul:* Fără sincronizare și fără notificări, e o aplicație „pe cont propriu".
- **Verdict: PĂSTREAZĂ**, ca aplicație principală, și investește în ea (R21).

**4.26 Designul Morlet, cu aceeași culoare pentru toate domeniile**
- *Avocatul:* E elegant și unitar, și e decizia lui Ciprian.
- *Procurorul:* 22 de plăci identice se citesc greu.
- **Verdict: PĂSTREAZĂ** paleta și adaugă gruparea pe categorii (U1, D3).

**4.27 22 de domenii: lățime sau adâncime?**
- *Avocatul:* Cultura generală înseamnă lățime.
- *Procurorul:* Lățimea a crescut mai repede decât adâncimea: 27% din carduri n-au explicație, iar vocabularul n-are exemple.
- **Verdict: AMÂNĂ domeniile noi** până la R10-R14.

**4.28 Domeniile de pasiune (734 de carduri de mașini și ceasuri, 18% din total)**
- *Avocatul:* Sunt motorul motivației. Învață și lucruri serioase: mecanisme, tehnică auto, istorie industrială, cine deține ce companie.
- *Procurorul:* Faptele despre mărci și grupuri se învechesc repede (C4). Iar cu Bacalaureatul aproape, timpul contează.
- **Verdict: PĂSTREAZĂ** (e scopul ales), cu data de valabilitate pe cardurile sensibile.

**4.29 Setarea „Reamintire zilnică" (nefuncțională)**
- *Avocatul:* Pregătește o funcție viitoare.
- *Procurorul:* O setare care nu face nimic e o mică minciună.
- **Verdict: SCOATE** până există notificări (R5).

### 4.B Ce am putea adăuga

**4.30 Ligi și clasamente (ca la Duolingo)**
- *Avocatul:* Competiția crește angajamentul la mulți utilizatori.
- *Procurorul:* Matei nu are cu cine concura în aplicație, iar clasamentele cu necunoscuți sunt motivație din afară.
- **Verdict: NU.** În schimb, un duel prin link cu tata sau cu un prieten (R23).

**4.31 Vieți sau energie care blochează învățarea (Duolingo, Gizmo)**
- *Avocatul:* Te fac atent.
- *Procurorul:* Pedepsesc exact greșeala din care înveți. La Gizmo, viețile sunt cea mai des întâlnită plângere. La Duolingo, energia a primit critici că limitează practica gratuită.
- **Verdict: NU.**

**4.32 Pronunție (citire cu voce)**
- *Avocatul:* Pentru vocabular, pronunția e jumătate din cuvânt. Vocea telefonului (`speechSynthesis`) merge și fără internet, inclusiv în artifact.
- *Procurorul:* Calitatea vocii diferă de la un telefon la altul.
- **Verdict: DA**, ieftin (R11).

**4.33 Carduri și notițe scrise de Matei**
- *Avocatul:* A genera e mai eficient decât a citi (efectul de generare, „Memorie și învățare" chiar în deck-ul de erori de gândire). Memrise a pornit de la trucurile de memorare scrise de utilizatori.
- *Procurorul:* Conținutul făcut de utilizatori poate avea greșeli.
- **Verdict: DA:**
  - întâi „Notița mea" pe card (R17);
  - apoi carduri proprii, marcate ca ale lui.

**4.34 Tutore AI în aplicație („Explică-mi")**
- *Avocatul:* Ar explica la cerere orice card.
- *Procurorul:* În artifact nu se poate (funcțiile sunt înghețate). La Khan Academy, mulți elevi au abandonat tutorele când acesta refuza să le dea răspunsul.
- **Verdict: AMÂNĂ.** Dacă se face, explicația e la cerere, nu impusă (prin Workerul din R21).

**4.35 „Laboratoare" interactive pentru domeniile de concepte (ca la Brilliant)**
- *Avocatul:* Problema Monty Hall, p-hacking sau un algoritm de sortare se înțeleg făcând, nu memorând o definiție.
- *Procurorul:* Fiecare laborator e cod scris de mână.
- **Verdict: DA, puține și alese:** 2-3, în „Date și statistică" și „Programare" (R20).

**4.36 Conținut pentru Bacalaureat**
- *Avocatul:* Anul acesta contează.
- *Procurorul:* Nu e scopul ales, iar aplicația nu trebuie să devină încă un manual.
- **Verdict: ÎNTREABĂ-L PE MATEI** (D9).

**4.37 Raportul săptămânal pentru Ciprian**
- *Avocatul:* E ieftin (un text copiabil) și dă vizibilitate fără supraveghere.
- *Procurorul:* La 18 ani, Matei poate să nu vrea asta.
- **Verdict: DA, doar dacă Matei e de acord.**

---

## 5. Cele 10 aplicații: pe ce se bazează, ce merge, ce nu

Am ales aplicațiile ca să acopere fiecare idee importantă din învățarea digitală:
- obiceiul zilnic: Duolingo;
- cardurile făcute cu AI: Gizmo;
- repetiția spațiată pură: Anki, Brainscape;
- platformele de carduri: Quizlet;
- trucurile de memorare: Memrise;
- stăpânirea treptată: Khan Academy;
- învățarea prin rezolvare: Brilliant;
- jocul în grup: Kahoot!;
- hărțile: Seterra.

Unde o informație vine doar din surse secundare, am scris asta.

### 5.1 Duolingo

- **Pe ce se bazează:**
  - lecții foarte scurte;
  - gamificare (serie, XP, ligi săptămânale);
  - personalizare cu învățare automată: un model al uitării („half-life regression", publicat în 2016) și un sistem care estimează dificultatea fiecărui exercițiu pentru fiecare utilizator.
- **Ce face diferit:** a transformat învățarea într-un obicei zilnic de câteva minute. În 2025 a înlocuit „inimile" cu „energia" (25 de unități; abonații au energie nelimitată) și a extins aplicația la șah, matematică și muzică.
- **Ce merge:**
  - **creșterea:** la 30 septembrie 2026 avea aproximativ 64,9 milioane de utilizatori activi zilnic (+29% într-un an) și 13,1 milioane de abonați plătitori (+14%);
  - **seria:** datele companiei arată că cine ajunge la o serie de 7 zile are de 2,4 ori mai multe șanse să revină a doua zi, iar un prag mai mic pentru serie a crescut cu peste 40% numărul celor care ajung la 7 zile.
- **Ce nu merge:**
  - Studiile de eficiență sunt în mare parte ale companiei. De exemplu: 5 unități ar echivala cu 4 semestre universitare la citit și ascultat, dar metodologia a fost criticată. Pentru vorbire și pentru memorie pe termen lung, dovezile sunt slabe.
  - Memoriul „AI-first" din aprilie 2025 a stârnit un val de critici.
  - Energia a fost criticată pentru că limitează practica gratuită.
- **Față de OpenMind:**
  - Duolingo e mai bun la obicei: notificări, ligi, misiuni.
  - OpenMind e mai bun la conținut verificat de cultură generală și la reamintirea scrisă.
- **Ce preluăm:** prag mic pentru serie (există deja), reamintiri (R21), progres vizibil.
- **Ce nu preluăm:** energia, ligile.

### 5.2 Gizmo

- **Pe ce se bazează:**
  - AI care transformă notițele, PDF-urile sau videoclipurile în carduri și teste;
  - repetiție spațiată (algoritmul nu e publicat);
  - gamificare: vieți zilnice limitate pentru greșeli, serii, clasamente, provocări între prieteni.
- **Ce face diferit:** elimină munca de a face carduri.
  - Peste 13 milioane de utilizatori în peste 120 de țări.
  - Runda de finanțare de 22 de milioane USD din aprilie 2026, condusă de Shine Capital.
  - Făcută de trei prieteni de la Cambridge.
- **Ce merge:** pornești în câteva secunde de la materialul tău, iar jocul ține utilizatorii activi.
- **Ce nu merge:**
  - Viețile sunt cea mai des întâlnită plângere din recenzii.
  - Nu există un algoritm publicat sau un studiu de eficiență (surse secundare).
  - Cardurile generate depind de calitatea materialului și a AI-ului.
- **Față de OpenMind:** Gizmo e exact ce vrea să devină planul 10.2. Diferența de fond e că OpenMind are conținut verificat, iar Gizmo nu.
- **Ce preluăm:** provocarea între prieteni, generarea doar cu verificare.
- **Ce nu preluăm:** viețile.

### 5.3 Anki

- **Pe ce se bazează:** repetiție spațiată pură, open source.
  - Algoritmul FSRS e disponibil din 2023, ca opțiune; din 2025 Anki folosește FSRS-6, conform surselor secundare.
  - Pachetele sunt făcute de utilizatori sau descărcate de la alții.
- **Ce face diferit:** controlul total, adică algoritmul cel mai bun și personalizarea parametrilor.
  - Pe 2 februarie 2026, creatorul Damien Elmes a anunțat că AnkiHub preia conducerea proiectului, pentru că volumul de muncă devenise de nesusținut. Ulterior s-a precizat că nu sunt planificate schimbări ale modelului de venituri (pe forumul oficial; pagina nu s-a putut deschide din sesiune, am folosit rezumatele).
- **Ce merge:** eficiența maximă pe minut de studiu; comunitatea (de exemplu, pachetele medicale).
- **Ce nu merge:**
  - curba de învățare abruptă și interfața veche;
  - lipsa oricărei motivații în afară de disciplină;
  - datoria de repetări când adaugi prea multe carduri noi, adică exact riscul Î1.
- **Față de OpenMind:**
  - OpenMind are același motor (FSRS, deși mai vechi), plus tot ce lipsește la Anki: conținut gata făcut, verificator tolerant, hărți, comparații, motivație.
  - Anki e mai bun la algoritm și la statistici.
- **Ce preluăm:** jurnalul de repetări, FSRS-6, retenția dorită, prognoza globală (R1, R15).

### 5.4 Quizlet

- **Pe ce se bazează:** seturi de carduri făcute de utilizatori și profesori, cu mai multe moduri de studiu:
  - „Learn" adaptiv, care pornește cu variante și trece la răspuns scris;
  - test;
  - jocul „Match" contra cronometru.
- **Ce face diferit:** biblioteca uriașă și modurile multiple pe același set.
- **Ce merge:** pornești imediat; „Learn" urcă dificultatea treptat; „Match" e distractiv.
- **Ce nu merge:**
  - Conținutul făcut de oricine nu e verificat.
  - Modul „Learn" a fost mutat în mare parte în abonament din 2022. Abonamentul Plus costă în SUA aproximativ 7,99 USD pe lună sau 35,99 USD pe an (surse secundare).
  - Tutorele AI „Q-Chat" a fost oprit în 2025 (mai multe surse secundare; nu am găsit anunțul oficial).
- **Față de OpenMind:**
  - Quizlet e mai bun la urcarea treptată a dificultății.
  - OpenMind e mai bun la verificare și la repetiția pe termen lung.
- **Ce preluăm:** prima întâlnire cu un card nou prin variante (Î6), jocul de potrivire pe orice domeniu.

### 5.5 Brainscape

- **Pe ce se bazează:** „Confidence-Based Repetition".
  - După ce întorci cardul, îți notezi încrederea de la 1 la 5. Notele mici aduc cardul mai repede.
  - Aplicația nu introduce material nou până nu crește încrederea la cel vechi.
  - „Stăpânirea" e media notelor (dacă dai 5 la tot, ai 100%).
- **Ce face diferit:** se bazează pe metacogniție, adică pe judecata ta despre cât știi.
- **Ce merge:** e simplu, iar frâna la material nou protejează de datoria de repetări.
- **Ce nu merge:** dacă autoevaluarea e prea generoasă, „stăpânirea" e falsă. E aceeași problemă ca Î2.
- **Față de OpenMind:** OpenMind are deja notare în patru trepte și un algoritm mai bun. Lecția utilă e frâna.
- **Ce preluăm:** limita de carduri noi care scade automat când repetările restante sunt multe (R1).

### 5.6 Memrise

- **Pe ce se bazează:** la început, pe trucuri de memorare („mems") și pe cursuri făcute de comunitate, plus repetiție spațiată. Azi pune accentul pe videoclipuri cu vorbitori nativi și pe un partener de conversație cu AI (MemBot, din 2023).
- **Ce face diferit:** a pornit de la ideea că o imagine sau o poveste ajută memoria.
- **Ce nu merge, și e lecția principală:**
  - Din 31 martie 2024, cursurile comunității au fost scoase din aplicație, pe un site separat, din motive de cost.
  - Trucurile de memorare ale utilizatorilor fuseseră scoase deja (în 2022, conform surselor secundare).
  - Utilizatorii fideli au reacționat negativ, iar în 2026 compania readuce conținutul utilizatorilor, ca liste de cuvinte.
- **Față de OpenMind:** OpenMind are trucuri de memorare doar la circa 60 de carduri.
- **Ce preluăm:** „Notița mea", adică trucul personal al lui Matei, pe orice card (R17).
- **Ce nu repetăm:** nu luăm înapoi ce utilizatorul a construit.

### 5.7 Khan Academy

- **Pe ce se bazează:** e o organizație nonprofit, gratuită.
  - Învățarea prin stăpânire: treci mai departe când o abilitate e „stăpânită".
  - Exerciții cu feedback imediat.
- **Ce face diferit:**
  - Măsoară doza. Datele companiei arată că 30 de minute pe săptămână se asociază cu progrese cu circa 20% peste așteptări. E un studiu corelațional; compania însăși spune că nu e un experiment controlat.
  - Are tutorele AI Khanmigo, care pune întrebări în loc să dea răspunsuri.
- **Ce merge:** gratuit, structurat, progres vizibil pe abilități.
- **Ce nu merge:**
  - Puțini elevi ating doza recomandată.
  - Când Khanmigo refuza să dea răspunsul și punea întrebări, mulți elevi au încetat să-l folosească (relatat de KQED despre un studiu din Tennessee).
- **Față de OpenMind:** progresul pe subcategorii există deja; lipsește un ritm recomandat clar.
- **Ce preluăm:** „Obiectivul săptămânii" în minute, nu doar zilnic; progresul pe subcategorii pus mai în față.
- **Ce nu preluăm:** un tutore care refuză să răspundă.

### 5.8 Brilliant

- **Pe ce se bazează:** învățare activă prin probleme interactive, în matematică, știință, informatică și date. Manipulezi, încerci, greșești, apoi primești explicația.
- **Ce face diferit:** conceptele se învață făcând, nu citind definiții.
- **Ce merge:** lecții vizuale foarte bine construite, care plac celor care vor să înțeleagă, nu doar să rețină.
- **Ce nu merge:**
  - E un abonament scump. Recenziile pe Trustpilot se plâng des de reînnoiri și rambursări.
  - Unii utilizatori găsesc lecțiile prea simple.
  - Prețurile din surse diferă, deci nu le citez.
- **Față de OpenMind:** cele 5 domenii tehnice ale OpenMind sunt de concepte, iar cardurile singure le servesc prost.
- **Ce preluăm:** 2-3 „laboratoare" mici (R20).

### 5.9 Kahoot!

- **Pe ce se bazează:** quiz-uri live în clasă.
  - Întrebările apar pe un ecran comun, iar fiecare răspunde de pe telefon.
  - Puncte pentru corectitudine și viteză, clasament, muzică.
  - Are și unelte AI care fac quiz-uri din notițe și documente, extinse în 2025 pentru studiul individual.
- **Ce face diferit:** învățarea ca eveniment social.
  - În ianuarie 2024 a fost delistat de la bursa din Oslo, după preluarea de către un consorțiu condus de Goldman Sachs Asset Management.
- **Ce merge:** o analiză a 93 de studii (Wang și Tahir, 2020) găsește efecte pozitive asupra rezultatelor și atmosferei din clasă, dar și studii fără niciun efect.
- **Ce nu merge:** viteza răsplătește reflexul în locul gândirii, iar efectul depinde mult de cum e folosit.
- **Față de OpenMind:** OpenMind e o aplicație de unul singur.
- **Ce preluăm:** duelul (R23).
- **Ce nu preluăm:** scorul pe viteză ca regulă generală.

### 5.10 Seterra

- **Pe ce se bazează:** quiz-uri pe hartă (țări, capitale, steaguri, râuri, lacuri), gratuite pe web, cu scor în procente și timp. Din 2022 face parte din GeoGuessr.
- **Ce face diferit:** sesiuni foarte scurte, pe un set complet („toate țările din Europa"), pe care le repeți până ajungi la 100% și îți bați timpul.
- **Ce merge:** e simplu și focalizat, iar recordul personal te face să revii.
- **Ce nu merge:** nu are repetiție spațiată, deci uiți ce nu repeți.
- **Față de OpenMind:** hărțile OpenMind sunt deja la nivelul Seterra și au în plus repetiția spațiată. Lipsește doar modul contra cronometru.
- **Ce preluăm:** contra cronometru, cu record pe regiune (R18).

### 5.11 Tabelul comparativ

| Aplicația | Nucleul | Repetiție spațiată | Cine face conținutul | AI | Motivația | Preț |
|---|---|---|---|---|---|---|
| **OpenMind** | Carduri + teste + hărți + comparații | FSRS 4.5 | Verificat (Claude + Ciprian), în română | Nu, încă | Serie, XP, insigne | Gratuit, fără reclame |
| Duolingo | Lecții scurte de limbi | Model propriu al uitării | Echipa Duolingo (și AI) | Da | Serie, ligi, energie | Gratuit + abonament |
| Gizmo | Carduri și teste din materialul tău | Da (nepublicat) | AI, din notițele tale | Da, central | Vieți, serii, clasamente | Gratuit + abonament |
| Anki | Repetiție spațiată pură | FSRS-6 | Tu sau comunitatea | Nu, în aplicația de bază | Doar disciplina | Gratuit (iOS plătit) |
| Quizlet | Seturi de carduri, mai multe moduri | Neclar (Learn e pe termen scurt) | Utilizatorii | Da | Jocuri | Gratuit + abonament |
| Brainscape | Încredere 1-5 | Propriu (relativ) | Utilizatorii | Neverificat | Procent de stăpânire | Gratuit + abonament (neverificat) |
| Memrise | Limbi, video, conversație AI | Da | Echipa (comunitatea scoasă) | Da (MemBot) | Neverificat | Gratuit + abonament (neverificat) |
| Khan Academy | Stăpânire pe abilități | Nu, în sensul clasic | Echipa nonprofit | Da (Khanmigo) | Progres pe abilități | Gratuit (Khanmigo separat) |
| Brilliant | Probleme interactive | Nu | Echipa | Neverificat | Progres (neverificat) | Abonament |
| Kahoot! | Quiz live în grup | Nu | Profesori, utilizatori, AI | Da | Clasament, viteză | Gratuit + abonament |
| Seterra | Quiz pe hartă | Nu | Echipa | Nu | Procent + timp | Gratuit pe web |

### 5.12 Ce ne învață cele 10

1. **Ce funcționează:** testarea, repetiția și obiceiul, puse împreună. Aplicațiile care rezistă au cel puțin două din trei. OpenMind le are pe toate trei, doar că obiceiul nu are încă reamintiri.
2. **Ce strică încrederea:**
   - paywall-ul pus peste ce era gratuit (Quizlet);
   - conținutul utilizatorilor luat înapoi (Memrise);
   - pedeapsa pentru greșeli (vieți, energie);
   - AI-ul fără verificare.
   OpenMind nu are niciuna dintre ele. Planul 10.2 ar putea-o aduce pe ultima.
3. **Gamificarea ajută puțin și doar când e legată de învățarea reală.** XP-ul pe autoevaluare (Î2) e exact tipul de gamificare care nu e legată de învățare.
4. **Poziția unică a OpenMind:**
   - conținut verificat, în română, pe pasiunile utilizatorului;
   - verificator tolerant;
   - comparații;
   - hărți;
   - fără reclame și fără abonament.
   Nicio aplicație din listă nu are combinația asta.
5. **Golurile reale față de cele mai bune:**
   - reamintirile (Duolingo);
   - sincronizarea și copia de siguranță (toate);
   - pronunția (Memrise, Duolingo);
   - cardurile proprii (Anki, Quizlet, Gizmo);
   - urcarea treptată a dificultății (Quizlet);
   - învățarea prin rezolvare la concepte (Brilliant).

---

## 6. Ce reparăm și ce adăugăm, în ordine

Efort: **S** = câteva ore de agent, **M** = 1-2 zile, **L** = mai mult. Fiecare rând spune și cum verifică Ciprian pe telefon după ce e făcut.

### 6.1 Acum: reparații mici, cu efect mare

| # | Ce | De ce | Efort | Cum verifici pe telefon |
|---|---|---|---|---|
| R1 | Limită globală de carduri noi pe zi (implicit 20), prognoză globală pe 7 zile, avertisment când repetările depășesc obiectivul zilnic | Î1 | S-M | Setări: noua limită; Statistici: prognoza; după 20 de carduri noi, „Învață" nu mai adaugă altele |
| R2 | XP egal pe card, indiferent de notă; bonus pentru răspuns scris corect; confirmare la „Bine" și „Ușor" după un răspuns scris greșit | Î2 | S | Învață 5 carduri cu „Ușor" și 5 cu „Greșit": XP identic |
| R3 | Testul cu imagine afișează modelul ca răspuns principal | U2 | S | Mașini → Testează → Recunoaște după imagine |
| R4 | Cardul zilei, cu întrebarea pe placă | U3 | S | Ecranul principal |
| R5 | Scoatem „Reamintire zilnică" până există notificări | U4 | S | Setări |
| R6 | Export ca fișier sau prin partajare (Android) în aplicația instalată; import cu „combină" | U5, D2 | S-M | Setări → Exportă: apare fereastra de partajare |
| R7 | Reparații mărunte: textul insignei, cod mort, sedila, liniuțele lungi, data conținutului, README și AGENTS.md la zi | C6, U8, T6, T8 | S | Setări → Despre conținut |
| R8 | „Raportează o eroare" (planul 10.3) | Calitate, înainte de 10.2 | M | Pe spatele unui card: butonul; Setări → Rapoartele mele |
| R9 | Testele rulează automat la fiecare PR (GitHub Actions) | T2 | S | Pe GitHub, la PR apare bifa verde |

### 6.2 Runda următoare: adâncime înaintea lățimii

| # | Ce | De ce | Efort |
|---|---|---|---|
| R10 | Explicații pentru cele 1.110 carduri fără `d`; întâi propoziții-exemplu la vocabular, apoi exemple la erori de gândire și finanțe | C1 | M (pe domenii) |
| R11 | Pronunție în engleză (`speechSynthesis`) la vocabular | 4.32 | S |
| R12 | Carduri inverse: vocabular român → englez, capitală → țară | Î5 | M |
| R13 | Psihologie reechilibrată: DISC redus și încadrat critic, Big Five extins | C2 | M |
| R14 | Cardurile model → marcă, cu poza pe față | C3 | S-M |
| R15 | Jurnal de repetări, apoi FSRS-6 și retenția dorită în Setări | Î3 | M |
| R16 | Ecranul principal grupat pe categorii, plus căutare globală | U1, 4.22 | M |
| R17 | „Notița mea" (trucul personal) pe orice card | 4.33, Memrise | S |
| R18 | Hartă contra cronometru, cu record pe regiune | 4.11, Seterra | M |
| R19 | Test de plasare mai strict | Î4 | S |
| R20 | Lecții de început pentru cele 5 domenii tehnice; 2-3 laboratoare interactive (Monty Hall, p-hacking, sortare) | C5, Brilliant | M |

### 6.3 Mai târziu: platformă

| # | Ce | De ce | Efort |
|---|---|---|---|
| R21 | Un Worker Cloudflare comun: sincronizare pentru aplicația instalată, notificări, raport săptămânal (cu acordul lui Matei) | D1, M3, D3 | L |
| R22 | „Domeniu nou" reproiectat: generare cu schemă JSON, verificare cu căutare web, aprobare card cu card de către Matei | 3.8 | L |
| R23 | Duel prin link (aceleași întrebări, scoruri comparate), fără server | 4.30 | M |
| R24 | Font local, poze ca fișiere separate în aplicația instalată, CSP | T3, T4, T5 | M |
| R25 | `app.js` împărțit în module; Matei coautor prin PR-uri | T1, 10.4 | L |

### 6.4 Ce NU facem, și de ce

- **Vieți sau energie:** pedepsesc greșeala, iar la Gizmo și Duolingo sunt principala sursă de plângeri.
- **Ligi cu necunoscuți:** nu există comunitate, iar motivația ar veni din afară.
- **Reclame sau abonament:** proiectul e personal.
- **Generare AI fără verificare și fără aprobare:** contrazice regula 2.
- **Domenii noi înainte de R10-R14:** lățimea a depășit deja adâncimea.
- **Notificări insistente sau care induc vinovăție:** obiceiul trebuie să fie al lui Matei, nu al aplicației.
- **Un tutore AI care refuză să răspundă:** lecția Khanmigo.

---

## 7. Decizii pentru Ciprian

Conform regulii 1 din AGENTS.md, înainte de orice implementare:

| # | Întrebare | Variante | Recomandarea mea |
|---|---|---|---|
| D1 | Câte carduri noi pe zi, în total? | 15 / 20 / 25 / 30 | **20**, cu ajustare automată în jos când repetările restante sunt multe |
| D2 | Cum se dă XP-ul? | Egal pe card / doar pe răspunsuri verificate / rămâne cum e | **Egal pe card, plus bonus** pentru răspunsul scris corect |
| D3 | Ecranul principal | Grupat pe categorii / listă compactă / rămâne | **Grupat pe categorii**, cu aceleași culori Morlet |
| D4 | Viitorul artifactului Claude | Păstrat până la sincronizarea aplicației instalate / oprit acum | **Păstrat până la R21**, apoi oprit |
| D5 | Licența repo-ului | MIT pentru cod + CC BY-SA 4.0 pentru carduri / repo privat / fără licență | **MIT + CC BY-SA 4.0**; pozele își păstrează licențele din CREDITS.md |
| D6 | Domeniul de psihologie | DISC redus la aproximativ 15 carduri, Big Five extins / rămâne | **Reducere și încadrare critică** |
| D7 | Ordinea Etapei 3 | 10.3 → 10.4 → sincronizare → 10.2 reproiectat / ordinea veche | **Ordinea nouă** |
| D8 | Citesc progresul real al lui Matei (din baza artifactului), ca să calibrez limita de carduri și să măsor retenția reală? | Da, cu acordul lui Matei / Nu | **Da, doar dacă Matei e de acord** |
| D9 | Un domeniu opțional pentru Bacalaureat? | Da (literatură română) / Nu | **Întrebați-l pe Matei**; e în afara scopului ales |

---

## 8. Surse

### Despre aplicație (din acest repo)
- Codul (`app.js`, `index.html`, `sw.js`), datele (`data/`) și testele (`tools/test/`), la commitul `ee9bc06`.
- Simularea de încărcare: codul FSRS din `app.js`, rulat pe 180 de zile cu ipotezele din Î1.

### Știința învățării
- Dunlosky, J. și colaboratorii (2013). *Improving Students' Learning With Effective Learning Techniques.* Psychological Science in the Public Interest, 14(1).
- Roediger, H. L. și Karpicke, J. D. (2006). *Test-Enhanced Learning.* Psychological Science, 17(3).
- Rowland, C. A. (2014), meta-analiză a efectului testării, Psychological Bulletin: [rezumat și PDF](https://courseware.epfl.ch/assets/courseware/v1/fdde2f0aa590bf3b1324077a6bf1540c/asset-v1%3AEPFL%2BDEMO%2B2020%2Btype%40asset%2Bblock/Rowland2014-meta-analysis.pdf)
- Adesope, O., Trevisan, D. și Sundararajan, N. (2017). *Rethinking the Use of Tests: A Meta-Analysis of Practice Testing:* [Review of Educational Research](https://journals.sagepub.com/doi/10.1177/1475725717695149), [rezumat WSU](https://education.wsu.edu/documents/2018/01/rethinking-use-tests.pdf/)
- Cepeda, N. J. și colaboratorii (2006). *Distributed Practice in Verbal Recall Tasks.* Psychological Bulletin, 132(3).
- Kornell, N. și Bjork, R. A. (2008). *Learning Concepts and Categories: Is Spacing the „Enemy of Induction"?:* [PDF, Bjork Lab](https://bjorklab.psych.ucla.edu/wp-content/uploads/sites/13/2016/07/Kornell_Bjork_2008_PsychScience.pdf)
- Sailer, M. și Homner, L. (2020). *The Gamification of Learning: a Meta-analysis:* [Educational Psychology Review](https://link.springer.com/article/10.1007/s10648-019-09498-w), [repository Augsburg](https://opus.bibliothek.uni-augsburg.de/opus4/frontdoor/index/index/docId/109056)
- Deci, E. L., Koestner, R. și Ryan, R. M. (1999). *A Meta-Analytic Review of Experiments Examining the Effects of Extrinsic Rewards on Intrinsic Motivation.* Psychological Bulletin, 125(6).
- Benchmarkul algoritmilor de repetiție: [open-spaced-repetition/srs-benchmark](https://github.com/open-spaced-repetition/srs-benchmark), [Expertium, explicații](https://expertium.github.io/Benchmark.html)

### Duolingo
- Rezultatele T3 2026: [SEC, 10-Q](https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069692/duol-20260930.htm), [SEC, scrisoarea către acționari](https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069474/q3fy26duolingo9-30x26share.htm)
- Seria: [How the Duolingo streak builds habit](https://blog.duolingo.com/how-duolingo-streak-builds-habit), [Improving the streak](https://blog.duolingo.com/improving-the-streak), [How streaks keep learners committed](https://making.duolingo.com/how-streaks-keep-duolingo-learners-committed-to-their-language-goals)
- Eficiența și critica ei: [Duolingo efficacy studies](https://blog.duolingo.com/results-duolingo-efficacy-studies), [recenzie metodologică, CALL-EJ](https://callej.org/index.php/journal/article/download/419/347/1013)
- Energie și „AI-first": [Nuclear Monster, energie](https://nuclearmonster.com/2025/05/duolingo-switches-from-hearts-to-energy-adds-chess), [TechRepublic, reacția la memoriu](https://www.techrepublic.com/de/article/news-duolingo-ai-strategy-backlash/)

### Gizmo
- [TechCrunch, aprilie 2026](https://techcrunch.com/2026/04/15/ai-learning-app-gizmo-levels-up-with-13m-users-and-a-22m-investment/) (citit prin rezumatul căutării), [Series A Stories](https://seriesastories.substack.com/p/three-cambridge-friends-built-a-flashcard), [recenzie Techpoint](https://techpoint.africa/guide/gizmo-ai-review/), [recenzie Tools for Humans](https://www.toolsforhumans.ai/ai-tools/gizmo)

### Anki
- [Anunțul „Anki's Growing Up", forumul Anki](https://forums.ankiweb.net/t/ankis-growing-up/68610) (citit prin rezumatul căutării), [Byteiota](https://byteiota.com/anki-transferred-to-ankihub-open-source-at-risk/), [LavX News](https://news.lavx.hu/article/anki-s-founding-developer-transitions-stewardship-to-ankihub-after-19-years)

### Quizlet
- [AI Tools Atlas, prețuri și funcții](https://aitoolsatlas.ai/tools/quizlet-ai/pricing), [Quizgecko, Q-Chat oprit](https://quizgecko.com/de/blog/best-q-chat-alternative) (surse secundare)

### Brainscape
- [Confidence-Based Repetition](https://www.brainscape.com/academy/confidence-based-repetition-definition/), [centrul de ajutor Brainscape](https://brainscape.zendesk.com/hc/en-us/articles/17773783760141-Everything-you-need-to-know-to-study-effectively-in-Brainscape), [Wikipedia](https://en.wikipedia.org/wiki/Brainscape)

### Memrise
- [Ajutor Memrise, cursurile comunității](https://memrise.zendesk.com/hc/en-us/articles/20218164673681), [Memrise, community courses](https://explore.memrise.com/community-courses), [Wikipedia](https://en.wikipedia.org/wiki/Memrise)

### Khan Academy
- [Efficacy results, noiembrie 2024](https://blog.khanacademy.org/?p=18194), [Multiple studies show Khan Academy drives learning gains](https://blog.khanacademy.org/multiple-studies-show-khan-academy-drives-learning-gains-evidence-for-our-platforms-effectiveness), [KQED MindShift despre Khanmigo](https://www.kqed.org/mindshift/66662/students-didnt-get-answers-from-khanmigo-they-didnt-want-its-questions-either)

### Brilliant
- [Nibble, Is Brilliant worth it](https://nibble-app.com/blog/is-brilliant-worth-it), [Trustpilot](https://uk.trustpilot.com/review/brilliant.org?page=2)

### Kahoot!
- [Goldman Sachs Asset Management, delistarea](https://am.gs.com/en-int/advisors/news/press-release/2024/kahoot-delisted-from-oslo-bors-following-successful-acquisition-led-by-goldman-sachs-asset-management), [Kahoot!, unelte AI 2025](https://kahoot.com/blog/2025/09/19/new-ai-self-study-features/), [Wang și Tahir (2020), PDF](https://research.gold.ac.uk/id/eprint/39435/1/1-s2.0-S0360131520300208-main.pdf)

### Seterra
- [Wikipedia, GeoGuessr](https://en.wikipedia.org/wiki/GeoGuessr), [Seterra](https://www.seterra.net)

### Verificări de conținut
- Guineea Ecuatorială: [Africanews, 5 ianuarie 2026](https://www.africanews.com/2026/01/05/equatorial-guinea-relocates-capital/), [ArchDaily](https://www.archdaily.com/1037773/equatorial-guinea-relocates-its-capital-from-malabo-to-ciudad-de-la-paz-on-central-africas-mainland)
- Thomas Erikson și DISC: [Wikipedia](https://en.wikipedia.org/wiki/Thomas_Erikson), [ECSO, premiile scepticilor suedezi 2018](https://www.ecso.org/?p=574), [SVT](https://www.svt.se/kultur/arets-forvillare-om-kritiken-psykologi-ingen-exakt-vetenskap)

### API-ul Claude (pentru planul 10.2)
- Prețurile și funcțiile (structured outputs, căutare web, Batch) sunt din documentația de referință a API-ului Claude, actualizată la 3 noiembrie 2026.
- Prețurile se schimbă; înainte de implementare, verificați pagina oficială de prețuri.

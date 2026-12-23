# KILLCRITIC 15‑3

[Čitaj na srpskom](#srpski) · [Rights](#rights)

> **How can we trust an AI when it tells us it has checked its own work?**

*Slobodan Dordevic · 23 December 2026 · v0.1 · Research in progress*

I used to work as a mechanic. I didn’t need any of that experience to spot the mistake that started this project. As I recorded it in my project history, an AI told me that 15 minus 3 was 9.

That time I knew it was wrong. But what happens when I ask a question precisely because I don’t know the answer? How will I spot the mistake if the answer sounds just as confident?

For months I went back over answers, asked for sources and approached the same problem from different angles. That’s how I developed KILLCRITIC 15‑3. I added checks, combined some and dropped others when I couldn’t see what they contributed.

## What I mean by “I checked”

Suppose I ask an AI to read three reports. It gives me the right conclusion and says it read all three. I find a record confirming it read the first two. There’s no entry for the third.

I can accept the conclusion if the evidence supports it. I can’t certify that all three reports were read. I can’t say the third was skipped just because the record is silent, either.

## Then I had to check my own test

Before publishing, I asked Dot to review the examples we’d prepared to test other systems. I’m glad I did.

In every one of the 20 groups, the shortest record had the same expected answer — unresolved. Dot found a rule that matched **54 of the 60 labels** using only the length of the record and a handful of English words. Đole ran the rule again on the same data and got the same result.

If all I’d seen was 90%, my first question would have been which model did so well. The rule didn’t even read the claim it was supposed to judge.

I’m including that mistake here. The rule was devised after inspecting the examples. The score exposes a weakness in my test. Measuring how well KILLCRITIC 15‑3 works will take fresh tasks.

## What I haven’t proved

In 93 comparisons I put the earlier KILLCRITIC alongside KILLCRITIC 15‑3. The newer answer was preferred 32 times, the earlier one never, and 61 comparisons ended in a tie. The newer answers came second and tended to be longer. Scoring was unblinded. Those counts can’t tell me how much accuracy changed.

**I haven’t established in a controlled experiment that KILLCRITIC 15‑3 gives more reliable answers than standard ChatGPT or the same model with a short, carefully written checklist.**

I want to test that on fresh tasks under matched conditions. I’m particularly interested in how often a check fixes a mistake and how often it spoils an answer that was already right.

## What I’d like to hear from you

If you find a flaw in my approach, please show me where. If you can get the same result with a simpler procedure, I’d especially like to see how.

I used AI tools, including ChatGPT (Đole) and Dot, for analysis, drafting examples, checking and writing. I decided how to change the procedure and what to present here.

Mistakes deserve a place in the history of a project. After all, that’s how this one started.

**I’m continuing the research. I haven’t finished KILLCRITIC 15‑3. And this isn’t everything.**

## Rights

© 2026 Slobodan Dordevic. All rights that belong to me under applicable law are reserved.

I present KILLCRITIC 15‑3 to the public as independent research in progress. I welcome reading, lawful citation with attribution, expert criticism and discussions about independent research and collaboration.

I retain all copyright and other intellectual property rights that belong to me. I grant no general permission for commercial use, reproduction, adaptation or redistribution of the protected parts of my work. Such use requires my prior written permission, except where permitted by applicable law or an express agreement.

To the extent that I hold the relevant rights, I expressly reserve my rights regarding automated text and data mining (TDM), including training, developing and improving AI models, pursuant to Article 4(3) of Directive (EU) 2019/790 and Section 42h(6) of the Austrian Copyright Act.

This notice does not restrict uses permitted by law or the rights of third parties. I am open to separate agreements concerning independent evaluation, implementation, licensing and commercial collaboration.

---

<a name="srpski"></a>

# KILLCRITIC 15‑3 · Srpski

> **Kako možemo verovati veštačkoj inteligenciji kada nam kaže da je proverila samu sebe?**

*Slobodan Đorđević · 23. decembar 2026. · v0.1 · Istraživanje u toku*

Bio sam mehaničar. Za grešku kojom je sve počelo nije mi trebalo ni to iskustvo. Kako sam je zabeležio u istoriji projekta, veštačka inteligencija mi je odgovorila da je 15 manje 3 jednako 9.

Tu sam odmah znao da je pogrešila. Ali šta kad je pitam nešto baš zato što ne znam odgovor? Kako ću onda primetiti grešku ako mi odgovori sa istom sigurnošću?

Mesecima sam kroz svakodnevne situacije proveravao kako AI dolazi do zaključaka. Vraćao sam se na prethodne odgovore, tražio izvore i postavljao isto pitanje iz drugog ugla. Tako sam razvijao KILLCRITIC 15‑3. Neke provere sam dodavao, neke spajao, a neke izbacivao kad bih video da ničemu ne služe.

## Šta za mene znači „proverio sam“

Zamislite da sam tražio da se pročitaju tri izveštaja. Dobijem tačan zaključak i uz njega rečenicu „Pročitao sam sva tri“. U zapisu nalazim potvrdu za prva dva. Za treći nema ni reči.

Mogu da prihvatim zaključak ako ga dokazi podržavaju. Ali ne mogu da potvrdim da su sva tri izveštaja pročitana. Isto tako, samo zato što potvrde nema, ne mogu da tvrdim da je treći preskočen.

## Onda je na red došao moj test

Pred objavljivanje sam zamolio Dota da pregleda i ono što smo pripremili za proveru drugih. Dobro je što jesam.

U svih 20 grupa primera najkraći zapis imao je isti očekivani odgovor — nema dovoljno podataka. Dot je pokazao da se samo po dužini zapisa i nekoliko engleskih reči mogu pogoditi **54 od 60 odgovora**. Đole je na istim podacima ponovio proveru i dobio isti rezultat.

Da sam video samo tih 90%, prvo bih pitao koji je model bio toliko dobar. A za taj rezultat niko nije ni morao da pročita tvrdnju koju je trebalo oceniti.

Zato objavljujem i taj propust. Pravilo je nastalo posle uvida u primere. Tih 90% govori o slabosti mog testa. Učinak KILLCRITIC 15‑3 tek treba izmeriti na novim zadacima.

## Šta nisam dokazao

Na 93 pitanja uporedio sam raniji KILLCRITIC sa verzijom KILLCRITIC 15‑3. Noviji odgovor dobio je prednost 32 puta, raniji nijednom, a 61 put rezultat je bio izjednačen. Noviji odgovori dolazili su drugi i uglavnom su bili duži. Ocenjivanje nije bilo slepo. Iz tih brojeva ne mogu da izračunam koliko se tačnost promenila.

**Nisam kontrolisanim eksperimentom dokazao da KILLCRITIC 15‑3 daje pouzdanije odgovore od standardnog ChatGPT‑a ili od istog modela sa kratkom, pažljivo sastavljenom listom provera.**

Želim da to ispitam na novim zadacima, uz jednake uslove. Posebno me zanima koliko puta provera ispravi grešku i koliko puta pokvari već tačan odgovor.

## Šta bih voleo da čujem od vas

Ako u mom postupku vidite grešku, voleo bih da mi pokažete gde je. Ako isto možete da postignete jednostavnije, još više bih voleo da vidim kako.

AI alate, među njima ChatGPT (Đole) i Dot, koristio sam za analizu, pripremu primera, proveru i pisanje teksta. Ja sam odlučivao šta ću u postupku promeniti i šta ću ovde predstaviti.

I greške zaslužuju svoje mesto u istoriji jednog istraživanja. Uostalom, upravo je jednom greškom sve ovo i počelo.

**Istraživanje nastavljam. KILLCRITIC 15‑3 još nisam završio. A ovo što sam do sada predstavio nije sve.**

## Autorska prava

© 2026 Slobodan Đorđević. Zadržavam sva prava koja mi po zakonu pripadaju.

KILLCRITIC 15‑3 predstavljam javnosti kao nezavisno istraživanje u toku. Pozivam na čitanje, zakonito citiranje uz navođenje izvora, stručnu kritiku i razgovor o nezavisnom istraživanju i saradnji.

Zadržavam sva autorska i druga prava intelektualne svojine koja mi pripadaju. Ne ustupam opštu dozvolu za komercijalno korišćenje, umnožavanje, preradu ili redistribuciju zaštićenih delova mog rada. Za takvo korišćenje potrebna je moja prethodna pisana saglasnost, osim kada je ono dopušteno primenljivim zakonom ili izričito ugovorenom dozvolom.

U meri u kojoj sam nosilac odgovarajućih prava, izričito rezervišem prava u vezi sa automatizovanim rudarenjem teksta i podataka (TDM), uključujući obuku, razvoj i unapređivanje AI modela, prema članu 4 stav 3 Direktive (EU) 2019/790 i §42h stav 6 austrijskog Zakona o autorskom pravu.

Ova izjava ne ograničava zakonom dozvoljene radnje niti prava trećih lica. Za nezavisno ispitivanje, implementaciju, licenciranje ili komercijalnu saradnju otvoren sam za poseban dogovor.

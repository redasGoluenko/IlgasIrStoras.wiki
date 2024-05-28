# Ilgas ir Storas

***

# Komandos nariai

Projekto autoriai yra Kauno Technologijos Universiteto, Programų sistemų, IFF-2/4 grupės studentai: Redas Goluenko, Justinas Lisauskas, Paulius Petruškevičius, Maja Vincevičiūtė.

# Techninė užduotis
Projektas sukurtas naudojant "Unity" kūrimo aplinką ir C# programavimo kalba. Projekto valdymui, komandos darbui naudota "Jira", bendravimui "Discord".

Pagrindinis projekto techninis reikalavimas - sukurti pilnai funkcionuojantį vieno asmens žaidimą, kuris būtų sukurtas pagal mūsų vizija.
Pagrindinės įgyvendintos techninės užduotys:

* Meniu su punktais: Start, Exit;
* Pradėti žaidimą pašovus Start mygtuką;
* Pasikeistų scena naujame lygyje;
* Priešai atsirastų šalia kiaušinių puodų;
* Žaidėjas galėtų šaudyti;
* Būtų implementuoti Powerup'ai;
* Priešai atakuotų žaidėja;
* Žaidimas turėtų paskutinį lygi, su sunkiausiai įveikiamu priešu, ir pergalės ekraną;
* Žaidimas turėtų būti įveikiamas, bet ir sunkus;

Pilnas ir išsamus techninių užduočių sąrašas(backlog) [čia](https://github.com/redasGoluenko/IlgasIrStoras/wiki/Backlog)

# Architekūra

Atidarius programą yra paleidžiama "PlayerController" klasė, ši klasė leidžia žaidėjui kontroliuoti tanką ir atlikti visokius veiksmus. Šovus į "Play" mygtuką, yra inicijuojama "SceneControl" klasė, kuri perjungia scenas, žaidėjui atlikus tam tikrus veiksmus. "AudioManager" - reguliuoja garsą. Prasidėjus pirmajam lygiui, pradeda veikti daug skirtingų klasių:
"Enemy" klasė - leidžia priešui vytis ir šaudyti į žaidėją. Ji skaičiuoja optimaliausią kelią tarp žaidėjo ir priešo, nustato kada priešas gali šaudyti ir kada jis miršta.
"Enemy Spawner" klasė - yra atsakinga už tai, kad priešai atsirastų.
"Healthbar" klasė - judina gyvybių indikatorių, pagal tai kiek gyvybių turi žaidėjas.
"Follow mouse" - padaro, kad taikinys sektų pelę.
"DamageUI" - spalvina priešus raudonai, kai jie sužeisti.
"weapon" - klasė atsakinga už kulkų veikimą, greitį.
"bullet" - klasė atsakinga už kulkų atsimušimą nuo objektų ir visas kitas savybes
"DeathText" - į ekraną išveda tekstą kai žaidėjas pralaimi.

"BossHealthBar" - klasė atsakinga už bosų gyvybių indikatorius ir jų veikimą.
"Nuke" - klasė atsakinga už pirmo boso mėlynas kulkas (padaro, kad bosas įgautų labai daug greičio kai jo mėlyna kulka yra sunaikinta)
"powerup" - klasė priskiria žaidėjui vieną iš daugeliu patobulinimų, kai yra paliečiamos dėžės.
"ShootOrb" - klasė atsakinga už violetinius rutulius (žaidimo objektas, kuris gydo žaidėją)

# Testavimas



# Naudotojo dokumentacija

1. Nukeliaukite į puslapį: https://ridorian.itch.io/ilgasirstoras
2. Išjunkite programos garsą, nes išprotėsite
3. Paspauskite “Run Game”
4. Žaidimas prasidės:

Pamatysite Žaidimo pagrindinį meniu:

![image](https://github.com/redasGoluenko/IlgasIrStoras/assets/162721607/183fcba2-96bd-4398-9dbd-ece183ae70af)

Šiame meniu parašyta:

Žaidimo pavadinimas.
Dešinėje, trumpai aprašytos kontrolės:

judėti galima su WASD klavišais, taikytis su pele, šaudyti su kairiuoju pelės mygtuku ir pagreitėti paspaudus SpaceBar.

Settings mygtukas yra dėl grožio :)
Užlipus ant vėliavų žaidimas bus išjungtas(crashins).
Pašovus Play mygtuką, prasidės pirmas lygis.

Pirmas lygis:

![image](https://github.com/redasGoluenko/IlgasIrStoras/assets/162721607/451aea00-dec7-4d60-9abb-e4ae0feeca99)

Šiame lygyje žaidėjas pamatys nemažai naujų objektų:

dėžė - tai powerup'as, į kurį reikia atsimušti (kurių yra daug, siūlome pažaisti ir patys visus pamatyti)

puodas su kiaušiniais - tai priešų spawneris, iš kurio atsiranda po priešą kas 10 sekundžių

kiaušinis - priešas, kuris šaudo ir vejasi žaidėją

kiaušinių dėžė - objektas, kurį reikia pasiekti, kad žaidėjas įveiktų lygį

Antras lygis:

![image](https://github.com/redasGoluenko/IlgasIrStoras/assets/162721607/7520b204-fa91-458d-b70c-0eca90027485)

Šis lygis yra sunkesnė pirmo lygio versija, nėra daugiau ko ir pridurti.

Trečias lygis:

![image](https://github.com/redasGoluenko/IlgasIrStoras/assets/162721607/b815d68b-6f52-4ec4-944b-fad06976793c)

Kai prasideda šis lygis, žaidėjas iš karto pradeda prarasti gyvybes, savaime suprantama - jeigu jos pasieks 0, žaidimas bus pralaimėtas.

Šiame lygyje matosi 8 violetiniai rutuliai, kai tie rutuliai yra pašauti, jie žaidėjui gražina dalį prarastų gyvybių. Juos palietęs žaidėjas pralaimės.

Pašovus visus aštuonis rutulius, atsiras pirmas žaidimo bosas — Ilgas

![image](https://github.com/redasGoluenko/IlgasIrStoras/assets/162721607/8cfcf6f3-8827-42e0-8333-c34eda1599c1)

Šis bosas turi daugiau gyvybių negu įprastas priešas.

Žaidėjas taip pat nenustoja prarasdinėti savo gyvybių bosui atsiradus.

Bosas šaudo dvi skirtingas kulkas - violetinę, kuri veikia taip pat kaip anksčiau nurodyta. Ir mėlyna - jos negalima nei paliesti nei pašauti.

Įveikus bosą, prasidės paskutinis žaidimo lygis:

![image](https://github.com/redasGoluenko/IlgasIrStoras/assets/162721607/deae6a3a-c5fa-47cd-851e-41c37f4418fc)

Šis lygis tiap pat turi bosą, tačiau jis visai kitoks. 

Lygio tikslas - pasiketi Kiaušinių dėžę kuo greičiau, jeigu nespėji, ateina STORAS ir nuskina žaidėją iš vaizdo:

![image](https://github.com/redasGoluenko/IlgasIrStoras/assets/162721607/62567d6d-48e1-4bbc-b401-435aec4047a1)

Jeigu žaidėjas pasiekia finišą laiku, žaidimas yra laimimas:

![image](https://github.com/redasGoluenko/IlgasIrStoras/assets/162721607/38a95c00-1949-4966-9ad4-7be2c9b1514e)

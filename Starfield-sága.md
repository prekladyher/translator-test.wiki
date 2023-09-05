# Jak vypadala tvorba DeepL překladu

## Pátek 00:00 

Je půlnoc a já vím, že mě rozhodně dnes nečeká spánek. Ve dvě ráno totiž vychází Starfield a já chci co nejdříve vydat strojový překlad.
Primární motivací je ukázat, že to není složité a sekundární je sebrat jiným týmům možnost bít se v hruď, jak jsou oni dobří a my dinosauři, kterým ujel vlak :).


## Pátek 01:00

Čekání je dlouhé... hru jsem si koupil na Steamu už před několika měsíci. Věděl jsem, co budu dneska dělat. Bohužel jsem nevěděl,
že si mezitím koupím nový počítač, ke kterému dostanu Premium edici jako bonus. Takže mám hru dvakrát... no nic, dostane to později
nějaký člen překladatelského týmu.


## Pátek 02:00

Jsou dvě hodiny a Steam začal dekryptovat dopředu stažené soubory... snad to nebude trvat dlouho. Zapínám nahrávání obrazovky.

![image](https://github.com/prekladyher/translator-test/assets/2012726/9a363627-dabd-4d9c-9c14-d3de54b17493)


## Pátek 02:10

Všechno nainstalováno, tlačítko "PLAY" na Steamu chybí! Chvilka paniky... restart Steamu nepomáhá... snad to půjde spustit napřímo přes `Starfield.exe`.

Před spuštěním ještě kontroluji záznamy ve Windows registrech a složky v `~/Documents/My Games`. V registrech je několik Starfield záznamů,
ale všechny jsou z Xbox verze, kterou mám staženou taky (tu ale nemám s předběžným přístupem). V domovské složce není nic... to mi jen
potvrzuje, že si hra nejspíš vše registruje a zakládá až s prvním spuštěním (stejně se chovaly i předchozí hry na Creation Engine).

![image](https://github.com/prekladyher/translator-test/assets/2012726/780232fc-c6de-4ca6-b117-23c5e6e52ee9)


## Pátek 02:15

Zkouším spustit hru přes `Starfield.exe`... a z obrazovky se na mě usmívá úvodní logo hry. Hra běží, ale já ji okamžitě vypínám a jdu se
podívat na soubory.


## Pátek 02:20

V domovské složce vznikl adresář pro uložené pozice a uživatelskou konfiguraci. Vše vypadá standardně. V adresáři hry je několik INI
souborů a halda BA2 archivů. Nic, co by mělo znamenat revoluci v použitém enginu. Pohybuji se tedy ve známém prostředí...

Zkouším otevřít archiv `Starfield - Localization.ba2` v nástroji Bethesda Archive Extractor a skutečně se mi načte obsah. Vidím standardní
STRINGS soubory, se kterými umím pracovat... výborně.

![image](https://github.com/prekladyher/translator-test/assets/2012726/29a1e372-4598-4add-a993-62aa29bf68bd)

Otevírám druhý archiv `Starfield - Interface.ba2` a hledám soubor pro překlad uživatelského rozhraní `translate_en.txt` a soubory pro konfiguraci
fontů `fonts_en.swf` a `fontconfig_en.txt`. Všechno tam je tak, jak bych čekal... možná až na `fonts_en.gfx`, který vidím prvně.


## Pátek 02:30

Zkouším extrahovat soubory na disk a ejhle - soubory mají velikost 0 bytů. Nástroj BAE bohužel selhal. Otevírám Nexus Mods, zda není
k dispozici novější verze, než ta, kterou mám ještě z doby překladu Fallout 4. A hurá - nová verze BAE je dokonce jako jeden z prvních
nástrojů na Nexus Mods v relativně nově vzniklé sekci Starfield. Nová verze funguje a potřebné soubory mám vytažené.

Mezitím mi na pozadí vypnulo OBS nahrávání obrazovky (o tom se ale dozvím až za několik hodin).


## Pátek 02:40

Zkouším do hry hodit upravený `translate_en.txt`, abych zjistil, zda funguje standardní přepráskávání assetů. V souboru jsem si změnil
nadpis tlačítka `PLAY` na `PH Squad ěščřžýáé`. První spuštění upravený název neukazuje... to jsem ale čekal. Chování je potřeba upravit
v nastavení. Do domovské složky dávám `StarfieldCustom.ini` s minimalistickým obsahem:

```ini
[Archive]
bInvalidateOlderFiles=1
```

Spouštím hru a dvakrát hurá - z obrazovky na mě svití PH Squad a halda čtverečků. Zdá se, že jsem si tipl název souboru a jeho obsah
celkem dobře (stejná konvence byla u Fallout 4). Pokud by tohle někdo hledal na webu, tak mu to najde spoustu nesmyslných
nastavení navíc, které "jsou zaručeně potřeba".


## Pátek 02:50

Zakládám překladatelský projekt a začínám psát skripty, které jsou potřeba pro převod textů ze STRINGS souborů do GetText PO souborů
(soubory pro překladatelské nástroje). Na vytežení textů zkouším knihovnu [beth-parser](https://www.npmjs.com/package/beth-parser),
kterou jsem před třemi lety napsal. Funguje!


## Pátek 03:30

Mám připravený projekt a vytažené texty do několika PO souborů rozdělených podle herních komponent. V tento moment jsem schopný spočítat
velikost překladu - jde o 6000 NS. Monstrózní projekt, ale ne tak velký, jak se při sledování rozhovorů s Toddem Howardem zdálo. Navíc
to je o 1000 NS méně, než má Baldurs Gate 3... ale DLC to určitě doženou :).


## Pátek 03:50

Z projektu pro překlad Pillars of Eternity II jsem vzal skript pro generování DeepL podkladů a kontroluji, zda ho bude nutné nějak
upravovat. Skript transformuje nahrazuje klíčové výrazy entitami, které DeepL nechává nepřeložené a kouskuje překlad do souborů
o maximální velikosti 1000000 znaků (limit DeepL). Starfield se oproti Pillarsům liší v tom, že používá v překladech HTML - musím
skript tedy malinko upravit.

Ve výsledku končím se 17 soubory, které budu muset postupně přes uživatelské rozhraní DeepL nechat přeložit... každý soubor trvá několik
minut, takže to je anabáze minimálně na hodinu. Využít strojové rozhraní (DeepL API) bohužel není možnost, protože to by u takto velkého
překladu člověka finančně zruinovalo.


## Pátek 04:00

Prohnal jsem DeepLem první soubor a jsou tam slušné koniny... ale to nevadí. I to je jeden z cílů tohohle cvičení. Ostatně to dělám
tak trošku pod hlavičkou projektu [translator-test](https://prekladyher.github.io/translator-test/).


## Pátek 04:30

Teď mám konečně čas si zkusit hru zahrát. Procházím úvod a zjišťuji, že hráčova postava nemluví. Na to dost lidí u předchozích her
nadávalo, tak je to fajn.


## Pátek 05:00

Proháním postupně zbylé soubory přes DeepL a pomalu to balím. Ještě vytahuji fonty pomocí JPEXS nástroje do TTF a posílám je Flu,
zda by mi tam mohla pomocí FontForge přidat české znaky `áčďéěíňóřšťúůýžÁČĎÉĚÍŇÓŘŠŤÚŮÝŽ`.

![image](https://github.com/prekladyher/translator-test/assets/2012726/8a181734-f490-49c1-9e3a-6688f6b04d91)

Jsem příliš unavený, abych byl produktivní... jdu spát. Je dobře, že jsem si v práci vzal na dnešek dovolenou.


## Pátek 09:00

Vstávám... moc spánku za sebou nemám, ale chci to dodělat. Při rychlém pohledu na "konkurenci" vidím, že nikdo nebyl takový blázen,
že by to už měl hotové. To je dobře.


## Pátek 09:30

Pokračuji, kde jsem skončil... dokončuji skripty pro sestavení STRINGS souborů. Opět za pomoci mé knihovny, takže k tomu nepotřebuji
žádné externí nástroje.

![image](https://github.com/prekladyher/translator-test/assets/2012726/eae7124d-6043-44ce-8d96-5eda6793aa0a)


## Pátek 10:00

Flu mi posílá upravené fonty. Otevírám JPEXS a importuji české znaky... vypadá to dobře. Spouštím hru se svým `PH Squad ěščřžýáíé`
v naději, že uvidím české znaky, ale to se neděje. Pokouším se doplňovat další hovadiny do `StarfieldCustom.ini` v naději, že
můj minimalistický obsah je možná až moc minimalistický. Nefunguje nic.

![image](https://github.com/prekladyher/translator-test/assets/2012726/d58c12bc-2c82-4888-af7a-64536d43991a)


## Pátek 10:10

Vzpomněl jsem si na záhadný soubor `fonts_en.gfx`... a hele, ono to jde otevřít v JPEXS a obsah vypadá stejně jako SWF. Výborně,
provádím stejnou úpravu jako u SWF, ukládám změny a spouštím hru znovu. Haleluja, české fonty fungují! V konfiguraci pro fonty
`fontconfig_en.txt` přidávám povolené znaky pro jméno hráčské postavy.

![image](https://github.com/prekladyher/translator-test/assets/2012726/8cd93df6-dad3-48cd-bd11-6e46e546a42b)


## Pátek 10:30

Jdeme do finále - už chybí jen interface. Tenhle soubor je dostatečně malý na to, aby se to dalo prohnat webovým formulářem DeepL.
Malinko upravuji formátování, kopíruji text a na výstup nemusím čekat ani tak dlouho.


## Pátek 10:40

Spouštím kompletně přeloženou hru. Hlavní menu nic moc... přeloženého toho moc není. Někde se asi stala chyba. Nastavení hry ale
vypadá dobře - tam je vše v pořádku. Soubor `translate_en.txt` bude nutné ještě doladit.

Flu si vzpomněla, že DeepL "nemá rád" slova zapsaná kapitálkami. Překladač je bere za klíčové pojmy, které se nemají překládat.
A v uživatelském rozhraní hry je každý druhý výraz kapitálkami. No nic... jdeme upravovat ručně to, co nás nejvíce pálí do očí.


## Pátek 11:00

Po vyšších desítkách ručních oprav je to dostatečně dobré. Plnohodnotný překlad není naše priorita. Připravuji ZIP balíček
a přemýšlíme kam ho nahrát. Nechceme to mít na profilu překladu.


## Pátek 12:00

Nakonec po domluvě v týmu soubor nahrávám pod projekt `translator-test` (ostatně tam i patří) a připravuji novinku na profil
překladu, kde chci informovat o tom, že náš překlad začíná. Mezitím hru s naším strojovým překladem začíná hrát na Twitchi Karporace.


## Pátek 13:00

Náš překlad očividně rozbil animace ve hře... nejdříve se takovému nařčení bráním, ale na streamu Karporace to bylo jasně
vidět - s překladem je to rozbité, bez překladu to funguje. Bethesda je v tom tentokár nevinně :).

![image](https://github.com/prekladyher/translator-test/assets/2012726/fd8800c0-df0f-44a6-9245-926302f3296a)

Začínám metodou půlení intervalů mezi 190 tisíci řádky hledat ten jeden, který za to může.


## Pátek 13:30

Hru jsem musel spustit a vypnout snad stokrát, ale špatný překlad jsem našel. Jde o referenci na `skeleton.rig` soubor, kterou
DeepL chybně přeložil. Upravuji skripty pro sestavování překladu, aby si nevšímal záznamů, co vypadají jako identifikátor,
nebo cesta (až později mě napadlo, že by bylo vhodnější tohle tahat z ostatních oficiálních překladů).

![image](https://github.com/prekladyher/translator-test/assets/2012726/4cd0edcb-e2a6-4a1c-8b22-89191448ac9c)


## Pátek 13:45

Vytvářím novou verzi, kterou nahrávám na web. Vše se zdá, že funguje tak, jak má. Při opravě jsem si ale všiml, že mi zpracování
DeepL překladu zahodilo u některých překladů odřádkování. Na to se ještě kouknu, i když do hry to bude mít minimální vliv (nejspíš
se to projeví u terminálů a knih).


## Pátek 14:00

Upravil jsem skript pro přípravu DeepL podkladů tak, aby odřádkování změnil na entitu, kterou mi DeepL nezahodí. Jiným skriptem
jsem si vyfiltroval záznamy, kterých se chyba týká - celkem 3000 záznamů. Soubory proháním DeepL a aktualizuji překlad... tím
vzniká verze starfield-deepl-0.0.2.zip a já s tím končím.

Vypadá to, že nikdo rychlejší nebyl. Jsem zvědavý, jak si s tím poradí ostatní týmy.

----

## Sobota 00:36

Streamerka Squiee uvolňuje svoji verzi češtiny. Jsem zvědavý, jak se bude lišit od té naší... stahuji instalátor. Ten spouštět
nehodlám, ale naštěstí jde rozbalit.

Struktura češtiny je totožná s tou naší. Obsah `StarfieldCustom.ini` je minimalistický - zcela jistě inspirace naším překladem,
protože google tohle nenapoví. Soubory s fonty (SWF a GFX) jsou naše. V README jako autoři nejsme :/.

Překlad se kupodivu radikálně liší. Asi překládala z jiného jazyku. Dle jejích slov si naprogramovala nějakou chytristiku, ale
ono toho zase moc vymyslet nejde. Nicméně má asi nějakou překladovou paměť, kterou použila. A zcela jistě věnovala čas projití
`translate_en.txt` (to, co se nám dělat nechtělo).


## Neděle 10:00

Vychází čeština od Pařanského ráje. Stahuji a koukám, jak ji dělali. Soubor s nastavením je totožný, to se dalo čekat. Překlad
uživatelského rozhraní `translate_en.txt` je 1:1 ten od nás, stejně tak fonty. Hlavní soubory překladu mají koncovku velkými
písmeny - museli to prohnat nějakým starším nástrojem, Starfield má vše malými.

Překlad jako takový se od toho našeho liší v základním souboru s 48000 řádky ve zhruba 28000 řádcích. S překladem od Squiee se
liší v 2600 řádcích. Celkem zajímavá shoda na to, že čistý DeepL z angličtiny je ten náš :).

## Neděle večer

Squiee obviňuje Pařanský ráj z ukradení překladu. Nevšimla si, že ten "jediný soubor, ve kterém se překlad zásadně liší" je
zkopírovaný od nás. Píšu jí o tom komentář pod video, kde ji zároveň pošťouchnu ohledně fontů... komentář mi smazala :/.

![image](https://github.com/prekladyher/translator-test/assets/2012726/00f85f49-78e7-431e-80a1-56b2a06e717c)

Beru popcorn a jdu sledovat, co se bude dít dál... 

...ve skutečnosti musím pokračovat na přípravě projektu, aby mohli začít pracovat naši překladatelé :).
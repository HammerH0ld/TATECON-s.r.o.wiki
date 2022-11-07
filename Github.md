# Github

1. Label
2. Issue
3. Pushování
4. Merge requesty

## Label
Labely fungují jako tagy. Díky ním můžete jednoduše shrnout práci, která se bude konat. Přidávají se do Issue
Příklad labelů:
- Snadný -> Úkol bude trvat 10-20 minut
- Střední -> Úkol bude trvat 30 minut až hodinu
- Obtížný -> Úkol bude trvat více než hodinu
- Bug -> Nastala nějaká chyba, nutno se podívat

## Issue
Issue jsou skvělé pro stanovení cílů nebo úkolů. Issue je obecně nějaké shrnutí problémů, které budete mít za úkol řešit.
Nejlepší je si udělat Issue (To má na starosti vedoucí projektu, neboli Lukáš Rathauský).

***

![image](https://user-images.githubusercontent.com/83949689/200400114-41f17d01-7819-4883-bfdc-0c1478f6c9da.png)
Zde můžete vidět všechny Issues.

***

![image](https://user-images.githubusercontent.com/83949689/200400510-f7021e37-b88a-4620-9cc1-7fb0cc031ab0.png)

Zde najdete, kde můžete větev vytvořit pro určité Issue

***

![image](https://user-images.githubusercontent.com/83949689/200400802-25ee3e77-5867-40b5-9df1-144582c78e90.png)

Zde prosím nechte vše, jak je. Můžete větve přejmenovávat, ale nedoporučuji, pouze v případě, že chcete verzovat -> Tj. v1.0.0, v1.0.1 po dalším issue atd. Ale je lepší nechávat jména větví takové, jaké jsou, ať jsou dlouhé jakkoliv.
***
Poté je potřeba skočit do vaší složky s projektem, ve kterém je .git soubor. Pokud ještě nemáte, skočte si do Powershellu / Linux bashe, podle OS, skočte si na plochu nebo tam, kde chcete složku s projektem mít a zkopíruje si projekt pomocí příkazu: 
`git clone git@github.com:HammerH0ld/TATECON-s.r.o.git`

Možná to bude chtít přihlášení, pokud nejste v projektu přidáni a nebo pokud jste se ještě nepřihlašovali přes Gitlab. Přihlašte se tedy (Po příkazu by to měl sám vyžádat)

Po úspěšném přihlášení použijte
`git checkout nazev-vetve-vytvorene-z-issue`

A můžete upravovat!

## Pushování

VSCode má na levé straně sloupec. Nahoře je speciální místečko pro Git a nástroj pro pushování -> Vložení kódu do projektu a větve (Protože to, co máte u sebe na vývoji sice na větvi máte, ale v projektu - míněno githubu to není, dokud to nepushnete do větve). Dole můžete vidět aktuální větev.
Na novou větev se přepnete pomocí `git checkout nova_vetev`

![image](https://user-images.githubusercontent.com/83949689/200403098-52a009bb-0ff0-4e96-9d4f-82ee5bac1c52.png)

Jakmile budete mít s prací hotovo, otevřte si speciální okénko s Gitem a nahoře budete mít velké tlačítko Commit. Nahoru prosím napište komentář, co jste dělali -> Například "small css changes","main page html fixing","adding new page - Contact". Stačí krátce a zkuste to prosím anglicky.

![image](https://user-images.githubusercontent.com/83949689/200403650-57cf145d-497e-4958-8c18-c3d1a3cdc1db.png)

Poté klikněte na vedle tlatíčka Commit na malou šipku, vyberte "Commit and push" a poté klikněte. Během pár sekund by měl github zaregistrovat váš commit a už zbývá jen merge request.

## Merge request
Jakmile uděláte Issue a uzevřete ho, máte po pushi a commitu, můžete požádat o merge request, zváno MR. MRko vezme vaší větev, kterou jste vytvořili z nějaké Issue a požádá někoho na vyšší pozici v týmu (V tomhle projektu jsme si všichni rovni, takže na tom se ještě domluvíme), aby MRko schválil. Pokud to udělá, MR se stane, stará větev zmizí (Nebo ne, dá se nastavit) a vloží se do mainu.

MR jsou super kvůli tomu, že nám umožní projekt sledovat a zabránit případným chybám. Po pushování do mainu se totiž hodně blbě získávají verze předtím. Pokud ale najdeme větev, na které se předtím pracovalo, tak můžeme případný chybný kód zachránit. 


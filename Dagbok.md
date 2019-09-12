## 2019-09-09
Påbörjade projektet i fredags (6/9) med att bygga ett skelett. Använde Angulars CLI för att bygga SPAn och dotnet CLI för att bygga ett Web API. Använder SQLite för databasen och entity framework för att hantera den. Hittills lägger jag till feeds manuellt via DB Browser.

Idag (måndag) gjorde jag GET-funktionen för att hämta hem alla feeds från databasen. Jag installerade paketet FeedReader från CodeHollow via NuGet och kan med hjälp av det läsa in feeden på ett väldigt simpelt sätt för att sedan bygga ett RssFeed-objekt och skicka det till klienten. I och med att jag inte gjort något front-end än så använde jag Postman för att testa APIt.

## 2019-09-10
Började med front-end. Kom en bra bit på vägen. Jag använder bootstrap för att göra utvecklingen snabbare. Hittills har jag hämtat hem feedsen från APIt, läst in alla nyhetspuffar och får ut dem i applikationen. Någonting som jag funderar på är hur jag skulle göra för att endast göra en GET-request till APIt när applikationen startar. Det vore isåfall att passa data från parent till child med input binding men är osäker på om det är best practice att tex navbar ska vara parent till innehållet så hittills kör jag två stycken requests. Det som återstår nu för att bli klar med minimikraven är att sortera puffarna med datum och att visa endast puffarna från de källor som man trycker på i navigationsbaren.

## 2019-09-11
Lyckades idag fixa till sorteringen, samt refaktorera om lite i koden. Jag ändrade även stylingen så att det ser lite bättre ut, samt blir mer responsivt till skärmstorlek. Lite ovan vid bootstrap så det tog längre tid än vad jag vill erkänna. :)

Utförde även tester på en virtuell Ubuntu så det har lyckligtvis inte blivit någonting fel med versionshanteringen heller.  


![](https://i.imgur.com/Xn7jH9p.png)

## 2019-09-12
Blev idag klar med minimikraven för projektet. Det sista jag gjorde var att sortera nyheterna på vilken källa de kommer ifrån när användaren klickar på länkarna. Jag använde EventEmitter och gick genom app-root för att göra detta. Jag är osäker på om det är det absolut bästa sättet att göra det på men jag blev iallafall helt klart nöjd med resultatet.
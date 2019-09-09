## 2019-09-09
Påbörjade projektet i fredags (6/9) med att bygga ett skelett. Använde Angulars CLI för att bygga SPAn och dotnet CLI för att bygga ett Web API. Använder SQLite för databasen och entity framework för att hantera den. Hittills lägger jag till feeds manuellt via DB Browser.

Idag (måndag) gjorde jag GET-funktionen för att hämta hem alla feeds. Jag lade till paketet FeedReader från CodeHollow via NuGet och kan med hjälp av det läsa in feeden på ett väldigt simpelt sätt för att sedan bygga ett RssFeed-objekt och skicka det till klienten. I och med att jag inte gjort något front-end än så använde jag Postman för att testa APIt.


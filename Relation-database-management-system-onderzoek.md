# Samenvatting


# 1. Inleiding
Super Mario Pizza Bros is een restaurantketen die zich voornamelijk richt op klanten voorzien van kwalitatieve en smaakvolle maaltijden, en een goede belevenis binnen de winkels. 

Het doel van Super Mario Pizza Bros is de beste te zijn. Om dat te bereiken wil Mario zich vooral focussen op omzet en uitbreiden. Een van deze uitbreidingen zal bestaan uit een webshop voor klanten om bestellingen te plaatsen, openingstijden, eigen pizza’s maken en nog veel meer. 

Om toekomstige uitbreidingen makkelijker te ondersteunen heeft Mario besloten om data te gaan optimaliseren en centraliseren. In de huidige situatie worden gegevens niet optimaal verwerkt waardoor er veel foutieve data en dubbele data bestaat. 

Het onderzoek richt zich op het vinden van een passend relationeel-databasemanagementsysteem. De hoofdvraag van dit onderzoek is dan als volgt: 
> Welk relationeel-databasemanagementsysteem kan het beste toegepast worden voor een pizzeria-restaurantketen. 

# 2. Theoretisch kader
In dit hoofdstuk wordt voor iedere deelvraag de onderbouwing, onderzoeksstrategie en grenzen beschreven. Elke methode die wordt gebruikt behoort tot een bepaalt type onderzoeksstrategie van het DOT framework, en bestaat uit de volgende strategieën:
* Library - Wat is er al gedaan en welke theorie is er beschikbaar
* Field - Verwachtingen van de eindgebruikers en applicatie context onderzoeken
* Lab - Het onderzoeken en testen van onderdelen of concepten van het eindproduct
* Showroom - Het testen van ideeën in relatie tot bestaand werk
* Workshop - Het onderzoeken van mogelijkheden om meer inzicht te creëren

> Welk relationeel-databasemanagementsysteem kan het beste toegepast worden voor een pizzeria-restaurantketen.

Tijdens dit onderzoek gaan we 4 relationele-databasemanagementsystemen (RDBMS) onderzoeken. Deze systemen zijn gekozen in onderzoek van Solid IT (2021) over DB-Engines Ranking, vernomen van Wikipedia.  Dit onderzoek is gebaseerd van deze informatiebronnen:
* Aantal vermeldingen in zoekopdrachten van zoekmachines
* Frequentie van zoekopdrachten
* Aantal gerelateerde vragen en het aantal geïnteresseerde gebruikers
* Aantal vacatures
* Aantal profielen in professionele netwerken
* Aantal vermeldingen in sociale netwerken

Er is gekozen voor 4 managementsystemen gezien de duur van het project erg krap is, en er zijn 300+ verschillende RDBMS. Om deze reden zullen we de 4 meest populaire RDBMS kiezen, omdat meeste mensen wel van hebben gehoord/mee hebben gewerkt.

Dit onderzoek zal de 4 gekozen RDBMS verder onderzoeken en een besluit te nemen op basis van meerdere criteria. De criteria zijn als volgt: 
* Kosten
* Triggers
* Stored procedures (Voor snellere sql queries) 
* Opslag capaciteit
* Besturingssysteem compatibiliteiten

# 3. Onderzoeksopzet
Tijdens dit onderzoek is voornamelijk een literatuurstudie uitgevoerd. Deze studies zijn uitgevoerd per besluit criteria en per database. Een voorbeeld hoe er gezocht werd was “MySQL cost”. Als de steekwoorden niet hielpen om antwoorden te vinden, dan werd vanuit de gevonden resultaten nieuwe steekwoorden gekozen. De gevonden informatiebronnen worden in de literatuurlijst dan opgenomen, hiermee kan het onderzoek herhaald kan worden. 

# 4. Resultaten

# 5. Conclusie
### Welke database is het meest geschikt voor Super Mario’s Pizzeria? 

Om de hoofdvraag van ons onderzoek te beantwoorden moeten we ons eerst afvragen aan welke specificaties de database van Super Mario's Pizza's moet voldoen om daadwerkelijk gezien te worden als meest geschikt. Wij hebben geconcludeerd dat de database van SMP gratis beschikbaar moet zijn omdat Super Mario's Pizza's van origine een kleine keten is met weinig budget voor uitbreiding. Bij het investeren in het overnemen van de concurrentie heeft management besloten dat daar de focus ligt. Het opbouwen van een solide managementsysteem en onderliggende database moet dan dus ook het liefst zo goedkoop mogelijk. Daarnaast is het voor Super Mario's Pizza's belangrijk dat er gemakkelijk uitgebreid kan worden. Het uitbreiden van een database en het daarbij horende systeem moet dus veel mogelijkheden bieden. Als laatste hebben we geconcludeerd dat, omdat we geen kennis hebben over het besturingssysteem van Super Mario's Pizza's, de database compatibel moet zijn met zoveel mogelijk besturingssystemen.  

Omwille van deze punten hebben we geconcludeerd dat MySQL, MSSQL en Oracle niet voldoen aan de gestelde specificaties van Super Mario's Pizza's. Ten eerste zijn deze databases deels of in het geval van Oracle alleen verkrijgbaar in abonnementsvorm. Ten tweede biedt MSSQL wel de mogelijkheid tot uitbreiding maar gaat dit gepaard met het uitbreiden van het abonnement en zal Super Mario's Pizza's hiervoor een consultant of specialist voor moeten raadplegen. Ten laatste hebben we geconcludeerd dat MSSQL niet voldoet omdat het in alle compleetheid uitsluitend beschikbaar is op Microsoft Windows 8 en hoger. MySQL en het aangeboden Oracle pakket bieden wat dat betreft meer mogelijkheden maar moeten het afleggen tegen PostgreSQL. 

Naar aanleiding van onze onderzoeksresultaten zijn we tot de conclusie gekomen dat de database PostgreSQL op alle fronten het meest geschikt is voor Super Mario's Pizza's. Ten eerste is PostgreSQL volledig gratis, geen kleine lettertjes of abonnementen die afgesloten moeten worden. Ten tweede biedt PostgreSQL gemakkelijk uitbreiding aan mocht het nodig zijn zonder dat hiervoor nieuwe services of abonnementen aangewend moeten worden. Ten laatste is PostgreSQL veruit het meest compatibel met allerlei OS, mocht hier ooit binnen Super Mario's Pizza's de behoefte voor zijn. 

# 6. Aanbevelingen


# Literatuurlijst
Solid IT. (2021, 1 September). DB-Engines Ranking. DB-Engines. https://db-engines.com/en/ranking

Oracle Corporation. (z.d.). MySQL products. MySQL. https://www.mysql.com/products/

Oracle Corporation and/or its affiliates. (z.d.). MySQL 8.0 Reference Manual. Reference Manual. Geraadpleegd op 27 september 2021, van https://dev.mysql.com/doc/refman/8.0/en/

[Database vergelijking](https://db-engines.com/en/system/Microsoft+SQL+Server%3BMySQL%3BOracle%3BPostgreSQL)

[Bestaand onderzoek](https://www.altexsoft.com/blog/business/comparing-database-management-systems-mysql-postgresql-mssql-server-mongodb-elasticsearch-and-others/)

[Voor/nadelen van MSSQL & Oracle](https://www.techwalla.com/articles/advantages-disadvantages-of-microsoft-sql)

[Voor/nadelen PostgreSQL](https://www.javatpoint.com/postgresql-features)

[Voor/nadelen MySQL](https://www.javatpoint.com/mysql-features)

[Wikipedia comparison](https://en.wikipedia.org/wiki/Comparison_of_relational_database_management_systems#Operating_system_support)

# Bijlagen
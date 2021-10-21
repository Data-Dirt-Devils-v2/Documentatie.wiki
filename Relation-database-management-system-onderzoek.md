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

# Samenvatting


# 1. Inleiding
Ons onderzoek is als volgt opgebouwd. De verschillende databases zijn onderverdeeld in hoofdstukken.  

Per hoofdstuk besteden we aandacht aan kosten die direct online beschikbaar zijn. Er zijn gedurende dit onderzoek geen offertes en of aanbestedingen gedaan waarop wij de actuele prijzen baseren. Daarna beschrijven we de mogelijkheden wat betreft triggers en stored procedures. Waar nodig vullen we dit aan met voorbeelden uit de praktijk. Ten derde beschrijven we de maximale opslagcapaciteit bij de genoemde database. Ten laatste behandelen we de mogelijkheden voor eventuele andere besturingssystemen in het kader van uitbreiding. Denk hierbij aan mogelijke extra OS die later bijgeschakeld moet worden ter ondersteuning van het database-management systeem. 

# 2. Theoretisch kader
In dit hoofdstuk wordt voor iedere deelvraag de onderbouwing, onderzoeksstrategie en grenzen beschreven. Elke methode die wordt gebruikt behoort tot een bepaalt type onderzoeksstrategie van het DOT framework, en bestaat uit de volgende strategieën:
* Library - Wat is er al gedaan en welke theorie is er beschikbaar
* Field - Verwachtingen van de eindgebruikers en applicatie context onderzoeken
* Lab - Het onderzoeken en testen van onderdelen of concepten van het eindproduct
* Showroom - Het testen van ideeën in relatie tot bestaand werk
* Workshop - Het onderzoeken van mogelijkheden om meer inzicht te creëren

> Welk relationeel-databasemanagementsysteem kan het beste toegepast worden voor een pizzeria-restaurantketen.

Dit onderzoek zal de 4 relationele databasemangementsystemen onderzoeken en een besluit te nemen op basis van meerdere criteria. De criteria zijn als volgt: 
* Kosten
* Triggers
* Stored procedures (Voor snellere sql queries) 
* Opslag capaciteit
* Besturingssysteem compatibiliteiten
* Populaire gebruiksgevallen

# 3. Onderzoeksopzet
Dit onderzoek begint met het onderzoeken welke vier databases onderzocht gaan worden. Dit zal in "4.1. Welke relationele databases zijn beschikbaar?" beschreven worden. Daarna zullen de gekozen database verder onderzocht worden. Tijdens het onderzoek over de databases zullen voornamelijk literatuurstudies uitgevoerd worden. Deze studies zijn uitgevoerd per besluit criteria en per database. Een voorbeeld hoe er gezocht werd was “MySQL cost”. Als de steekwoorden niet hielpen om antwoorden te vinden, dan werd vanuit de gevonden resultaten nieuwe steekwoorden gekozen. De gevonden informatiebronnen worden in de literatuurlijst dan opgenomen, hiermee kan het onderzoek herhaald kan worden. 

# 4. Resultaten
## 4.1. Welke relationele databases zijn beschikbaar? 
Het online platform DB-Engines.com hebben we geraadpleegd om een overzicht te krijgen van enkele honderden verschillende beschikbare databases. Om ervoor te zorgen dat het onderzoek niet te uitgebreid wordt, hebben we de scope bepaald. We hebben besloten om de vier beste databases van DB-Engines.com te onderzoeken. DB-Engines.com baseert hun ranking op een aantal betrouwbare informatiebronnen. Een aantal factoren waarop DB-Engines bepaalt hoe goed een database is zijn onder andere: 

* Google/Bing zoekopdrachten 
* De interesse in een systeem, gebaseerd op Google Trends informatie 
* Technische discussies die online plaats vinden, bijvoorbeeld op Stack Overflow & DBA Stack Exchange 
* Aantal vacatures geplaatst op Indeed en Simply Hired 
* Aantal profielen dat het systeem benoemt op LinkedIn 
* Relevantie op sociale netwerken, zoals Twitter. 

Op het moment van schrijven, waren de volgende relationele databases het meest populaire: 

1. Oracle 
2. MySQL 
3. Microsoft SQL Server (MSSQL) 
4. PostgreSQL 

Deze databases zullen dus onderzocht worden in dit onderzoek.  

## 4.2. Oracle - Stan
Oracle Database-producten bieden klanten kostenbesparende en hoogwaardige versies van Oracle Database, 's werelds toonaangevende geconvergeerde, multi-model databasebeheersysteem, evenals in-memory, NoSQL en MySQL-databases. Met Oracle Autonomous Database, beschikbaar on-premises via Oracle Cloud@Customer of in de Oracle Cloud Infrastructure, kunnen klanten relationele-databaseomgevingen vereenvoudigen en beheerworkloads verminderen. 

### Kosten
Oracle heeft een database editie genaamd "Oracle Database Express Edition (XE)". Dit is volgens Oracle een perfecte plek om kennis te maken met wat Oracle heeft te bieden en is dus volledig gratis. 

Abonnement | Prijs per jaar | Licentiemodel | Kanaalbeschikbaarheid 
---------- | -------------- | ------------- | ---------------------
Oracle XE  | Gratis         | Niet van toepassing | Te downloaden
Standard editie 2 | $ 17,500 | Eenmalig | Na betaling in bezit
Enterprise editie | $ 47,500 | Eenmalig | Na betaling in bezit 

### Triggers
Oracle DB Gebruikt SQL waar je dus best makkelijk een trigger kan maken zoals je bij andere sql databases ook zou doen. 

Een voorbeeld hoe een trigger een update kan voorkomen ziet er als volgt uit.  
![Oracle trigger](https://cdn.discordapp.com/attachments/884472456910352384/900812584729575494/unknown.png)

### Stored procedure
Oracle geeft ook ondersteuning voor stored procedures. Dit gaat ook op een bekende manier.
Een Voorbeeld van een Stored procedure die een product uitvoert als die niet bestaat is hieronder beschreven.

![Oracle stored procedure](https://cdn.discordapp.com/attachments/884472456910352384/900812850027712512/unknown.png)

### Opslagcapaciteit
Dit kleine tabelletje geeft alles aan over de database opslagcapaciteit bij Oracle 9i.
Block size | Maximum datafile size | Maximum database size
---------- | --------------------- | ---------------------
2 K | 8 GB | 512 TB
4 K | 16 GB | 1 PB
8 K | 32 GB | 2 PB
16 K | 64 GB | 4 PB
32 K | 128 GB | 8 PB

### Besturingssystemen
* Windows
* Linux
* Mac OS X
* Unix
* Solaris

### Populaire gebruiksgevallen

### Samenvatting
Kosten Min | Kosten Max | Triggers | Stored procedure | Opslag | Besturingssystemen
---------- | ---------- | -------- | ---------------- | ------ | ------------------
Gratis | $ 47,500 | Ja | Ja | 8 PB | 5

## 4.3. MySQL - Joris
MySQL is een open-source relationeel databasemanagementsysteem dat ontwikkeld wordt door Oracle. MySQL is het meest gebruikte gratis databasemanagementsysteem op het moment van schrijven. Dit komt door het gemakkelijk opzetten van de database en verschillende tools om de database grafisch weer te geven. Een ander voordeel van MySQL is dat het erg goed geïntegreerd zit in de LAMP stack. De LAMP stack bestaat uit Linux, Apache MySQL en PHP/Perl/Python. 

### Kosten
MySQL biedt gratis MySQL Community editie aan voor iedereen die er gebruik van wilt maken. Hierbij zal de eindgebruiker zelf nog de server hosting & LAMP/WAMP/XAMPP stack moeten regelen. 

MySQL biedt ook commerciële pakketten aan met server hosting inbegrepen. De commerciële pakketten verschillen tussen de extra functionaliteiten die je erbij krijgt, maar ook hoeveel kernen de server toegewezen krijgt. 

De volgende pakketten stelt MySQL beschikbaar.
Abonnement | Prijs per jaar | Licentiemodel | Kanaalbeschikbaarheid
---------- | -------------- | ------------- | ---------------------
Community editie | Gratis | Niet van toepassing | Te downloaden
Standard editie | $ 2.000, - per jaar | Pakket met 1 tot 4 kernen | Subscriptie
Standard editie | $ 4.000, - per jaar | Pakket met 5+ kernen | Subscriptie
Enterprise editie | $ 5.000, - per jaar	| Pakket met 1 tot 4 kernen | Subscriptie
Enterprise editie | $ 10.000, - per jaar | Pakket met 5+ kernen | Subscriptie
Cluster Carrier Grade editie | $ 10.000, - per jaar | Pakket met 1 tot 4 kernen | Subscriptie
Cluster Carrier Grade editie | $ 20.000, - per jaar | Pakket met 5+ kernen | Subscriptie

### Triggers
MySQL ondersteund triggers. Je kan een begin/end definiëren, variabelen declareren, logica toepassen (zoals if/else, loop, while, iterate) en nog vele andere dingen. 
Een voorbeeld hoe een trigger een update kan voorkomen ziet er als volgt uit.  

![MySQL trigger](https://media.discordapp.net/attachments/884472456910352384/900815343776317531/unknown.png)

### Stored procedure
Net zoals triggers ondersteund MySQL ook stored procedures, en net zoals bij triggers kan er in een stored procedure ook logica toegepast worden, variabelen gedefinieerd worden en nog vele andere dingen. 
Een voorbeeld hoe een stored procedure een product insert als hij nog niet bestaat ziet er als volgt uit. 

![MySQL Stored procedure](https://media.discordapp.net/attachments/884472456910352384/900817629210624080/mysqlsp.png)

### Opslagcapaciteit
Mysql ondersteund verschillende database engines, MyISAM en InnoDB. InnoDB is complexer dan MyISAM, maar InnoDB is weer sneller in schrijf intensieve opdrachten zoals inserts en updates. Als er met transacties gewerkt moet worden dan zal InnoDB gebruikt moeten worden, gezien MyISAM dat niet ondersteund. 
De opslagcapaciteit van MyISAM en InnoDB verschilt op sommige onderdelen, maar niet overal. Zie de tabel om de verschillen in te zien.

Database engines | MyISAM | InnoDB
---------------- | ------ | ------
Database grootte | Onbeperkt | Onbeperkt 
Tabel grootte | 256 TB | 64 TB
Max rij grootte | 64 KB | 8000 bytes*
Max kolommen | 4096 | 1017

*) exclusief varbinary, varchar, blob of tekst kolommen.

### Besturingssystemen
MySQL ondersteund veel verschillende besturingssystemen. Dit kan belangrijk zijn als je eerst op Windows een server had, maar in de toekomst wilt switchen naar bijvoorbeeld een Linux server. Om deze redenen hebben we onderzocht welke besturingssystemen ondersteund worden.
* Windows
* Linux
* MacOS
* BSD
* UNIX
* AmigaOS
* Z/OS
* IOS*
* Android*

*) Kan niet direct verbinden met een database. Dit kan opgelost worden door een webserver op te zetten, en de applicatie daarmee te laten communiceren. 

### Populaire gebruiksgevallen
MySQL is een relationeel databasemanagementsysteem wat snel gekozen wordt vanwege visuele tools en bekendheid, maar voordat een database gekozen moet wordt is het eerst belangrijk om te weten waar je database goed in is. Zo is MySQL geoptimaliseerd voor OLTP-systemen, e-commerce applicaties en & applicaties gebouwd op de LAMP stack. 

De kenmerken van elke optimalisatie is als volgt:
* OLTP
  * OLTP staat voor Online transaction processing. De voordelen hiervan zijn bijvoorbeeld: Sterk genormaliseerd, sterk afgedwongen schema’s bij wegschrijven & ACID-garanties.
* E-commerce 
  * E-Commerce staat voor elektronische commercie. Dus MySQL is geoptimaliseerd voor commerciële gegevens op te slaan, zo dat er later mogelijk mee gerekend kan worden.
* LAMP stack
  * Een LAMP stack bestaat uit Linux, Apache, MySQL & Perl/PHP/Python. Zoals de afkorting al zegt is de stack deels gebaseerd op MySQL. 


### Samenvatting
Kosten Min | Kosten Max | Triggers | Stored procedure | Opslag | Besturingssystemen
---------- | ---------- | -------- | ---------------- | ------ | ------------------
Gratis | $ 20.000,- per jaar | Ja | Ja | Onbeperkt | 9*

*) Kan niet direct verbinden met een database. Dit kan opgelost worden door een webserver op te zetten, en de applicatie daarmee te laten communiceren. 

## 4.4. MSSQL - Niels
### Kosten
**Microsoft SQL Server**

MSSQL Server is een krachtig databasesysteem van Microsoft. De database MSSQL kan gebruikt worden met virtuele servers die draaien op Linux, Microsoft Windows Server of in een Docker container. MSSQL is in verschillende versies beschikbaar waarvan de meest recente release van 2019 is. Deze versie is in de volgende opties verkrijgbaar. 

**Microsoft SQL Server 2019**
* 2019 Standard
* 2019 Enterprise
* 2019 Standard Core
* 2019 User/Device CAL

Microsoft hanteert een abonnementsvorm bij het verstrekken van de servers en uitbreidingen. Extra uitbreidingen zijn mogelijk, uiteraard brengt dit hogere licentiekosten met zich mee. 

**Kosten**

MSSQL is in verschillende versies beschikbaar waarvan de meest recente release van 2019 is. Deze versie is in de volgende opties verkrijgbaar.

**Microsoft SQL Server 2019**
* 2019 Standard
* 2019 Enterprise
* 2019 Standard Core
* 2019 User/Device CAL

Microsoft hanteert een abonnementsvorm bij het verstrekken van de servers en uitbreidingen. Extra uitbreidingen zijn mogelijk, uiteraard brengt dit hogere licentiekosten met zich mee.

Abbonement | Prijs per jaar | Licentiemodel | Kanaalbeschikbaarheid
---------- | -------------- | ------------- | ---------------------
SQL Server standard | $ 1.418, - | Pakket met twee kernen | Volumelicenties
SQL Server Enterprise | $ 5.434, - | Pakket met twee kernen | Volumelicenties
SQL Server Standard Core | $ 3.586, - | Pakket met twee kernen | Volumelicenties, hosting
SQL Server Standard Server | $ 899, - | Server | Volumelicenties, hosting
SQL Server Standard CAL * | $ 209, - | CAL | Volumelicenties, hosting
Developer | Gratis | Per gebruiker | Te downloaden
Express | Gratis | Niet van toepassing | Te downloaden
Web | Verschilt per hostingpartner | Niet van toepassing | Alleen hosting
Big data-knooppuntkenmerken | $ 400, - | Pakket met twee kernen | Volumelicenties

*) CAL staat voor Client Access License. De client (de bedrijfseigenaar) krijgt hiermee toegang tot de Windows 2019 Server met zijn gebruikers of apparaten. Het bedrijf moet uitzoeken welke licentie ze willen: de User-CAL of de Device-CAL licentie.
De User CAL licentie betekent dat u betaalt voor elke gebruiker die toegang heeft tot services via de server. Als u bijvoorbeeld een gebruiker heeft die via zijn apparaat toegang tot de server heeft, heeft deze gebruiker een licentie nodig. Deze User CAL is handig wanneer je gebruikers roaming-toegang hebben tot het bedrijfsnetwerk. Met andere woorden: er worden binnen het bedrijfsnetwerk door meerdere gebruikers op verschillende apparaten gecommuniceerd met de server. 
De Device CAL licentie betekent dat u betaalt voor elk apparaat dat toegang heeft tot services via de server. Dit is voordelig als u de licentie slechts op één apparaat wilt gebruiken. Dit is bijvoorbeeld handig als er met ploegen gewerkt wordt die af en toe toegang hebben tot de computers. De gedachte hierachter is, waarom betalen voor een gebruikerslicentie voor elke werknemer, gewoon betalen voor de apparaten die toegang hebben tot de server. Dit betekent wel dat u precies moet bijhouden welke apparaten toegang hebben tot het netwerk, maar dit kan het bedrijf veel licentiekosten schelen. Met meerdere apparaten is de User CAL licentie goedkoper. 

Veel aanbieders verstrekken ook eerdere versies van MSSQL. 
Deze zijn over het algemeen een stuk goedkoper (“Don’t throw your money out of the Windows.”) en beschikken eveneens over de juiste functionaliteiten.  

### Triggers
MSSQL ondersteund geen BEFORE-triggers. De meest gebruikte alternatief is INSTEAD OF waarbij de trigger het SQL-statement overschrijft en op deze manier de acties van het statement kan voorkomen. 

![MSSQL Trigger](https://media.discordapp.net/attachments/884472456910352384/900815468980490320/unknown.png)

### Stored procedure
MSSQL gebruikt MERGE waarbij tabellen direct met elkaar gelinkt kunnen worden aan de hand van een kolom die in beide tabellen een identieke naam heeft. Door middel van deze MERGE te gebruiken in een Stored Procedures kunnen de waardes opgegeven aan de INSERT verwerkt worden in een UPDATE statement op het bijbehorende record. 

![MSSQL Stored procedure](https://media.discordapp.net/attachments/884472456910352384/900815496813895690/unknown.png)

### Opslagcapaciteit
De opslagcapaciteit van een SQL Server 2019 en later is afhankelijk van de database engine en de mate waarin de database gebruikt wordt. Voor objectopslag zoals grote binaire objecten waaronder afbeeldingen, tekstbestanden, video- en audiostreams, grote toepassingsgegevensobjecten en documenten en schijfafbeeldingen van virtuele machines biedt Microsoft haar Azure Blob Storage en Azure Data Lake Storage Gen2 aan. Deze services vergroten de database opslagcapaciteit aanzienlijk. Zie hieronder voor de opslagcapaciteit van een SQL Server 2019 uitgedrukt in een 64-bit SQL Server.

SQL Server Database Engine object | Maximum capacity SQL Server (64-bit)
--------------------------------- | ------------------------------------
Columns per table/view | 1024
Columns per INSERT/SELECT statement | 4096
Database size | 524.272 TB
Rows per table | Limited by total available storage
Tables per database | Limited bij total number of objects in a database

### Besturingssystemen
* Windows
  * Windows 10 TH1 1507
  * Windows Server 2016
* Linux (XFS en EXT4 ondersteund, BTRFS niet)
* MacOS (Via Virtual Machine/Docker container)

### Populaire gebruiksgevallen
De reden dat een bedrijf voor SQL Server 2019 kiest heeft vaak te maken met bestaande software architectuur binnen het bedrijf. De samenwerking tussen de verschillende Microsoft applicaties is hierbij ook een argument.  SQL Server gaat gepaard met een waslijst aan nieuwe en verbeterde functies. De release van Windows Server zou vooral IT-professionals moeten aanspreken, vanwege het enorme aantal functionele scenario’s dat het OS biedt. 

Het relationele databasebeheersysteem biedt twee verschillende gebruiksscenario's:

Business Operations: 
* Gericht op het gebruik van Microsoft SQL Server puur voor operationele databasebehoeften, in de trant van klassieke online transactieverwerking (OLTP).
* Biedt mogelijkheden voor verwerken en analyseren van data in Power BI.

### Samenvatting
Kosten min | Kosten max | Triggers | Stored procedure | Opslag | Supported OS
---------- | ---------- | -------- | ---------------- | ------ | ------------
1000/year | 10000/year | Yes | Yes | 16 ZB | 7 

## 4.5. PostreSQL - Ricardo
PostgreSQL is een krachtig open source object relationele database, waar al 30 jaar actief aan wordt gewerkt. PostgreSQL wordt niet beheerd of gecontroleerd door één bedrijf maar wordt onderhouden door een wereldwijde gemeenschap van ontwikkelaars en bedrijven.
PostgreSQL is overigens een database die zowel relationele data kan opslaan als document oritentent data (NoSQL)

### Kosten
PostgreSQL is uitgebracht onder de PostgreSQL License gelijkwaardig aan de MIT-licenties en daardoor volledig gratis en open source.

### Triggers
![PostreSQL Trigger](https://media.discordapp.net/attachments/884472456910352384/900815217758453790/unknown.png)

### Stored procedure
![PostreSQL Stored procedure](https://media.discordapp.net/attachments/884472456910352384/900815249022787684/unknown.png)

### Opslagcapaciteit
Limiet | Waarde
------ | ------
Maximale database grote | Onbeperkt 
Maximale tabel grote | 32 TB 
Maximale row grote | 1.6 TB 
Maximale field grote | 1 GB 
Maximale rows per tabel | Onbeperkt 
Maximale kolomen per tabel | 250- 1600 afhankelijk van het type 
Maximaal aantal indexes per tabel | Onbeperkt 

### Besturingssystemen
PostgreSQL werkt met onderstaande besturingssystemen: 
* Linux 
* Windows (windows2000 SP4 en later) 
* FreeBSD 
* OpenBSD 
* NetBSD 
* Mac OS X 
* AIX 
* HP/UX 
* IRIX 
* Solaris 
* Tru64 Unix 
* UnixWare 
Echter werkt in het algemeen PostgreSQL met onderstaande CPU-architecturen meestal altijd: 
* x86  
* x86_64  
* IA64  
* PowerPC 
* PowerPC 64  
* S/390 
* S/390x  
* Sparc  
* Sparc 64  
* Alpha  
* ARM  
* MIPS  
* MIPSEL  
* M68K  
* PA-RISC 

### Populaire gebruiksgevallen
PostgreSQL is volledig ACID compliant en daardoor ideaal voor OLTP-systemen. Ook is het erg geschikt voor geometrische data in verschillende, hiervoor is echter wel de GIS plugin PostGIS nodig. Doordat PostgreSQL ook een NoSQL-style data store kan zijn is deze erg geschikt voor moderne web frameworks waarbij gedacht moeten worden aan de volgende frameworks: 
* Django 
* Node.js 
* Hibernate
* Ruby on rails 
* PHP 
In het algemeen wordt PostgreSQl veel toegepast bij het volgende: 
* Financiële industrie 
* GIS-gegevens van de overheid 
* Productie 
* Web technology 
* NoSQL workloads 
* Wetenschappelijke gegevens 

### Samenvatting
Kosten min | Kosten max | Triggers | Stored procedure | Opslag | Supported OS
---------- | ---------- | -------- | ---------------- | ------ | ------------
Gratis | Gratis | Yes | Yes | Onbeperkt | 12 

# 5. Conclusie & Aanbeveling
Om de hoofdvraag van ons onderzoek te beantwoorden moeten we ons eerst afvragen aan welke specificaties de database van Super Mario's Pizza's moet voldoen om daadwerkelijk gezien te worden als meest geschikt. Wij hebben geconcludeerd dat de database van SMP gratis beschikbaar moet zijn omdat Super Mario's Pizza's van origine een kleine keten is met weinig budget voor uitbreiding. Bij het investeren in het overnemen van de concurrentie heeft management besloten dat daar de focus ligt. Het opbouwen van een solide managementsysteem en onderliggende database moet dan dus ook het liefst zo goedkoop mogelijk. Daarnaast is het voor Super Mario's Pizza's belangrijk dat er gemakkelijk uitgebreid kan worden. Het uitbreiden van een database en het daarbij horende systeem moet dus veel mogelijkheden bieden. Als laatste hebben we geconcludeerd dat, omdat we geen kennis hebben over het besturingssysteem van Super Mario's Pizza's, de database compatibel moet zijn met zoveel mogelijk besturingssystemen.  

Omwille van deze punten hebben we geconcludeerd dat MySQL, MSSQL en Oracle niet voldoen aan de gestelde specificaties van Super Mario's Pizza's. Ten eerste zijn deze databases deels of in het geval van Oracle alleen verkrijgbaar in abonnementsvorm. Ten tweede biedt MSSQL wel de mogelijkheid tot uitbreiding maar gaat dit gepaard met het uitbreiden van het abonnement en zal Super Mario's Pizza's hiervoor een consultant of specialist voor moeten raadplegen. Ten laatste hebben we geconcludeerd dat MSSQL niet voldoet omdat het in alle compleetheid uitsluitend beschikbaar is op Microsoft Windows 8 en hoger. MySQL en het aangeboden Oracle pakket bieden wat dat betreft meer mogelijkheden maar moeten het afleggen tegen PostgreSQL. 

Naar aanleiding van onze onderzoeksresultaten zijn we tot de conclusie gekomen dat de database PostgreSQL op alle fronten het meest geschikt is voor Super Mario's Pizza's. Ten eerste is PostgreSQL volledig gratis, geen kleine lettertjes of abonnementen die afgesloten moeten worden. Ten tweede biedt PostgreSQL gemakkelijk uitbreiding aan mocht het nodig zijn zonder dat hiervoor nieuwe services of abonnementen aangewend moeten worden. Ten laatste is PostgreSQL veruit het meest compatibel met allerlei OS, mocht hier ooit binnen Super Mario's Pizza's de behoefte voor zijn. 

# Literatuurlijst
Microsoft SQL Server vs. MySQL vs. Oracle vs. PostgreSQL Comparison. (2019). Db-Engines.com. https://db-engines.com/en/system/Microsoft+SQL+Server%3BMySQL%3BOracle%3BPostgreSQL 

SQL Bulk Insert and Update Records Using Stored Procedures. (2021). C-Sharpcorner.com. https://www.c-sharpcorner.com/article/sql-bulk-insert-and-update-records-using-stored-procedures/ 

SQL Server-downloads | Microsoft. (2021). Microsoft.com. https://www.microsoft.com/nl-nl/sql-server/sql-server-downloads 

‌ Wat zijn CALs en heb ik deze nodig voor Windows Server? | Softtrader. (2020, October 15). Softtrader. https://softtrader.nl/weblog/wat-zijn-cals-en-heb-ik-deze-nodig-voor-windows-server/ 

‌ SQL Server licenties. (2021, June 11). License Partners. https://www.licensepartners.nl/microsoft-sql-server/ 

‌ (2018). Oracle.com. https://www.oracle.com/assets/technology-price-list-070617.pdf 

Database/tablespace block size | Oracle ASM on ScaleIO Best Practices | Dell Technologies Info Hub. (2021). Delltechnologies.com. https://infohub.delltechnologies.com/l/oracle-asm-on-scaleio-best-practices-4/database-tablespace-block-size-4 

CREATE PROCEDURE. (2021, August 12). PostgreSQL Documentation. https://www.postgresql.org/docs/11/sql-createprocedure.html 

‌ CREATE TRIGGER. (2016, October 27). PostgreSQL Documentation. https://www.postgresql.org/docs/9.1/sql-createtrigger.html 

‌ PostgreSQL: License. (2021). Postgresql.org. https://www.postgresql.org/about/licence/ 

Supported Platforms. (2016, October 27). PostgreSQL Documentation. https://www.postgresql.org/docs/9.1/supported-platforms.html 

MySQL | Most Popular Open Source Relational Database | AWS. (2021). Amazon Web Services, Inc. https://aws.amazon.com/rds/mysql/what-is-mysql/ 

MySQL Features - javatpoint. (2011). Www.javatpoint.com. https://www.javatpoint.com/mysql-features 

Comparing Database Management Systems: MySQL, PostgreSQL, MSSQL Server, MongoDB, Elasticsearch and others. (2019). AltexSoft. https://www.altexsoft.com/blog/business/comparing-database-management-systems-mysql-postgresql-mssql-server-mongodb-elasticsearch-and-others/ 

‌ Wikipedia Contributors. (2021, October 16). Comparison of relational database management systems. Wikipedia; Wikimedia Foundation. https://en.wikipedia.org/wiki/Comparison_of_relational_database_management_systems#Operating_system_support 

‌ Microsoft SQL Server vs. MySQL vs. Oracle vs. PostgreSQL Comparison. (2019). Db-Engines.com. https://db-engines.com/en/system/Microsoft+SQL+Server%3BMySQL%3BOracle%3BPostgreSQL 

‌ LeTourneau, K. (2018, September 6). Which Microsoft SQL Server* Use Case is Right for You? IT Peer Network. https://itpeernetwork.intel.com/enterprise-analytics-microsoft-sql-use-case/ 
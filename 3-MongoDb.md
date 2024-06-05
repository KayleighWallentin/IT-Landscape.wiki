# MongoDb
## Inleiding
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/MongoDB_Logo.svg/2560px-MongoDB_Logo.svg.png" width=35% height=35% align="right">
MongoDb is een NoSQL*- en documentgeoriënteerde database. In plaats van gegevens op te slaan in tabellen met rijen en kolommen zoals bij SQL-databases, wordt elk record in een MongoDB-database opgeslagen als een document, beschreven in BSON, een binaire representatie van de gegevens. Applicaties kunnen deze informatie vervolgens in JSON-formaat ophalen.<br><br>

Documentdatabases zijn zeer flexibel, waardoor variaties in de structuur van documenten mogelijk zijn en onvolledige documenten kunnen worden opgeslagen. Binnen één document kunnen andere documenten worden ingesloten. Velden in een document spelen de rol van kolommen in een SQL-database, en net als kolommen kunnen ze worden geïndexeerd om de zoekprestaties te verbeteren.

MongoDb is een logische keuze voor ontwikkelaars, omdat ze niet hoeven na te denken over het normaliseren van gegevens. Het kan ook grote hoeveelheden gegevens aan en kan zowel verticaal als horizontaal schalen om grote databelastingen te verwerken.

> *NoSQL: niet alleen SQL

### Voorbeeld van MongoDb document
![image](https://github.com/KayleighWallentin/IT-Landscape/assets/160498095/e4b3edf0-3628-4c7d-9b62-fb33434c8d38)

In dit document worden verschillende gegevens van een persoon opgeslagen, zoals naam, e-mail, leeftijd, adres en vaardigheden. Het adres is een genest document en vaardigheden is een array van strings, wat de flexibiliteit van MongoDB toont bij het omgaan met complexe gegevensstructuren.

## Wat wordt er ondersteunt
### Functionaliteiten
Er zijn verschillende functionaliteiten dat MongoDb ondersteunt. Hieronder zijn er een aantal opgelijst.
* Ad-hoc Queries: Ondersteunt dynamische queries en complexe zoekopdrachten.

* Indexering: Ondersteunt diverse soorten indexen (enkelvoudig, samengesteld, geospatiaal, tekst).

* Aggregatie Framework: Biedt krachtige tools voor gegevensaggregatie, zoals filtering, groeperen en sorteren.

* Loadbalancing: Verdeelt gelijktijdige clientverzoeken over meerdere databaseservers om de hoeveelheid belasting op een enkele server te verminderen. Dit kan de prestaties van de database drastisch verbeteren.

* Het uitvoeren van JavaScript op de server.

* Hoge beschikbaarheid door ingebouwde replicatie en failover.

* Horizontale schaalbaarheid met ingebouwde sharding.


### Programmeertalen
MongoDb onstersteunt diverse programmeertalen. Hieronder vindt u een lijst van een aantal van de belangrijkste, samen met enkele voorbeelden van populaire drivers en frameworks voor elke taal.

* JavaScript / Node.js
  * Officiële Driver: [MongoDB Node.js Driver](https://www.npmjs.com/package/mongodb)
  * ODM*: [Mongoose](https://www.npmjs.com/package/mongoose)

* Python
  * Officiële Driver: [PyMongo](https://pymongo.readthedocs.io/en/stable/)
  * ORM**: [Motor](https://motor.readthedocs.io/) (asynchrone driver)

* Java
  * Officiële Driver: [MongoDB Java Driver](https://www.mongodb.com/docs/drivers/java-drivers/)
  * ORM**: [Morphia](https://morphia.dev/)

* C# / .NET
  * Officiële Driver: [MongoDB .NET Driver](https://www.mongodb.com/docs/drivers/csharp/)
  * ORM**: [MongoFramework](https://github.com/TurnerSoftware/MongoFramework)

* Go 
  * Officiële Driver: [MongoDB Go Driver](https://www.mongodb.com/docs/drivers/go/current/)

* PHP
  * Officiële Driver: [MongoDB PHP Library](https://www.php.net/manual/en/set.mongodb.php)
  * ORM**: [Doctrine MongoDB ODM](https://github.com/doctrine/mongodb-odm)

* Ruby 
  * Officiële Driver: [MongoDB Ruby Driver](https://www.mongodb.com/docs/drivers/ruby/)
  * ODM*: [Mongoid](https://docs.mongodb.com/mongoid/current/)

* C++ 
  * Officiële Driver: [MongoDB C++ Driver (mongocxx)](https://mongocxx.org/)

* Swift 
  * Community Driver: [MongoSwift](https://github.com/mongodb/mongo-swift-driver)

> *ODM: Object Document Mapper: een tool waarmee men kan communiceren met de MongoDB-database met behulp van JavaScript-objecten.
>
> **ORM: Object Relational Mapping: een methode om objecten in de database losjes te koppelen aan een gegevensopslag.

## Waarvoor wordt het gebruikt
* Content Management Systemen (CMS)
* E-commerce Platforms
* Real-time Analytics
* Internet of Things (IoT)
* ...

# Docker
##  Inleiding tot Docker
<img src="https://blog.codewithdan.com/wp-content/uploads/2023/06/Docker-Logo.png" width=25% height=25% align="right">
Docker is een open-source platform dat het gemakkelijker maakt om software te ontwikkelen en delen. Het maakt gebruik van containertechnologie om applicaties te isoleren van het hostbesturingssysteem en een constante werkomgeving te bieden, ongeacht waar ze worden uitgevoerd. 

## Geschiedenis
Docker werd in maart 2013 geïntroduceerd door Solomon Hykes van dotCloud en maakte gebruik van LXC (Linux Containers). Al snel werd Docker populair vanwege de eenvoud en efficiëntie die het bood.

In juni 2013 werd Docker als open-source project vrijgegeven, wat leidde tot snelle groei en brede adoptie door ontwikkelaars. In oktober 2013 hernoemde dotCloud zichzelf naar Docker, Inc., om zich volledig te richten op Docker. In juni 2014 werd Docker 1.0 uitgebracht, wat markeerde dat het project stabiel en klaar voor productiegebruik was.

Na Docker 1.0 introduceerde Docker, Inc. diverse tools zoals Docker Hub, Docker Compose en Docker Swarm om het gebruik van containers te vergemakkelijken. In 2017 werd de integratie met Kubernetes versterkt, waardoor Docker-containers eenvoudig in Kubernetes-clusters gebruikt konden worden.

Docker Desktop werd geïntroduceerd om ontwikkelaars te helpen Docker op hun lokale machines te gebruiken, wat DevOps-werkstromen vereenvoudigde. Ondanks de populariteit kreeg Docker te maken met concurrentie en verkocht in 2019 zijn enterprise business aan Mirantis om zich te focussen op open-source en ontwikkelaarstools. Docker blijft een cruciaal onderdeel van moderne DevOps-praktijken en cloud-native applicaties.

## Belangrijkste concepten
Er zijn een aantal concepten die belangrijk zijn om te begrijpen vooraleer men met Docker kan beginnen werken. Hieronder een beknopte oplijsting van een aantal van deze concepten.

### Image
Een image is een soort blauwdruk voor het maken van containers. Deze bevat alle benodigde code, dependencies en tool om een applicatie te draaien.

### Container
Containers zijn een soort lichtgewicht, geïsoleerde doos die alles bevatten om een applicatie te laten draaien. Ze kunnen snel opgestart en afgesloten worden, waardoor de ontwikkelings-, test- en implementatiecycli versnelt wordt.

### Dockerfile
Een dockerfile bevat instructies om een Docker-image aan te maken. Het gebruik van zo'n dockerfile maakt het gemakkelijk om uw applicaties in een consistente en geautomatiseerde manier te verpakken, zodat het overal kan worden uitgevoerd.
> [Klik hier voor meer informatie over het gebruik van dockerfiles.](https://github.com/KayleighWallentin/IT-Landscape/wiki/4.-Dockerfile-&-Docker-Compose)

### Docker Hub
Docker Hub is een cloudgebaseerd platform waar men images kan vinden en delen. Het geeft ontwikkelaars snel en gemakkelijke toegang tot vooraf gebouwde images voor software, tools en frameworks.


# Home

## Inleiding tot Docker
Opgericht in 2008 door _Solomen Hykes_, _Sebastien Pahl_ en _Kamel Founadi_ onder de naam dotCloud.

Docker is een platform dat het bouwen, delen en uitvoeren van applicaties in geïsoleerde omgevingen, bekend als containers, mogelijk maakt. Deze containers bevatten alles wat nodig is om een applicatie uit te voeren, inclusief code, runtime, systeemgereedschappen en afhankelijkheden. Docker wordt veel gebruikt vanwege zijn draagbaarheid, efficiëntie, schaalbaarheid en consistentie in verschillende omgevingen.

Docker wordt vandaag de dag breed toegepast in verschillende domeinen van softwareontwikkeling en IT-infrastructuur. De primaire functie van Docker is om applicaties in consistente omgevinge te bouwen, ongeacht hun besturingssyteem.

Docker debuteerde voor het publiek in Santa Clara op PyCon in 2013. Het werdt uitgebracht als open-source in maart 2013. Destijds gebruikte het LXC als standaarduitvoeringsomgeving

![Docker logo](https://www.docker.com/app/uploads/2023/08/logo-guide-logos-1.svg)

## Installatie Instructies
In het volgende onderdeel zullen we het hebben over het installatie process van Docker. Dit kan gedaan worden door onderstaande stappen in volgorde uit te voeren.
**1. Installeer Docker desktop via https://www.docker.com/101-tutorial/**
![image](https://github.com/user-attachments/assets/fc596a73-fb02-4bcb-ab09-b62a28f64875)

**2. Type het volgende command in je terminal `docker run -dp 80:80 docker/getting-started`**
![image](https://github.com/user-attachments/assets/055c4c84-4274-47cf-b752-5bc1803f04cf)
Dit zal een website hebben opgestart waarbij verdere uitleg staat over Docker.

**Tip!:** Je kunt checken of dit gelukt is door op Docker Desktop te kijken in de _Containers_ tab.
![image](https://github.com/user-attachments/assets/ed5566a8-2606-48d0-8600-cb9c53015ee4)

## Basiscommando's
Docker heeft verschillende commando's met verschillende functies en bedoeling. Hieronder staan enkele van de basiscommando's met wat uitleg en context.

**Tip!:** Ben je een commando vergeten? Maak gebruik van de Docker cheatsheet hieronder vermeld!
`https://docs.docker.com/get-started/docker_cheatsheet.pdf`

**1. docker run --name <container_image> <image_name>**

Dit is het commando wat we zojuist gebruikt hebben om beide een container te creëren en op te starten. Deze ziet eruit als volgt.
![image](https://github.com/user-attachments/assets/055c4c84-4274-47cf-b752-5bc1803f04cf)

**2. docker ps (--all)**

Dit commando wordt gebruikt om een lijst te genereren van alle runnende containers. Deze kan aangepast worden door `--all` toe te voegen aan het einde voor ook een lijst te krijgen van alle _NIET_ runnende containers. Dit ziet eruit als volgt.
![image](https://github.com/user-attachments/assets/090de9cd-9447-4eb4-b836-96235ced6e67)

**3. docker stop <container_id>**

Dit commando wordt gebruikt voor een container stop te zetten. Houd in gedachten, hierbij wordt de _CONTAINER ID_ gevraagt, **NIET** de naam van de container.
![image](https://github.com/user-attachments/assets/83629bca-695c-4aab-80c1-61946133eef8)

**Tip!:** Je vindt het container id met gebruik van het vorige commando!

**4. docker start <container_name> (of) <container_id>**

Dit commando wordt gebruikt voor een container terug op te starten zoals volgt.
![image](https://github.com/user-attachments/assets/325293bf-0ba2-4e6d-bad4-cfbd8d0dd4f1)


**5. docker rm (-f) <container_id>**

Dit commando wordt gebruikt om containers te verwijderen. Met behulp van de `-f` kan dit geforceert worden en wordt de container gestopt en verwijdert in één commando.
![image](https://github.com/user-attachments/assets/c1794a22-398f-435a-8490-9166bae30733)

**6. docker container stats**

Dit is een commando wat gebruikt wordt om te zien wat voor bronnen je containers gebruiken en hoeveel. Dit is een constant runnende functie. Om deze te stoppen. Druk op `CTRL+C`.
![image](https://github.com/user-attachments/assets/27fcc3ac-8f27-4853-9774-bac1d4308440)


**7. docker --help**

Dit is een handig commando in het geval dat je een commando vergeten bent of je docker cheat sheet niet bij de hand hebt. Het resultaat ervan ziet eruit als volgt.
![image](https://github.com/user-attachments/assets/9ff8d7aa-b428-4c1f-a95b-9b012f6600dd)






## Dockerfile
Docker kan automatisch images bouwen door instructies van een Dockerfile te lezen. Een dockerfile is een tekstdocument dat alle opdrachten bevat die een gebruiker op de opdrachtregel kan aanroepen om een image te maken.

**VOORBEELD**

In voorafgaande instructies hebben we al enkele keren een dockerfile gebruikt en een varia aan instructies. Deze zal ik dus hergebruiken voor het onderstaande voorbeeld.

**1. docker run --name <container_image> <image_name>**
* Docker: Dit zorgt ervoor dat we de docker interface gebruiken
* run: Dit verteld Docker om een nieuwe container te maken en op te starten op basis van een image
* --name <container_image>: Dit bepaalt de naam van de container
* <image_name>: Dit is de naam van de image die gebruikt wordt om de container te creëren

![image](https://github.com/user-attachments/assets/055c4c84-4274-47cf-b752-5bc1803f04cf)



## Dockercompose
Docker Compose is een tool voor het definiëren en het uitvoeren van multicontainerapplicaties. Docker Compose vereenvoudigt de controle over de volledige applicatiestack wat het gemakkelijk maakt om services, netwerken en volumes te beheren in één YAML-configuratiebestand.


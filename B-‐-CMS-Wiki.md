# Wat is een CMS?

CMS staat voor _content management system_. CMS is computersoftware of een applicatie die een database gebruikt om alle content te beheren, en het kan gebruikt worden bij het ontwikkelen van een website. Enkele voorbeelden van een CMS zijn Drupal, (waar we het later verder over zullen hebben), Wordpress, Magento, Wix, Squarespace, etc.

De bedoeling van deze systemen is het maken van een applicatie die later beheerd kan worden door de klant zelf zonder veel tussenstand van een programmeur of IT deskundige.


![image](https://github.com/user-attachments/assets/4535a299-82b8-4530-bd9e-405dec04e49f)


# Starten van een CMS met behulp van Docker

Hierbij zullen wij, zoals eerder vermeld, gebruik maken van Drupal. Dit doen we uit persoonlijk nieuwsgierigheid.

## **Stap 1:** Terminal klaarzetten
Open je terminal en zorg dat je in de docker app zit zoals hieronder. Dit wordt gedaan met behulp van het `cd` (Change Directory) commando.

![image](https://github.com/user-attachments/assets/de4d34dd-f763-4dfd-ac95-231ca57ef444)


## **Stap 2:** Drupal Image downloaden/vinden
In de onderstaande afbeelding wordt de volgende code gebruikt `docker run --name some-drupal -p 8080:80 -d drupal`.
* `docker run` = Het maken en uitvoeren van de image
* `--name DrupalWebsite` = Onze image een naam geven
* `-p 8080:80` = Port identificatie

![image](https://github.com/user-attachments/assets/1894ed55-497f-4b2c-a28f-5654cf4ebc2e)

Na dat je dit commando uitvoert zal je port 8080:80 open staan en kan je naar deze link gaan `localhost:8080`. Dit zal je naar de Drupal installatie pagina brengen om je website op te zetten. Deze hoort eruit te zien als volgt.

![image](https://github.com/user-attachments/assets/7c06bca1-fc26-4067-b699-f70c0676027b)


## **Stap 3:** Website opzetten
Als eerst kan je al beginnen met het selecteren van een taal van jouw voorkeur voor de website.

### **Installatie profiel**
Wij zullen hiervoor het standaard profiel gebruiken sinds dit komt met de meest voorkomende features die pre-configured komen.

![image](https://github.com/user-attachments/assets/31379627-7a73-4e52-9d06-cfb7abd1f971)


#### **Database creëren**
Voor dat we onze database creëren met behulp van het 2de commando zullen we eerste en network moeten maken. Dit kan zeer simpel met het volgende commando.

`docker network create some-network`

Nu kunnen we het onderstaande commando gebruiken voor onze database te maken. Vergeet niet enkele lijnen aan te passen naar keuze. Hieronder volgt wat uitleg over wat de de commando exact doet.

`docker run -d --name dbDrupal --network docker-network -e MYSQL_DATABASE=drupal -e MYSQL_USER=simonheims -e MYSQL_PASSWORD=password -e MYSQL_ROOT_PASSWORD=password mysql:5.7`

* `--name dbDrupal` = Hier wordt de naam gekozen voor de docker container, deze mag veranderd worden.
* `--network docker-network` = Hier wordt het netwerk gekozen dat gebruikt zal worden. Gebruik hier dezelfde naam die je gekozen hebt bij het creëren van je netwerk.
* `MYSQL_DATABASE=drupal` = Hier wordt de naam van de database gekozen. Deze kan ook veranderd worden naar keuze.
* `MYSQL_USER=simonheims` = Hier wordt de username gekozen. Deze kan ook veranderd worden naar keuze.
* `MYSQL_PASSWORD=password` = Hier wordt het wachtwoord gekozen voor de user. Deze kan ook veranderd worden naar keuze.
* `MYSQL_ROOT_PASSWORD=password` Hier wordt het wachtwoord gekozen voor de superuser. Deze kan ook veranderd worden naar keuze.
* `mysql:5.7` = Hier wordt de sql versie gekozen die gebruikt zal worden.

## **Database instellen**

Bij deze stap zullen het onze database opstellen die we nodig hebben voor website gerelateerde data te bewaren. Ik gebruik hiervoor de standaard naming convenction voor databases en noem mij database _dbDrupal_ aangezien dit mijn enige Drupal gerelateerde database zal zijn. Andere gegevens zoals de databasegebruikersnaam en databasewachtwoord worden automatisch aangevuld op basis van je Docker log-in gegevens.

![image](https://github.com/user-attachments/assets/7020ab73-9484-49d3-a2f6-697bacf4a927)
![image](https://github.com/user-attachments/assets/a87abb86-1d5b-47fb-a4c7-ef04fc2a66ef)

***

**NOTE!** De waakzame onder ons zullen gezien hebben dat we de stap _Vereisten controleren_ overgeslagen hebben. Dit komt omdat er op mijn system op het moment van creatie geen problemen waren met het systeem en de controle vlakkeloos liep. _**Dit is niet gegarandeert op ieder systeem!**_

***














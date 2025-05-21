# Wat is CI/CD?
CI/CD pipeline is een combinatie van _Continues Integration_ en _Continues Delivery_. Deze pipelines bestaan uit geautomatiseerde stappen die gemaakt zijn om de vooruitgang van applicatieontwikkeling simpeler te maken.

![image](https://github.com/user-attachments/assets/631d1857-97e8-4c6e-82bb-3a96eb4b9806)

## Wat is Continues Integration (CI)?

**Continues Integration** is een aanpak waarbij ontwikkelingsteams regelmatig incrementele wijzigingen in de code implementeren en testen. Deze wijzigingen worden vervolgens samengevoegd in een gedeelde, centrale opslagplaats. Deze repository kent versiebeheer, waardoor ontwikkelaars updates kunnen bekijken en indien nodig terug kunnen gaan naar eerdere versies. Deze iteraties, zogenaamde 'check-ins', kunnen meerdere keren per dag plaatsvinden tijdens de ontwikkelingscyclus. Elke wijziging wordt gecontroleerd door een geautomatiseerde build en tests om ervoor te zorgen dat problemen in de code snel kunnen worden geïdentificeerd en opgelost.

## Wat is Continues Delivery (CD)?

CI automatiseert ontwikkeling en testen, maar **Continues Delivery** (CD) sluit de cyclus door aspecten van de softwarelevering te automatiseren. Terwijl de feedback wordt verwerkt en oplossingen worden geïmplementeerd, worden deze wijzigingen automatisch geüpload totdat het team de beslissing neemt om de applicatie richting productiefase te verplaatsen. CD resulteert in een implementeerbaar product, maar is afhankelijk van menselijke autorisatie om producten uit te rollen, zodat teams kunnen beslissen wat er moet worden gelanceerd en wanneer. Hierdoor kunnen ontwikkelaars de applicatie blijven verfijnen voordat deze aan de eindgebruiker wordt overgedragen.

Wat is continue implementatie?

## Wat zijn de voornaamste voordelen?
* **Snellere feedback**

Via een pipeline kunnen gebruikers en testers direct feedback geven wat dan weer direct terug komt bij het ontwikkelingsteam om aan te werken.

* **Kortere testcyclussen**

Bij traditionele ontwikkeling worden er vaak volledige producten meermaals getest wat leidt tot lange en complexe testfases. Door gebruik te maken van een pipeline en daardoor dus kleinere hoeveelheden code wordt de testfase aanzienlijk vermindert.

* **Code van hogere kwaliteit**

Kleine en stapsgewijze aanpassingen zijn gemakkelijker te beoordelen op kwaliteit en efficiency. Ook kunnen eventuele problemen en bugs in de code vroegtijdig worden gezien en kunnen eerder in het proces opgelost worden. Dit zorgt voor een algemene betere kwaliteit van code.

# Hoe opzetten van een CI/CD pipeline
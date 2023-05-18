![](media/image1.jpg){width="3.6875in" height="1.2291666666666667in"}

**Azure naamgevingsconventie**

Versie: 0.8

Datum: 17-5-2023

Auteur: R. van der Mieden

Inhoudsopgave

[1 Naamgevingsconventie
[4](#naamgevingsconventie)](#naamgevingsconventie)

[1.1 Introductie [4](#introductie)](#introductie)

[2 Generieke kaders [5](#generieke-kaders)](#generieke-kaders)

[2.1 Generieke naamgevingsconventie
[5](#generieke-naamgevingsconventie)](#generieke-naamgevingsconventie)

[2.1.1 Voorbeeld Resource Group
[5](#voorbeeld-resource-group)](#voorbeeld-resource-group)

[2.2 Variant 1: Geen streepje (hyphen)
[5](#variant-1-geen-streepje-hyphen)](#variant-1-geen-streepje-hyphen)

[2.2.1 Voorbeeld storage account
[5](#voorbeeld-storage-account)](#voorbeeld-storage-account)

[2.3 Variant 2: Virtuele Machine
[6](#variant-2-virtuele-machine)](#variant-2-virtuele-machine)

[2.3.1 Voorbeeld Virtuele machine
[6](#voorbeeld-virtuele-machine)](#voorbeeld-virtuele-machine)

[2.4 Variant 3: Subnets [6](#variant-3-subnets)](#variant-3-subnets)

[2.4.1 Voorbeeld Subnet [6](#voorbeeld-subnet)](#voorbeeld-subnet)

[2.5 Variant 4: Resources afhankelijk of gerelateerd aan andere
resources
[7](#variant-4-resources-afhankelijk-of-gerelateerd-aan-andere-resources)](#variant-4-resources-afhankelijk-of-gerelateerd-aan-andere-resources)

[2.5.1 Voorbeeld NSG [7](#voorbeeld-nsg)](#voorbeeld-nsg)

[2.6 Variant 5: Azure SQL Databases
[7](#variant-5-azure-sql-databases)](#variant-5-azure-sql-databases)

[2.7 Variant 6: Subscriptie naamgeving
[8](#variant-6-subscriptie-naamgeving)](#variant-6-subscriptie-naamgeving)

[2.7.1 Voorbeeld Subscriptie
[8](#voorbeeld-subscriptie)](#voorbeeld-subscriptie)

[2.8 Variant 7: Subscriptie unieke resources
[9](#variant-7-subscriptie-unieke-resources)](#variant-7-subscriptie-unieke-resources)

[2.8.1 Voorbeeld Key Vault
[9](#voorbeeld-key-vault)](#voorbeeld-key-vault)

[2.9 Variant 8: ASG-conventie
[9](#variant-8-asg-conventie)](#variant-8-asg-conventie)

[2.9.1 Voorbeeld ASG [9](#voorbeeld-asg)](#voorbeeld-asg)

[2.10 Variant 9: Key Vault attributen
[10](#variant-9-key-vault-attributen)](#variant-9-key-vault-attributen)

[2.10.1 Voorbeeld Key Vault secret
[10](#voorbeeld-key-vault-secret)](#voorbeeld-key-vault-secret)

[2.11 Variant 10: Sub resource Resource Group
[10](#variant-10-sub-resource-resource-group)](#variant-10-sub-resource-resource-group)

[3 Resource eigenschappen (properties)
[11](#resource-eigenschappen-properties)](#resource-eigenschappen-properties)

[3.1 Azure Load Balancer
[11](#azure-load-balancer)](#azure-load-balancer)

[3.2 Application Gateway
[11](#application-gateway)](#application-gateway)

[3.3 Azure Kubernetes Services (AKS)
[11](#azure-kubernetes-services-aks)](#azure-kubernetes-services-aks)

[4 Voorbeeld naamgevingen per resource
[12](#voorbeeld-naamgevingen-per-resource)](#voorbeeld-naamgevingen-per-resource)

Document-informatie

  ------------------ ------------------------- ------------------ -------------
  **Projectnaam:**   Programma Eigentijdse ICT                    

  **Programma        Cor Soeters               **Versie:**        0.8
  Manager**                                                       

  **Titel:**                                   **Versiedatum:**   17-5-2023

  **Akkoord door:**                            **Datum akkoord:** 
  ------------------ ------------------------- ------------------ -------------

Distributielijst

  ----------------------------------------------------------------------------
  **Naam**         **Versie**        **Bedrijf**   **Functie**
  ---------------- ----------------- ------------- ---------------------------
                                                   

                                                   

                                                   

                                                   

                                                   

                                                   

                                                   
  ----------------------------------------------------------------------------

Documentversies

  ---------------------------------------------------------------------------------------------
  **Versie**   **Versie-datum**   **Aangepast   **Omschrijving**   **Naam bestand**
                                  door**                           
  ------------ ------------------ ------------- ------------------ ----------------------------
  0.1          10-05-2023         R. van der    Initiële versie    Naamgevingsconventie Azure
                                  Mieden                           

  0.8          17-05-2023         R. van der    Reviewwaardige     Naamgevingsconventie Azure
                                  Mieden        versie             

                                                                   

                                                                   

                                                                   

                                                                   

                                                                   
  ---------------------------------------------------------------------------------------------

# Naamgevingsconventie

Dit document beschrijft de naamgevingsconventie die geldig is binnen de
Azure tenant van de gemeente Westland en Midden Delfland. Dit document
geeft invulling aan het architectuur kader "De standaard
naamgevingsconventie is gebaseerd op de richtlijnen van Microsoft" uit
het [Cloud
architectuurkaders.docx](https://gemeentewestlandnl.sharepoint.com/:w:/r/sites/EigentijdseICT/Gedeelde%20documenten/General/Architectuur/Cloud%20architectuurkaders.docx?d=wd1068f209acd4f52b3d5e7ff89642658&csf=1&web=1&e=M52Gb0)
document.

De naamgevingsconventie voor de beide gemeenten is een organisatie
specifieke vertaling van de best practises van Microsoft. Deze staan wat
afkortingen betreft
[hier](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations)
en wat conventie betreft
[hier](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)
beschreven.

## Introductie

Azure gebruikt namen om resources binnen een Azure tenant te
identificeren. Daarnaast is het mogelijk tags toe te voegen aan de
meeste Azure resources waarmee additionele logica toegevoegd kan worden
aan een resource. De combinatie van een naam en een tag maakt het
mogelijk te filteren, te sorteren of een query op een resource uit te
voeren. Hierdoor is het niet direct noodzakelijk alle logica al in de
naam te hebben, maar enige logica in de naamgeving is doorgaans wel
gemakkelijk. Zowel in deployment templates en scripts, als ook in de
designs. Daarnaast vereist Azure voor een aantal resources global unieke
naamgeving en hebben een aantal resources limitaties wat betreft aantal
en type karakters in een naam. Hierdoor is het vaststellen van een
naamgevingsconventie essentieel voor het gebruik van Azure.

# Generieke kaders

De volgende kaders zijn generiek van toepassing op de naamgeving van
resources:

-   Binnen de scope van een resource dient de naam uniek te zijn. Zie
    [MS
    documentatie](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/resource-name-rules).

-   Resource types hebben limitaties betreffende aantal en type
    karakters die in de naam gebruikt kunnen worden. Zie [MS
    documentatie.](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/resource-name-rules)

-   De afkorting die in sommige varianten toegepast wordt voor de
    gemeenten zijn:

    -   WL: Gemeente Westland

    -   MD: Gemeente Middendelfland

## Generieke naamgevingsconventie

Resources die uitgerold worden in Azure dienen de volgende generieke
naamgevingsconventie te volgen. Namen zijn altijd in "lower case"
geschreven.

+----------------------+-----------------------------------------------+
| **Sectie**           | **Waarde**                                    |
+======================+===============================================+
| \<resource naam\>    | \<resource type                               |
|                      | afk                                           |
|                      | orting\>-\<environment\>-\<applicatie/service |
|                      | name\>-\<increment\>                          |
+----------------------+-----------------------------------------------+
| Resource type        | [Zie best practises van                       |
| afkorting            | Microsoft](https://docs.microsoft.c           |
|                      | om/en-us/azure/cloud-adoption-framework/ready |
|                      | /azure-best-practices/resource-abbreviations) |
+----------------------+-----------------------------------------------+
| Omgeving             | De omgeving waarin de resource uitgerold      |
|                      | wordt, zoals:                                 |
|                      |                                               |
|                      | \"o\"/ \"t\"/ \"a\"/ \"p\"/"c". (De "c" staat |
|                      | voor cursus)                                  |
+----------------------+-----------------------------------------------+
| Applicatie / Service | Een max 7-letterige afkorting van de          |
| Name                 | applicatie of de services waar de resource    |
|                      | voor uitgerold wordt.                         |
+----------------------+-----------------------------------------------+
| Increment            | Een 2-digit increment nummer                  |
+----------------------+-----------------------------------------------+

### Voorbeeld Resource Group

**rg-p-key2fin-01** (Resource Group in productie voor de applicatie
Key2Financien).

## Variant 1: Geen streepje (hyphen)

Deze naamgevingconventie is van toepassing voor die resources die geen
hyphens ondersteunen, zoals Storage Accounts, File Share Accounts, etc.

+-----------------------+----------------------------------------------+
| **Sectie**            | **Waarde**                                   |
+=======================+==============================================+
| \<resource naam\>     | \<resource type                              |
|                       | afkorting\>\<omgeving\>\<applicatie/service  |
|                       | name\>\<random id\>                          |
+-----------------------+----------------------------------------------+
| Resource type         | [Zie best practises van                      |
| afkorting             | Microsoft](https://docs.microsoft.com        |
|                       | /en-us/azure/cloud-adoption-framework/ready/ |
|                       | azure-best-practices/resource-abbreviations) |
+-----------------------+----------------------------------------------+
| Omgeving              | De omgeving waarin de resource uitgerold     |
|                       | wordt, zoals:                                |
|                       |                                              |
|                       | \"o\"/ \"t\"/ \"a\"/ \"p\"/"c". (De "c"      |
|                       | staat voor cursus).                          |
+-----------------------+----------------------------------------------+
| Applicatie / Service  | Een max 7-letterige afkorting van de         |
| Name                  | applicatie of de services waar de resource   |
|                       | voor uitgerold wordt.                        |
+-----------------------+----------------------------------------------+
| Random ID             | Een 6-digit random ID                        |
+-----------------------+----------------------------------------------+

### Voorbeeld storage account

**stpkey2fin36dk98** (Storage account in een productie omgeving voor
Key2Financiën met een random ID van 36dk98)

## Variant 2: Virtuele Machine

De Virtuele Machine (VM) is naar verwachting een veel gebruikte
resource. Deze Azure resource kan uit 64 karakters bestaan, maar het
Windows OS limiteert echter tot 15 karakters (NetBios restrictie). Om
verwarring te voorkomen wordt de Azure resource naam van een Virtuele
Machine gelijk gehouden met de OS hostname. Hierdoor geldt de limiet van
15 karakters voor de Azure Resource naam ook voor een VM.

+-----------------------+----------------------------------------------+
| **Sectie**            | **Waarde**                                   |
+=======================+==============================================+
| \<Resource naam\>     | \<resource type                              |
|                       | afkorting\>\<gemeente\>-\<applicatie/service |
|                       | name\>-\<omgeving\>\<1 increment nummer\>    |
+-----------------------+----------------------------------------------+
| Resource type         | [Zie best practises van                      |
| afkorting             | Microsoft](https://docs.microsoft.com        |
|                       | /en-us/azure/cloud-adoption-framework/ready/ |
|                       | azure-best-practices/resource-abbreviations) |
+-----------------------+----------------------------------------------+
| Gemeente              | WL (Westland) of MD (Midden Delfland)        |
+-----------------------+----------------------------------------------+
| Omgeving              | De omgeving waarin de resource uitgerold     |
|                       | wordt, zoals:                                |
|                       |                                              |
|                       | \"o\"/ \"t\"/ \"a\"/ \"p\"/"c". (De "c"      |
|                       | staat voor cursus).                          |
+-----------------------+----------------------------------------------+
| Applicatie / Service  | Een max 7-letterige afkorting van de         |
| Name                  | applicatie of de services waar de resource   |
|                       | voor uitgerold wordt.                        |
+-----------------------+----------------------------------------------+
| Increment             | Een 1-digit increment nummer                 |
+-----------------------+----------------------------------------------+

### Voorbeeld Virtuele machine

**vmwl-key2fin-t1** (Virtuele Machine in test voor gemeente Westland met
de applicatie Key2Financiën).

## Variant 3: Subnets

Het zoneringsconcept wordt ingevuld met behulp van segmentatie op basis
van subnetten die beveiligd worden door een of meerdere
beveiligingsmaatregelen. Om onderscheid te maken tussen de verschillende
zones wordt de desbetreffende zone in de naam van het subnet verwerkt.
Zo is altijd in een enkel oogopslag te zien tot welke zone het subnet en
de resources in dat subnet behoren.

+-----------------+----------------------------------------------------+
| **Sectie**      | **Waarde**                                         |
+=================+====================================================+
| \<Resource      | \<resource type                                    |
| naam\>          | afko                                               |
|                 | rting\>-\<omgeving\>-\<zone\>-\<applicatie/service |
|                 | name\>-\<2-digit increment nummer\>                |
+-----------------+----------------------------------------------------+
| Resource type   | [Zie best practises van                            |
| afkorting       | Microsoft](https://docs.m                          |
|                 | icrosoft.com/en-us/azure/cloud-adoption-framework/ |
|                 | ready/azure-best-practices/resource-abbreviations) |
+-----------------+----------------------------------------------------+
| Omgeving        | De omgeving waarin de resource uitgerold wordt,    |
|                 | zoals:                                             |
|                 |                                                    |
|                 | \"o\"/ \"t\"/ \"a\"/ \"p\"/"c". (De "c" staat voor |
|                 | cursus).                                           |
+-----------------+----------------------------------------------------+
| Zone            | sv (semi-vertrouwd), vt (vertrouwd), zv            |
|                 | (zeer-vertrouwd), mgmt (Management)                |
+-----------------+----------------------------------------------------+
| Applicatie /    | Een max 7-letterige afkorting van de applicatie of |
| Service Name    | de services waar de resource voor uitgerold wordt. |
+-----------------+----------------------------------------------------+
| Increment       | Een 2-digit increment nummer                       |
+-----------------+----------------------------------------------------+

### Voorbeeld Subnet

**snet-p-vt-key2fin-01** (Subnet in de vertrouwde zone in productie voor
de applicatie Key2Financiën).

## Variant 4: Resources afhankelijk of gerelateerd aan andere resources

Sommige resources zijn gerelateerd aan of afhankelijk van andere
resources. Voorbeelden hiervan zijn een netwerk interface card of een
OS-disk van een Virtual Machine, een NSG gekoppeld aan een subnet of een
Private Endpoint aan een Azure PaaS resource. Met uitzondering van de
Azure SQL database (zie variant 5) is de volgende conventie van
toepassing voor deze resources:

  -----------------------------------------------------------------------
  **Sectie**               **Waarde**
  ------------------------ ----------------------------------------------
  \<Resource naam\>        \<Resource type afkorting\>-\<naam van de
                           gerelateerde resource\>

  -----------------------------------------------------------------------

### Voorbeeld NSG

**nsg-snet-p-vt-key2fin-01** (NSG geassocieerd aan het Subnet
snet-p-vt-key2fin-01).

## Variant 5: Azure SQL Databases

Op een Azure SQL server kunnen meerdere databases gehost worden. Elke
database kan een eigen doel hebben. Om dit doel te definiëren en de
relatie met de SQL-server inzichtelijk te maken is de volgende conventie
voor Azure SQL databases van toepassing:

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Sectie**           **Waarde**
  -------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------
  \<resource naam\>    \<Resource type afkorting\>-\<omschrijving\>-\<SQL-server naam\>

  Resource type        [Zie best practices van
  afkorting            Microsoft](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/naming-and-tagging#recommended-resource-type-prefixes)

  Omschrijving         Omschrijf het doel van de database.

  SQL-Server naam      De naam van de SQL-server waar de database op draait.
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Voorbeeld SQL-database

**sqldb-stagingdatabase-sql-p-key2fin-01** (Een SQL Database genaamd
stagingdatabase welke draait op de databaseserver sql-p-key2fin-01)

##  {#section .unnumbered}

## Variant 6: Subscriptie naamgeving

Een subscriptie vormt een demarcatiepunt binnen een landing zone. Indien
er specifieke afdelingen of teams specifieke rechten nodig hebben in een
applicatie landschap, dan wordt dit doorgaans op subscriptie niveau
gedaan. Daarnaast wordt het onderscheid tussen productie en
non-productie systemen op subscriptieniveau gelegd. Om dit te
faciliteren is een conventie in de naamgeving van een subscriptie
vereist. Deze zal af moeten wijken van de generieke conventie.

+--------------------+-------------------------------------------------+
| **Sectie**         | **Waarde**                                      |
+====================+=================================================+
| \<resource naam\>  | \<Resource type                                 |
|                    | afkor                                           |
|                    | ting\>-\<gemeente\>-\<omgeving\>-\<subscription |
|                    | domein naam\>-\<2-digit increment nummer\>      |
+--------------------+-------------------------------------------------+
| Resource type      | [Zie best practices van                         |
| afkorting          | Microsoft](http                                 |
|                    | s://docs.microsoft.com/en-us/azure/cloud-adopti |
|                    | on-framework/ready/azure-best-practices/naming- |
|                    | and-tagging#recommended-resource-type-prefixes) |
+--------------------+-------------------------------------------------+
| domain naam        | Subscriptie domein naam. Mogelijke varianten    |
|                    | zijn:                                           |
|                    |                                                 |
|                    | -   burgerzaken                                 |
|                    |                                                 |
|                    | -   sociaaldomein                               |
|                    |                                                 |
|                    | -   ruimte                                      |
|                    |                                                 |
|                    | -   bedrijfsvoering                             |
|                    |                                                 |
|                    | -   \<Leveranciersnaam\> (Indien een externe    |
|                    |     partij verantwoordelijk is voor de          |
|                    |     resources in deze subscriptie).             |
+--------------------+-------------------------------------------------+
| omgeving           | De subscription specifieke omgeving, genaamd    |
|                    | "nonprod" of "prod".                            |
+--------------------+-------------------------------------------------+
| Increment          | Een 2-digit increment nummer                    |
+--------------------+-------------------------------------------------+

### Voorbeeld Subscriptie

**sub-wl-prod-ruimte-01** (subscriptie in gemeente Westland in de
productie omgeving van het domein ruimte).

## Variant 7: Subscriptie unieke resources

Indien een resource uniek binnen een subscription is en wordt gebruikt
door andere resources (Een Key Vault bijvoorbeeld) is de volgende
conventie is van toepassing:

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Sectie**             **Waarde**
  ---------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------
  \<resource naam\>      \<Resource type afkorting\>-\<subscription omgeving\>-\<subscription domein naam\>

  Resource type          [Zie best practices van
  afkorting              Microsoft](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/naming-and-tagging#recommended-resource-type-prefixes)

  subscription domain    Subscription domein naam.
  naam                   

  subscription omgeving  De subscriptie specifieke omgeving, "nonprod" of "prod".
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Voorbeeld Key Vault

**kv-ruimte-nonprod** (Key Vault aanwezig in de nonprod subscriptie van
het domein Ruimte).

## Variant 8: ASG-conventie

Voor een ASG is een afwijkende naamgevingsconventie gewenst. Door het
doel in de naamgeving te verwerken is in een oogopslag te zien welke
functie de ASG ondersteund.

+----------------------+-----------------------------------------------+
| **Sectie**           | **Waarde**                                    |
+======================+===============================================+
| \<resource naam\>    | \<resource type                               |
|                      | afk                                           |
|                      | orting\>-\<environment\>-\<applicatie/service |
|                      | name\>-\<doel\>                               |
+----------------------+-----------------------------------------------+
| Resource type        | [Zie best practises van                       |
| afkorting            | Microsoft](https://docs.microsoft.c           |
|                      | om/en-us/azure/cloud-adoption-framework/ready |
|                      | /azure-best-practices/resource-abbreviations) |
+----------------------+-----------------------------------------------+
| Omgeving             | De omgeving waarin de resource uitgerold      |
|                      | wordt, zoals:                                 |
|                      |                                               |
|                      | \"o\"/ \"t\"/ \"a\"/ \"p\"/"c". (De "c" staat |
|                      | voor cursus).                                 |
+----------------------+-----------------------------------------------+
| Applicatie / Service | Een 3-letterige afkorting van de applicatie   |
| Name                 | of de services waar de resource voor          |
|                      | uitgerold wordt.                              |
+----------------------+-----------------------------------------------+
| Doel                 | Het functionele doel van de ASG, bijvoorbeeld |
|                      | tier1, tier2, tier3, web, app, or db, etc.    |
+----------------------+-----------------------------------------------+

### Voorbeeld ASG

**asg-p-tier2-key2fin** (ASG op een Tier2 resource die aanwezig is in de
prod subscruptie behorende bij de applicatie Key2financien.

## Variant 9: Key Vault attributen

De Key Vault heeft een aantal attributen zoals keys, secrets en
certificates. Dit onderscheid kan met onderstaande conventie gemaakt
worden.

+----------------------+-----------------------------------------------+
| **Sectie**           | **Waarde**                                    |
+======================+===============================================+
| \<attribuut naam\>   | \<resource type                               |
|                      | a                                             |
|                      | fkorting\>-\<environment\>-applicatie/service |
|                      | name\>-\<doel\>-\<increment\>                 |
+----------------------+-----------------------------------------------+
| Resource type        | \"key\" / \"sec\" / \"cer\"                   |
| afkorting            |                                               |
+----------------------+-----------------------------------------------+
| Omgeving             | De omgeving waarin de resource uitgerold      |
|                      | wordt, zoals:                                 |
|                      |                                               |
|                      | \"o\"/ \"t\"/ \"a\"/ \"p\"/"c". (De "c" staat |
|                      | voor cursus).                                 |
+----------------------+-----------------------------------------------+
| Applicatie / Service | Een 7-letterige afkorting van de applicatie   |
| Name                 | of de services waar de resource voor          |
|                      | uitgerold wordt.                              |
+----------------------+-----------------------------------------------+
| Increment            | Een 2-digit increment nummer                  |
+----------------------+-----------------------------------------------+

### Voorbeeld Key Vault secret

**sec-p-key2fin-01** (Secret opgeslagen in een Key Vault behorende bij
de productie applicatie van Key2Financien).

## Variant 10: Sub resource Resource Group

Het kan soms voorkomen dat het wenselijk is een verwijzing in een
Resource Group naam naar een specifieke sub resource op te nemen, zodat
de relatie inzichtelijk wordt. Een voorbeeld hiervan is de Application
Gateway en de bijbehorende WAF policy. Om rechten op een WAF policy te
geven aan een specifiek team kan er op een specifieke RG waar de WAF
policy in zit RBAC uitgegeven worden. De standaard naamgeving voorziet
niet in dit onderscheid. Hiervoor kan dus onderstaande conventie
gebruikt worden.

+----------------------+-----------------------------------------------+
| **Sectie**           | **Waarde**                                    |
+======================+===============================================+
| \<resource naam\>    | \<resource type afkorting\>-\<Sub-Resource    |
|                      | type                                          |
|                      | afk                                           |
|                      | orting\>-\<environment\>-\<applicatie/service |
|                      | name\>-\<increment\>                          |
+----------------------+-----------------------------------------------+
| Resource type        | [Zie best practises van                       |
| afkorting            | Microsoft](https://docs.microsoft.c           |
|                      | om/en-us/azure/cloud-adoption-framework/ready |
|                      | /azure-best-practices/resource-abbreviations) |
+----------------------+-----------------------------------------------+
| Sub-Resource type    | Een 4-letterige afkorting van de              |
| afkorting            | sub-resource.                                 |
+----------------------+-----------------------------------------------+
| Omgeving             | De omgeving waarin de resource uitgerold      |
|                      | wordt, zoals:                                 |
|                      |                                               |
|                      | \"o\"/ \"t\"/ \"a\"/ \"p\"/"c". (De "c" staat |
|                      | voor cursus).                                 |
+----------------------+-----------------------------------------------+
| Applicatie / Service | Een 7-letterige afkorting van de applicatie   |
| Name                 | of de services waar de resource voor          |
|                      | uitgerold wordt.                              |
+----------------------+-----------------------------------------------+
| Increment            | Een 2-digit increment nummer                  |
+----------------------+-----------------------------------------------+

# Resource eigenschappen (properties)

Sommige Azure resources vereisen naamgeving voor bepaalde properties. De
onderstaande tabellen beschrijven de conventies voor deze properties.

## Azure Load Balancer

  --------------------------------------------------------------------------
  **Property**   **Waarde**
  -------------- -----------------------------------------------------------
  LB Name        \<afkorting interne loadbalancer\>-\<subscription
                 omgeving\>-\<applicatie/service name\>

  Frontend IP    ftip-\<omgeving\>-\<application/service name\>

  Backend Pool   bkpl-\<omgeving\>-\<application/service name\>

  Health Probe   htpb-\<omgeving\>-\<application/service
                 name\>-\<protocol\>-\<portnr\>

  LB Rule        rule-\<omgeving\>-\<application/service
                 name\>-\<increment\>

                 
  --------------------------------------------------------------------------

Subscription omgeving: De subscription specifieke omgeving, "nonprod" of
"prod".

Omgeving: De omgeving waarin de resource uitgerold wordt, zoals: \"o\" /
\"t\" / \"a\" / \"p\", etc.

## Application Gateway

  -----------------------------------------------------------------------
  **Property**    **Waarde**
  --------------- -------------------------------------------------------
  Gateway Name    agw-\<int / ext\>-\<subscription
                  omgeving\>-\<application name/centrale subscription\>

  Frontend IP     ftip-\<omgeving\>-\<application/service name\>

  Backend Pool    bkpl-\<omgeving\>-\<application/service name\>

  Routing Rule    rule-\<omgeving\>-\<application/service
                  name\>-\<increment\>

  Listener        lsnr-\<routing rule name\>

  HTTP settings   \"http\" / \"https\"-\<omschrijving\> (max 80 chars)
  name            

  WAF Policy OPCO waf-\<app
                  afkorting\>-\<omgeving\>-\<AppGW-name\>-\<increment\>
  -----------------------------------------------------------------------

Subscription omgeving: De subscription specifieke omgeving, "nonprod" of
"prod".

Omgeving: De omgeving waarin de resource uitgerold wordt, zoals: \"o\" /
\"t\" / \"a\" / \"p\", etc.

## Azure Kubernetes Services (AKS)

  -----------------------------------------------------------------------
  **Property**     **Waarde**
  ---------------- ------------------------------------------------------
  Cluster Naam     aks-\<domain/application\>-\<subscription
                   omgeving\>-\<increment\>

  -----------------------------------------------------------------------

Subscription omgeving: De subscription specifieke omgeving, "nonprod" of
"prod".

Met behulp van verschillende Namespaces in het nonprod AKS cluster kan
vervolgens verder onderscheid gemaakt worden in omgevingen (test,
ontwikkel en acceptatie).

# Voorbeeld naamgevingen per resource

Naar aanleiding van bovenstaande naamgevingsconventie wordt in
onderstaande tabel voor enkele resources een voorbeeld gegeven. Hierdoor
wordt het makkelijker de naamgevingconventie te interpreteren en kan er
makkelijk in een design de juiste conventie vertaald worden naar de
praktijk. De 3-letterige applicatie afkorting in onderstaande
voorbeelden is "key2financien".

  -----------------------------------------------------------------------------------
  **Azure Resource**          **Voorbeeld**                            **Max Char
                                                                       Lengte**
  --------------------------- ---------------------------------------- --------------
  Subscription                sub-wl-prod-bedrijfsvoering-01           ?

  Resource Group              rg-p-key2fin-01                          90

  Resource Group with         rg-wafp-p-key2fin-01                     90
  sub-resource                                                         

  Virtual Machine             vmwl-key2fin-t1                          15 host name,
                                                                       64 resource
                                                                       name

  Network Interface           nic-vmwl-key2fin-t1                      80

  Disk (operating system)     osdisk-vmwl-key2fin-t1                   80

  Disk (data)                 datadisk01-vmwl-key2fin-t1               80

  Subnet                      snet-p-vt-key2fin-01                     80

  Network Security Group      nsg-snet-p-vt-key2fin-01                 80

  Application Security Group  asg-p-tier2-key2fin                      80

  Internal Load Balancer      lbi-prod- key2fin                        80

  Application Gateway         agw-ext-p- key2fin                       80

  SQL server                  sql-p-key2fin-01                         63

  SQL database                sqldb-stagingdatabase-sql-p-key2fin-01   128

  Azure function App          func-p-key2fin-01                        53

  Data Factory                adf-p-key2fin-01                         63

  Integration Runtime Data    ir-adf-p-key2fin-01                      ?
  Factory                                                              

  DataBricks Workspace        Dbw-p-key2fin-01                         30

  Log Analytics Workspace     log-prod-key2fin -01                     ?

  App Service Environment     plan-p-key2fin-01                        ?

  App Insights                appi-p-key2fin-01                        255

  Azure Key Vault             kv-ruimte-nonprod                        24

  Key Vault secret            sec-t-key2fin-01                         ?

  Subscription generic        rg-bedrijfsvoering-shared-nonprd         90
  Resource Group                                                       

  Storage Account             stpkey2fin36dk98                         24

  Private Link (Endpoint)     pl-stpkey2fin36dk98                      80

  System-assigned managed     adf-p-key2fin-01 (naam is gelijk aan     ?
  identity                    resource naam)                           

  Service Principle           spn-bedrijfsvoering-p-key2fin-01         ?

                                                                       
  -----------------------------------------------------------------------------------

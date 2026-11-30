# DRP: Pla de còpies de seguretat — Muntatges i Serveis Tècnics SL

## Resum de l'Escenari i Requisits (Anàlisi Inicial)

* **Volum total al servidor:** 420 GB (300 GB Projectes + 20 GB BBDD + 100 GB Carpetes Personals).
* **Equips clients:** 10 PCs amb Windows 11 (amb documents temporals locals).
* **Connexió a Internet:** Fibra òptica simètrica de 600 Mbps.
* **RTO (Temps màxim de recuperació):** < 4 hores per a Comptabilitat/Clients.
* **RPO (Pèrdua màxima de dades admesa):** 4 hores (BBDD) / 24 hores (resta de dades).
* **Retenció mínima:** 1 mes (30 dies).

---

## Fase 1: Treball Individual

### 1. Què copiar? (Priorització)

#### Classificació de les dades del servidor

| Dades | Volum | Criticitat | RPO Màxim | Justificació |
| :--- | :--- | :--- | :--- | :--- |
| **Bases de Dades (Comptabilitat/Clients)** | 20 GB | Alta / Crítica | 4 hores | Són el nucli operatiu de l'empresa. Tenen els requisits més estrictes (RPO i RTO inferiors a 4 hores) i pateixen canvis constants; sense elles, l'empresa quedaria bloquejada a nivell de facturació, comandes i gestió de clients. |
| **Documents de Projectes** | 300 GB | Mitjana-Alta | 24 hores | Són el capital intel·lectual i tècnic de la companyia (plànols i especificacions). Tenen un RPO de 24 hores, però perdre'ls suposaria aturar les instal·lacions i manteniments. |
| **Carpetes Personals dels Usuaris** | 100 GB | Mitjana-Baixa | 24 hores | Tenen menor criticitat immediata (RPO de 24 hores), tot i que contenen feina diària i documentació dels tècnics que cal protegir. |

#### Gestió dels 10 equips clients (Windows 11)

* **Cal fer còpia de seguretat periòdica dels equips?** No. Fer còpies contínues dels 10 sistemes operatius seria ineficient i redundant. En el seu lloc, es crearà **una única imatge del sistema** (amb eines com *Clonezilla* o *FOG*) del sistema operatiu base amb el programari corporatiu instal·lat per poder restaurar qualsevol equip en pocs minuts en cas d'avaria de disc.
* **Solució per als informes temporals de la carpeta *Documents*:** Configurar la redirecció de carpetes cap al servidor Ubuntu (mitjançant SMB o sincronització automàtica) perquè la carpeta *Documents* dels 10 clients es bolqui directament a les Carpetes Personals del servidor. D'aquesta manera, totes les dades crítiques dels tècnics queden centralitzades i protegides dins la política de còpies del servidor.

---

### 2. Periodicitat i Tipus de Còpia (Esquema GFS)

| Dades | Freqüència | Tipus de còpia | Horari | Rotació / Retenció (GFS) |
| :--- | :--- | :--- | :--- | :--- |
| **BBDD Comptabilitat/Clients** | Diària + Cada 4 h | Completa (nit) + Diferencial / Dump (dia) | 22:00 h / 10h, 14h, 18h | **Fill (Diària):** 7 dies / **Pare:** 4 setmanes / **Avi:** 6-12 mesos |
| **Projectes + Carpetes Usuaris (inclou Documents clients)** | Setmanal | Completa (Full) | Diumenge 01:00 h | **Pare (Setmanal):** 4-5 setmanes (cintes S1-S5) / **Avi:** Mensual |
| **Projectes + Carpetes Usuaris (inclou Documents clients)** | Diària (Dl-Ds) | Incremental *(o Diferencial si < 4 GB)* | 23:00 h | **Fill (Diària):** 7 dies (es sobreescriuen setmanalment) |

#### Justificació tècnica de l'estratègia

* **Bases de Dades (20 GB):** Com que el volum és inferior a 50 GB, es realitza una còpia completa diària a les 22:00 h i volcats (*dumps*) diferencials cada 4 hores durant la jornada laboral (10:00 h, 14:00 h i 18:00 h). Això garanteix el compliment estricte del **RPO de 4 hores**, manté la consistència de les dades en calent i permet restaurar en pocs minuts per complir el **RTO inferior a 4 hores**.
* **Projectes i Carpetes d'Usuaris (400 GB):** En superar els 50 GB totals, s'aplica una còpia completa setmanal (diumenge a la matinada per no saturar la xarxa) combinada amb còpies incrementals diàries (de dilluns a dissabte) assumint un volum de canvis diaris superior a 4 GB *(si en la pràctica les modificacions diàries fossin inferiors a 4 GB, s'aplicaria còpia diferencial per agilitzar la restauració)*.
* **Esquema de rotació *Grandfather-Father-Son* (Avi-Pare-Fill):**
  * **Fill (*Son* - Diària):** Còpies diàries de dilluns a dissabte que es van reutilitzant cada setmana.
  * **Pare (*Father* - Setmanal):** Cada diumenge es fa una còpia completa en una cinta dedicada per setmana (S1, S2, S3, S4 i S5), garantint l'historial mínim d'un mes exigit pel cas.
  * **Avi (*Grandfather* - Mensual/Anual):** L'última còpia completa de cada mes s'extreu de l'esquema de rotació setmanal per conservar-se a llarg termini (*archiving*), permetent recuperar fitxers modificats o esborrats accidentalment mesos enrere.

---

### 3. Mitjans i Ubicació (Regla 3-2-1)

#### Tipus de mitjans escollits

1. **Servidor NAS local (en RAID 1 o RAID 5):** Automatitza les còpies ràpides (incloent-hi els volcats cada 4 hores de les BBDD) i permet restaurar per xarxa local Gigabit en qüestió de minuts per garantir el RTO < 4 hores.
2. **Unitat de Cintes magnètiques (LTO):** S'utilitza per implementar l'esquema de rotació GFS (especialment les còpies setmanals *Pare* i mensuals *Avi*). Les cintes ofereixen una gran durabilitat (fins a 50 anys en condicions òptimes), són econòmiques per GB i proporcionen aïllament físic real (*air-gap*) un cop s'extreuen de la unitat.
3. **Emmagatzematge al Núvol (Cloud Backup xifrat):** Aprofitant la fibra òptica simètrica de 600 Mbps (~75 MB/s teòrics), les còpies diàries es repliquen en minuts i una còpia completa de 420 GB es pot transferir en menys de dues hores (~1 h 35 min). El proveïdor estarà ubicat dins la **Unió Europea** per garantir el compliment estricte del **RGPD** en les dades de clients i comptabilitat.

#### Aplicació de la Regla 3-2-1

* **3 còpies de les dades:** Les dades originals en producció al Servidor Ubuntu, la còpia local automatitzada al NAS/Cintes i la còpia externa replicada al Cloud.
* **2 suports físics diferents:** Discs durs magnètics (Servidor i NAS) combinats amb **suport de cinta magnètica (LTO)** per a la rotació GFS i l'arxivament a llarg termini, eliminant el risc de fallada simultània d'una mateixa tecnologia d'emmagatzematge.
* **1 còpia fora de les instal·lacions (*Off-site*):** Doble protecció externa mitjançant el repositori al Cloud xifrat i l'extracció física de la cinta mensual (*Avi*) fora de l'edifici de l'empresa.
* **Seguretat i protecció anti-ransomware:** Totes les còpies es xifren abans de sortir del servidor. A més, l'ús de cintes extraïbles garanteix que el *ransomware* no pugui accedir físicament a les còpies històriques, i els suports descartats al final de la seva vida útil se sotmetran a destrucció segura (desmagnetització o trituració).

#### On s'ha de guardar físicament la còpia més recent?

* **A nivell local (immediatesa):** La còpia més recent (especialment els volcats cada 4 hores de comptabilitat) es manté al NAS i a la cinta diària en curs dins un **armari rack ignífug tancat amb clau**, connectat a un SAI i en una sala separada del servidor principal per assegurar una restauració immediata (< 4 hores).
* **A nivell extern (supervivència davant desastres):** Aquesta mateixa còpia recent es replica automàticament al Cloud i, al final de cada setmana/mes, les cintes corresponents de l'esquema GFS es traslladen físicament a una **ubicació externa segura** (com una caixa forta en una altra seu o un servei de custòdia externa amb control ambiental) per protegir l'empresa davant d'incendis, inundacions o robatoris.

---

## Fase 2: Treball en grup

### 1. Taula Resum de la Proposta Unificada i Justificació

| Element | Proposta Unificada | Justificació |
| --- | --- | --- |
| **Dades crítiques** | • **Bases de Dades** (Comptabilitat i Clients: 20 GB).<br>• **Documents de Projectes** (300 GB).<br>• **Carpetes Personals dels Usuaris** (100 GB, incloent-hi la redirecció de *Documents* dels 10 PCs clients Windows 11). | • Les **Bases de Dades** tenen la criticitat més alta amb un **RPO i RTO < 4 hores**, ja que la seva pèrdua aturaria la facturació i la gestió de clients.<br>• Els projectes i carpetes personals tenen un **RPO de 24 hores**.<br>• Per als 10 equips clients s'utilitza una imatge base (*Clonezilla / FOG*) i es redirigeix la carpeta *Documents* al servidor per centralitzar les dades sense fer còpies redundants de sistemes operatius. |
| **Periodicitat** | • **BBDD:** Còpia completa diària (22:00 h) + volcats (*dumps*) diferencials **cada 4 hores** (10:00 h, 14:00 h, 18:00 h).<br>• **Projectes i Carpetes Personals:** Còpia **setmanal completa** (diumenge 01:00 h) i **diària incremental** (dilluns a dissabte 23:00 h).<br>• **Rotació GFS (Avi-Pare-Fill):** Retenció diària de 7 dies (Fill), setmanal de 4-5 setmanes (Pare) i mensual/anual de 6 a 12 mesos (Avi). | • Els volcats cada 4 hores garanteixen complir l'**RPO de 4 hores** a les BBDD.<br>• Per a volums superiors a 50 GB (Projectes i Usuaris), la combinació setmanal completa amb incrementals diàries optimitza la finestra de còpia i l'ús de xarxa.<br>• L'esquema GFS assegura la **retenció mínima d'1 mes (30 dies)** exigida i l'arxivament històric a llarg termini. |
| **Tipus de còpia** | • **Completa (*Full*):** Diària per a BBDD i setmanal per a la resta de dades.<br>• **Incremental:** Diària per a Projectes i Carpetes d'Usuaris.<br>• **Diferencial / Dump:** Cada 4 hores per a les BBDD. | • La còpia completa diària/setmanal estableix punts de restauració consistents.<br>• Les còpies incrementals diàries només enregistren els canvis, reduint l'espai de disc i el temps d'execució durant la setmana.<br>• Els volcats diferencials de BBDD mantenen la consistència en calent sense interrompre l'activitat laboral. |
| **Mitjà 1 (local)** | • **Servidor NAS local** configurat en **RAID 1 o RAID 5**, protegit en un armari rack ignífug tancat amb clau i connectat a un SAI. | • Permet una velocitat de recuperació molt alta mitjançant la xarxa local Gigabit, garantint un **RTO < 4 hores** per a Comptabilitat i Clients.<br>• El RAID aporta tolerància a fallades de disc dur, mentre que l'armari ignífug i el SAI protegeixen el suport contra avaries elèctriques i danys físics locals. |
| **Mitjà 2 (extern)** | • **Unitat de cintes magnètiques (LTO)** per a la rotació GFS (amb extracció física fora de l'edifici).<br>• **Emmagatzematge al Núvol (Cloud Backup xifrat)** en un proveïdor ubicat a la Unió Europea. | • Les cintes LTO ofereixen aïllament físic real (**air-gap**) un cop extretes, immunitzant les còpies històriques contra atacs de *ransomware*.<br>• La connexió de fibra òptica simètrica de **600 Mbps** permet replicar al Cloud les còpies diàries en pocs minuts.<br>• Es garanteix el compliment del **RGPD** (servidors a la UE) i la protecció enfront de catàstrofes físiques a la seu principal (incendis o robatoris). |

---

### 2. Dades Objecte de la Còpia de Seguretat

* **Dades Crítiques (Alta criticitat):**
  * **Bases de Dades de Comptabilitat i Clients (20 GB):** Són el nucli operatiu de l'empresa (RPO < 4 hores, RTO < 4 hores).
    * *Freqüència:* Còpia completa diària a les 22:00 h i volcats (*dumps*) diferencials cada 4 hores (10:00 h, 14:00 h i 18:00 h).
* **Dades No Crítiques / Criticitat Mitjana:**
  * **Documents de Projectes (300 GB):** Plànols i especificacions tècniques amb un RPO de 24 hores.
  * **Carpetes Personals dels Usuaris (100 GB):** Documentació interna i la redirecció automàtica de la carpeta *Documents* dels 10 PCs clients Windows 11 (RPO de 24 hores).
    * *Freqüència:* Còpia setmanal completa (diumenges a les 01:00 h) i còpies incrementals diàries (de dilluns a dissabte a les 23:00 h).
* **Gestió dels 10 equips clients (Windows 11):**
  * Es manté una imatge base del sistema operatiu (*Clonezilla / FOG*) per a la restauració ràpida de qualsevol PC i es centralitza la carpeta *Documents* cap al servidor Ubuntu per evitar duplicar còpies de seguretat del SO.

---

### 3. Cronograma Setmanal Detallat

| Dia | Dades | Tipus de còpia | Mitjà |
| --- | --- | --- | --- |
| **Dilluns** | • BBDD (20 GB)<br>• BBDD (20 GB)<br>• Projectes i Carpetes Usuaris (400 GB) | • Volcat Diferencial / *Dump* (10h, 14h, 18h)<br>• Completa / *Full* (22:00 h)<br>• Incremental diària (23:00 h) | • NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat |
| **Dimarts** | • BBDD (20 GB)<br>• BBDD (20 GB)<br>• Projectes i Carpetes Usuaris (400 GB) | • Volcat Diferencial / *Dump* (10h, 14h, 18h)<br>• Completa / *Full* (22:00 h)<br>• Incremental diària (23:00 h) | • NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat |
| **Dimecres** | • BBDD (20 GB)<br>• BBDD (20 GB)<br>• Projectes i Carpetes Usuaris (400 GB) | • Volcat Diferencial / *Dump* (10h, 14h, 18h)<br>• Completa / *Full* (22:00 h)<br>• Incremental diària (23:00 h) | • NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat |
| **Dijous** | • BBDD (20 GB)<br>• BBDD (20 GB)<br>• Projectes i Carpetes Usuaris (400 GB) | • Volcat Diferencial / *Dump* (10h, 14h, 18h)<br>• Completa / *Full* (22:00 h)<br>• Incremental diària (23:00 h) | • NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat |
| **Divendres** | • BBDD (20 GB)<br>• BBDD (20 GB)<br>• Projectes i Carpetes Usuaris (400 GB) | • Volcat Diferencial / *Dump* (10h, 14h, 18h)<br>• Completa / *Full* (22:00 h)<br>• Incremental diària (23:00 h) | • NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat |
| **Dissabte** | • BBDD (20 GB)<br>• BBDD (20 GB)<br>• Projectes i Carpetes Usuaris (400 GB) | • Volcat Diferencial / *Dump* (10h, 14h, 18h)<br>• Completa / *Full* (22:00 h)<br>• Incremental diària (23:00 h) | • NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat<br>• NAS Local + Cloud xifrat |
| **Diumenge** | • Projectes i Carpetes Usuaris (400 GB)<br>• BBDD (20 GB) | • Completa setmanal (Pare GFS) (01:00 h)<br>• Completa / *Full* (22:00 h) | • NAS Local + Cinta LTO + Cloud<br>• NAS Local + Cloud xifrat |

---

### 4. Elecció dels Mitjans i Ubicació (Regla 3-2-1)

* **Mitjà 1 (Local):**
  * Servidor NAS local en RAID 1 o RAID 5, ubicat en un armari rack ignífug tancat amb clau, alimentat per un SAI i situat en una sala independent de la del servidor principal.
* **Mitjà 2 (Extern):**
  * **Emmagatzematge al Núvol xifrat (Cloud Backup):** Proveïdor de Cloud (AWS, Azure o Google Cloud) amb regió a la Unió Europea per complir el RGPD. La connexió de 600 Mbps permet pujar la còpia completa en menys de 2 hores.
  * **Cintes Magnètiques LTO:** Per a l'arxivament de l'esquema GFS, aportant protecció d'aïllament físic (*air-gap*).
* **Ubicació Fora de Lloc (*Off-site*) i Responsabilitat:**
  * **Ubicació Lògica:** Repositori Cloud xifrat des de l'origen.
  * **Ubicació Física:** Les cintes LTO mensuals/anuals s'extrauen i es custodien en una caixa forta ignífuga externa fora de l'edifici principal.
  * **Responsable de la gestió:** El Responsable de TI / Administrador de Sistemes, qui gestiona l'extracció de cintes, revisa diàriament els registres d'execució (*logs*) i realitza les proves de verificació.

---

### 5. Estratègia de Recuperació (Compliment de RPO i RTO < 4 hores)

* **Garantia de l'RPO (< 4 hores per a BBDD):**
  * S'aconsegueix amb els volcats diferencials cada 4 hores (10:00 h, 14:00 h i 18:00 h). Si es produeix un incident a les 15:30 h, es restaura la còpia de les 14:00 h, de manera que només es perden 1,5 hores de feina (complint l'objectiu màxim de 4 hores).
* **Garantia de l'RTO (< 4 hores per a BBDD):**
  * Com que la mida de la BBDD és de 20 GB, la restauració es realitza directament des del NAS local a través de la xarxa Gigabit, completant-se en pocs minuts. En cas de fallada de maquinari, es restaura sobre una instància secundària o servidor virtual de contingència preconfigurat.

---

### 6. Resum de Compliment de la Regla 3-2-1

1. **3 Còpies de les dades:** Dades originals al Servidor Ubuntu + Còpia local automatitzada al NAS + Còpia externa al Núvol/Cintes LTO.
2. **2 Suports diferents:** Discs durs magnètics (Servidor/NAS) + Cintes magnètiques LTO / Emmagatzematge Cloud.
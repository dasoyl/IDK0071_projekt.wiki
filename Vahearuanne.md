### Kasutajalood
1. Mina kui kasutaja sisenen veebikeskkonda, kus mul on võimalik ennast identifitseerimata luua uusi ülesandeid, määrata neile kindel pealkiri ja tekstiline sisu ning seejärel need serverisse salvestada.

2. Mina kui kasutaja sisenen veebikeskkonda, kus mul on võimalik kuvada varem loodud ülesandeid, nende pealkirju ja tekstilist sisu.

### Kasutajalugude ülesanneteks jaotamine
1. kasutajalugu:
    *  Lahtrite loomine andmete sisestamiseks.
    *  Fetch API klient objektide loomine HTTP requestide saatmiseks.
    *  Backend controlleri loomine HTTP requestide vastuvõtmiseks.
    *  Backend domeenimudeli loomine 'Task' objekti jaoks.
    *  Teenuse loomine backendis ülesannete salvestamiseks andmebaasi.
    *  Andmebaasi ja schema loomine.

2. kasutajalugu:
    *  Backend controlleri täiendamine uute võimalike HTTP requestidega.
    *  Frontend projekti Fetch API klient objektide loomine HTTP vastuste vastuvõtmiseks.
    *  Teenuse täiendamine backendis 'Task' objektide tagastamiseks veebilehitsejale.
    *  HTTP vastusega saadud 'Task' objektide kuvamine.

### Liikmete tehtud tööde raport:
Nikita -- Aurelia frontend.

Darja -- Projektipüstitus, iteratsiooniplaanid.

Silver -- Spring Boot backend, MariaDB, pisut Aurelia frontendi.

### Projektiseis
Praeguse seisuga on implementeeritud ülesannete andmebaasi salvestamine ja andmebaasist tagastamine. Ülesandeid on võimalik salvestada ja kuvada Aurelia frontend veebirakenduse kaudu. Spring Boot rakendus on võimeline vastu võtma HTTP requeste ning olenevalt requesti sisust ka õigesti toimetama. Rakendus suudab saadud JSON kujul ülesandeid salvestada andmebaasi ning salvestatud ülesandeid ka JSON kujul veebirakendusele tagastada.
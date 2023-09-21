# VMWare kehitysympäristönä
Mahdollistaa ns. puhtaan tietokoneen luomisen projektia varten. VMWare Pro -versiossa on mahdollisuus tallentaa virtuaalikoneen (Virtual Machine, VM) tila,
jolloin on käytettävissä koko tietokonetta koskeva historiatieto (snapshot), joka vastaa ohjelmakoodin versionhallintaa.

# VMWare-verkot
Kun tietokoneeseen (host) luodaan uusi virtuaalikone (guest) se liitetään johonkin kolmeesta VMWare vakioverkosta. Oletuksena uusi kone
luodaan NAT-verkkoon (Network Address Translation). Siinä virtuaalikoneelle annetaan intranet-osoite. Koulussa se on vakioitu siten, että NAT-verkossa osoitesarjana on `192.168.196.0/24`. Se kannattaa muuttaa samaksi myös kotona, jolloin koulusta tuodut virtuaalikoneet toimivat suoraan kotikoneessa ilman verkkomuutoksia. Oikea tietokone eli VM host käyttää silloin IP-osoitetta `192.168.196.1` ja virtuaalikone eli VMWare guest saa osoitteensa NAT-verkon DHCP-palvelimelta (Dynamic Host Configuration Protocol). Jos se on ensimmäinen VM, se saa osoitteekseen `192.168.196.128`. Kun VM liikennöi internettiin, VMWaren NAT-palvelin vaihtaa sen IP-osoitteen oikean koneen todellikseksi IP-osoitteeksi. NAT-palvelin löytyy osoitteesta `192.168.196.2`. Se toimii samalla reitittimenä todelliseen lähiverkkoon. 

![](https://github.com/jukkaprami/VMWARE-verkot/blob/main/VMWare%20verkko.png)


### DHCP-palvelin
DHCP (Dynamic Host Configuration Protocol) on palvelu ja protokolla määritys siitä, miten tietokone saa automaattisesti toimivat IP-asetukset.
VMWaren DHCP jakaa virtuaalikoneille osoitteita väliltä 192.168.196.128 - 192.168.196.250. Verkkopeitteenä (subnet mask) on oletuksena `255.255.255.0`. Sen avulla koneet saavat tiedon siitä, mikä osa IP-osoitteesta kuuluu verkkko-osaan ja mikä koneosaan. `255`, joka on binäärimuodossa `11111111`, kertoo, että vastaavat osoitteen 8 bittiä (octect) kuuluvat verkko-osaan. `0`, joka on binäärimuodossa `00000000` puolestaan kertoo, että oktetti kuuluu koneosaan. Esimerkin tapauksessa koneen `192.168.196.128` IP-osoitteesta `192.168.196` kuuluu verkko-osaan eli verkon osoite on `192.168.196.0`. Koneosa on osoitteesta viimeinen oktetti `128`.  Tietoliikenteessä puhutaan okteteista, kun kyseessä on 8 bitin kokonaisuus. Tämä siksi, että eri aikoina tavun (byte) pituus on viidestä kahdeksaan bittiin.  Koneelle ei voi koskaan antaa osoitetta, jonka koneosa on `0` tai `255`. IP-osoitetta, jossa kaiki koneosan bitit olisivat `1`-bittejä ei voi myöskään antaa koneelle. NAT-verkossa osoite `192.168.196.255` on varattu pakettien lähettämiseen verkon kaikille koneille. Osoitetta kutsutaan suunnatuksi levitysosoitteeksi (directed broadcast address). IP-osoite `255.255.255.255` on puolestaan yleislevitysosoite (broadcast address) jolla paketin voi lähettää verkkojen kaikille koneille. Jokaisen reitittimen ja palomuurin tehtävä on suodattaa nämä yleislevitysosoiteella varustetut paketit.

Nykyisin ei ole tarvetta jakaa verkko- ja koneosaa pisteen kohdalta (8 bitin välein), vaan jakaminen voidaan tehdä vapaasti välillä 2 - 30 bittiä. Tällöin puhutaan ns. CIDR-merkinnästä (Class Inter Domain Routing) tai luokattomista IP-osoitteista. Maski määritellään verkko-osaan kuuluvien bittien määrän perustella, esim. virtuaalikoneemme tapauksessa se olisi `192.168.196.128/24`. 

DHCP-palvelin antaa koneille, jolla ei ole kiinteästi määriteltyjä IP-asetuksia, tarvittavat tiedot verkko- ja internetliikennettä varten.
Perustiedot ovat:

* IP-osoite
* siihen liittyvä verkkopeite
* lähimmän reitittimen (default gateway,oletusyhdyskäytävä), jonka kautta pääsee omasta lähiverkosta ulos, IP-osoite
* nimipalvelimen (DNS), josta saadaan tieto kohdekoneen nimeä vastaavasta IP-osoitteesta, IP-osoite
* muita tietoja, kuten toimialueen (domain) nimen ja asetusten maksimikäyttöajan

DHCP-palvelin antaa asetukset aina määräajaksi käyttöön. Kun puolet määräajasta on kulunut,DHCP-asiakas pyytää jatkoaikaa. Jos palvelimen aseutuksia ei ole muutettu, se myöntää lisää käyttöaikaa. Jos muutoksia on tehty, asiakas joutuu pyytämään itselleen uuudet asetukset.

### IP-osoitteet ja verkkopeitteet

Esimerkkejä verkkopeitteistä

| IP-osoite | Perinteinen maski | CIDR-maski | Verkko-osa (net) | Kone-osa (host) | Max konemäärä / verkko |
| ----| ----| ----| ----| ---- | ---- |
192.168.196.128 | 255.255.255.0 | 24 | 192.168.196 | 128 | 254 |
172.16.184.250 | 255.255.0.0 | 16 | 172.16 |  184.250 | 65534 |
10.54.27.144 | 255.0.0.0 | 8 | 10 | 54.27.144 | 16 000 000 |

### Luokalliset ja luokattomat osoitteet

Alunperin verkkopeitettä ei tarvittu, vaan IP-osoitteen ensimmäisestä okteteista voitiin päätellä verkko- ja koneosien välinen raja. Kyseessä ovat ns. luokalliset osoitteet (class based addressing scheme).

* A-luokka 1 - 127, 16 miljoonaa konetta / verkko, järjetön määrä yhteen verkkoon
* B-luokka 128 - 191, 65534 konetta / verkko, edelleen liaan suuri määrä koneita yhteen verkkoon
* C-luokka 192 - 223, 254 konetta / verkko, useimmille suuryrityksille liian pieni
* D-luokka 224 - 239, ryhmälähetysosoitteet (multicast group)
* E-luokka 240 - 255, kokeilut ja kehitysprojektit (experimental)

> 😄 Ja ymmärsivät aikoinaan varata oman koneen sisäiseen likenteeseen viimeiseen A-luokan. Windows-koneiden reitystaulussa ohjataan kaikki
127-alkuisiin osoitteisiin liikenteen yhteen **loopcheck**-osoitteeseen `127.0.0.1` eli vedettiin 16 miljoonaa osoitetta kankkulankaivoon.

Jos verkko- ja kone osan raja on muodostettu muuten kuin 8 bitin välein, kyseessä on luokaton osoite. Esimerkiksi voimme yhdistää kaksi peräkkäistä c-luokan osoitesarjaa yhdeksi n. 500 koneen verkoksi muuttamalla maskia:

Alkuperäiset C-luokat `192.168.2.0/24` ja `192.168.3.0/24` voidaan yhdistää verkoksi `192.168.2.0/23`. Desimaalimaskiksi tulisi tässä tapauksessa `255.255.254.0`. Verkon osoite olisi nyt `192.168.2.0` ja levitysosoie `192.168.3.255`. Joissakin ohjelmistoissa ei kuitenkaan voi käyttää osoitteita `192.168.2.255` tai `192.168.3.0`, vaikka ne ovat standardin mukaisesti toimivia osoitteita. 

Toinen tyypillinen tilanne on minikokoisen verkon luominen kodin ja operaattoriverkon välille. Siinä on 4 osoitetta: verkon osoite, verkon levitysosoite sekä osoite ADSL-reitittimelle ja sen vastinparille operaattorin päätekeskuksessa. CIDR-maski `/30` ja desimaalimaski `255.255.255.252`. Todellisuudessa sekä osoite että maski ovat 32-bittisiä binäärilukuja. Maskissa oleva 1-bittinen kertoo, että vastaava bitti osoittesta kuuluu osoitteen verkko-osaan, 0-bitti taas kertoo sen kuuluvan koneosaan.

Esim. `/30` tai `255.255.255.252` maski on todellisuudessa `11111111111111111111111111111100`. Maskissa ei voi olla koskaa nollia ykkösten välissä, eikä viimeinen bitti voi olla 1. 

### Yksityiset ja julkiset osoitteet

Yksityisiä(private, intranet) osoitteita ei omista kukaan, vaan kaikki halukkaat voivat käyttää niitä omien sisäisten verkkojensa laitteissa. Tästä
syystä niillä ei voi suoraan käydä internet-liikennettä, vaan ne on vaihdettava NAT-palvelussa julkisiksi IP-osoitteiksi (public, internet). Julkiset IP-osoitteet on ostettava ja rekisteröitävä niitä käyttävälle organisaatiolle. Myös yksityishenkilö voi ostaa itselleen osoitteen. Käytännössä yksityishenkilö käyttää oman operaattorinsa julkista IP-osoitetta. Se voi olla muuttumaton (kiinteä,static) tai muuttuva (dynaaminen, dynamic), jolloin se saadaan operaattorin DHCP-palvelimelta.

Yksityiset osoitteet:
* A-luokka 10.0.0.0/8 (1kpl à 16 miljoonaa konetta
* B-luokat 172.16.0.0/16 - 172.31.0.0/16 (16kpl à 65500 konetta)
* C-luokkt 192.168.0.0/24 - 192.168.255.0/24 (256 à 250 konetta)


### DNS-palvelin

Domain Name Services on koko internetin kattava hajautettu tietokonta, josta löytyvät verkkojen ja koneiden nimet ja niitä vastaavat IP-osoitteet.
Jokaisella internettiin näkyvällä verkollaa pitää olla DNS-palvelin, joka tuntee tämän verkon koneiden nimet ja IP-osoitteet.
DNS-palvelimen ei tarvitse olla fyysisesti samassa verkossa, vaan sen voi ostaa palveluna omalta operaattorilta. Yleensä organisaatiot asentavat DNS-palvelimen myös sisäisiin verkkoiinsa, joiden ei haluta näkyvän internettiin. Tähän tarkoitukseen luodaan verkkotyyppi, joka ei sisälly internetin hierarkiaan, esim. `.intra` tai `.local`. 

#### Domain-nimet

Internetissä käytetään ns. hierakkisia nimiä, jotka nimeävät yleensä koneen, omistavan organisaation ja verkon tyypin.
Esim. `www.raseko.fi` DNS nimessä www on koneen nimi, raseko on organisaation nimi, ja verkon tyyppi on kansallinen (Suomalainen) verkko.
Nimi voidaan muodostaa myös pidemmäksi, esim. `www.europe.bigcompany.com`, jossa organisaatioyksikkö (OU) europe tai lyhyemmäksi, esim.
`www.fi`, jossa on vain organisaatio (www) ja verkon tyyppi. Koneet rekisteröidään omaan DNS-palvelimeen osoitetietueina (A-record IPv4:ssä AAA-record IPv6:ssa). A-tietue näyttää seuraavalta `postgres1 IN A 192.168.196.10` tietue sijaitsee tietokannassa vyöhykkessä (zone) `tivi20oa.intra`. Tällä rakenteella voidaan selvittää koneen `postgres.tivi20oa.intra` IP-osoite. 

### NAT-palvelin
NAT-palvelin muuttaa lähiverkon sisällä käytettävät yksityiset IP-osoitteet julkisiksi IP-osoitteiksi silloin, kun lähiverkosta liikennöidään internettiin. Monissa organisaatioissa palvelua käytetään myös omien sisäisten lähiverkkojen välillä liikennöitäessä. Palvelua käytetään IPv4 osoitteiden kanssa, koska niitä ei riitä enää kaikille maailman internettiin liitetyille koneille. IPv6, jossa osoitteessa on 128 bittiä, ei käytä NAT-palvelua.  

![](https://github.com/jukkaprami/VMWare-verkot/blob/main/kotiverkko.png)

Edellisessä kuvassa on tyypillisen kodin tai pienyrityksen verkko. Tietokoneissa käytetään intranet-osoitteita. Reitittimessä on operaattorilta saatu julkinen IP-osoite. Kun työasema lähettää dataa internettiin lähettäjän IP-osoitteen tilalle pannan reitittimen julkinen IP-osoite. Laitteiden NAT-palvelu on oikeasti NAPT (Network Address and Port Translation)- tai PAT (Port Address Translation)-prosessi.

Lisää NAT:in toiminnasta löytyy täältä
[https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/wiki](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/wiki)


# Verkkoasetusten muuuttaminen VMWaressa
VMWare Workstation -ohjelman Edit-valikosta löytyvällä **Network Editor**-työkalulla kannattaa muuttaa kotikoneen verkot samoiksi kuin koulussa.
Silloin kopioidut virtuaalikoneet toimivat suoraan ilman asetusmuutoksia. Koulun verkko on 192.168.196.0 alkuinen.
Asetusten muuttaminen vaatii pääkäyttöoikeudent paikalliseen koneeseen.

Ikkunasta näkyvät verkot:

*VMNet0 Bridged: virtuaalikone liittyy suoraan oikeaan lähiverkkoon. Jos siinä on DHCP-palvelin virtuaalikone saa siitä asetukset.
*VMNet1 HostOnly: Virtuaalikoneet voivat liikennöidä keskenään sekä todellisen tietokoneen kanssa, ei internet-yhteyttä.
*VMNet8 NAT: Kuten edellinen, mutta internet-yhteys NAT-palvelimen kautta, mahdollista myös määritellä staattisia asetuksia (port forwarding).

# VMWare kehitysympäristönä
Mahdollistaa ns. puhtaan tietokoneen luomisen projektia varten. VMWare Pro -versiossa on mahdollisuus tallentaa virtuaalikoneen (Virtual Machine, VM) tila,
jolloin on käytettävissä koko tietokonetta koskeva historiatieto (snapshot), joka vastaa ohjelmakoodin versionhallintaa.

# VMWare-verkot
Kun tietokoneeseen (host) luodaan uusi virtuaalikone (guest) se liitetään johonkin kolmeesta VMWare vakioverkosta. Oletuksena uusi kone
luodaan NAT-verkkoon (Network Address Translation). Siinä virtuaalikoneelle annetaan intranet-osoite. Koulussa se on vakioitu siten, että NAT-verkossa osoitesarjana on `192.168.196.0/24`. Se kannattaa muuttaa samaksi myös kotona, jolloin koulusta tuodut virtuaalikoneet toimivat suoraan kotikoneessa ilman verkkomuutoksia. Oikea tietokone eli VM host käyttää silloin IP-osoitetta `192.168.196.1` ja virtuaalikone eli VMWare guest saa osoitteensa NAT-verkon DHCP-palvelimelta (Dynamic Host Configuration Protocol). Jos se on ensimmäinen VM, se saa osoitteekseen `192.168.196.128`. Kun VM liikennöi internettiin, VMWaren NAT-palvelin vaihtaa sen IP-osoitteen oikean koneen todellikseksi IP-osoitteeksi. NAT-palvelin löytyy osoitteesta `192.168.196.2`. Se toimii samalla reitittimenä todelliseen lähiverkkoon. 

![](https://github.com/jukkaprami/VMWARE-verkot/blob/main/VMWare%20verkko.png)


### DHCP-palvelin
DHCP (Dynamic Host Configuration Protocol) on palvelu ja protokolla määritys siitä, miten tietokone saa automaattisesti toimivat IP-asetukset.
VMWaren DHCP jakaa virtuaalikoneille osoitteita väliltä 192.168.196.128 - 192.168.196.250. Verkkopeitteenä (subnet mask) on oletuksena `255.255.255.0`. Sen avulla koneet saavat tiedon siitä, mikä osa IP-osoitteesta kuuluu verkkko-osaan ja mikä koneosaan. `255`, joka on binäärimuodossa `11111111`, kertoo, että vastaavat osoitteen 8 bittiä (octect) kuuluvat verkko-osaan. `0`, joka on binäärimuodossa `00000000` puolestaan kertoo, että oktetti kuuluu koneosaan. Esimerkin tapauksessa koneen `192.168.196.128` IP-osoitteesta `192.168.196` kuuluu verkko-osaan eli verkon osoite on `192.168.196.0`. Koneosa on osoitteesta viimeinen oktetti `128`.  Tietoliikenteessä puhutaan okteteista, kun kyseessä on 8 bitin kokonaisuus. Tämä siksi, että eri aikoina tavun (byte) pituus on viidestä kahdeksaan bittiin.  
## Apache Web server -palvelun asennus

1. Ubuntu LAMP- palvelimen asennus VMware workstation -ohjelmalla.

1. Apache -palvelimen asennus.

1. Hakemisto verkkosivuja varten (namebased)

1. MySQL:n asennus.

1. PHP:n asennus

1. Tietoturva (portit, TLS/SSL, HTTPS)

1. Varmistus

1. Asiakastuki, tikettijärjestelmä

1. Kaikkiin vaiheisiin liittyvä tietoturva

## Tarkempi kuvaus ja ohjelinkkejä:

### Palvelinympäristön suunnittelu ja dokumentointi

Kaavio Muraliin ja tarkempi suunnitelma Githubiin.

### Linux Ubuntu serverin asennus

Tietokone, jossa käyttöjärjestelmänä Alma Linux OS ja VMware Workstation asennus.

Asennetaan Ubuntu server edition LAMP VMwarella. Ubuntu on avoimen lähdekoodin OS, suosituin Apachen kanssa käytetty käyttöjärjestelmä.

[LAMP stack for Apache](https://en.wikipedia.org/wiki/LAMP_(software_bundle))

[How to install Linux, aPache, MySQL, PHP (LAMP) Stack un Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-22-04)  

### Apache web serverin asennus

Palvelin tarjoaa HTTP-palvelua (HTTP-service).

[Install and configure Apache](https://ubuntu.com/tutorials/install-and-configure-apache#1-overview)

[Name based virtual hosting](https://httpd.apache.org/docs/2.4/vhosts/name-based.html)

`e2ensite` ja `e2dissite` = enables/disable site

`e2ensite esimerkki.fi` = "käynnistää" sivuston (tämän jälkeen pitää reload, jotta muutokset tulevat voimaan)

`ls etc/apache2/sites-available` = näyttää hakemistot/config-tiedot, jotka saatavilla

`nano etc/apache2/sites-available/esimerkki.fi.conf` = tekee uuden konfiguntointitiedoston sivustosta

`mkdir -p /srv/www/esimerkki.fi/public_html` = tekee hakemiston sivustolle

`mkdir /srv/www/esimerkki.fi/logs` = luo logihakemistot

[Shared web hosting service](https://en.wikipedia.org/wiki/Shared_web_hosting_service)

[videosarja Apache serverin asennuksesta.](https://youtu.be/1ZioHruINOA)

[Apache basic tutorial](https://youtu.be/1CDxpAzvLKY)

### Tarvittavien moduulien asennus

[How to setup WorPress on an Apache LAMP Server](https://youtu.be/q-qfLUTgUl8)

### MySQL-tietokanta

### PHP

Verkkosivut käyttävät usein php:tä, esim. wordpress.

[How to configure PHP](https://youtu.be/Z1nFb4kvuJk)

### DNS, DHCP

[Ohjeita](https://www.studypool.com/documents/10223019/installation-and-configuration-of-dns-dhcp-and-apache-server)

### SSH-yhteys serveriin

SSH:lla saadaan turvallinen etäyhteys palvelimeen (remote management tool) ja voidaan hallita palvelinta sekä siirtää tietoa turvallisesti. OpenSSH käyttää porttia 22.

[OpenSSH Server](https://ubuntu.com/server/docs/service-openssh)

[SSH-palvelin](https://wiki.ubuntu-fi.org/ssh-palvelin)

[OpenSSH Full Guide video](https://youtu.be/YS5Zh7KExvE)

**Komentoja, joilla pääsee etäältä kiinni palvelimeen SSH-yhteydellä:**

`which ssh` = Tarkista, onko SSH asennettu (Linuxilla yleensä oletuksena client)

`apt search OpenSSH-client`= tarkistaa mikä versio SSH

`ssh root@172.105.7.26` = yhdistää serveriin SSH yhteydellä (oltava serverin ip-osoite root-tai jokin muu tunnus. Tarvitaan salasana, jonka jälkeen pääsee serverille. Tämä tapa voidaan ohittaa sillä, että conf-tiedostoon luodaan valmiiksi nämä tiedot, jolloin ei tarvitse muistaa ulkoa ip-osoitteita.

`logout` = kirjaa ulos serveriltä

`ssh-keygen` = luo avainparin omalla koneella (sen jälkeen serverille lisätään tämä uusi avain)

Config-tiedostoon voidaan laittaa useita eri palvelimia.

SSH-keyn avulla voidaan parantaa tietoturvaa ja käyttää avainta sekä turvalausetta (passphrase). Avaimeen pitää olla ns. avainpari (key pair), eli public key (.pub, näkyvissä kaikille) ja private key.

[Getting started with SSH-Key Management](https://youtu.be/GxRu35fy-oY)

### Firewall, tietoturva

[How to secure a LAMP stack](https://www.linode.com/docs/guides/securing-your-lamp-stack/)

### Varmistukset ja palautukset

Varmistuksen ottaminen ja palautuksen käyttö (käytettävyyden ylläpito)

### Asiakastilit

Hakemistojen luonti ja tilien konfigurointi serverille.

### Asiakaspalvelu ja tiketti-järjestelmä

OSticket?

### Serverin levytilan käyttö

Vähäisen levytilan hälytys, sähköpostilaatikoiden koko...

## Webbipalvelun kloonaus/testaus

Lokaali asennus koneelle päivitysten testaus varten.
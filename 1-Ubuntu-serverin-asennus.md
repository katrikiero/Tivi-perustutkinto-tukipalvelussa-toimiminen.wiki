## Ubuntu palvelimen asennus

1. Ubuntu palvelin asennetaan UTM Virtual machines -ohjelmistolla Macbook M1-koneelle, jolla on käytössä macOS Ventura.

1. Asenna UTM App storesta (onnistuu myös lataamalla asennuspaketti).

1. Asenna [Ubuntu serveri](https://releases.ubuntu.com/22.04/) käyttäen ISO-pakettia: ubuntu-22.04-live-server-amd64.iso. Asennuksen yhteydessä asennetaan myös SSH.

1. Poista asennusmedia CD/DVD, jotta asennus ei lähde uudestaan käyntiin

1. Päivitä juuri asennettu Ubuntu palvelin `sudo apt-get upgrade`

1. Käynnistä palvelin uudestaan `reboot` 

1. Asenna GUI (Graphical user interface)

1. Avaa ja tarkista SSH-yhteys `sudo service ssh status` Pitää olla "active (running)". Kuuntelee porttia 22.

1. 

Varmista, että on käyttäjä, jolla ei ole root-oikeuksia -> jos ei ole, niin luo sellainen. Parantaa tietoturvaa -> asennuksessa luotu käyttäjä, jolla oikeudet 1000, joka on normaali käyttäjä sudo oikeuksin (non-root user)
JÄIN tähän ja ohjeita [täällä](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-20-04)

[Install Ubuntu on Mac ARM1 with UTM](https://youtu.be/MVLbb1aMk24)
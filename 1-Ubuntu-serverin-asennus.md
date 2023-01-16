## Ubuntu palvelimen asennus

Ubuntu palvelin asennetaan UTM Virtual machines -ohjelmistolla Macbook M1-koneelle, jolla on käytössä macOS Ventura.

1. Asenna UTM App storesta (onnistuu myös lataamalla asennuspaketti).

1. Asenna [Ubuntu serveri](https://releases.ubuntu.com/22.04/) käyttäen ISO-pakettia: ubuntu-22.04-live-server-amd64.iso. Asennuksen yhteydessä asennetaan myös SSH.

1. Poista asennusmedia CD/DVD, jotta asennus ei lähde uudestaan käyntiin

1. Päivitä juuri asennettu Ubuntu palvelin `sudo apt-get upgrade`

1. Käynnistä palvelin uudestaan `reboot` 

1. Asenna GUI (Graphical user interface)

1. Kirjaudu sisään roottina `sudo su`, jotta pystyt luomaan käyttäjän. Lisää käyttäjä `add user` ja anna hänelle sudo oikeudet `usermod -aG sudo username`. Kirjaudu sisään uutena käyttäjänä ja testaa oikeuksia.

1. Avaa ja tarkista SSH-yhteys `sudo service ssh status` Pitää olla "active (running)". Kuuntelee porttia 22.

Asennuksen aikana on myös luotu käyttäjä, jolla on sudo oikeudet (normaali käyttäjä sudo oikeuksin, ns. non-root user). Varmista aina, että ET ole root:na sisällä.

### Linkkejä ohjeisiin, joita käytin apuna:

[Install Ubuntu on Mac ARM1 with UTM](https://youtu.be/MVLbb1aMk24)
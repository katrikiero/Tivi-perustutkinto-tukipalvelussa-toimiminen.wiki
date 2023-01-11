## Ubuntu palvelimen asennus

Asennus tehdään UTM Virtual machines -ohjelmistolla virtuaalisesti.

Asenna Ubuntu serveri käyttäen ISO-pakettia: ubuntu-22.04-live-server-amd64.iso

Päivitä juuri asennettu Ubuntu palvelin `sudo apt-get upgrade`

Käynnistä palvelin uudestaan `reboot` 

Varoitus ja jäi jumiin "ubuntu warning use fallback datasource" -> [CTL-ALT-F2](https://askubuntu.com/questions/1321968/ubuntu-server-20-04-2-lts-hangs-after-bootup-cloud-init-1781-yyyy-mm-dd-h)
tarkistetaan, että onko SSH-yhteys toiminnassa systemctl status ssh -> active (running)
Serverin konfigurointi

Varmista, että on käyttäjä, jolla ei ole root-oikeuksia -> jos ei ole, niin luo sellainen. Parantaa tietoturvaa -> asennuksessa luotu käyttäjä, jolla oikeudet 1000, joka on normaali käyttäjä sudo oikeuksin (non-root user)
JÄIN tähän ja ohjeita [täällä](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-20-04)

[Install Ubuntu on Mac ARM1 with UTM](https://youtu.be/MVLbb1aMk24)
## Ubuntu palvelimen asennus

Ubuntu palvelin asennetaan UTM Virtual machines -ohjelmistolla Macbook M1-koneelle, jolla on käytössä macOS Ventura.

1. Asenna UTM App storesta (onnistuu myös lataamalla asennuspaketti).

1. Asenna [Ubuntu serveri](https://releases.ubuntu.com/22.04/) käyttäen ISO-pakettia: ubuntu-22.04-live-server-amd64.iso. Asennuksen yhteydessä asennetaan myös SSH.

1. Poista asennusmedia CD/DVD, jotta asennus ei lähde uudestaan käyntiin

1. Päivitä juuri asennettu Ubuntu palvelin `sudo apt-get upgrade`

1. Käynnistä palvelin uudestaan `reboot` 

1. Asenna GUI (Graphical user interface)

1. Avaa ja tarkista SSH-yhteys `sudo service ssh status` Pitää olla "active (running)". Kuuntelee porttia 22.

1. Tarkista, että verkko toimii `dig @1.1.1.1 duckduckgo.com`. Jos antaa vastauksen, verkko toimii.

1. Luo SSH-keyt macbookilla `cd .ssh` `ssh-keygen -t ed25519 -C kommentti`, tallenna oletustiedostoon tai itse nimeämääsi tiedostoon id_ed25591 ja id_ed25591.pub ja luo passphrase.

1. Kopioi public key macilta `cat /Users/user_name/.ssh/id_ed25591.pub`. Tallenna key Ubuntu palvelimelle avaamalla `cd .ssh` -> `ls` -> `nano authorized_keys`. Tallenna public key authorized_keys tiedostoon. Tämän voi tehdä myös helpommin [toisella tavalla](https://www.ssh.com/academy/ssh/copy-id) käyttämällä ssh-copy-id komentoa.

1. Katso palvelimen palomuurin status `sudo ufw status`. Palomuurin pitäisi olla aktiivinen "Status:active".

1. Tarkista palomuurin asetukset `sudo ufw status verbose`. "Default: deny (incoming)" tarkoittaa, että sisääntulevat yhteydet on kielletty, niinkuin pitääkin. Palomuurin on sallittava sisääntulevat porttiin 22 (tai muuhun määrittelemääsi), joten salli sisääntulevat `sudo ufw allow ssh`.

1. Tarkista mitä logeja näkyy SSH-yhteydelle ja rajaa ne grep-toiminnolla vain sshd:n `sudo grep sshd /var/log/auth.log` Tein tämän, koska ssh-yhteys antoi errorin "timed out", eikä yhdistänyt palvelimeen.

<img width="427" alt="image" src="https://github.com/katrikiero/Tivi-perustutkinto-tukipalvelussa-toimiminen/assets/111054270/b92f8b7e-f341-47e8-a730-9c439aaa6139">


### Linkkejä käyttämiini ohjeisiin:

[Install Ubuntu on Mac ARM1 with UTM](https://youtu.be/MVLbb1aMk24)

[Firewall Ubuntu.com](https://ubuntu.com/server/docs/security-firewall)

[How To Set Up a Firewall with UFW on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-20-04)

[How to Open/Allow incoming firewall port on Ubuntu 22.04 Jammy Jellyfish](https://linuxconfig.org/how-to-open-allow-incoming-firewall-port-on-ubuntu-22-04-jammy-jellyfish)

[How to Install and Use UFW Firewall on Linux](https://linuxconfig.org/how-to-install-and-use-ufw-firewall-on-linux)

[SSH Port](https://www.ssh.com/academy/ssh/port)

[How to SSH on Mac](https://www.servermania.com/kb/articles/ssh-mac/)

[SSH Copy ID for Copying SSH Keys to Servers](https://www.ssh.com/academy/ssh/copy-id)
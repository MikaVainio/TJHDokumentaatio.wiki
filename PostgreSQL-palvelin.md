# Käyttöjärjestelmä
Käyttöjärjestelmäksi asennettiin CentOS 8 64 bit (CentOS-8.2.2004-x86_64-dvd1.iso).


# Tietokantapalvelin
Tietokantapalvelimeksi asennettiin postgresql.org:n virallisesta `Yum`-repositoriosta `PostgreSQL` versio `12`

Asennus suoritettiin [Techmintin ohjeen](https://www.tecmint.com/install-postgressql-and-pgadmin-in-centos-8/) mukaisesti.
Asennuksessa poistettiin CentOS:n alkuperäinen Postgresql-moduli ennen virallisen version asennusta. Lisäksi asennettiin `PGAdmin4`-hallintasovellus ja siihen kuuluva web-palvelin.

[Kattava asennusohje](https://www.enterprisedb.com/edb-docs/static/docs/epas/12/EDB_Postgres_Advanced_Server_Installation_Guide_Linux_v12.pdf) EDB:n PostgreSQL Advanced Server -jakelusta sisältää runsaasti taustatietoja Linux-alustalle asentamisesta.

## Asennustiedot
Asennuksessa luodaan PostgreSQL-palvelin ja sen hallintakäyttöliittymäksi asennetaan PGAmin4-sovellus, joka toimii selainpohjaisesti. Tätä tarkoitusta varten asennus luo Apache2-palvelimen web-palvelua varten. 

| Ohjelmisto | Versio | 
|---|---|
| PostgreSQL | 12.4 | 
| PGAdmin4 | 4.27 |
| Apache2 | 2.4.37 |

PostgreSQL-palvelimen tärkeimmät hakemistot ovat `/usr/pgsql-12`, josta löytyvät esim. binääritiedostot ja `/var/lib/pgsql/12`, josta löytyvät datatiedostot. Datahakemiston polku on `/var/lib/pgsql/12/data` ja varmistushakemisto on `/var/lib/pgsql/12/backups`
> :bulb: PostgreSQL-palveluiden asetukset ja hakemistot selviävät helpoiten SQL-komentojen avulla. `SHOW data_directory`-komennolla selvitetään datahakemiston sijainti. `SELECT * FROM pg_catalog.pg_config`-komennolla selviävät lähes kaikkien muiden hakemistojen sijainnit.

Jos web-palvelinta halutaan käyttää myös muuhun kuin PGAdmin4:n toimintoihin, se on mahdollista. Web-sivujen hakemisto on `/var/www/html/`. Määrittelyt, kuten juuri URL:n poistaminen käytöstä, voidaan tehdä tiedostossa `/etc/httpd/conf.d/welcome.conf`.
## Asennuksen jälkeiset muutokset
Asennuksen jälkeen tehtiin muutoksia asetustiedostoihin TCP-liikenteen sallimiseksi paikallisesta lähiverkosta. Muutetut tiedostot ilmenevät alla olevasta taulukosta:

| Tiedosto | Polku |
|---|---|
| pg_hba.conf | /var/lib/pgsql/12/data/pg_hba.conf |
| postgresql.conf | /var/lib/pgsql/12/data/postgresql.conf |
| pgadmin4.conf | /etc/httpd/conf.d/pgadmin4.conf

### Pääsynvalvonta-asetukset
Työasemien yhteydet palvelimeen sallitaan lisäämällä `pg_hba.conf`-tiedostoon seuraavat rivit:
```
# IPV4 hosts from local network:
host	all		all		192.168.196.0/24	md5
```
Palvelin kuuntelee oletuksena vain `loopback`-osoitetta. Todellinen verkkokortti saadaan kuuntelemaan `TCP`-porttia `5432` muokkaamalla `postgresql.conf`-tiedostoa, jossa porttien kuuntelumääritys on kommenttina. `*`-merkinnällä palvelin määritellään kuuntelemaan kaikkia verkkokortteja:
```
listen_addresses = '*'
```
`Apache 2`-webpalvelimen käyttöoikeudet luotiin kopioimalla mallitiedosto `pgadmin4.conf.sample` konfiguraatiotiedostoksi `pgadmin4.conf`. Tiedostoon lisättiin sallituiksi IP-osoitteiksi paikallisen lähiverkon osoitteet. Konfiguraatio on kokonaisuudessaan seuraava:
```
LoadModule wsgi_module modules/mod_wsgi.so
WSGIDaemonProcess pgadmin processes=1 threads=25
WSGIScriptAlias /pgadmin4 /usr/lib/python3.6/site-packages/pgadmin4-web/pgAdmin4.wsgi

<Directory /usr/lib/python3.6/site-packages/pgadmin4-web/>
	WSGIProcessGroup pgadmin
	WSGIApplicationGroup %{GLOBAL}
	<IfModule mod_authz_core.c>
		# Apache 2.4
                Require local
                Require ip 192.168.196
		 
	</IfModule>
	<IfModule !mod_authz_core.c>
		# Apache 2.2
		Order Deny,Allow
		Deny from All
		Allow from 127.0.0.1
		Allow from ::1
		Allow from 192.168.196.0/24
	</IfModule>
</Directory>
```
> :bulb: Apachen dokumentaatiosta löytyy tarkempia tietoja version `2.4` [pääsynvalvonnan toteutuksesta](https://httpd.apache.org/docs/2.4/howto/access.html) ja vanhemman version `2.2` [pääsynvalvonta-asetuksista](https://httpd.apache.org/docs/2.4/mod/mod_access_compat.html#allow). Asennettu versio on `2.4.37`, joten `2.2` version asetuksia ei tarvittaisi lainkaan. Alkuperäinen `Require all granted` olisi yksinään riittävä asetus, mutta se sallisi liikenteen kaikista IP-osoitteista. Parempi tapa on sallia loopback:n ja paikallisen lähiverkon yhteydet. Määritys sallii vajaat osoitemerkinnät: `Require ip 192.168.196` tarkoittaa kaikkia 192.168.196 alkuisia IP-osoitteita. Myös merkintää `Require ip 192.168.196.0/24` olisi voitu käyttää.

## Palomuuriasetukset
Palvelimessa on CentOS 8:n mukana tuleva `Firewalld`-palomuuri. `PGAdmin4`-sovelluksen web-palvelua ja itse tietokantapalvelinta varten on luotu seuraavat säännöt:
```
firewall-cmd --permanent --zone public --add-port 80/tcp
firewall-cmd --permanent --zone public --add-port 443/tcp
firewall-cmd --permanent --zone public --add-port 5432/tcp
firewall-cmd --reload
```

## Käyttäjätunnukset
Käyttäjärjestelmän ja tietokantapalvelimen asennuksen yhteydessä luotiin seuraavat käyttäjätunnukset

| Käyttötarkoitus | Tunnus | Salasana |
|---|---|---|
Root-tunnus | root | Q2werty
Asentajan pääkäyttötunnus | mikav | Q2werty
PostgreSQL:n Linux käyttäjä | postgres | Q2werty
Tietokantapalvelimen pääkäyttäjä | postgres | Q2werty
PGAdmin4-käyttäjätunnus | mika.vainio@raseko.fi | Q2werty

## PGAdmin asetukset
Hallintasovellus on suunniteltu toimimaan useamman valmistajan Postgresql-jakelun kanssa. Sovelluksen asennuksen jälkeen on muistettava lisätä tieto binääritiedostojen sijainnista. Asetuksia päästään muuttamaan PGAdmin-käyttöliittymästä `File - Preferences`.

![Binääritiedostojen hakemiston määritys](https://github.com/MikaVainio/TJHDokumentaatio/blob/master/Docs/binPolku.png)
# Käyttöjärjestelmä
Käyttöjärjestelmäksi asennettiin CentOS 8 64 bit (CentOS-8.2.2004-x86_64-dvd1.iso).


# Tietokantapalvelin
Tietokantapalvelimeksi asennettiin postgresql.org:n virallisesta `Yum`-repositoriosta `PostgreSQL` versio `12`

Asennus suoritettiin [Techmintin ohjeen](https://www.tecmint.com/install-postgressql-and-pgadmin-in-centos-8/) mukaisesti.
Asennuksessa poistettiin CentOS:n alkuperäinen Postgresql-moduli ennen virallisen version asennusta. Lisäksi asennettiin `PGAdmin4`-hallintasovellus ja siihen kuuluva web-palvelin.

[Kattava asennusohje](https://www.enterprisedb.com/edb-docs/static/docs/epas/12/EDB_Postgres_Advanced_Server_Installation_Guide_Linux_v12.pdf) EDB:n PostgreSQL Advanced Server -jakelusta sisältää runsaasti taustatietoja Linux-alustalle asentamisesta.

## Asennuksen jälkeiset muutokset
Asennuksen jälkeen tehtiin muutoksia asetustiedostoihin TCP-liikenteen sallimiseksi paikallisesta lähiverkosta. Muutetut tiedostot ilmenevät alla olevasta taulukosta:

| Tiedosto | Polku |
|---|---|
| pg_hba.conf | /var/lib/pgsql/12/data/pg_hba.conf |
| postgresql.conf | /var/lib/pgsql/12/data/postgresql.conf |
| pgadmin4.conf | /etc/httpd/conf.d/pgadmin4.conf

### Pääsynvalvonta-asetukset
Työasemien yhteydet palvelimeen sallitaan lisäämällä `pg_hba.conf `-tiedostoon seuraavat rivit:
```

```


## Käyttäjätunnukset
Tietokantapalvelimen pääkäyttötunnus `postgres` salasana `Q2werty`

PGAdmin käyttäjätunnus `mika.vainio@raseko.fi` salasana `Q2werty`

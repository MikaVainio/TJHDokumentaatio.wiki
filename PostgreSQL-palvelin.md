# Käyttöjärjestelmä
Käyttöjärjestelmäksi asennettiin CentOS 8 64 bit (CentOS-8.2.2004-x86_64-dvd1.iso).


# Tietokantapalvelin
Tietokantapalvelimeksi asennettiin virallinen `PostgreSQL` versio 12

Asennus suoritettiin [Techmintin ohjeen](https://www.tecmint.com/install-postgressql-and-pgadmin-in-centos-8/) mukaisesti.

[Kattava asennusohje](https://www.enterprisedb.com/edb-docs/static/docs/epas/12/EDB_Postgres_Advanced_Server_Installation_Guide_Linux_v12.pdf) EDB:n PostgreSQL Advanced Server -jakelusta sisältää runsaasti taustatietoja Linux-alustalle asentamisesta.

| Tiedosto | Polku |
|---|---|
| pg_hba.conf | /var/lib/pgsql/12/data/pg_hba.conf |


## Käyttäjätunnukset
Tietokantapalvelimen pääkäyttötunnus `postgres` salasana `Q2werty`

PGAdmin käyttäjätunnus `mika.vainio@raseko.fi` salasana `Q2werty`

# Käyttöjärjestelmä
Palvelin on asennettu Windows 2019 palvelimeen `Windows Server 2019 Standard 10.0 (17763)`, johon on lisätty AD- ja DNS-roolit. Tätä **asennustapaa ei suositella tuotantoympäristöihin**, vaan niissä hakemistopalvelin asennetaan aina erilliselle palvelimelle. 

## Asennuksen valmistelevat työt
Hakemistopalvelimeen on luotu seuraavat palvelutunnukset (managed service accounts):
| Käyttötarkoitus | Tunnus | Salasana |
|---|---|---|
SQL Server Database Engine | sqldbe | Q2werty
SQL Server Agent | sqlagent | Q2werty
SQL Analysis services | sqlanalysis | Q2werty
SQL Reporting service | sqlreporting | Q2werty

> :bulb: Palveluiden käyttöä varten luotavat käyttäjätunnukset pitäisi aina sijoittaa Managed Service Accounts-kansioon AD-hakemistossa. Jos SQL Servereiden vaatimat tunnukset on nimetty kaikkia alkamaan merkkijonolla SQL, ne voidaan hakea PS-komennolla: 
`Get-ADUser -Filter "Name -like 'SQL*'" -SearchBase "CN=Managed Service Accounts, DC=firma,DC=intra"`. 
Palveluita ei pitäisi koskaan käyttää palvelimen paikallisella järjestelmätunnuksella.

# Microsoft SQL Server
Tietokantapalvelimen versio on `15.00.2000`.

Datahakemiston polku on `C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\`

Varmistushakemiston polku on `C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup\`

## Database Engine

| Product | Instance | Instance ID | Feature | Language | Edition | Version| Clustered | Configured |
|---|---|---|---|---|---|---|---|---|
| Microsoft SQL Server 2019 | MSSQLSERVER | MSSQL15.MSSQLSERVER | Database Engine Services | 1033 | Enterprise Edition | 15.0.2000.5 | No | Yes |

> :bulb: Asennetut palvelut voi selvittää käyttämällä `SQL Server Installation Center` -sovelluksen työkaluja:
`Tools - Installed SQL Server features report` 
Jos palvelut asennetaan kaikki samalla kerralla on järkevää tallentaa asennusraportti dokumentaatiota varten. Datahakemiston voi selvittää hyödyntämällä järjestelmätauluja. Seuraava kysely kertoo, missä hakemistoissa tietokannan taulut ja lokitiedot sijaitsevat: 
```sql
SELECT type_desc, physical_name 
FROM sys.database_files
```
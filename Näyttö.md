# 1. Tehtävä - CSV-tiedosto tietokantaan
Tämän repositorion Code-sivulta löytyy CSV-tiedosto `Hallitus.csv`. Lataa se virtuaalipalvelimelle dc00.firma.intra.
Tuo tiedot `Hallitus.csv`-tiedostosta tietokannan `Tietohallinto` tauluun `Hallitus` SQL Server Import and Export Vizard -työkalulla. Taulua ei ennestään ole, anna ohjatun toiminnon luoda se.

# 2. Tehtävä - Tietokannan taulu Excel-työkirjaan
Muodosta Excelin tyhjästä työkirjasta yhteys `Tietohallinto`-tietokantaan ja lataa `Henkilökunta`-taulun tiedot laskentataulukkoon. Tallenna laskentataulukko nimellä `Henkilöstö.xlsx`, jotta sitä voidaan katsoa arviointitilaisuudessa. 

# 3. Tehtävä - PowerBi-yhteys tietokantaan
Luo PowerBi Desktop ohjelmalla `tjhw10.firma.intra`-työasemassa uusi raportti, jossa on **taulukkomuodossa** kerrottu kuinka monta työtuntia kukin tukihenkilö  on käyttänyt eri tietojärjestelmiin. Tukihenkilöiden nimet löytyvät `ICT-tunnukset`-taulusta, Järjestelmien nimet `Järjestelmät`-taulusta ja työtunnit `Kirjaukset`-taulusta. Tallenna raportti nimellä `TyöajanSeuranta.pbix`

![Taulukkomalli](https://github.com/MikaVainio/TJHDokumentaatio/blob/master/Teht3Talukko.PNG)

# 4. Tehtävä - PowerBi-kaavio
Tee edelliseen raporttiin kaavio, josta selviää kuka tilaajista on suurin tukihenkilöiden työllistäjä, käytä visualisointiin `Treemap`-työkalua. Tallenna muutokset.

![Treemap-kaavio](https://github.com/MikaVainio/TJHDokumentaatio/blob/master/teht4Teemap.PNG)

# 5. Tehtävä - Sankey-kaavio
Lisää aikaisempaan PowerBi-raporttiin `Get More Visuals`-työkalulla Sankey Chart-kaaviotyökalu ja luo silla kaavio tietokannan `Tietohallinto ` `SankeyTH`-näkymästä. Sen pitäisi näyttää graafisesti, mihin tukihenkilöiden työaika on mennyt.

![Malli Sankey-kaaviosta](https://github.com/MikaVainio/TJHDokumentaatio/blob/master/Teht5Sankey.PNG)


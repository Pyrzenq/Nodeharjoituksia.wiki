# Node-asennus
Node.js asennetaan osoitteesta https://nodejs.org/en/download. Tuotantoympäristössä kannattaa käyttää uusinta LTS-versiota.
# Globaalit kirjastot
Sovelluskehityksen aikana kannattaa ajaa sovellus **nodemon**-komennon avulla. Se käynnistää palvelimen aina, kun sovelluskoodi tallennetaan. Asennus tehdään globaalisti, jolloin nodemon-komento on käytettävissä kaikissa projekteissa, eikä sitä tarvitse asentaa erikseen jokaiseen projektiiin. Asennus tehdään komennolla 'npm install nodemon -g'.
# Uuden projektin alkutyöt
Github-repositorioon ei tallenneta sovelluksen vaatimia asennettavia kirjastoja. Jotta muut voivat rakentaa sovelluksen oikeita kirjastoja hyödyntymällä, luodaan tiedosto 'package.json', jossa on tarvittavat sovelluksen ja sen käyttämien kirjastojen tiedot. Se luodaan komennolla 'npm init'. Komento kysyy käyttäjältä joitakin tietoja sovelluksesta, kuten versionumeron ja repositorion osoitteen. Kysymyksiin voi antaa haluamansa vastauksen tai hyväksyä oletusarvot 'Enter'-näppäimeillä.
Jos sovellus käyttää asennettavia (ulkoisia) kirjastoja, ne asennetaan **npm**-repositoriosta komennolla 'npm install kirjaston-nimi'. 'install'-komennon voi lyhentää 'i'-kirjaimella.
## Express ja Express-handlebars
Harjoituksessa luodaan palvelin, joka käyttää **Express**-palvelinkirjasto.
Ne asennetaan heti projektin alussa:
'npm install express'
'npm install express-handlebars'

Projektia varten luodaan hakemistorakenne:
* public-hakemisto projektin (repositorion) juurihakemistoon
* public-hakemisto alle hakemistot: css, javascript, images ja icons
* views-hakemisto projektin juurihakemistoon
* views-hakemisto alle layouts-hakemisto

Jos käytetään kirjastojen oletusmäärityksiä, luodaan layouts-hakemistoon tiedosto 'main.handlebars', johon tallennetaan sivujen yhteiset ominaisuudet (head). Views-hakemistoon luodaan varsinaiset sivut, joiden tiedostotyypiksi annetaan '.handlebars'.



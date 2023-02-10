# Analyseren

Tijdens de analyseer fase begon ik met het bekijken van de nodejs webpagina. Hier heb ik vervolgens node gedownload en geinstalleerd op mijn laptop. Vervolgens heb ik deze via VS code met behulp van npm geinstalleerd en hier heb ik vervolgens de template opgestart om te checken of alles werkte. Ik heb verder gekeken naar de whois API en hier vervolgens mijn gegevens aan toegevoegd volgens de instructies. 

# Ontwerpen

Ik heb geen herontwerp gemaakt dus voor nu is er geen ontwerpfase.

# Bouwen

Om mijn visitekaartje over te zetten naar het nieuwe template, moest ik eerst de bestanden over kopieren naar de huidige repo van mijn originele repo. De plaatsing van het HTML bestand bestond uit het nieuwe index.ejs bestand waar ik de body in plakte zonder de tags er om heen. Het CSS bestand heb ik in zijn geheel over kunnen kopiëren naar het bestaande style.css bestand in de public folder. Mijn originele js bestand was iets moeilijker omdat deze code niet simpelweg in het index.js bestand kon. Na uitleg van een docent heb ik deze in de public folder geplaatst samen met mijn bestaande assets folder. Dit zorgde ervoor dat het script werkte via node en de foto's ingeladen konden worden.

![image](https://user-images.githubusercontent.com/45001009/218072272-d644f0e2-ee0b-4818-bdb6-4119eeb06e63.png)


Om gebruik te maken van de whois API data die ik in de analyseer fase had aangemaakt, moest ik deze toevoegen aan mijn project. Dit is gedaan door gebruik te maken van fetch in JS om de url met mijn specifieke JSON data toe te voegen als een nieuw element. 

![image](https://user-images.githubusercontent.com/45001009/218072181-1e5453b6-6fee-4b5e-805e-7c409fa6f487.png)


Deze is vervolgens meegegeven aan Express om deze gebruikbaar te maken in mijn index.ejs. Vervolgens heb ik verschillende elementen in mijn HTML vervangen met data uit de JSON zoals mijn naam, achternaam en link.

![image](https://user-images.githubusercontent.com/45001009/218072219-6b0434b1-ebb8-40ba-aa8d-75cc29ff3c7a.png)


# Integreren

De Integreer fase bestond uit het online zetten van de website door gebruik te maken van cyclic. Dit was erg simpel en bestond als het ware uit 1 knop, ik logde me namelijk in met github en selecteerde de repository om online te zetten. Dit hele proces duurde 2 minuten en bestond uit 3 klikken.

# Testen

Tijdens de code/design review van 10-02-2023 heb ik mijn huidige code en visitekaartje gepresenteerd aan mijn squadleden. Deze squadleden hebben mijn code doorlopen en design getest waarna ze vervolgens meerdere issues hebben ingeschoten. Deze issues heb ik vervolgens opgenmoen en zal ik aan werken als ik in de toekomst terug kom bij mijn visite kaartje.

## Deze week in het kort 

Ik heb me deze week voornamelijk bezig gehouden met het bouwen van de webapplicatie. De basis had ik al staan, maar alles kon nog een stukje netter. Daarnaast ben ik een tijdje bezig geweest met het opzetten van express-sessions. Om zo een extra functionaliteit binnen de applicatie hebben. Ook heb ik deze week de lokale database weten te migreren naar MongoDB Atlas en is de webapplicatie deployed via Heroku. 

## Express Sessions 
Om onder andere onderscheid te maken tussen een ingelogde- en niet ingelogde gebruiker, maak ik gebruik van Express Sessions. Nadat men ingelogd is, worden de gegevens van de gebruiker onthouden in het geheugen. Eerst had de sessions laten opslaan in de lokale Mongo database, d.m.v. Mongo-Connect. Zo kon ik door de GUI van MongoDB (Compass) precies zien, wanneer een session actief was. Helaas gaf Mongo-Connect in een later stadium tijdens het migreren van de database en het deployen een probleem. Waardoor ik ervoor heb gekozen om de sessions niet meer te laten opslaan in de database. 

## Database as a Service
MongoDB Atlas heb ik gebruikt om de database niet langer lokaal te gebruiken. Om de webapplicatie te testen heb ik een langere tijd een lokale Mongo database gebruikt. Ik vond dit handiger, zodat het testen van de functionaliteiten wat sneller ging en wellicht ook wat minder fout gevoelig, omdat de gehele app lokaal draaide. 

Nu de webapplicatie zo goed als af was, kon ik de database migreren naar MongoDB Atlas. Uiteindelijk erg handig, want ook via de webinterface van Atlas kan je een GUI van de database krijgen. Waar ik eerst MongoDB Compass voor gebruikte. 

## Compass
MongoDB Compass is een grafische interface voor je database. Ik heb deze applicatie veel gebruikt tijdens de ontwikkeling van de DatingApp. Het gaf mij een live weergave van welke data beschikbaar was, maar ook hoe ik de data kon aanspreken. 

Uiteindelijk ben ik er dus achtergekomen dat je Compass ook kan gebruiken als je gebruik maakt van Database as a Service. Je kan namelijk Compass gewoon connecten, waardoor je naast de web-interface ook een applicatie heb waarin je de data in je database kan managen. Vooral erg handig tijdens het opzetten van Express Sessions! Zo kon ik zien wie wanneer actief was.

## Deployen 
Toen de DatingApp eenmaal af was en het voldeed aan de Job Story, kon ik de applicatie gaan deployen. Zodat hij live te gebruiken/zien is voor anderen. Ik begon met het deployen naar Zeit Now. Aangezien, overal werd aangegeven dat dit een van de makkelijkere manieren was. Na een registratie werd er stap voor stap uitgelegd hoe dit in zijn werking ging. Dit heb ik gevolgd, waardoor ik uiteindelijk mijn Github kon koppelen. Na elke verandering, was er een push request actief die de applicatie zou deployen. Echter gaf dit in praktijk wel wat problemen. Om die reden heb ik gekeken naar de desktop omgeving van Now. Helaas hetzelfde verhaal en is het niet gelukt om via Zeit Now de applicatie te deployen. 

Toen ben ik gaan kijken naar andere deploy mogelijkheiden en zo kwam ik uit bij Heroku. Eerst wat ingelezen en video's bekeken op YouTube. Vervolgens ook hiermee aan de slag gegaan, maar ook hier kwam ik helaas wat errors tegen. Ik heb de errors proberen op te lossen en zo kwam ik steeds een stapje verder. Uiteindelijk bleek er een conflict te zijn met het storen van express-sessions in de database. Door Connect-Mongo niet langer te gebruiken en de referenties in de code weg te halen, is het uiteindelijk (na heel wat uren) gelukt om de applicatie te deployen via Heroku. 


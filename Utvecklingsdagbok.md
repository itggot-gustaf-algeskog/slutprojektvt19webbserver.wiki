# 2019-03-28
## Vad har du gjort?
Jag har börjat med projektplanen d.v.s. jag har gjort projektbeskrivningen och skissat tre delsidor.

## Vilka problem stötte du på?
Hade lite svårt att komma på vad jag skulle göra men bestämde mig senare för att göra en webbshop.

## Vad ska du göra nästa gång?
Förhoppningsvist göra klart projektplanen så att jag kan påbörja projektet.

# 2019-04-04
## Vad har du gjort?
Skissade uteseendet på profilsidan, gjorde även detta på logga in sidan samt registrera sidan. Sen började jag med sekvensdiagram och gjorde det för huvudsidan/profilsidan, produktsidan, produktsidan skriva inlägg, lägg till i kundvagn, sök funktion, ta bort från kundvagn, profilsida, redigera profil och logga in.

## Vilka problem stötte du på?
Det var ett litet problem att komma ihåg hur man gjorde er- och sekvensdiagram så jag behövde spendera lite tid på att repetera hur man gjorde.

## Vad ska du göra nästa gång?
Bli helt klar med projektplanen då jag har ganska lite kvar av den och vet att jag faktiskt kan blir klar nästa gång och då som jag skrev senast kunna börja med projektet.

# 2019-04-11
## Vad har du gjort?
Jag har fortsatt med projektplanen och nu gjort klart den eftersom jag gjorde klart ER-diagrammet och beskrivningen av mappstruktur och filer.

## Vilka problem stötte du på?
Jag hade lite problem med online verktyget jag använde när jag gjorde ER-diagrammet men lyckades förstå hur jag skulle göra det snyggare i slutändan

## Vad ska du göra nästa gång?
Jag ska påbörja mitt projekt d.v.s. skapa min databas, slim filer, app.rb och min funktionsfil och göra mina skisser och planering till verklighet.

# 2019-04-25
## Vad har du gjort?
Jag har skapat filer såsom app.rb och functions.rb där jag har gjort den första funktionen som läser in produkt information. Jag har även skapat layout och index sidan och lagt till saker som searchbar, kundvagn och länk till inloggning.

## Vilka problem stötte du på?
Jag hade lite problem att få app.rb och functions.rb att samarbeta eftersom jag glömde använda mig av sessions först så jag spenderade lite tid på det.

## Vad ska du göra nästa gång?
Jag ska börja på de olika delsidorna såsom kundvagnen, produktsidor och inloggningssida och skapa funktioner till dessa sidor.

# 2019-05-01
## Vad har du gjort?
Först fixade jag headern på sidan d.v.s. jag la till css så att alla elementen lades på rätt plats och anpassades. Sedan skapade jag en login sida och la till css på den och gjorde sedan samma sak med registreringssidan. Sedan skapade jag routes för dessa sidor och gjorde funktionerna så att information kunde sparas i databasen. Sen skapade jag länkning till produktsidor så att när man klickar på en viss produkt tas man till den specifika produktsidan och la till så att lite information visas på de specifika produktsidorna. Sedan la jag till unika kundvagnar så att om man är inloggad så länkas man till sin egna kundvagn.

## Vilka problem stötte du på?
När jag skapade sidorna som genereras såsom produktsidorna så funkade inte css:en eller bilderna vilket jag fixade genom att ge mer specifika routes genom att lägga till ../ innan det jag länkade till innan och då funkade både css:en och bilderna efter det.

## Vad ska du göra nästa gång?
Jag ska lägga till så att man kan likea och dislikea produkter om man är inloggad samt göra en kommentars funktion på produktsidorna. Jag ska även fixa så att man kan lägga till produkter i kundvagnen och göra en profilsida där man kan se information om vilket stadie leveransen är i.

# 2019-05-02
## Vad har du gjort?
Jag la till en sökfunktion så man kan söka på produkter och få upp dem. Sen designade jag produktsidan och startsidan så att de blev tydligare att se vad som tillhör var och så att det inte ser stökigt ut. Sedan la jag till ett ratingsystem på produktsidorna så att man kan tumma upp eller ner produkten så den totala ratingen förändras. Sist la jag till en profilsida och en utloggningsknapp på denna sida.

## Vilka problem stötte du på?
Jag märkte att om man gick in på en specifik produktsida kunde man fortfarande se information från andra produkter så jag la till så att bara informationen från rätt produkt visades. Först hade också problem med sökningsfunktionen att den bara funkade om man skrev helt rätt med stora bokstäver men jag fixade så att man kunde skriva med små bokstäver.

## Vad ska du göra nästa gång?
Jag ska göra klart kommentarsfunktionen på produktsidan och skapa funktionen för att lägga till produkter i kundvagnen.

# 2019-05-03
## Vad har du gjort?
Först så skapade jag kommentarsfunktion på produktsidorna och gjorde så att bara den som skrivit kommentaren kan redigera den. Jag skapade även error meddelanden på alla funktionerna såsom t.ex. att man måste vara inloggad för att kommentera produkter och om man inte är det så kommer ett meddelande upp som skickar dig till inloggningssidan. Sist gjorde jag hela kundvagnssystemet d.v.s. jag gjorde så man kan lägga till produkter i kundvagnen och sen att man kan "köpa" dem och även att man kan ta bort enstaka produkter från kundvagnen.

## Vilka problem stötte du på?
Jag hade glömt fixa med error variablerna så att de resetades efter man fått errorn vilket gjorde att även om man inte gjorde något fel andra gången så fick man ändå errormeddelandet.

# 2019-05-09
## Vad har du gjort?
Jag har gjort så att funktionerna i functions ligger i en module. Sedan gjorde jag även dokumentation för alla gets och post i app.rb och skapade dokumentationssidan.

## Vilka problem stötte du på?
Det var lite svårt att tänka på vad man skulle skriva i dokumentationen.

## Vad ska du göra nästa gång?
Jag ska fortsätta med dokumentationen och dokumentera mina funktioner i functions.rb och börja ändra på saker som jag får feedback på.

# 2019-05-23
## Vad har du gjort?
Jag flyttade så att det nu inte ligger några sessions eller redirects i modeln och gjorde om funktionerna så att de funkar med ändringarna. sedan dokumenterade jag allt i både app.rb och functions.rb.

## Vilka problem stötte du på?
Det var lite klurigt ibland att skriva om funktionerna så de fungerade på samma sätt som innan såsom att tänka på var jag behövde lägga in variabler för att byta ut sessions.

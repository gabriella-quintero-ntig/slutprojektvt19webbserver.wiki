# 2019-03-28
## Vad har du gjort?
Jag har skissat ett ER-diagram. I diagrammet har jag user, article, post, category och comment. Jag tänkte antagligen bara skapa en helt vanlig blogg där man kan publicera, kommentera och kategorisera sina inlägg. Efter när diagrammet var klar, lade jag allt i SQL.

## Vilka problem hade du?
Det känns som det fattas något i mitt diagram fast jag vet inte exakt vad det är. Är även fundersam om jag har gjort rätt i SQL.

## Vad ska du göra nästa gång?
* Kolla om något fattas i ER-diagrammet och SQL
* Fortsätta lite till med SQL

-------------------

# 2019-04-04
## Vad har du gjort?
Jag har ändrat lite på mitt ER-diagram och har lagt in allt i SQL. Det visade sig att "Post" är samma som "Article" och då raderade jag "Post". Dessutom har jag lekt lite med slim och börjar förstå mer hur det fungerar. Vad jag har lagt in på min hemsida är home, about, register och login. 

## Vilka problem hade du?
Små problem stötte jag på. Jag hade lite problem med att länka eftersom jag var van med att använda HTML-filer. Tillslut fick jag hjälp med hur man länkar en "slim-fil". Nu är mitt nästa problem är hur ska jag lägga in databasen, hur det kommer fungera och hur manipulerar man databasen inne i koden. 

## Vad ska du göra nästa gång?
* Kolla hur man lägger in sin databas och hur man manipulerar det i koden
* Fortsätta med slim

-------------------

# 2019-04-25
## Vad har du gjort?
Jag har ändrat lite i min databas. Lade in password inne i user eftersom jag ville ha en password i tabellen samt testa om det fungerar. Dessutom har jag lagt in databasen inne i koden och testat "session" för att kolla hur det fungerar.

## Vilka problem hade du?
Databasen fungerar inte. Kanske beror på att jag har placerat databasen på fel rad men det vet jag faktiskt inte om det ska spela någon roll. 

## Vad ska du göra nästa gång?
* Lista ut vad felet är 
* Fortsätta med slim

-------------------

# 2019-05-02
## Vad har du gjort?
Databasen är inlagt i koden och har försökt att lägga params i koden. Har även märkt att jag behövde lägga till en "method" och en "action" inne i slim-filarna för att submit ska kunna fungera.

## Vilka problem hade du?
Det var problem med submit och databasen. Submit ville inte fungera men problemet löstes med hjälp av "method" och "action" som jag hade inte lagt till. Databasen fungerar nu. Jag märkte att jag länkade inte databasen inne i koden när jag trodde att jag gjorde det. Den mest problematiska problemet som jag stötte på var params. Jag behöver params för att allt ska kunna fungera (som t.ex inloggningen och registreringen). Jag vet inte just nu hur jag ska lösa problemet än.

## Vad ska du göra nästa gång?
* Kolla med params 
* Inlämning på fredag

-------------------

# 2019-05-09
## Vad har du gjort?
Jag har dokumenterat och lärt mig hur "module Model" fungerar och skapat en ruby-fil (model.rb) där jag ska dokumentera min kod som finns i app.rb. Dessutom har jag dokumenterat i app.rb. 

## Vilka problem hade du?
I min ruby-kod (app.rb) har jag inga params, vilket gör att jag kan inte skriva en fullständig dokumentation i min model.rb. Det betyder att jag kan inte dokumentera i model.rb därför att jag har nästan ingenting i app.rb. Jag har även lämnat in projektet försent, vilket gör att jag har inte fått feedback. 

## Vad ska du göra nästa gång?
* Lägg till params för att åtminstone jag ska kunna dokumentera om något
* Vänta tills jag får feedback 
* Dokumentera

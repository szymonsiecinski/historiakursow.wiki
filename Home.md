Witamy na wiki historiakursow!

## Założenia projektu
* Użytkownicy mają swoje konta
* Historia kursów walut, później akcji itp.
* Stack: Spring (Boot), DB, HTML5, CSS3, ES2015(?)/ES 5.1
* Użytkownik - 1000 usd na pln i zapis
* Użytkownik wchodzi i może sprawdzić przeszłe kursu.
* Przeliczenia 5 najpopularniejszych walut
* 3 razy dziennie zaciąganie kursów

## Materiały dla developerów

https://spring.io/guides/tutorials/spring-security-and-angular-js/

https://spring.io/blog/2015/01/12/spring-and-angular-js-a-secure-single-page-application

## Kursy NBP
Web service NBP: http://api.nbp.pl/

Pobieranie kursów z tabeli:
http://api.nbp.pl/api/exchangerates/tables/{table}/

### tabela A
XML (nie przez API):
http://www.nbp.pl/kursy/xml/a187z160927.xml

XML (przez API):
http://api.nbp.pl/api/exchangerates/tables/A/

JSON (przez API):
http://api.nbp.pl/api/exchangerates/tables/A/?format=json

### kurs wybranej waluty
**USD**: http://api.nbp.pl/api/exchangerates/rates/A/usd/?format=json

**USD dzisiaj**: http://api.nbp.pl/api/exchangerates/rates/A/usd/today/?format=json
# C#
C# ON C-kielten perheeseen kuuluva käännettävä ohjelmointikieli. Se on rakennettu alunperin Microsoftin ekosysteemiä ajatellen.
Alkuperäisenä ajatuksena on ollut luoda perus C-kieltä joustavampi, mutta C++ kieltä yksinkertaisempi ohjelmointikieli kaupallishallinnolisten sovellusten rakentamiseen. Nykyisen kielellä voi tehdä myös pelejä. 

Kielellä voi luoda konsolisovelluksia (console application) ja graafisen käyttöliittymän omaavia ohjelmia. Windows-ekosysteemissä käytetään kahta eri työvälinettä Windows Forms perinteisiin toimistosovelluksiin Windows-alustalle ja Windows Presentation Foundation (WPF).

C# on oliokieli (Object Oriented Programming, OOP). Siinä kaikki ohjelmointi tehdään luokkien (class) avulla. Ne ovat myöhemmin muodostettavien olioiden malleja. Olioilla on ominaisuuksia (property) ja metodeja (method). Esim. voimme määritellä luokan ihmiselle ja määritellä, että hänellä on ominaisuuksia, kuten
* ikä
* pituus
* paino
* silmien väri

Terminologisesti luokassa ominaisuuksia kutsutaan kentiksi (field) ja vasta luokasta johdetusta (instantiated) oliossa niitä kutsutaan ominaisuuksiksi. Luokkaan voidaan määritellä funktioita, joita olio-ohjelmoinnissa kutsutaan metodeiksi (method). Metodien avulla olio tekee jotain: suorittaa laskutoimituksen, tallentaa tietoja tiedostoon tms. 

Kun luokkaan tai ylipäätänsä C#-ohjelmaan määritellään ominaisuuksia ne ovat muttujia (variable). Käännettävissä ohjelmointikielissä muuttujien tietotyyppi on määriteltävä (type definition) ennen kuin muuttujalle annetaan arvo. Useimmissa tulkkikielissä tyyppi määräytyy silloin, kun muuttujalle annetaan arvo (set value).

## Yksinkertaiset tietotyypit

| Englanti | Suomi | Käyttötarkoitus
| ----| ----| ----|
int | kokonaisluku 32 bittiä, mukana etumerkki | Numerot ilman desimaaliosaa, esim. 5
long | Kokonaisluku 64 bittiä, mukana etumerkki |
char | kirjain | Yksittäinen merkki esim. "k", huomaa kirjoitusasun lainausmerkit
string | merkkijono | Useammasta kirjaimesta koostuva teksti,  esim. "Mika" voidaan käyttää myös puolilainaus merkkejä tarvittaessa, esim. `Mika "Kyylä" Vainio` suositeltavaa on kuitenkin käyttää täysiä lainausmerkkejä "Mika´s favourite language is Python"
bool | totuusarvo | Boolen algebran totuusarvot true (tosi) ja false (epätosi)
decimal | desimaaliluku | suuri numeerinen tarkkuus max 29 numeroa
float | perustarkkuuden liukuluku | tarkkuus max 9 numeroa
double | kaksoistarkkuuden liukuluku | tarkkuus max 17 numeroa

> :bulb: Kokonaislukuja on useita. Jos haluaa pelkästää positiivisia lukuja voi lisätä tietotyypin eteen u-kirjaimen (unsigned, etumerkitön). Tämän eteen voi lisätä vielä n-kirjaimen (native), jolloin saadaa käyttöjärjestelmän maksimi.


[C# tietotyypeistä](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types)

## Rakenteelliset tietotyypit

Yksinkertaisia tietotyyppejä käytettäessä muuttujaan saattoi tallentaa yhden arvon kerrallaan. Usein kuitenkin haluttaisiin sijoittaa muuttujaan useampia arvoja. Tällöin puhutaan rakenteellisista tietotyypeistä (structured data type). Tärkein rakenteellinen tietotyyppi on olio. Niiden lisäksi **vektorit** (array) mahdollistavat useamman arvon tallentamisen samaan muuttujaan. Toisin kuin useimmissa tulkkia käyttävissä kielissä, vektorin kaikkien **alkioiden** (element) on oltava samaa tietotyyppiä. C# on erittäin vahvasti oliokieli, jossa vektorit luodaan samalla `new`-komennolla kuin oliotkin.

`// Declare an array of course names and scores
string[] kurssit;
int[] arvosanat;

// Initialize the arrays, necessary for compiler memory allocation 
kurssit = new string[3] {"ohjelmointi", "ohjelmistokehittäjänä toimiminen", "kyberturvallisuus"};
arvosanat = new int[3] {5, 5, 4};

// Write element values to the console
Console.WriteLine("Jonnen " + kurssit[0] + "-kurssin arvosana oli " + arvosanat[0];

// Change the value of an array
arvosanat[2] = 5;`



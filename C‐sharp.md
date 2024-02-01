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


Edellisessä esimerkissä käytettiin kahta yksiulotteista vektoria. Vektorissa voi olla useampia ulottuvuuksia. 2-ulotteinen (2 dimensional,2D) vektori muodostaa **taulukon**. Seuraavassa esimerkissä on esimerkki kahden rivin (row) ja kolmen sarakkeen (column) taulukosta (table).

`
// Define and initialize 2d array with 2 rows and 3 columns
int[,] taulukko = new int[2,3] {{1, 3, 5}, {2,4, 6}};
Console.WriteLine("2 rivin kolmannen sarakkeen arvo on " + taulukko{1,2]);
`

Huomaa, että vektorissa indeksit alkavat aina `0`:sta. Ensimmäinen rivi on siis rivi 0.

Kääntäjästä johtuen vektoreiden koko määritellään etukäteen, jotta tiedetään kuinka paljon muistia vektoria varten pitää varata.
Joskus halutaan käyttää muissa kielissä suosittuja listoja (**list**). Listat vaativat lisäkirjaston lataamisen ohjelman alkuu:`using System.Collections.Generic;`. Tämä kirjasto tulee yleensä sovelluksen runkoon automaattisesti Visual Studiota käytettäessä. Kirjasto mahdollistaa yleisempien rakenteelisten tietotyyppien muodostamisen.

Listaa käytettäesäs voi määritellä jäsenten määrän tai antaa sen määräytyä tarpeen mukaan. Jos jäsenten määrän asettaa alun perin liian pieneksi, kääntäjä osaa kuitenkin kasvattaa listan kokoa automaattisesti. Listaan voidaan lisätä ja siitä pistaa jäseniä `List` -luokan metodien avulla:

`// Define and intialize and empty list with 3 items
List<string> kurssiLista = new List<string>(3);

// Add values to the list
kurssiLista.Add("Sovelluksen toteuttaminen komponenttikirjastolla");
kurssiLista.Add("Sulautetutun järjestelmän toteuttaminen");
kurssiLista.Add("Työpaikkaohjaajaksi valmentautuminen");

// Remove values from the list
kurssiLista.Remove("Työpaikkaohjaajaksi valmentautuminen");
kurssiLista.RemoveAt(1);`

Toinen merkittävä perinteinen tietorakenne (data structure) on **pino** (stack). Sen ideana on se, että viimeksi pinoon lisätty arvo saadaan sieltä ensimmäisen ulos. Tämä on ns. LIFO -rakenne (Last In, First Out). Seuraavassa esimerkissä rakennetaan pino:

`// Create a stack for a sandwich

Stack<string> sampyla = new Stack<string>();

// Add ingredients
sampyla.Push("Ruissämpylä");
sampyla.Push("Voita");
sampyla.Push("Kinkkuviipale");
sampyla.Push("Juustosiivu");
sampyla.Push("Suolakurkkua");
sampyla.Push("Sipulia");

// Check what's been added last
Console.WriteLine("Päälimmäisenä on " + sampyla.Peek());

// Does it contain onion which makes me feel sick
Console.WriteLine("Sisältää sipulia? " + sampyla.Contains("Sipulia"));

// Remove the topmost ingredient ie. onion
sampyla.pop();

// What's now the topmost item?
Console.WriteLine("Päälimmäisenä on " + sampyla.Peek());`

Silloin, kun halutaan säilyttää alkuperäinen järjestys,käytetään **jonoa** (queque), joka puolestaan on FIFO-rakenne (First in, First out).

`
// Define a new queue
Queue<string> ruokajono = new Queue<string>();

// Students are rushing to dining room
ruokajono.Enqueue("Jonne");
ruokajono.Enqueue("Assi");
ruokajono.Enqueue("Jakke");

// First who is being served is
Console.WriteLine("Ja nyt ruokaa saa " + ruokajono.Dequeue());

// Is Jonne still in the queue
Console.WriteLine("Jonne on jonossa? " + ruokajono.Contains("Jonne"));
`

**Avain-arvo-parit** (key-value-pair) eli **sanakirjat** (dictionary) on tärkeä osa sovelluskehitystä. Seuraavassa esimerkissä on sanakirja, joka yhdistää kokonaisluvun sitä vastaavan arvioon mielipiteestä:

`
Dictionary<int, string> mielipide = new Dictionary<int, string>(){
  {0, "Täysin eri mieltä"},
  {1, "En ota kantaa"},
  {2, "Täysin samaa mieltä"}
};

Console.WriteLine("Valintasi 1 tarkoitti: " + mielipide[1])
`

**Hajautustaulu** (Hashtable) on toinen ratkaisu sanakirjojen rakentamiseen. Lisäksi käytettävänämme on muitakin rakenteelisia tietotyyppejä, joihin tutustumme tarkemmin myöhemmässä vaiheessa kurssia.

## Luokka

Luokat ovat myös rakenteelisia tietotyyppejä, mutta käsittelemme ne erikseen, koska koko ohjelmointiajattelu C# -ympäristössä perustuss luokkiin ja niiden perusteella luotuihin olioihin. Luokkiin liittyviä metodeja käsitellään erillisellä Wiki -sivulla. Tässä yhteydessä tutustutaan kuitenkin uusien olioiden luonnissa tarvittavaan **olionmuodostimeen** (constructor), joka on osittain jo tullut esille aiemmissa esimerkeissä.

## Muuttujat

Ohjelmistossa olioiden ominaisuudet ja joissain tilanteissa myös muita tietoja tallennetaan muuttujiin. Yksinkertaisemmissa tulkkeihin perustuvissa ohjelmistokielissä muuttuja luodaan **sijoituslauseessa** määrittelemällä muuttujan nimi ja antamalla sille arvo. Esimerkiksi **Python** -kielessä muuttuja voitaisiin luoda seuraavasti. `sukunimi = "Keckelberg"`. Muuttujan tietotyyppi määrittyy sille annettavan arvon perustella. Sitä ei erikseen määritellä ja arvo on pakollinen. Kääntäjää käyttävissä kielissä muuttujan tietotyyppi on erikseen määriteltävä, eikä muuttujalle välttämättä heti anneta arvoa. C# -kielessä voidaan ensin **esitellä** (declare variable) ja antaa sille arvo (assign value) vasta myöhemmin.

`// Declare variables
string sukunimi;
int ika;

// Assign values
sukunimi = "Jäynä";
ika = 32;`

## Näkyvyys

Muuttujaaa voidaan käyttää sen **näkyvyysalueella** (scope). Näkyvyyttä säädellään pääasiassa lohkorakenteen perusteella (variable scope) sekä erilaisten saantimääreiden (access modifier) avulla. Lisäksi käytettävissä ovat nimiavaruudet (name space) joiden avulla muttujia voidaan suojata tahattomalta ylikirjoittamiselta. Seuraavassa esimerkissä on tärkeimmät lohkomääritykset ja saantimääreet.







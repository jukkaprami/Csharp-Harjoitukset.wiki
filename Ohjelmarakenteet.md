# Rakenteellinen ohjelmointi

Sovelluksissa käytetään toistorakenteita toimintojen toistamiseen ja valintarakenteita, joiden avulla ohjelmaan saadaan erilaisia toiminnallisia haaroja.
Seuraavissa esimerkeissä on tärkeimmät rakenteet.

# Toistorakenteet

Ohjelmissa on usein tarvetta toistaa joko tietty määrä tai kunnes jokin ehto täyttyy. Useimmat konsolisovellukset perustuvat ikuiseen silmukkaan, jossa ohjelman toimintoja toistetaan, kunnes käyttäjä päättää sulkea ohjelman ennalta määritellyllä tavalla.

## Silmukat

Toistorakenteita kutsutaan yleisesti silmukoiksi (loop). Silmukat voi olla joko ikuinen ja kertamääräinen. Yleensä silmukoista poistutaan, kun jonkin tietty ehto täyttyy.

## While-silmukka

Silmukan sisällä olevaa ohjelma koodia toistetaan, kunnes ehto täyttyy. Ehdon täyttymisen tutkitaan silmukan sisällä olevan koodin suorittamista. Koodia ei siis välttämättä suoriteta lainkaan. Tämä on ns. aluehtoinen silmukka.

`int counter = 10;
while (counter >= 0) 
{
    Console.WriteLine(counter);
    counter--;
}
Console.WriteLine("And lift off, engines started")`


Silmukan sisälle voidaan tarvittaessa lisätä `break` tai `continue` -komento, joiden avulla voidaan keskeyttää silmukan suoritus jonkin muun ehdon
täyttyessä.

`string correctAnswer = "42";
string myAnswer = "?";
int counter = 0;

while (myAnswer != correctAnswer)
{
    Console.WriteLine("Mikä on elämän tarkoitus? ");
    myAnswer = Console.ReadLine();
    if (myAnswer == "")
        {
             Console.WriteLine("Päätit sitten jättää leikin kesken.");
             break;
        }

        counter++;
        Console.WriteLine("Olet vastannut " + counter + " kertaa.");

}
Console.WriteLine("Huh, huh, pääsimpäs pois silmukasta.");`

`break` -komento päättää silmukan suorituksen ja siirtyy silmukan jälkeiselle koodiriville. `continue` siirtää suorituksen takaisin silmukan alkuun
ja ohittaa silmukan sisällä olevat komennon jälkeiset rivit.

Silmukka voidaan toteuttaa myös loppuehtoisesti:

`int number = 1;

do
{
   number++;
   Console.WriteLine(number + " pientä elefanttia marssi näin, aurinkoista tietä eteenpäin");
   Console.WriteLine(" ja koska matka oli hauska niin, pyysivät he mukaan 1 toverin");
   Console.WriteLine();

} while (number < 10);`

Edellisessä esimerkissä on syytä huomata,että koska ehto tarkistetaan vasta silmukan jälkeen, myös 10.elefantin säkeistö tulee näkyviin. Loppuehtoinen silmukka suoritetaan aina vähintään kerran. Alkuehtoitsa ei välttämättä suoriteta kertaakaan, jos ehto täyttyy.

## For-silmukka

For-silmukat `for` ja `foreach` on tarkoitettu toistamaan toimintoja määrätty kertamäärä tai käymään jonkin tietorakenteen kaikki osat läpi:

`// Luodaan satunnaislukugeneraattoriobjekti
Random random = new Random();

int numberOflapses = 10;
int[] times = new int[10];
int totalTime = 0;

// Sijoitetaan kierrosajat vektoriin, indeksi alkaa 0:sta
for (int i = 0; i < numberOflapses; i++)
{
   int lapseNumber = i + 1;
   int time = random.Next(50, 60);
   Console.WriteLine("Kierros " + lapseNumber + " ajassa " + time);
   times[i] = time;

}

// Luetaan vektorin kaikki alkiot ja summataan kierrosajat yhteen
foreach (int time in times)
{
   totalTime += time;
                
}

Console.WriteLine("Ja kokonaisaika oli: " + totalTime);`

# Valintarakenteet

Usein on tarve haarauttaa ohjelmaa valintarekenteiden avulla. Yleisimmät valintarakenteet ovat `if` - ja `switch` -rakenteet.

# IF-rakenne

If rakenne on tarkoitettu tilanteisiin jossa on tyypillisesti vain 2 vaihtoehtoa, mutta tarvittaessa vaihtoehtoja voidaan myös lisätä.

`Console.WriteLine("Ja kokonaisaika oli: " + totalTime);

if (totalTime < 550)
{
    Console.WriteLine("Tavanomaista parempi kokonaisaika!");
}
else if (totalTime < 560)
{
    Console.WriteLine("Njaa, ihan tavanomainen aika!");
}
else
{
     Console.WriteLine("Tarttis mennä kovempaa!");
}
`

Edellisessä esimerkissä oli 3 vaihtoehtoa. Jos niitä on enemmän, voi ratkaisuksi ottaa `switch` -rakenteen:

`Console.WriteLine("Syitä laiskotteluun, milloin minä olisin työt tehnyt");
Console.WriteLine("=====================================================");
Console.WriteLine();
Console.WriteLine("Mikä viikonpäivä?");
string weekDay = Console.ReadLine();

switch (weekDay)
{
    case "maantantai":
        Console.WriteLine(weekDay + "na en malttanut");
        break;

    case "tiistai":
        Console.WriteLine(weekDay + "na en tietänyt");
        break;

    case "keskiviikko":
        Console.WriteLine(weekDay + "na en kerennyt");
        break;

    case "torstai":
        Console.WriteLine(weekDay + "na en tohtinut");
        break;

    case "perjantai":
        Console.WriteLine(weekDay + "on paha päivä");
        break;

    case "lauantai":
        Console.WriteLine(weekDay + "on pyhän aatto");
        break;

    case "sunnuntai":
        Console.WriteLine(weekDay + "on suuri juhla");
        break;

    default:
        Console.WriteLine("Ei semmosta päivää olekaan!");
        break;
}            `

# Virheenkäsittely

Virheiden käsittelyssä on oma rakenteensa, jolla ohjelman toimintaa voidaa haarauttaa sen perustella tapahtuiko virhe vai ei.
Seuraavassa esimerkissä on tyypillinen try-catch-finally-rakenne. `finally` voidaan tarvittaessa jättää pois, jollei ole tarpeen tehdä mitään
toimintoa, joka tarvittaisiin sekä virhetilanteessa että normaalissa tilanteessa. Virheenkäsittelyn tarkoituksena on estää koko sovelluksen kaatuminen johonkin käyttäjästä johtuvaan virheeseen. Seuraavaa esimerkkiä voi testata esimerkiksi syöttämällä painoksi jotain tekstiä.

`
Console.Write("Henkilön paino täysinä kiloina: ");
string weightStr = Console.ReadLine();
            
try
{
    int weight = int.Parse(weightStr);
    Console.WriteLine("Muunnettiin onnistuneesti numeroksi");
}

catch (Exception ex)
{
    Console.WriteLine("Nyt sössit, tuli virheilmoitus: " + ex.Message);
}
finally
{
    Console.WriteLine("Tää oli täsä ny");
}`



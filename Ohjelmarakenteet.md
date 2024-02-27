# Rakenteellinen ohjelmointi

Sovelluksissa käytetään toistorakenteita toimintojen toistamiseen ja valintarakenteita, joiden avulla ohjelmaan saadaan erilaisia toiminnallisia haaroja.
Seuraavissa esimerkeissä on tärkeimmät rakenteet.

# Toistorakenteet

Ohjelmissa on usein tarvetta toistaa joko tietty määrä tai kunnes jokin ehto täyttyy. Useimmat konsolisovellukset perustuvat ikuiseen silmukkaan, jossa ohjelman toimintoja toistetaan, kunnes käyttäjä päättää sulkea ohjelman ennalta määritellyllä tavalla.

## Silmukat

Toistorakenteita kutsutaan yleisesti silmukoiksi (loop). Silmukat voi olla joko ikuinen ja kertamääräinen. Yleensä silmukoista poistutaan, kun jonkin tietty ehto täyttyy.

## While-silmukka

Silmukan sisällä olevaa ohjelma koodia toistetaan, kunnes ehto täyttyy. Ehdon täyttymisen tutkitaan silmukan sisällä olevan koodin suorittamista. Koodia ei siis välttämättä suoriteta lainkaan. Tämä on ns. aluehtoinen silmukka.

`
int counter = 10;
while (counter >= 0) 
{
    Console.WriteLine(counter);
    counter--;
}
Console.WriteLine("And lift off, engines started")
`




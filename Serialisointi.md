# Serialisointi

Serialisoinnilla (serialization) tarkoitetaan menetelmää, jolla oliot tallennetaan tietokantaan tai tiedostoon. Tiedostoon Tallentaminen voidaan tehdä konekielisessä muodossa (binary serialization), rakenteellisena tiedostona (simple object access protocol, SOAP) joka hyödyntää XML -rakenteita tai JSON -serialisointina, jossa hyödynnetään JavaScript Object Notation rakennetta (JSON). Myös tietokantaan tallennus on eräs serialisoinnin muoto.

## Tallennus konekieliseen muotoon


Silloin, kun oliosta halutaan tehdä täydellinen levylle tallennettava kopio, käytetään binäärimuotoa. Konsolisovelluksessa tämä edellytttää `System.io`, `System.Runtime.Serialization` ja `System.Runtime.Serialization.Formatters.Binary` kirjastojen käyttämistä. Seuraavassa esimerkissä
tehdään serialisointi lakkoon osallistumisesta (tämä saattaa todellisuudessa olla laitonta EU:n tietosuoja -asetuksien vuoksi, esimerkki päivän lakkouutisten innoittamana).

`using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

// Needed for serilization and disk I/O
using System.IO;
using System.Runtime.Serialization;
using System.Runtime.Serialization.Formatters.Binary;

namespace Serialisointi
{
    // The Employee class to be serialized
    [Serializable]
    public class Employee
    {
        // Private fields
        string name;
        int age;

        // Public properties
        public string Name {
            get { return name; } 
            set { name = value; }
        }
        public int Age {
            get { return age; }
            set { age = value; }
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            // CREATE AN ARRAY OF STRIKING WORKERS
            // -----------------------------------

            Employee[] strikers = new Employee[3];
            strikers[0] = new Employee();
            strikers[0].Name = "Jakke Jäynä";
            strikers[0].Age = 37;

            strikers[1] = new Employee();
            strikers[1].Name = "Jonne Janttari";
            strikers[1].Age = 19;

            strikers[2] = new Employee();
            strikers[2].Name = "Liisa Lopari";
            strikers[2].Age = 54;

            // SERIALIZE THE ARRAY TO A DATA FILE
            // ----------------------------------

            // Interface (a completely abstract class) for the binary formatter
            IFormatter formatter = new BinaryFormatter();

            // Create file stream to create and write a data file
            Stream writeStream = new FileStream("StrikingWorkes.dat", FileMode.Create, FileAccess.Write);

            // Use the formatter to serialize the array of strikers to the file stream
            formatter.Serialize(writeStream, strikers);

            // Close the stream when finished serializing
            writeStream.Close();

            // DESERIALIZE DATA FILE BACK TO AN ARRAY OF OBJECTS
            // -------------------------------------------------

            // Create another file stream for reading the file
            Stream readStream = new FileStream("StrikingWorkes.dat", FileMode.Open, FileAccess.Read);

            // Create an array for striking workers
            Employee[] unionMembers;

            // Deserialize back to objects see how brackets have been used
            unionMembers = (Employee[])formatter.Deserialize(readStream);

            // Close the stream after reading
            readStream.Close();

            // SHOW SOME DATA
            Console.WriteLine("Lakkolaisia on kaikkiaan " + unionMembers.Length + " työntekijää");
            Console.WriteLine();
            Console.WriteLine("Lakossa on mm. " + unionMembers[1].Name + " ja " + unionMembers[2].Name);

            Console.ReadLine();

        }
    }
}
`


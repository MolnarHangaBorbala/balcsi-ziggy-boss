
using System;

class Recept
{
    public string Nev;
    public int Gramm;
    public int CsomagGramm;
}

class Program
{
    // 1. Kezdő receptek létrehozása
    static int Mintak(Recept[] tomb)
    {
        Recept elso = new Recept();
        elso.Nev = "Paradicsomos penne";
        elso.Gramm = 90;
        elso.CsomagGramm = 250;

        Recept masodik = new Recept();
        masodik.Nev = "Gombás rizs";
        masodik.Gramm = 80;
        masodik.CsomagGramm = 500;

        Recept harmadik = new Recept();
        harmadik.Nev = "Zabkása";
        harmadik.Gramm = 60;
        harmadik.CsomagGramm = 200;

        tomb[0] = elso;
        tomb[1] = masodik;
        tomb[2] = harmadik;

        return 3;
    }

    // 2. Receptek neveinek kiírása
    static void Nevek(Recept[] tomb, int db)
    {
        for (int i = 0; i < db; i++)
        {
            Console.WriteLine(tomb[i].Nev);
        }
    }

    // 3. Keresés név alapján
    static int Keres(Recept[] tomb, int db, string nev)
    {
        for (int i = 0; i < db; i++)
        {
            if (tomb[i].Nev.Trim().ToLower() == nev.Trim().ToLower())
            {
                return i;
            }
        }

        return -1;
    }

    // 4. Szám bekérése
    static int SzamotKer(string kerdes, int min, int max)
    {
        int szam;
        bool jo = false;

        while (!jo)
        {
            Console.WriteLine(kerdes);
            string be = Console.ReadLine();

            if (int.TryParse(be, out szam))
            {
                if (szam >= min && szam <= max)
                {
                    return szam;
                }
            }

            Console.WriteLine("Hibás adat! Próbáld újra.");
        }

        return 0;
    }

    // 5. Csomagok kiszámítása
    static int Csomagok(Recept valasztott, int adag)
    {
        double osszesGramm = valasztott.Gramm * adag;

        double csomag = osszesGramm / valasztott.CsomagGramm;

        return (int)Math.Ceiling(csomag);
    }

    // 6. Új recept felvétele
    static int Felvesz(Recept[] tomb, int db)
    {
        if (db >= 10)
        {
            Console.WriteLine("Megtelt a receptlista!");
            return db;
        }

        string nev;

        while (true)
        {
            Console.WriteLine("Add meg az új recept nevét:");
            nev = Console.ReadLine();

            if (nev.Trim() == "")
            {
                Console.WriteLine("A név nem lehet üres!");
            }
            else if (Keres(tomb, db, nev) != -1)
            {
                Console.WriteLine("Ez a recept már szerepel!");
            }
            else
            {
                break;
            }
        }

        int gramm = SzamotKer(
            "Egy adag fő hozzávalója grammban:",
            1, 10000);

        int csomagGramm = SzamotKer(
            "Egy bolti csomag tömege grammban:",
            1, 10000);

        Recept uj = new Recept();

        uj.Nev = nev.Trim();
        uj.Gramm = gramm;
        uj.CsomagGramm = csomagGramm;

        tomb[db] = uj;

        Console.WriteLine("Új recept sikeresen felvéve!");

        return db + 1;
    }

    // 7. Főprogram
    static void Main(string[] args)
    {
        Recept[] tomb = new Recept[10];

        int db = Mintak(tomb);

        Random veletlen = new Random();

        int valasz = -1;

        do
        {
            Console.WriteLine();
            Console.WriteLine("===== KOLLÉGIUMI RECEPTMENTŐ =====");
            Console.WriteLine("1 - Én választok");
            Console.WriteLine("2 - Sorsolj");
            Console.WriteLine("3 - Új elem");
            Console.WriteLine("0 - Kilépés");

            valasz = SzamotKer("Válassz:", 0, 3);

            switch (valasz)
            {
                case 1:
                    // Kézi választás
                    Console.WriteLine("Választható receptek:");

                    Nevek(tomb, db);

                    int hely = -1;

                    while (hely == -1)
                    {
                        Console.WriteLine("Melyiket választod? Írd be a nevét!");

                        string nev = Console.ReadLine();

                        hely = Keres(tomb, db, nev);

                        if (hely == -1)
                        {
                            Console.WriteLine("Nincs ilyen recept! Próbáld újra.");
                        }
                    }

                    int adag1 = SzamotKer(
                        "Hány adagot főzöl? (1-12)",
                        1, 12);

                    int csomag1 = Csomagok(tomb[hely], adag1);

                    Console.WriteLine(
                        "A fő hozzávalóból " + csomag1 +
                        " csomagot vegyél.");

                    break;

                case 2:
                    // Véletlenszerű választás
                    int sorsolt = veletlen.Next(db);

                    Console.WriteLine("A gép ezt sorsolta:");
                    Console.WriteLine(tomb[sorsolt].Nev);

                    int adag2 = SzamotKer(
                        "Hány adagot főzöl? (1-12)",
                        1, 12);

                    int csomag2 = Csomagok(tomb[sorsolt], adag2);

                    Console.WriteLine(
                        "A fő hozzávalóból " + csomag2 +
                        " csomagot vegyél.");

                    break;

                case 3:
                    // Új recept hozzáadása
                    db = Felvesz(tomb, db);
                    break;

                case 0:
                    Console.WriteLine("Viszlát! Jó étvágyat!");
                    break;

                default:
                    Console.WriteLine("Csak 0, 1, 2 vagy 3 választható!");
                    break;
            }

        } while (valasz != 0);
    }
}

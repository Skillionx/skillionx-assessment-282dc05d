# Geavanceerde .NET Assembly en Interop Oplossing

Ontwikkel een robuuste .NET-oplossing die de principes van assembly's, Microsoft Intermediate Language (MSIL) en interoperabiliteit tussen beheerde en onbeheerde code demonstreert. De oplossing moet een dynamische bibliotheek (DLL) bevatten die een specifieke functionaliteit implementeert en die vervolgens wordt aangeroepen vanuit een hoofdapplicatie. De kernuitdaging ligt in het correct afhandelen van datatransformaties, met name voor strings, tussen de beheerde .NET-omgeving en een onbeheerde C++-component.

**Specifieke vereisten:**

1.  **Assembly Manifest en Structuur:** Creëer een .NET Assembly (DLL) die een duidelijke structuur heeft met een assembly manifest. Deze assembly moet een methode bevatten die een string als input accepteert en een gemanipuleerde string retourneert.
2.  **MSIL Generatie:** Zorg ervoor dat de code wordt gecompileerd naar MSIL. De manipulatie van de string binnen de beheerde code mag geen directe stringmanipulatie zijn, maar moet gebruik maken van methoden die de MSIL-representatie van stringbewerkingen benutten (bijvoorbeeld door gebruik te maken van `System.Text.StringBuilder` of vergelijkbare technieken die efficiënte MSIL genereren).
3.  **Interop met Onbeheerde Code:** Ontwikkel een eenvoudige onbeheerde C++ DLL die een functie exposeert die een pointer naar een karakter array (C-style string) accepteert en deze aanpast (bijvoorbeeld door tekens om te wisselen of een suffix toe te voegen). Deze C++ DLL moet worden aangeroepen vanuit de .NET Assembly.
4.  **Data Conversie (String):** Implementeer de logica binnen de .NET Assembly om een `System.String` veilig door te geven aan de onbeheerde C++ functie en de gemanipuleerde string terug te ontvangen. Dit omvat het correct alloceren van geheugen in de beheerde code voor de onbeheerde functie en het correct interpreteren van de geretourneerde data.
5.  **Delegate Gebruik:** Gebruik delegates binnen de .NET Assembly om de aanroep naar de onbeheerde functie te abstraheren. Definieer een delegate die overeenkomt met de signatuur van de onbeheerde functie (na marshalling) en koppel deze aan een methode die de interop-logica afhandelt.
6.  **Testen en Demonstratie:** Creëer een consoleapplicatie die de .NET Assembly aanroept. De consoleapplicatie moet de inputstring, de gemanipuleerde string uit de .NET Assembly, en de uiteindelijke string na de onbeheerde aanroep weergeven. Gebruik de `GetUpperBound()` en `GetLowerBound()` methoden van arrays (indien relevant voor de interne implementatie van stringmanipulatie, bijvoorbeeld bij het werken met character arrays) om de grenzen van de gebruikte arrays te demonstreren.
7.  **Documentatie:** Zorg voor duidelijke documentatie in de README.md van de GitHub repository die de architectuur, de gebruikte technieken (assembly's, MSIL, interop, delegates), de build-instructies en de verwachte output beschrijft.

**Moeilijkheidsgraad:** Hard. Vereist diepgaande kennis van .NET internals, assembly's, MSIL, P/Invoke, marshalling en C++ interoperabiliteit.

## Opdracht

Implementeer de gevraagde functionaliteit.
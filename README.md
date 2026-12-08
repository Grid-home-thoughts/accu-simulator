# Thuisaccu Simulator (Kwartierbasis)

Een open-source rekenblad (gemaakt in LibreOffice Calc) waarmee je op basis van je eigen kwartiermeterstanden kunt simuleren wat een thuisbatterij het afgelopen jaar ongeveer voor jou gedaan zou hebben.

### Direct downloaden
* [Download voor Microsoft Excel (.xlsx)](thuisaccu%20simulator%20obv%20zonnepanelen%20v1.xlsx)
* [Download voor LibreOffice Calc (.ods)](thuisaccu%20simulator%20obv%20zonnepanelen%20v1.ods)

<img width="225" height="189" alt="totalen" src="https://github.com/user-attachments/assets/9fdbe11a-3dde-4ef1-8d51-aac5f0e5289f" />

<img width="797" height="625" alt="accu&#39;s" src="https://github.com/user-attachments/assets/0d85c958-6409-4acb-904b-32bbb348f9ae" />

## Wat doet deze simulator?
* **Rekent op kwartierniveau:** Gebruikt jouw werkelijke verbruiks- en terugleverdata (bijv. uit een CSV-export van je energieleverancier of P1-meter).
* **Instelbare parameters:** Pas eenvoudig de capaciteit (kWh), het laad-/ontlaadvermogen (kW) en het rendement van de accu aan.
* **Inzicht in eigen gebruik:** Laat zien hoeveel zonnestroom je zelf had kunnen opslaan en verbruiken.

## Hoe te gebruiken?
1. Zorg dat je de meterstanden van een heel jaar hebt, per kwartier in Wh zonder punt of komma. Pas die data aan zoals in de eerste 5 kolommen en plak ze erin vanaf cel `A3`. Zorg er daarna voor dat de formules in kolom `F` t/m `Q` precies even ver naar beneden zijn doorgetrokken als jouw laatste datarĳ (geen lege rĳen onderaan laten staan zoals in het meegeleverde voorbeeld, waardoor die rare regel ontstaat).
2. Vul in kolom `AB` en verder (of voeg rechts meer kolommen toe) je gewenste accu's in. Vul op z'n minst alle groene cellen aan met de eigenschappen van jouw accu en plaatsing (uitzoeken en inschatten). Grĳze cellen verder naar believen (maar pas op).
3. Kopieer de waarden van 1 van de accu's naar kolom `T`, cel `3` t/m `32`.
4. Check het aantal gesimuleerde dagen in `T47`. Lees het resultaat af uit `T36` t/m `T45`, of bekijk de details in kolom `H` t/m `Q`.

## Meedenken & Verbeteren
Dit is een hobbyproject. De berekeningen zijn een benadering en zeker niet perfect. Heb je een foutje in een formule ontdekt of heb je een slimme verbetering (bijvoorbeeld voor dynamische tarieven of laadverliezen)? Open gerust een **Issue**.

## Uitgelichte cellen
* **`U43` (Verdeling systeemkosten):** Het sluimerverbruik wordt momenteel opgesplitst in 40% uit de accu (wanneer er voldoende lading/zon is) en 60% import uit het net (op lege momenten / in de winter). Dit is een inschatting en handmatig aan te passen in de formule.
* **`Rij 18` (Correctiefactor micro-pieken):** Omdat slimme meterdata per kwartier wordt uitgemiddeld, worden kortstondige verbruikspieken (waterkoker, magnetron) en zonnestroom-dipjes (wolken) vlakgestreken. Zonder correctie rekent een kwartiersimulatie te rooskleurig; deze 8% poogt dat naar de praktijk te corrigeren.
* **`Rij 23` (Gemiddelde capaciteit):** In plaats van te rekenen met een gloednieuwe 100% accu op dag 1, rekent het model met de gemiddelde capaciteit over een levensduur van 10 jaar (inclusief degradatie).

## Disclaimer
Deze simulator wordt "as-is" (in de huidige staat) en gratis aangeboden onder de MIT-licentie. Aan de berekeningen en uitkomsten kunnen geen rechten worden ontleend. De maker geeft geen garantie op de juistheid van het model en is op geen enkele wijze aansprakelijk voor (financiële) schade of investeringsbeslissingen die voortvloeien uit het gebruik van dit bestand. Gebruik op eigen risico.

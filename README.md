Togtavlen

Togtavlen er en mobilvenlig afgangstavle for direkte tog fra Slagelse til Odense. Du kan også vælge din egen rute mellem to stationer. Tavlen viser tognummer, spor, planlagt afgang og eventuelle forsinkelser.

Appen henter data fra Rejseplanen hvert 60. sekund, mens tavlen er åben. Tryk på Opdater for at hente nye tider med det samme.

Brug tavlen

|Fane             |Hvad kan du gøre?                                                                                                        |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|
|**Slag. → Od.**  |Se op til seks kommende afgange. Vælg **Tidligere afgange** for at bladre tre timer ad gangen op til 24 timer tilbage.   |
|**Ny rute**      |Skriv i **Fra** og **Til**, vælg stationerne fra forslagene, og tryk på **Vis afgange**. Brug **⇅** for at bytte retning.|
|**Indstillinger**|Vælg **Lyst**, **Mørkt** eller **Automatisk**. Automatisk følger enhedens tema.                                          |

Tavlen viser kun direkte tog. Brug linket Rejseplanen under tavlen, hvis du vil se forbindelser med skift.

Sådan læser du tiderne

• Planlagt betyder, at tavlen ikke har fået en ny afgangstid. Toget kan stadig blive forsinket.
• +7 min betyder, at toget forventes at køre syv minutter senere end planlagt.
• Tidligere afgange viser køreplanen og eventuelle prognoser. De faktiske afgangstider kan afvige.
• Ældre data betyder, at den seneste opdatering mislykkedes. Tjek tidsstemplet, og brug DSB Trafikinformation eller stationens tavle ved tvivl.

Alle tider vises i dansk tid.

Udgiv med GitHub Pages

Togtavlen består af statiske filer. Du behøver hverken en API-nøgle, en database eller et build-trin.

1. Udpak ZIP-filen, hvis du har hentet projektet som ZIP.
2. Upload filerne fra tabellen nedenfor direkte til roden af dit GitHub-repository på branchen main. Læg også denne README.md i roden.
3. Åbn Settings → Pages i dit repository.
4. Vælg Deploy from a branch under Build and deployment → Source.
5. Vælg main og /(root), og tryk på Save.
6. Åbn adressen under Settings → Pages, når GitHub har udgivet siden.

Hvis dit repository hedder Togtavlen, er adressen normalt https://<brugernavn>.github.io/Togtavlen/.

GitHubs vejledning til Pages

Føj til hjemmeskærmen på iPhone

1. Åbn den udgivne GitHub Pages-adresse i Safari.
2. Tryk på Del, og vælg Føj til hjemmeskærm.
3. Slå Åbn som webapp til, hvis valget vises.
4. Tryk på Tilføj.

Når du vender tilbage til tavlen, henter den friske tider. Den kræver internetadgang.

Filer og tilpasning

|Fil                                           |Indhold                                                                             |
|----------------------------------------------|------------------------------------------------------------------------------------|
|[index.html](./index.html)                    |Sidens struktur og JavaScript til stationssøgning, afgange, historik og opdateringer|
|[style.css](./style.css)                      |Farver, typografi, mobilvisning og temaer                                           |
|[manifest.webmanifest](./manifest.webmanifest)|Appnavn, startadresse og visning som webapp                                         |
|[icon.png](./icon.png)                        |Appikon på 512 × 512 pixels                                                         |

Vil du ændre udseendet, så redigér style.css. Farverne til mørkt tema ligger under :root[data-mode=dark].

Mens appen er åben, tjekker den hvert minut for nye udgaver af index.html og style.css. Når GitHub Pages har udgivet ændringerne, opdateres CSS direkte, mens ændringer i HTML får siden til at genindlæse. Du kan beholde ikonet på hjemmeskærmen.

Data og privatliv

Browseren gemmer dit tema og din senest valgte rute lokalt i localStorage. Når du søger efter stationer eller henter afgange, sender browseren søgeteksten eller stationsnumrene til Rejseplanen.

Togtavlen er et uofficielt projekt. Den læser Rejseplanens stationsforslag og afgangstavle. Hvis Rejseplanen ændrer formatet eller adgangen til data, kan søgning og afgange holde op med at virke.

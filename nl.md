---
layout: policy
lang: nl
title: Privacybeleid
permalink: /nl/
---

[Nederlands](/MP3-FolderPilot-Privacy/nl/) · [English](/MP3-FolderPilot-Privacy/) · [Español](/MP3-FolderPilot-Privacy/es/) · [Deutsch](/MP3-FolderPilot-Privacy/de/) · [Français](/MP3-FolderPilot-Privacy/fr/) · [Português (Brasil)](/MP3-FolderPilot-Privacy/pt/) · [हिन्दी](/MP3-FolderPilot-Privacy/hi/) · [Bahasa Indonesia](/MP3-FolderPilot-Privacy/id/) · [日本語](/MP3-FolderPilot-Privacy/ja/) · [Italiano](/MP3-FolderPilot-Privacy/it/) · [العربية](/MP3-FolderPilot-Privacy/ar/) · [한국어](/MP3-FolderPilot-Privacy/ko/)

Met **MP3 FolderPilot** voor Android speel je muziek af en beheer je bestanden in een map die je zelf kiest. De app heeft geen internettoegang en stuurt geen gegevens naar Networkings Software, adverteerders of analysediensten. De app gebruikt geen accounts, advertenties, tracking of externe crashrapportage.

## Android Auto · 1.1.2

Android Auto staat standaard aan. Zet het uit in Instellingen op je telefoon. Android Auto en de gekoppelde auto kunnen map- en bestandsnamen, titels, artiesten, albums, kleine hoezen, vastgepinde mappen, favorieten, de wachtrij en afspeelstatus tonen. Google kan spraakopdrachten verwerken. FolderPilot zoekt lokaal, heeft geen microfoon- of internettoegang en bewaart geen zoek- of luistergeschiedenis.

De koppeling gebruikt dezelfde speler en de gekozen muziekmap. Bij het verbinden start FolderPilot zelf geen muziek. Je kunt mappen afspelen, nummers kiezen en waar ondersteund favorieten, de wachtrij, willekeurig afspelen en herhalen bedienen. Tik in Android Auto één keer op de prullenbak om het huidige nummer na 10 seconden te verplaatsen. Tik tijdens het aftellen op het kruisje om te annuleren. Op de telefoon heb je 6 seconden. FolderPilot controleert lokaal of de auto verbonden is. Zonder bestaande schrijftoegang, bij een ander nummer of als de verbinding wegvalt, stopt de actie. Herstel het nummer via Prullenbak op de telefoon. De schakelaar wordt lokaal bewaard tot je hem wijzigt of de instellingen herstelt. Uitzetten blokkeert nieuwe bibliotheekverzoeken. Gewone Android-mediabediening blijft beschikbaar. Voor al getoonde gegevens en spraak gelden ook de instellingen en voorwaarden van de auto en Google.

## Toegang tot je muziek

Je kiest een map via de mapkiezer van Android. Android kan toegang geven tot alle bestanden en submappen daarin. De speler leest bestandsnamen, audio, tags en albumhoezen om je muziek te tonen en af te spelen. Tussen sessies bewaart de speler alleen leestoegang. Voor wijzigingen, zoals een nummer verplaatsen of een map maken, kan Android je vragen dezelfde map opnieuw te kiezen voor schrijftoegang. Je kunt dit annuleren.

Een mediaservice op de voorgrond laat de muziek doorspelen als het scherm uit is. Android kan de titel en afspeelknoppen tonen op je vergrendelscherm en op verbonden afspeelapparaten.

## Wat de app onthoudt

De app bewaart instellingen in de privéopslag van de app op je apparaat totdat je ze wijzigt of reset. Onder **Instellingen → Privacy** staan de volgende opties standaard aan.

* **Map onthouden** bewaart de gekozen map, de laatst geopende map, favorieten, vastgezette mappen en maximaal drie recente bestemmingen voor verplaatste bestanden.
* **Afspeelpositie onthouden** bewaart één nummer, de positie en of de muziek speelde. De app hervat het afspelen standaard als het nummer nog beschikbaar is en de app de map en positie onthoudt. Je kunt automatisch hervatten apart uitzetten.
* **Wachtrij onthouden** bewaart verwijzingen naar het huidige nummer en de volgende nummers.

* **Bibliotheek onthouden** Voor snel starten bewaart de lokale index standaard bij een onthouden map de paden, namen, grootte, wijzigingsdatum, titel, artiest, album en duur. Geen muziek of hoezen. Wis de index via Privacy. Uitschakelen, van hoofdmap wisselen en resetten wissen hem ook.

Sneller starten met een lokale index en verversen op de achtergrond. Tijdens het inlezen zie je de voortgang. De telling omvat alle submappen. Verborgen namen en bekende systeemmappen worden overgeslagen.

Zoekopdrachten, de lopende slaaptimer en albumhoezen zijn tijdelijk. De app houdt geen luistergeschiedenis of zoekgeschiedenis bij.

## Hoe werken favorieten?

Tik op het hartje om een nummer als favoriet te markeren. FolderPilot houdt een lijst bij van bestandspaden binnen je gekozen muziekmap, bijvoorbeeld `Jazz/Blue.mp3`. De app maakt geen kopie van het nummer en wijzigt de muziektags niet. Tik opnieuw op het hartje om alleen de favoriet te verwijderen.

Verplaats je een nummer in FolderPilot, dan verhuist het hartje mee. Als je het bestand via een andere app verplaatst of hernoemt, kan de verwijzing verloren gaan. **Verplaats je een nummer naar de prullenbak, dan verdwijnt het uit je favorieten.** Na het herstellen kun je het opnieuw markeren met het hartje.

Als ‘Map onthouden’ aanstaat, bewaart de app de lijst tussen sessies in de privéopslag op je apparaat. Zet je dit uit, dan wist de app de opgeslagen lijst. Je favorieten kunnen tijdens de lopende sessie nog zichtbaar zijn. Als je een andere hoofdmap kiest of de app reset, wordt de lijst gewist.

## Hoe werkt de prullenbak?

Op de telefoon en in de webspeler gaat één gekozen nummer na 6 seconden automatisch naar de prullenbak. Je kunt annuleren of het meteen verplaatsen. Hiervoor is schrijftoegang nodig. Je kunt het nummer herstellen via Prullenbak.

Als je een nummer verwijdert, verplaatst de app het muziekbestand zelf naar de zichtbare map `FolderPilot Prullenbak` in je gekozen hoofdmap. Zo wordt `Jazz/Blue.mp3` bijvoorbeeld `FolderPilot Prullenbak/Jazz/Blue.mp3`. Deze map staat los van de prullenbak van Android. FolderPilot leest de inhoud van deze map om verwijderde items te tonen en houdt geen aparte verwijdergeschiedenis bij.

Voordat je een map zonder muziek verplaatst, controleert de app de namen en kenmerken van de inhoud, ook van verborgen bestanden en mappen. Begint de naam van een mogelijk audiobestand met `._`? Dan leest de app bij de map- en prullenbakcontrole lokaal maximaal 218 bytes uit de bestandskop om AppleDouble-hulpbestanden te herkennen. De controle bewaart of verstuurt de kop niet. Herkende hulpbestanden tellen mee als extra bestanden en blijven bij de map, ook bij herstel. Bij twijfel over audio stopt de actie. De hele map gaat met alle bestanden en submappen naar een aparte herstelmap in de prullenbak. Andere apps met toegang kunnen deze bestanden lezen, wijzigen of synchroniseren.

**Herstellen** zet een item terug op de oorspronkelijke plek zonder een bestaand bestand te overschrijven. Ben je van hoofdmap gewisseld? Kies dan opnieuw de oorspronkelijke hoofdmap om de bijbehorende prullenbak te bekijken. Je kunt ook een bestandsbeheerder gebruiken. Items blijven staan totdat ze worden hersteld, verplaatst of gewist. FolderPilot leegt de prullenbak nooit automatisch.

**Prullenbak legen verwijdert de getoonde nummers en mappen definitief, inclusief de volledige inhoud van die mappen.** Controleer de lijst goed. Ook handmatig toegevoegde muziek kan erop staan. Vul ter bevestiging het totale aantal getoonde nummers en mappen in. Elke verwijderde map telt één keer mee. Kies daarna Verwijderen. FolderPilot maakt geen cloudback-up en kan deze actie niet ongedaan maken.

## Appgegevens wissen

Zet het onthouden van de map uit om bewaarde verwijzingen te wissen en blijvende maptoegang in te trekken. Tijdens de lopende sessie kan de app nog toegang hebben. Alle instellingen resetten stopt de muziek, wist je voorkeuren en trekt de bewaarde toegang in. Bij een reset of het verwijderen van de app blijven je muziek en prullenbak intact.

## Website, Google Play en contact

Google verwerkt downloads en eventuele aankopen in de winkel volgens het [privacybeleid van Google](https://policies.google.com/privacy?hl=nl). GitHub Pages host deze pagina en registreert IP-adressen van bezoekers voor beveiliging volgens de [privacyverklaring van GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Deze pagina gebruikt geen analyse- of trackingscripts.

Mail voor privacyvragen naar **Networkings Software** via [networkingssoftware@gmail.com](mailto:networkingssoftware@gmail.com). Als je contact opneemt, gebruiken we je e-mailadres en bericht om je vraag te beantwoorden. Stuur geen privébestanden of persoonsgegevens mee die niet nodig zijn voor je vraag.

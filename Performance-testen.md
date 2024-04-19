
![Screenshot 2024-04-19 at 10 48 01](https://github.com/driezie/break-the-web/assets/80174866/1dcef40f-3058-4cd5-a314-d6a7ad553bb0)

# Doel van deze opdracht
Het doel van deze opdracht is om erachter komen dat je misschien aannames hebt die niet kloppen, en om je in te laten leven in de eindgebruiker.

# Uitleg
Onderzoek met een groepje onderstaande features. Dat betekent uitvogelen wat het voor impact heeft op de sites die je kent en normaal gebruikt. Kies verschillende sites in je directe omgeving: van je werkgever, lokale vereniging of de cafetaria om de hoek.

Zoek uit hoe je de feature kan testen. Onderzoek de problemen, cijfers en/of meningen. Bedenk ook hoe je de problemen zou kunnen oplossen. Documenteer je bevindingen en geef een presentatie.

Quick naviagatie
- [Performance test & Internet snelheid ](#performance-test--internet-snelheid)
- - [Desktop Performance](#desktop-performance)
- - [Mobiel Performance](#mobiel-performance)
- [Afbeeldingen](#afbeeldingen)
- [Kleur & Kleurenblind](#kleur--kleurenblindsheid)
- [Javascript](#javascript)

# Mijn resultaten
De website die ik wil testen is van een volleybal team in mijn omgeving. Dit is [TweeVV | Volleybalvereniging](https://www.tweevv.nl/)

Hierin heb ik de volgende testen gedaan:
- Performance test & Internet snelheid
- Afbeeldingen
- Custom font/icon fonts
- Kleur en kleurenblinds test
- Muis en trackpad
- Javascript (volledig)
- Content/Ad blockers

## Performance test & Internet snelheid

### Desktop Performance
Bij het testen van de desktop heb ik een 77 als resultaat gekregen. Dit is best goed als performance van de website.

![Screenshot 2024-04-15 at 11 50 38](https://github.com/driezie/break-the-web/assets/80174866/15d3b4d9-33e0-43d8-bdb5-7abc0c6e3675)

De fouten of performance fouten waren:

![Screenshot 2024-04-15 at 11 53 53](https://github.com/driezie/break-the-web/assets/80174866/4f3bb995-aebb-4360-afd0-d3e588e4e7f5)

- Enable text compression Potential savings of 639 KiB
> Door text te zippen door middel van gzip, deflate of brotli kan de de pagina veel sneller inladen. Ik heb zelf even bekeken wat text compressie is door een van deze compressie methodes op te zoeken.

_Informatie_
> Gzip wordt ook vaak gebruikt door [browsers](https://nl.wikipedia.org/wiki/Webbrowser) en [webservers](https://nl.wikipedia.org/wiki/Webserver) om de hoeveelheid dataverkeer te verminderen en daarmee gebruikers een snellere ervaring te geven. Het is onderdeel van de [HTTP](https://nl.wikipedia.org/wiki/HTTP)-standaard. Naast gzip wordt ook vaak [Brotli](https://nl.wikipedia.org/w/index.php?title=Brotli&action=edit&redlink=1) gebruikt, een modernere versie met betere prestaties. Het is voor webservers mogelijk om Brotli en gzip tegelijk te ondersteunen (een browser geeft zelf aan welk algoritmes ondersteund worden).

- Eliminate render-blocking resources Potential savings of 1,320 ms
> De bronnen op je pagina houden de eerste verflaag tegen. Probeer belangrijke JS/CSS inline te plaatsen en stel het laden van niet-kritieke JS/stijlen uit. [Lees hier meer over hoe je dit kan verbeteren](https://developer.chrome.com/docs/lighthouse/performance/render-blocking-resources/?utm_source=lighthouse&utm_medium=devtools)

- Serve images in next-gen formats Potential savings of 6,257 KiB
> Door de fotos/afbeeldingen te herbouwen naar WebP en/of AVIF geeft betere performance dan PNG of JPEG. Dit betekent dat de download snelheid van de pagina beter is en kost minder data om de pagina te laden. 

- Largest Contentful Paint element 2,420 ms
> Deze verteld dat er op deze pagina een foto/element is dat heel veel data kost om te laden. [Bekijk hier meer informatie](https://developer.chrome.com/docs/lighthouse/performance/lighthouse-largest-contentful-paint/?utm_source=lighthouse&utm_medium=devtools)

- Reduce unused CSS Potential savings of 509 KiB
> Door het verminderen van CSS gebruik in de website kan je de pagina veel sneller laten laden. Bekijk hier [unused css rules by developer.chrome.com](https://developer.chrome.com/docs/lighthouse/performance/unused-css-rules/?utm_source=lighthouse&utm_medium=devtools)

- Reduce unused JavaScript Potential savings of 577 KiB
> Door het verminderen van JS gebruik in de website kan je de pagina veel sneller laten laden en kost minder bytes door het netwerk. Bekijk hier [unused js rules by developer.chrome.com](https://developer.chrome.com/docs/lighthouse/performance/unused-javascript/?utm_source=lighthouse&utm_medium=devtools)

- Minify CSS Potential savings of 12 KiB
> Dit verteld eigenlijk hetzelfde als ***Reduce unused CSS Potential savings***. Door het verminderen van CSS gebruik in de website kan je de pagina veel sneller laten laden. Bekijk hier [unused css rules by developer.chrome.com](https://developer.chrome.com/docs/lighthouse/performance/unused-css-rules/?utm_source=lighthouse&utm_medium=devtools)

- Page prevented back/forward cache restoration 1 failure reason
> Door het gebruik van *bfcache* kan je de pagina versnellen zodat de pagina niet helemaal opnieuw hoeft te laden maar de "cache" wordt op geslagen, [lees hier meer](ttps://developer.chrome.com/docs/lighthouse/performance/bf-cache/?utm_source=lighthouse&utm_medium=devtools)

Dit waren geen fouten maar die kunnen de website wel verbeteren:
- Minify JavaScript Potential savings of 3 KiB
- Serve static assets with an efficient cache policy 47 resources found
- Properly size images Potential savings of 905 KiB
- Efficiently encode images Potential savings of 979 KiB
- Avoid serving legacy JavaScript to modern browsers Potential savings of 0 KiB
- Avoid enormous network payloads Total size was 10,195 KiB

### Mobiel Performance
Bij het testen van de mobiel heb ik een 55 als resultaat gekregen. Dit is in algemeen prima vergeleken met wat ik van de desktop heb gevonden.

![Screenshot 2024-04-15 at 12 02 35](https://github.com/driezie/break-the-web/assets/80174866/36a76671-9198-4093-bd32-3c3271f909b7)


De fouten of performance fouten waren:
- Largest Contentful Paint element 26,280 ms
> Deze verteld dat er op deze pagina een foto/element is dat heel veel data kost om te laden. [Bekijk hier meer informatie](https://developer.chrome.com/docs/lighthouse/performance/lighthouse-largest-contentful-paint/?utm_source=lighthouse&utm_medium=devtools)

- Eliminate render-blocking resources Potential savings of 7,080 ms
> De bronnen op je pagina houden de eerste verflaag tegen. Probeer belangrijke JS/CSS inline te plaatsen en stel het laden van niet-kritieke JS/stijlen uit. [Lees hier meer over hoe je dit kan verbeteren](https://developer.chrome.com/docs/lighthouse/performance/render-blocking-resources/?utm_source=lighthouse&utm_medium=devtools)

- Enable text compression Potential savings of 639 KiB
> Door text te zippen door middel van gzip, deflate of brotli kan de de pagina veel sneller inladen. Ik heb zelf even bekeken wat text compressie is door een van deze compressie methodes op te zoeken.

- Reduce unused CSS Potential savings of 513 KiB
> Door het verminderen van CSS gebruik in de website kan je de pagina veel sneller laten laden. Bekijk hier [unused css rules by developer.chrome.com](https://developer.chrome.com/docs/lighthouse/performance/unused-css-rules/?utm_source=lighthouse&utm_medium=devtools)

- Serve images in next-gen formats Potential savings of 5,150 KiB
> Door de fotos/afbeeldingen te herbouwen naar WebP en/of AVIF geeft betere performance dan PNG of JPEG. Dit betekent dat de download snelheid van de pagina beter is en kost minder data om de pagina te laden. 

- Properly size images Potential savings of 307 KiB
> Zorg ervoor dat de fotos goeie grote is zodat je niet een te grote foto hebt zodat je een deel van de foto nooit ziet. [Bekijk hier meer informatie](https://developer.chrome.com/docs/lighthouse/performance/uses-responsive-images/?utm_source=lighthouse&utm_medium=devtools)

- Reduce unused JavaScript Potential savings of 577 KiB
> Door het verminderen van JS gebruik in de website kan je de pagina veel sneller laten laden en kost minder bytes door het netwerk. Bekijk hier [unused js rules by developer.chrome.com](https://developer.chrome.com/docs/lighthouse/performance/unused-javascript/?utm_source=lighthouse&utm_medium=devtools)

- Minify CSS Potential savings of 12 KiB
> Dit verteld eigenlijk hetzelfde als ***Reduce unused CSS Potential savings***. Door het verminderen van CSS gebruik in de website kan je de pagina veel sneller laten laden. Bekijk hier [unused css rules by developer.chrome.com](https://developer.chrome.com/docs/lighthouse/performance/unused-css-rules/?utm_source=lighthouse&utm_medium=devtools)

Dit waren geen fouten maar die kunnen de website wel verbeteren:
- Minify JavaScript Potential savings of 3 KiB
- Serve static assets with an efficient cache policy 34 resources found
- Efficiently encode images Potential savings of 975 KiB
- Avoid serving legacy JavaScript to modern browsers Potential savings of 0 KiB
- Avoid enormous network payloads Total size was 8,901 KiB


## Afbeeldingen
![Screenshot 2024-04-15 at 12 35 43](https://github.com/driezie/break-the-web/assets/80174866/b747c239-c973-43e5-860e-bb13f228cc09)


Ik heb een foto test gemaakt op [Cloudinary | Website image speed test](https://webspeedtest.cloudinary.com/results/240415_BiDc7R_7S5), hierop heb ik gevonden dat de fotos niet hele goeie kwaliteit zijn voor de groottes.

Ik heb gezien dat header_1024x300.png het langste erover doet om te laden. Dit is 3.26 seconden. Je zou dit op kunnen lossen door verschillende fotos of fotos op maat van de banner

[https://www.tweevv.nl/wp-content/uploads/header_1024x300.png](https://www.tweevv.nl/wp-content/uploads/header_1024x300.png)

![image](https://github.com/driezie/break-the-web/assets/80174866/3537d036-24db-4602-9582-8b15b0bbb19c)


![Screenshot 2024-04-15 at 12 39 45](https://github.com/driezie/break-the-web/assets/80174866/3363629b-2e4a-4cc9-8741-1d7bf7707d11)


Bron: [Cloudinary](https://cloudinary.com/)

## Kleur & kleurenblindsheid

### Kleur
#### Kleur contrast
De kleuren van TweeVV matchen best goed met elkaar omdat dit een duidelijke contrast is namenlijk blauw en wit.

![Screenshot 2024-04-15 at 13 06 22](https://github.com/driezie/break-the-web/assets/80174866/6fd2ae52-a8aa-4425-9c6e-f55c4498a7cd)

Bij deze kleuren heeft het een contrast van 16.58. Dit contrast haalt alle Compiances voor de regels van de WCAG richtlijnen.

![Screenshot 2024-04-15 at 13 09 04](https://github.com/driezie/break-the-web/assets/80174866/79d6b5bf-ccac-4c73-9b18-8777cd6793f0)

Bij de tabjes met alle links is het hetzelfde geval de achtergrond kleur met ongeveer #1c305c als background en #e2e6e9 als text kleur haalt alle richtlijnen van het contrast ratio van 10.28 en WCAG richtlijnen.

#### Kleuenblind testen
Omdat ik zelf ook kleurenblind zal ik dit ook in mijn onderzoek doen. Dit is een goeie bewijslast voor het invullen van "kleurenblind testen".
Voor mijn (Prontan) kleurenblindsheid zie ik een duidelijk verschil in alle knoppen. Deze zien er duidelijk uit en zelfs van 2 meter vanaf mijn toetsenboord zie ik de website heel goed en de tekst goed duidelijk.


## Javascript

Ik heb ook de javascript getest, hierbij ben ik achter gekomen dat de hooft menu weg gaat als de javascript uit staat. Ik weet niet waarom maar omdat dit is gemaakt met wordpress en de hover effecten ook denk ik dat het komt door wordpress. Belanrijke links zijn wel beschikbaar in de footer van de website.

![Screenshot 2024-04-19 at 10 37 47](https://github.com/driezie/break-the-web/assets/80174866/2a04de36-57ee-486c-aae5-3c7c32433fb3)
![Screenshot 2024-04-19 at 10 38 28](https://github.com/driezie/break-the-web/assets/80174866/8d925393-ddb1-4896-9ede-2227f00bfb15)
![Screenshot 2024-04-19 at 10 38 46](https://github.com/driezie/break-the-web/assets/80174866/795ce220-2d3a-4369-aafc-ec3ceb5c41c7)


# Criteria
- [x] Elke student heeft een performance test uitgevoerd en daarnaast nog minimaal 2 features onderzocht
- [x] Er is uitgezocht en gedocumenteerd welke problemen de features kunnen veroorzaken (verzamel cijfers, meningen, ervaringen)
- [x] Er is uitgezocht en gedocumenteerd hoe je dit kunt testen (hoe kun je een feature ‘uitzetten’ in je browser)
- [x] Er is uitgezocht en gedocumenteerd hoe je de problemen zou kunnen fixen
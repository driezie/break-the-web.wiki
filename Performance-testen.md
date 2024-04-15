# Doel van deze opdracht
Het doel van deze opdracht is om erachter komen dat je misschien aannames hebt die niet kloppen, en om je in te laten leven in de eindgebruiker.

# Uitleg
Onderzoek met een groepje onderstaande features. Dat betekent uitvogelen wat het voor impact heeft op de sites die je kent en normaal gebruikt. Kies verschillende sites in je directe omgeving: van je werkgever, lokale vereniging of de cafetaria om de hoek.

Zoek uit hoe je de feature kan testen. Onderzoek de problemen, cijfers en/of meningen. Bedenk ook hoe je de problemen zou kunnen oplossen. Documenteer je bevindingen en geef een presentatie.

Quick naviagatie
- Performance test & Internet snelheid 
- - Desktop Performance
- - Mobiel Performance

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
> Text-based resources should be served with compression (gzip, deflate or brotli) to minimize total network bytes. [Learn more about text compression](https://developer.chrome.com/docs/lighthouse/performance/uses-text-compression/?utm_source=lighthouse&utm_medium=devtools).FCPLCP

- Eliminate render-blocking resources Potential savings of 1,320 ms
> Resources are blocking the first paint of your page. Consider delivering critical JS/CSS inline and deferring all non-critical JS/styles. [Learn how to eliminate render-blocking resources](https://developer.chrome.com/docs/lighthouse/performance/render-blocking-resources/?utm_source=lighthouse&utm_medium=devtools).FCPLCP
WordPress
There are a number of WordPress plugins that can help you [inline critical assets](https://wordpress.org/plugins/search/critical+css/?utm_source=lighthouse&utm_medium=devtools) or [defer less important resources](https://wordpress.org/plugins/search/defer+css+javascript/?utm_source=lighthouse&utm_medium=devtools). Beware that optimizations provided by these plugins may break features of your theme or plugins, so you will likely need to make code changes.

- Serve images in next-gen formats Potential savings of 6,257 KiB
> Image formats like WebP and AVIF often provide better compression than PNG or JPEG, which means faster downloads and less data consumption. [Learn more about modern image formats](https://developer.chrome.com/docs/lighthouse/performance/uses-webp-images/?utm_source=lighthouse&utm_medium=devtools).
WordPress
Consider using the [Performance Lab](https://wordpress.org/plugins/performance-lab/?utm_source=lighthouse&utm_medium=devtools) plugin to automatically convert your uploaded JPEG images into WebP, wherever supported.

- Largest Contentful Paint element 2,420 ms
> This is the largest contentful element painted within the viewport. [Learn more about the Largest Contentful Paint element](https://developer.chrome.com/docs/lighthouse/performance/lighthouse-largest-contentful-paint/?utm_source=lighthouse&utm_medium=devtools)LCP

- Reduce unused CSS Potential savings of 509 KiB
> Reduce unused rules from stylesheets and defer CSS not used for above-the-fold content to decrease bytes consumed by network activity. [Learn how to reduce unused CSS](https://developer.chrome.com/docs/lighthouse/performance/unused-css-rules/?utm_source=lighthouse&utm_medium=devtools).FCPLCP

- Reduce unused JavaScript Potential savings of 577 KiB
> Reduce unused JavaScript and defer loading scripts until they are required to decrease bytes consumed by network activity. [Learn how to reduce unused JavaScript](https://developer.chrome.com/docs/lighthouse/performance/unused-javascript/?utm_source=lighthouse&utm_medium=devtools).LCP

- Minify CSS Potential savings of 12 KiB
> Minifying CSS files can reduce network payload sizes. [Learn how to minify CSS](https://developer.chrome.com/docs/lighthouse/performance/unminified-css/?utm_source=lighthouse&utm_medium=devtools).FCPLCP
WordPress
A number of [WordPress plugins](https://wordpress.org/plugins/search/minify+css/?utm_source=lighthouse&utm_medium=devtools) can speed up your site by concatenating, minifying, and compressing your styles. You may also want to use a build process to do this minification up-front if possible.

- Page prevented back/forward cache restoration 1 failure reason
> Many navigations are performed by going back to a previous page, or forwards again. The back/forward cache (bfcache) can speed up these return navigations. [Learn more about the bfcache](https://developer.chrome.com/docs/lighthouse/performance/bf-cache/?utm_source=lighthouse&utm_medium=devtools)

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
> This is the largest contentful element painted within the viewport. [Learn more about the Largest Contentful Paint element](https://developer.chrome.com/docs/lighthouse/performance/lighthouse-largest-contentful-paint/?utm_source=lighthouse&utm_medium=devtools)LCP

- Eliminate render-blocking resources Potential savings of 7,080 ms
> Resources are blocking the first paint of your page. Consider delivering critical JS/CSS inline and deferring all non-critical JS/styles. [Learn how to eliminate render-blocking resources](https://developer.chrome.com/docs/lighthouse/performance/render-blocking-resources/?utm_source=lighthouse&utm_medium=devtools).FCPLCP

- Enable text compression Potential savings of 639 KiB
> Text-based resources should be served with compression (gzip, deflate or brotli) to minimize total network bytes. [Learn more about text compression](https://developer.chrome.com/docs/lighthouse/performance/uses-text-compression/?utm_source=lighthouse&utm_medium=devtools).FCPLCP

- Reduce unused CSS Potential savings of 513 KiB
> Reduce unused rules from stylesheets and defer CSS not used for above-the-fold content to decrease bytes consumed by network activity. [Learn how to reduce unused CSS](https://developer.chrome.com/docs/lighthouse/performance/unused-css-rules/?utm_source=lighthouse&utm_medium=devtools).FCPLCP

- Reduce initial server response time Root document took 1,480 ms
> Keep the server response time for the main document short because all other requests depend on it. [Learn more about the Time to First Byte metric](https://developer.chrome.com/docs/lighthouse/performance/time-to-first-byte/?utm_source=lighthouse&utm_medium=devtools).FCPLCP

- Serve images in next-gen formats Potential savings of 5,150 KiB
> Image formats like WebP and AVIF often provide better compression than PNG or JPEG, which means faster downloads and less data consumption. [Learn more about modern image formats](https://developer.chrome.com/docs/lighthouse/performance/uses-webp-images/?utm_source=lighthouse&utm_medium=devtools).

- Properly size images Potential savings of 307 KiB
> Serve images that are appropriately-sized to save cellular data and improve load time. [Learn how to size images](https://developer.chrome.com/docs/lighthouse/performance/uses-responsive-images/?utm_source=lighthouse&utm_medium=devtools).

- Reduce unused JavaScript Potential savings of 577 KiB
> Reduce unused JavaScript and defer loading scripts until they are required to decrease bytes consumed by network activity. [Learn how to reduce unused JavaScript](https://developer.chrome.com/docs/lighthouse/performance/unused-javascript/?utm_source=lighthouse&utm_medium=devtools).LCP

- Minify CSS Potential savings of 12 KiB
> Minifying CSS files can reduce network payload sizes. [Learn how to minify CSS](https://developer.chrome.com/docs/lighthouse/performance/unminified-css/?utm_source=lighthouse&utm_medium=devtools).FCPLCP

- Preconnect to required origins Potential savings of 300 ms
> Consider adding preconnect or dns-prefetch resource hints to establish early connections to important third-party origins. [Learn how to preconnect to required origins](https://developer.chrome.com/docs/lighthouse/performance/uses-rel-preconnect/?utm_source=lighthouse&utm_medium=devtools).FCPLCP

- Page prevented back/forward cache restoration 1 failure reason
> Many navigations are performed by going back to a previous page, or forwards again. The back/forward cache (bfcache) can speed up these return navigations. [Learn more about the bfcache](https://developer.chrome.com/docs/lighthouse/performance/bf-cache/?utm_source=lighthouse&utm_medium=devtools)

Dit waren geen fouten maar die kunnen de website wel verbeteren:
- Minify JavaScript Potential savings of 3 KiB
- Serve static assets with an efficient cache policy 34 resources found
- Efficiently encode images Potential savings of 975 KiB
- Avoid serving legacy JavaScript to modern browsers Potential savings of 0 KiB
- Avoid enormous network payloads Total size was 8,901 KiB








# Criteria
- [ ] Elke student heeft een performance test uitgevoerd en daarnaast nog minimaal 2 features onderzocht
- [ ] Er is uitgezocht en gedocumenteerd welke problemen de features kunnen veroorzaken (verzamel cijfers, meningen, ervaringen)
- [ ] Er is uitgezocht en gedocumenteerd hoe je dit kunt testen (hoe kun je een feature ‘uitzetten’ in je browser)
- [ ] Er is uitgezocht en gedocumenteerd hoe je de problemen zou kunnen fixen
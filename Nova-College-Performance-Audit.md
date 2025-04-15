[Nova College](https://www.novacollege.nl/) is de website van mijn vorige school (/opleiding).

# Lighthouse performance test
## Voor mobile:
![image](https://github.com/user-attachments/assets/265d900e-a46b-47cb-b03f-27a9370a174c)

### Diagnostics:
* **Largest Contentful Paint element** - dit is een grote afbeelding die het laden van de website vertraagd. 
* **Minimize main-thread work** - JavaScript neemt veel tijd in beslag. 
* **Eliminate render-blocking resources** - inline JS/CSS blokkeren de eerste laag van de styling.
* **Reduce unused JavaScript** - er is JavaScript die geen nut heeft voor de website, dit kan beter weg gehaald worden.
* **Preconnect to required origins** - dit kan je aanzetten zodat je snellere connecties kan maken met derde partijen (zoals cookies).
* **Reduce unused CSS** - er is CSS die geen nut heeft voor de website, dit kan beter weg gehaald worden.
* **Avoid serving legacy JavaScript to modern browsers** - Polyfills en transforms zorgen dat oudere browsers nieuwe JavaScript-functies gebruiken, dat is niet nodig voor nieuwere browsers.
* **Serve images in next-gen formats** - je kan beter  WebP of AVIF img format gebruiken ipv PNG of JPEG.
* **Serve static assets with an efficient cache policy** - statische assets nemen minder cache ruimte in.
* **Ensure text remains visible during webfont load** - zorg ervoor dat de tekst (in een fallback lettertype) leesbaar is als het font nog niet is ingeladen.
* **Efficiently encode images** - zorg dat je afbeeldingen geoptimaliseerd zijn zodat ze sneller inladen.

## Voor desktop:
![image](https://github.com/user-attachments/assets/8663d003-f02e-4264-a5ec-0ae8dd55e061)
### Overeenkomsten in Diagnostics:
* Largest Contentful Paint element
* Preconnect to required origins
* Reduce unused JavaScript
* Eliminate render-blocking resources
* Reduce unused CSS
* Serve images in next-gen formats
* Serve static assets with an efficient cache policy
* Ensure text remains visible during webfont load
* Efficiently encode images
* Avoid serving legacy JavaScript to modern browsers

### Conclusie:
* In de diagnostics verschilt het niks, behalve de volgorde waarin ze staan.
* Qua metrics is de desktop versie op alle vlakken een stuk sneller.
* De overal peformance op desktop is 24% beter.

# PageSpeed Insights
## Voor mobile: 
* De algemene prestaties zijn een stuk beter dan in de lighthouse test.   
![image](https://github.com/user-attachments/assets/d5c388e1-9269-45bb-8ac8-fa8ceb7738ce)
* Ook in de statistieken zit een groot verschil, op alle vlakken is deze test sneller.    
![image](https://github.com/user-attachments/assets/c776dc53-7407-48f7-a61d-57b7d0830928)
* Het kopje diagnostigs is 9 puntjes korter. Deze opmerking was in de lighthouse test niet naar voren gekomen.
![image](https://github.com/user-attachments/assets/1c426c1b-a33a-4610-a558-ad1cfd49be78)

## Voor desktop: 
* De algemene prestaties zijn hetzelfde als bij de mobile test van PageSpeed.    
* De statistieken zijn ook voor desktop een heel stuk beter dan in de lighthouse test.
![image](https://github.com/user-attachments/assets/c6ce86f4-d6e7-4694-b962-ae68bc55758d)
* De diagnostics zijn het zelfde als bij de monile test van PageSpeed.

# WebPageTest
Ik heb deze test op verschillende apparaten geprobeerd, maar het werd steeds geblokkeerd.
![image](https://github.com/user-attachments/assets/310e3c62-5c85-46a8-9f2e-10e45b990bf0)   
Dit is de Waterfall View die ik kreeg, waar geen data in staat.    
![image](https://github.com/user-attachments/assets/c9313444-02bb-4c0f-98db-8c93c7437e53)


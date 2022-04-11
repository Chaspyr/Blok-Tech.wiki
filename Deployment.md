# 🚀 Deployment
Ik heb gekozen om het platform Heroku te gebruiken voor het deployen van mijn GitHub repo. Voor Heroku probeerde ik Netlify en kwam ik al snel achter dat die in gebruik een stuk lastiger is, na dat ging ik Heroku proberen en bleef ik daar bij hangen. Ook heb ik kort onderzoek gedaan naar DigitalOcean. Hieronder een kort onderzoek naar de benoemde deployment platformen.

### Heroku
Heroku is een makkelijk te gebruiken deployment platform. Je kan er gratis je project op laten hosten en bied ondersteuning voor Node.js wat niet elk platform heeft. Je kan bij Heroku heel makkelijk doormiddel van GitHub je project erop krijgen en deployen. Als je nog geen kennis er in hebt is het nog best goed te doen. Je zal wel misschien wat stappen missen die je nodig heb.

In het begin was het erg uitzoeken hoe je dit moet opzetten en bleven ik heel erg hangen op een error wanneer je de app probeerde te open in Heroku. Na enige tijd was het probleem dat er geen Procfile aanwezig was die Heroku nodig heeft. Verder paar kleine problemen die te maken met de .env die niet mee deployed werdt (aangezien deze uiteraard niet op GitHub gecommit worden) en Heroku dus bepaalde waardes miste en in config vars gestopt moest worden.

**Live deployment:** https://bloktech.herokuapp.com/

### Netlify
Netlify was het eerste platform die ik heb geprobeerd. Ik kwam op dit platform toen ik een vriend het zag gebruiken voor zijn project. Tijdens het opzetten werd duidelijk dat Netlify niet zo makkelijk te gebruiken was als Heroku. Heroku werd op school al veel aangeraden en na een tijdje zitten moeilijk doen heb ik dan ook gekozen om over te stappen naar Heroku.

### DigitalOcean
Een van de platformen die opgenoemd werd op school. Hier in werd al snel duidelijk gemaakt dat deze niet heel makkelijk in gebruik is. Na kort erover te lezen kwam die meer terug voor. GitHub Education pack bied wel gratis hosting voor op DigitalOcean, dit is iets wat normaal geld kost en dus betaald moest worden. Mocht je dus wel al bekend zijn DigitalOcean dan is dit in goeie combinatie met GitHub Education pack. DigitalOcean bied naast hosting heel hulp in van alles. Het opzetten van je server tot installeren van bepaalde onderdelen. Het is een groot en bekend platform, maar was voor mij nog even te ingewikkeld om naast dit project te moeten ontdekken. Hierdoor heb ik gekozen voor Heroku.

([Terug naar home](https://github.com/casperdennijs/Blok-Tech/wiki))
# 🚀 Deployment
Ik heb gekozen om het platform [Heroku](https://heroku.com/) te gebruiken voor het deployen van mijn GitHub repo. Voor **Heroku** probeerde ik [Netlify](https://www.netlify.com/) en kwam ik al snel achter dat die in gebruik een stuk lastiger is, na dat ging ik **Heroku** proberen en bleef ik daar bij hangen.

In het begin was het erg uitzoeken hoe je dit moet opzetten en bleven ik heel erg hangen op een error wanneer je de app probeerde te open in **Heroku**. Na enige tijd was het probleem dat er geen **Procfile** aanwezig was die **Heroku** nodig heeft. Verder paar kleine problemen die te maken met de .env die niet mee deployed werdt (aangezien deze uiteraard niet op GitHub gecommit worden) en **Heroku** dus bepaalde waardes miste en in config vars gestopt moest worden.

**Live deployment:** https://bloktech.herokuapp.com/

([Terug naar home](https://github.com/casperdennijs/Blok-Tech/wiki))
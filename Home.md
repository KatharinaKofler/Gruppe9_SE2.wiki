
Dieses Projekt implementiert die gesamte Funktionalität des Brettspiels Azul als Android App.

Die Netzwerkkommunikation wird mittels Server umgesetzt.
Dieser verwendet eine Postgres-Datenbank für die Nutzer Accounts zum Registrieren/Login und redis als in-memory data store für Spieldaten.
Die HTTP-Requests sind am Frontend mit Retrofit, die Socketverbindung mit Socket.io implementiert.
Am Backend haben wir einen node.js express-Server, der auch Socket.io verwendet, dieser wird auf Heroku gehosted.


***
Demo Video:
https://www.youtube.com/watch?v=cTkaJDTueJ8
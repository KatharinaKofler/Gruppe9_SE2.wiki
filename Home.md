
Dieses Projekt implementiert die gesamte Funktionalität des Brettspiels Azul als Android App.

Die Netzwerkkommunikation wird mittels Server umgesetzt.
Dieser verwendet eine Postgres-Datenbank für die Nutzer Accounts zum Registrieren/Login und redis als in-memory data store für Spieldaten.
Die HTTP-Requests sind am Frontend mit Retrofit und die Socketverbindung mit Socket.io implementiert.
Am Backend wurde ein node.js express-Server verwendet, der auch Socket.io nutzt, dieser wird auf Heroku gehosted.


***
Demo Video:
https://www.youtube.com/watch?v=cTkaJDTueJ8
Vediamo come avviene la notifica con Firebase dove gli attori sono i seguenti
* Device con app SM: è l'app che crea il messaggio che deve essere notificato
* Cillab: applicativo  a cui arriva il messaggio
* App Server Push4Hello: l'applicazione in ascolto su "Cillab"; quando il messaggio arriva a "Cillab", "App Server Push4Hello" viene notificata. "App Server Push4Hello" ricevuto il messaggio, lo notifica a "Firebase"
* Firebase: servizio di push notifica, riceve una richiesta di notifica da parte di "App Server Push4Hello"
* Device con app Hello: riceve la notifica inviata da "Device con app SM"

![](https://github.com/fangeli/Firebase/blob/master/Diagram/From%20Smart%20Messenger%20To%20app%20device.png)
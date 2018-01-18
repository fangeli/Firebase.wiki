Attori:
1. Device con app SM: è l'app che crea il messaggio che deve essere notificato
2. Cillab: applicativo  a cui arriva il messaggio
3. App Server Push4Hello: l'applicazione in ascolto su "Cillab"; quando il messaggio arriva a "Cillab", "App Server Push4Hello" viene notificata. "App Server Push4Hello" ricevuto il messaggio, lo notifica a "Firebase"
4. Firebase: servizio di push notifica, riceve una richiesta di notifica da parte di "App Server Push4Hello"
5. Device con app Hello: riceve la notifica inviata da "Device con app SM"

![](https://github.com/fangeli/Firebase/blob/master/Diagram/From%20Smart%20Messenger%20To%20app%20device.png)
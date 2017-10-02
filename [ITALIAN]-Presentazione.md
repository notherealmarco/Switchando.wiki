# Benvenuti su Switchando Automation v4.5!

Switchando Automation è un software di automazione sviluppato interamente da Marco Realacci.

<img align="right" src="http://fantasy2001.com/Switchando.svg">

Esso è progettato per funzionare su Raspberry Pi (al momento tutti i Pi sono supportati).

Il software open source permette l'automazione di un'intera abitazione utilizzando la GPIO dei Raspberry Pi, questo non esclude il supporto per altri sistemi, quali ad esempio: Hue, Z-Wave, Sonoff, prese wireless varie che potranno essere rese funzionanti grazie ai plug-in, questi ultimi sono molto semplici da implementare ed alla portata di ogni sviluppatore, che sia esperto o alle prime armi.

# Come funziona
Il software è stato concepito per rendere l'automazione di una casa più semplice che mai; per questo non sarà presente un'unica centralina alla quale collegare tutti gli apparati (luci, relé, persiane elettriche), ma è possibile collegare infiniti* Raspberry Pi e altre schede simili grazie all'API pubblica per semplificare la costruzione dell'impianto elettrico.

> *Né la RAM né il DHCP sono infiniti.

<br />
Il software prevede un'unità principale, il "Server", che gestisce tutte le connessioni con le altre unità Raspberry Pi nell'abitazione, i "Raspi-Client", quest'ultimo verrà collegato a tutti gli apparati.

Raspi-Client funziona solo su Raspberry Pi, ma grazie all'aggiunta di un plugin al Server si può estendere il supporto per Switchando a potenzialmente tutti i dispositivi IoT Open Source, come già è stato effettuato per i relé sugli ESP8266.
<br />

> N.B. Il Server contiene anche il Raspi-Client, perciò non c'è bisogno di dedicare un Raspberry Pi solo ed esclusivamente per gestire la rete, il Server può anche essere collegato a un qualsiasi apparato.

#
Sia Server che Raspi-Client possono essere connessi via Wi-Fi, ma in caso di segnale debole possono verificarsi rallentamenti causati da disconnessioni improvvise dei Raspberry dalla rete non causate da Switchando, pertanto è consigliabile che il Server venga connesso via cavo.

### Come comunicano tra di loro
Server e Raspi-Client sono in grado di comunicare tra di loro tramite un protocollo basato su messaggi in codifica UTF-8 inviati tramite una connessione TCP/IP sulla porta interna 2345 (verrà convertito in MQTT in una prossima versione).

Non c'è bisogno di impostare un IP fisso a tutti i Raspi-Client, solo il Server richiede un IP che non cambia, e le porte 80 (interfaccia web per browser) e 8080 (api HTTP) aperte verso l'esterno per poter controllare la casa da remoto.

## Funzioni da aggiungere in OB1BV4 (Bountiful Update)
* Migliorie agli scenari
* Supporto agli scenari da interfaccia web
* Eseguire uno scenario alla pressione di un pulsante
* Supporto a Telegram per log e notifiche
* Timer e scheduler (per esempio accendere le luci del giardino automaticamente dalle 19:00 alle 06:30)

## Funzioni da aggiungere in OB1BV5 (Feeling Update)
* Sensori di temperatura e umidità sia GPIO che remoti tramite API con grafici nell'app
* Widget meteo nuovamente attivo e funzionante

## Funzioni da aggiungere in OB1BV5 (Noisy Update)
* Antifurto con codice o impronta digitale da smartphone
* Supporto completo alle notifiche push

# Errori (versione OB1BV3 Developers Update)
* Avvio troppo lento (circa 10-15 secondi di avvio) causato dall'aggiunta di molti nuovi componenti
* Connessione tra Server e Raspi-Client meno stabile della precedente versione, si potrebbero verificare alcuni rallentamenti di pochi secondi utilizzando l'app web, ma ciò non accade frequentemente
* Raspi-Client è più lento all'avvio se viene riavviato il Server (non causa problemi nell'uso quotidiano)

# Domande frequenti

> Qual'è il link del gruppo Telegram di supporto italiano?

[https://t.me/joinchat/A2WWRkLBp8LdDPU8xL3tnQ](https://t.me/joinchat/A2WWRkLBp8LdDPU8xL3tnQ)

> Sono costretto ad utilizzare il client Android/Web ufficiale?

Assolutamente no, l'API REST permette lo sviluppo di un client a proprio piacimento.

L'API TCP invece è accessibile solo a livello di rete locale e permette una comunicazione molto più rapida di quella HTTP (compatibile anche con SSL per una maggiore sicurezza), ottima per creare le proprie luci psichedeliche con una striscia a LED RGB.

> Come lo faccio funzionare tramite HTTPS?

Puoi usare un qualsiasi server (come Apache o NGINX) per il reverse-proxy sulla porta locale HTTP 8080.
Per una guida su come fare _visualizza questa pagina_.

# Come installare e configurare Switchando Automation
Il sistema operativo deve essere Raspbian Lite (consigliato) o Raspbian Pixel, installabili anche tramite NOOBS (New Out Of Box Software).

* Scaricare i [precompilati](http://fantasy2001.com/SwitchandoAutomation.zip)
<br />CONSIGLIO INVECE DI SCARICARE LA VERSIONE PRECEDENTE ALLA OB1BV3 IN QUANTO E' ASSENTE DA BUG, SI PUO' REPERIRE QUI: [http://fantasy2001.com/HomeAutomation_OB1RC2.zip](http://fantasy2001.com/HomeAutomation_OB1RC2.zip)
* Installare le dipendenze obbligatorie: <code>apt-get install mono-complete</code>
* Installare solo se si vuole installare il client web ufficiale in locale o se si vuole configurare l'HTTPS: <code>apt-get install apache2</code>
* Installare la libreria [pigpio](http://abyz.co.uk/rpi/pigpio/download.html)
* In caso vogliate il client web ufficiale, copiatelo nella directory di apache2 (di default: /var/www/html)

Il client web ufficiale può anche essere utilizzato su un host esterno: <code>fantasy2001.com/HomeAutomationUI</code>

# Guida all'avvio
#### Configurazione del server

N.B. Il Raspi-Client non va installato sul Server, ma solo su altri eventuali Raspberry Pi.

Modificare il file "password.txt" scrivendo al suo interno la password scelta da inserire in tutti gli altri dispositivi per stabilire la connessione.

#### Avvio del server

<pre>sudo pigpiod #Inizializza la libreria pigpio
mono "HomeAutomation 4 Server.exe" #avvia il software</pre>

#### Configurazione ed avvio del Raspi-Client
Modificare il file "raspi-client.config" scrivendo il nome del Raspi-Client, l'IP (locale) e la password del Server separati da chiocciola, ad esempio:

<code>RaspiClient3@192.168.1.114@mypasswordisnot1234</code>

Una volta configurato, il Raspi-Client è pronto per essere avviato:

<pre>sudo pigpiod
mono "HomeAutomation 4 Raspi-Client.exe"</pre>

Non è una cattiva idea impostare uno script di auto-avvio, utilizzando GNU Screen per mantenere attiva la sessione.

Installiamo GNU Screen tramite apt-get (da eseguire con i permessi di root)

<code>apt-get install screen</code>

Creiamo nella directory di HomeAutomation uno script (chiamato ad esempio "run") (già presente nei precompilati):

<pre>#!/bin/bash
sudo pigpiod
while :
do
  mono "/home/pi/HomeAutomation/HomeAutomation 4 Server.exe"
  sleep 1
done</pre>

Ci spostiamo poi su "/etc/init.d", dove andremo a creare un altro script (chiamato ad esempio "boothomeautomation"):

<pre>#!/bin/bash
screen -d -m /home/pi/HomeAutomation/run</pre>

Rendiamo lo script eseguibile:

<code>chmod 755 /etc/init.d/boothomeautomation</code>

Infine configuriamo lo script per essere avviato:

<code>update-rc.d boothomeautomation defaults</code>

N.B. Tutti i comandi devono essere eseguiti da root (oppure tramite sudo).

# Guida alla configurazione tramite UI

#### Effettuare l'accesso alla sezione configurazioni del client web ufficiale

*Tramite browser (<code>ip-del-server/ui/config-index.html?protocol=<b>protocol</b>&ip=<b>ip</b>&password=<b>password</b></code>)

|Variabile|      |
|---------|------|
protocol|Deve essere "HTTP" o "HTTPS"|
ip|Ip e porta del server, appena installato è HTTP 8080 (esempio 192.168.1.114:8080)|
password|Password del Server|

(N.B. Tutti i Raspi-Client che verranno utilizzati devono essere connessi durante la configurazione)

#### Aggiungere una stanza

* Nome (esempio: Salotto, Stanza da letto, Cucina, Stanza di Marco);
* Friendly names (nomi che potranno essere utilizzati nei comandi vocali*);
* Hidden room (va a nascondere la stanza dall'interfaccia grafica, ottimo per creare dei raggruppamenti per i comandi vocali*, esempio: "spegni tutte le luci").

N.B. I comandi vocali non sono ancora implementati al 100%.

#### Aggiungere un apparato

* Nome;
* Friendly names;
* Description (descrizione visibile dall'interfaccia grafica);
* GPIO Pins (Il/i pin GPIO del Raspberry Pi dove è collegato l'apparato);
* Select the Raspi-Client (selezionare uno dei Raspi-Client (local è quello integrato nel Server) dove l'apparato è stato 
collegato);
* Select the room (selezionare la stanza dove si troverà l'apparato (per il raggruppamento nell'interfaccia grafica)).

#### Aggiungere relé ed interruttori remoti
Per aggiungere relé ed interruttori remoti utilizzando schede non Raspberry Pi o in generale non supportate da Raspi-Client, guarda [questa pagina](Web-relays-and-remote-buttons) dopo aver aggiunto un relé web dall'interfaccia della configurazione.


# Configurare un pulsante o un interruttore

Una volta creato l'interruttore (o pulsante) è possibile aggiungere al pulsate degli apparati aggiunti in precedenza in modo che essi verranno comandati alla pressione del pulsante.

E' possibile configurare interruttori e pulsanti anche attraverso i comandi dell'API (questa funzione va utilizzata solo per i casi in cui non è possibile l'utilizzo del metodo di configurazione precedente).

# Accedere alla UI WEB ufficiale

<code>ip-del-server/ui/index.html?protocol=<b>protocol</b>&ip=<b>ip</b>&password=<b>password</b></code>

|Variabile|      |
|---------|------|
protocol|Deve essere "HTTP" o "HTTPS"|
ip|Ip e porta del server, appena installato è HTTP 8080 (esempio 192.168.1.114:8080)|
password|Password del Server|

# Convertire Switchando Automation in HTTPS

E' consigliabile usare HTTPS per avere una connessione sicura al 100% ed evitare possibili attacchi informatici che potrebbero impossessarsi della password.
Noi consigliamo di usare i certificati gratuiti di [Let's Encrypt](https://letsencrypt.org/)
Per una guida completa su come fare, leggi [how to configure an SSL certificate](How-to-configure-an-SSL-certificate).

# L'API di Switchando Automation
Visita la pagina [HTTP API Documentation](HTTP-API-Documentation).

# Aggiungere plug-in per aumentare le funzioni di Server e Raspi-Client
Pagina work-in-progress.
Ein sog. [etherpd](http://etherpad.org/) ist ein einfacher Online-Editor zur gemeinsamen Bearbeitung von Text-Dokumenten. Dies ist die Dokumentation der Installation auf einem Standard-Server.

## Voraussetzungen

 * LAMP-Server, hier ein virtual ubuntu linux 16.04
 * Benötigt Node.js

## Installation von Node.js

* Installation von Abhängikeiten 

 ```
  sudo apt install git curl python libssl-dev pkg-config build-essential
 ```
 * Pruefen ob schon `gcc`installiert, wenn nicht installieren: 
 ```
   sudo apt-get install gcc g++ make
 ```
 * Herunterladen der aktuellen 10er-Version von Node.js:
 ```
 curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
 ```

 * Installation von Node.js

 ```
sudo apt-get install -y nodejs
 ```

 * Installierte Version checken: `nodejs -v`

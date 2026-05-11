# 🟠 Satoshi Spritz Treviso - Bot Regolamento

Bot Telegram per il gruppo [Satoshi Spritz Treviso](https://t.me/SatoshispritzTreviso) realizzato con Node-RED.

## Funzionalità

- Risponde al comando /regolamento con il testo del regolamento del gruppo

## Requisiti

- [Node-RED](https://nodered.org/) installato e funzionante
- Nodo node-red-contrib-telegrambot-plus installato in Node-RED
- Un bot Telegram creato tramite [@BotFather](https://t.me/botfather)

## Installazione

### 1. Installa il nodo Telegram

In Node-RED vai su **Menu → Manage Palette → Install** e cerca: node-red-contrib-telegrambot-plus

### 2. Importa il flusso

In Node-RED vai su **Menu → Import**, incolla il contenuto del file flow.json e clicca **Import**.

### 3. Configura il bot

- Fai doppio clic sul nodo **Bot legge messaggi**
- Clicca la matita accanto al campo Bot
- Inserisci il token ottenuto da [@BotFather](https://t.me/botfather)
- Clicca **Update** e poi **Done**

### 4. Aggiungi il bot al gruppo

- Aggiungi il bot al gruppo Telegram

### 5. Fai Deploy

Clicca **Deploy** in Node-RED.

## Utilizzo

Scrivi /regolamento nel gruppo e il bot risponderà con il regolamento completo.

## Licenza

MIT
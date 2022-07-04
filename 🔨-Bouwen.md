Tijdens de bouwfase zijn we bezig geweest met zowel de frontend als backend van de applicatie.

## 💻 Frontend
We zijn begonnen met de basis opzetten van de frontend. dit hebben we gedaan om het vervolgens makkelijker te maken om de backend te implementeren. Nadat de basis grid er stond is Daan verder gegaan met de backend en heeft boudewijn de front-end verder afgewerkt.

## 🌍 Backend
Voor de "backend" hebben we gebruik gemaakt van een JSON file die de positie van de kaartjes update en bewaart. Wij hebben hiervoor de volgende structuur bedacht.

```json
"card6c2e0fb2-5ead-45d8-9ba9-cf3b4287ce54": {
  "cardId": "6c2e0fb2-5ead-45d8-9ba9-cf3b4287ce54", //Uniek ID
  "title": "x", //Title van het kaartje
  "body": "x", //Body/Beschrijving van het kaartje
  "row": 0 //Rij positie (todo, in progress, done, etc.)
}
```

Deze file word dan geupdate op het moment dat iemand het kaartje versleept. Daarna word er via socket.io een event gestuurd zodat de posities bij de andere clients ook weer updaten.

### 💬 Chat
Naast de kaartjes verslepen hebben we ook nog een simpele chat implementatie ingebouwd zodat er gecommuniceerd kan worden tussen de teamleden via de applicatie. Dit hebben we gedaan doormiddel van socket.io. Om de chat berichten te controleren op user word de socket id doorgestuurd, deze kan dan weer in de client worden gecheckt.

server:
```js
socket.on('message', msg => {
  io.emit('message', { msg: msg, id: socket.id })
})
```

client:
```js
function appendMessage(msg) {
  const direction = msg.id === socket.id ? 'outgoing' : 'incoming'
  chats.insertAdjacentHTML(
    'beforeend',
    `
    <li class="${direction}">
      <div class="user">
        <img src="/assets/images/joost-chippr.jpg" alt="Joost">
      </div>
      <p>${msg.msg}</p>
    </li>
    `
  )
  chats.scrollTo(0, chats.scrollHeight)
}
```
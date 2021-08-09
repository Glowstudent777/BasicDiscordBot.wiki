# Hosting Locally
Cd to the bot files using command prompt
Run the command below to start the bot
```
node main.js
```

# Hosting on Repl.it

## Create the server
Create file called `server.js`

Open `server.js` and type
```js
const express = require('express');
const server = express();

server.all('/', (req, res)=>{
    res.send('Your bot is alive!')
})
function keepAlive(){
    server.listen(3000, ()=>{console.log("Server is Ready!")});
}
module.exports = keepAlive;
```
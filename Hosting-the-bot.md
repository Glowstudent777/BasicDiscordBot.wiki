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

## Adding the server to the bot
Put this at the top of the `main.js`
```js
const keepAlive = require('./server');
```

Put `keepAlive();` on the line above

```js
client.login(process.env.CLIENT_TOKEN);
```

It should look like this at this bottom

```js
keepAlive();
client.login(process.env.CLIENT_TOKEN);
```

## Starting the bot
To install the dependencies go to the console tab in the project and type
```
npm i
```

After that has finished to start the bot type
```
node main.js
```
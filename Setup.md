Welcome to the Moose_bot wiki!
# Setup
* Make sure to have [Node.JS](https://nodejs.org/en/download/) installed.
* Have some sort of text editor like [Visual Studio Code](https://code.visualstudio.com/) that can read Python files.
* Optionally, download [git](https://git-scm.com/downloads).
* Generate a [Discord](https://discord.com/developers/docs/intro) token.
* Generate a [Wolfram Alpha](https://products.wolframalpha.com/simple-api/documentation/) token.
* Generate a [Giphy](https://developers.giphy.com/docs/api#quick-start-guide) token.
* Set up a [MySQL](https://www.mysql.com/) instance.

# Download
![Imgur](https://i.imgur.com/oxn7Ye8.png)
* Download the zip from the repository and extract the file.

# Configure
* To use functions with API requests or database, you must set up a settings.json file to hold tokens.
* Place this file in the root directory of the project.
 
```
  {
  "token":"",
  "wolframA":"",
  "giphy":"",
  "db_pw": ""
  }
```

* You will also need to enter your MySQL information in cmd.js
```
var connection = mysql.createConnection({
 host: '',
 user: '',
 password: settings.db_pw,
 database: ''
});
```
# Run
* Make sure to [add the bot](https://discordjs.guide/preparations/adding-your-bot-to-servers.html) to your server.
* Open a command line in the file location.
* run 'npm install'.
* run 'node app.js'.
* The bot should be live.







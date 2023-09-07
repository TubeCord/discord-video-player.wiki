Hi, if you are reading this it means that 1. you are probably just curious or 2. you want to help us by contributing links to our database

If you want to contribute to the database then you came to the right place, I will show you how to run the selfbot and scrape links from any channel you want on discord.

## Prerequisites
* [Selfbot.zip](https://github.com/TubeCord/discord-cdnlink-scraper/archive/refs/heads/selfbot.zip)
* [Node.js](https://nodejs.org/en/)
* [pnpm](https://pnpm.io/installation)
* [git](https://git-scm.com/downloads)

## How to use
1. Download the repo

> Click [HERE](https://github.com/TubeCord/discord-cdnlink-scraper/archive/refs/heads/selfbot.zip) to automatically download the selfbot branch as zip

2. Unzip the file and rename it if you want (remove spaces if there are any)

3. Open the terminal inside the main selfbot folder

4. Install dependencies
```bash
pnpm install
```
3. Duplicate [config.json.example](config.json.example) and rename it to `config.json` and fill in the required values

4. Run the bot
```bash
pnpm start
```

5. Run this command inside any channel to start grabbing links (the execution command is only the dot)
```
.
```
> Prefix is what you put before the command and the command is what actually runs the scrape. example of how a prefix can look like: " ", ., !, ?, $, & |
> The actual command: start, help, ".". (Anything you want it doesn't matter)

This can be changed in the prefix value in line 2 inside the config file to whatever you want.
Other than empty space this won't work (_Didn't test_).
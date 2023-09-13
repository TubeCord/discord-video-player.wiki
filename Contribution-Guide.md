Hi, if you are reading this it means that 1. you are probably just curious or 2. you want to help us by contributing links to our database

If you want to contribute to the database then you came to the right place, I will show you how to run the selfbot and scrape links from any channel you want on Discord.

> (Note that technically speaking using self-bots is against Discord's TOS so we are not responsible if your account gets banned)
> Currently no user has been banned for using this so just don't openly say that you are using a selfbot and you should be fine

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
3. Duplicate [config.json.example](config.json.example) and rename it to `config.json` and fill in the required values _(Make sure to delete the line at the bottom of the file or it will error out)_

4. Run the bot
```bash
pnpm start
```

5. Run this command inside any channel to start grabbing links (the execution command is only the dot)
```
.
```
> Feel free to change the executing command that starts scraping but keep in mind that the prefix cannot be empty! only the command can be set as empty like in the example config.json.example
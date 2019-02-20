To get your bot up and running you must create a Discord application and retrieve your Client ID and Token. This tutorial will guide you through the mentioned Discord process.

#### 1. Log into discordapp.com and navigate to developer portal
![Imgur](https://i.imgur.com/2cqu7Tc.png?1)

#### 2. Click the "New Application" button to the right
![Imgur](https://i.imgur.com/BIJ4qdN.png?1)

#### 3. Name you application/bot whatever you'd like
![Imgur](https://i.imgur.com/fQGOMZp.png?1)

#### 4. Navigate to the "bot" section, in the menu to the left
![Imgur](https://i.imgur.com/XvWaBA7.png?1)

#### 5. Click the "add bot" button to the right
![Imgur](https://i.imgur.com/s07fssK.png?1)

#### 6. Confirm you want to go through with your action (it's okay)
![Imgur](https://i.imgur.com/fRcrLJ6.png?1)

#### 7. You can now find your bot token (click copy and save it somewhere)
> This token is what you use in the BotToken field of disgord.Config

![Imgur](https://i.imgur.com/7w8jLZy.png?1)

#### 8. Go back to the first page, "General Information", and copy your client ID
![Imgur](https://i.imgur.com/B81iFv9.png)

#### 9. Add the bot to your server/guild, or send this link to a friend so they can add it (only the owner can add it)
You can call `client.CreateBotURL()` to get the URL or you can manipulate the following:

https://discordapp.com/oauth2/authorize?&client_id={{client.id}}&scope=bot&permissions=0
> Note! you must replace {{client.id}} in the following URL, with your client ID from step 8. And remember to add your permission value if you have any.

#### That's it!
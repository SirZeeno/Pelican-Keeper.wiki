# Default Secrets Structure

```
{
  "ClientToken": "YOUR_CLIENT_TOKEN",
  "ServerToken": "YOUR_SERVER_TOEKN",
  "ServerUrl": "YOUR_BASIC_SERVER_URL",
  "BotToken": "YOUR_DISCORD_BOT_TOKEN",
  "ChannelIds": [THE_CHANNELID_YOU_WANT_THE_BOT_TO_POST_IN],
  "ExternalServerIP": "YOUR_EXTERNAL_SERVER_IP"
}
```

### Client Token
> Your Pelican Server Client API Key, which you can acquire in your Pelican profile, under the API Keys tab. ("/profile?tab=-api-keys-tab")<br><br>
> String

### Server Token
> Your Pelican Server API Key, which you can acquire in your Admin Panel under the API Keys tab. ("/admin/api-keys")<br><br>
> String

### Server URL
> Your Basic Server URL, like "https://panel.YourDomain.com".<br><br>
> String

### Bot Token
> The Bot Token you get from creating your Discord bot.<br><br>
> String

### Channel IDs
> List of Channel IDs you want the bot to post in.<br><br>
> Int

### External Server IP
> The outside IP of your server (Depending on your setup, it's the IP that other players connect to the games as well)<br><br>
> String

ProtonMC can send Telegram messages for certain server events. Here's how to set it up.

**Helpful Links:**
[Obtain your Bot Token](https://core.telegram.org/bots/tutorial#obtain-your-bot-token)
[How to get Telegram Bot Chat ID](https://gist.github.com/nafiesl/4ad622f344cd1dc3bb1ecbe468ff9f8a)
[How to get a Telegram Bot Chat ID](https://stackoverflow.com/a/32572159)

1. Send `/newbot` to *@BotFather* on Telegram
2. You will receive a token that looks like this: `4839574812:AAFD39kkdpWt3ywyRZergyOLMaJhac60qc`.
3. Add the bot to a group chat.
4. Open `https://api.telegram.org/bot{our_bot_token}/getUpdates` (replace `our_bot_token` with the token you received earlier).
5. Find the chat ID for the new group chat.
6. Open `servers.json` and add this under the server you want to receive notifications for:

```
"notify_bot_settings": [
	"{bot_token}",
	"{chat_id}",
	"{notify_mode}" // optional
]
```

# Intro

After EFC finishes, it can send a notification to your favorite platform (Discord, Telegram, email...).

Powered by [Apprise](https://github.com/caronc/apprise)

# Configuration

In `data` folder, copy `config.json.example` to `config.json` and edit it.

In `appriseUrl`, configure your URL with [Apprise syntax](https://github.com/caronc/apprise#popular-notification-services) to receive notifications.

Example for Telegram bot:

```json
{
    "appriseUrl": "tgram://12345:random_token/0987654321",
    "delay": 1440,
    "loop": false,
    "options": {}
}
```

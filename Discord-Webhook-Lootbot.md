Credit to [Forsco](https://github.com/forsco) for pointing me to Webhooks as a non-hosted bot solution: [Runelite PR](https://github.com/runelite/runelite/pull/6159). Focuses on drops and pets only, unlike to Forsco's PR which aimed to have more events.

Used [k3kdude's Webhook class](https://gist.github.com/k3kdude/fba6f6b37594eae3d6f9475330733bdb) as a base.

A user can input a Discord Webhook URL into the textbox. The plugin will watch for valuable drops and pet events and sends JSON to this URL. The Webhook will report the drops as an embedded message. 

![askirt](https://i.imgur.com/0vXNPc4.png)
![askirtdwh](https://i.imgur.com/lRimCzk.png)

Drops that are reported are:
* Greater than 1,000,000 GP or greater, based on the Grand Exchange value
* Items on the Boss Collection Log that are untradeable (and aren't head drops)
* Items on the Boss Collection Log that have a drop rate of 1/1000 or more 

***
Files: https://github.com/davidg100/runelite-discordwebhook/tree/master/runelite-client/src/main/java/net/runelite/client/plugins/discordwebhook
- Currently using MinLootValue toggle for testing 
***
**Concerns:** 
* Spam is a possible issue. Webhooks do not allow for moderation themselves, so servers would need to employ anti-spam to monitor it.

**Bugs/Fixes:**
* Clue rewards are not reported correctly
* Phoenix should work but it needs further testing
* A method to check for Ba gambles needs to be added
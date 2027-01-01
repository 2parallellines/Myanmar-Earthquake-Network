# Myanmar Earthquake Network
An earthquake network for Myanmar, to alert and notify the locals in case of an earthquake.
မြန်မာနိုင်ငံအတွက်ဒေသခံတွေကိုလိုအပ်လျှင် ငလျင်သတိပေးပြီး အသိပေးနိုင်မယ့်ငလျင်ကွန်ယက်။

Languages in this Readme: 🇬🇧 🇲🇲

# 🇬🇧 English language 

For simplicity, we will call the following phrases hereinafter
- **Earthquake Statement: An embed or text which includes the time, location and details of an earthquake**
<img width="518" height="328" alt="A screenshot showing an earthquake statement" src="https://github.com/user-attachments/assets/b97c059c-d3e1-42b1-a2a6-8008ab20e366" />

- **Earthquake Warning: An embed or text which requires urgent action for safety**
(Example: `⚠️M5.9 Earthquake in progress. Drop Cover and Hold!` <- We are trying to add this feature, but here is an idea.)

- **DYFI Notification**: An embed or text containing informations of local "*Did you feel it?* DYFI reports.
<img width="380" height="254" alt="A screenshot showing a DYFI Notification, with report details attached" src="https://github.com/user-attachments/assets/43bcf70e-041e-4226-bbdb-d533f3389ca0" />

- **DYFI Watch**: An embed or text alerting sudden surges of DYFI reports, usually meaning an earthquake.
<img width="493" height="152" alt="A screenshot notifying a sudden surge of DYFI reports, note that this is a deprecated feature and we're trying to refine this" src="https://github.com/user-attachments/assets/d0b56e94-684d-4fef-820c-18d3d48f1ac0" />




## How this works
- **Earthquake Statement**: A Telegram bot fetches seismological agencies (🇺🇸USGS, 🇪🇺EMSC, 🇹🇭Thai TMD) to fetch earthquakes near or in Myanmar using a time-based trigger. (Every 5 minutes)
` Agencies -> Bot -> Channel `

- **Earthquake Warning**: An EEW (Early Earthquake Warning) app pushes the bot to send information to the channel.
` EEW API -> Bot -> Channel `

- **DYFI Notification**: A user's report in the [Myanmar Earthquake Network page](https://2parallellines.github.io/Myanmar-Earthquake-Network) pushes the Javascript and HTML to command the bot to send DYFI report information to the channel.
` DYFI Report -> HTMl and JavaScript -> Bot -> Channel `
*Note that this is a deprecated feature and we're trying to refine this

- **DYFI Watch**: JavaScript frequently checks for sudden surge of DYFI reports. If there is a surge, it pushes a message to the channel.
` Yes surge: JavaScript -> Bot -> Channel , If else, don't trigger `
*Note that this is a deprecated feature and we're trying to refine this

To be continued...

*You can find the most Frequently Asked Questions here.*

#### Does TornTools collect any of my data?
TornTools doesn't collect any data as of this date. Users have the options to export their data to their own Google Account sync, copy to their clipboard or save as a file.

#### Is my API key safe?
Yes, TornTools doesn't collect your API key nor does it use the API key for anything else to what's allowed by the user.

#### I found a bug or have a suggestion.
Great! You can submit bugs/suggestions in Github, [TornTools Torn forum thread](https://www.torn.com/forums.php#/p=threads&f=67&t=16243863&b=0&a=0) in [Discord](https://discord.gg/ukyK6f6) if you are not sure about a bug or the possibility of the suggestion.

#### [Some feature] was working fine yesterday but doesn't anymore, what did I do wrong?
Most likely you didn't do anything wrong. Check the forum if there was a recent Torn update, those tend to break TornTools. You may check your settings to determine if you accidentally turned something off. If you are still uncertain, feel free to check our Discord for any reports on similar cases or ask for help if there are none.

#### Can I use TornTools on TornPDA?
Kind of, as TornPDA supports userscripts but not extensions. Our main product is an extension and thus not supported. However, we also offer a select amount of features as userscripts. 

All these userscripts can be found in [the TornTools script set on GreasyFork](https://greasyfork.org/en/scripts?set=595164). Not every feature exists as userscript. You can always request for us to create those. We only deny those that are simply not possible to exist as userscript without major userscript specific code (like stakeouts and notifications).

#### Someone is telling my [some storage key] is corrupt.
Sometimes something goes wrong which corrupts your storage. Most commonly this happens for 'userdata' or 'torndata'. Try force updating the corrupted storage. This can be done in the options, under 'API' (top navigation), after scrolling down a little bit.

![image](https://github.com/user-attachments/assets/a09e60b6-2d97-4e89-ba6e-db5c225fe127)

#### I use \<insert any mobile browser\>, but it doesn't work as intended

<img width="1065" height="696" alt="image" src="https://github.com/user-attachments/assets/071d76d3-bdaa-4be1-a1b8-ec29a42c7b6e" />

#### One of the developers asks me to do a full data dump. How can I do that?

First, make sure it's an actual developer to ask and only share it in private with them. Data dumps include a lot of data that you might not want to share publicly. Our data dump does exclude your API key, but it still includes all your userdata like battlestats and money on hand. These won't be shared or even used outside of development reasons, but be aware what you are sharing.

1. Open the TornTools settings through the popup.
2. Open the devtools console
  * This can be done by pressing F12.
3. Execute the following command in the console tab:
```js
DebugFunctions.fullDataDump()
```
or when asked explicitly for the alternative for even more information:
```js
DebugFunctions.fullDataDump(false)
```

4. Depending on your download settings, this should download a file automatically. If it doesn't go back to the settings page and finish the download process.

*If you want to expand the list then let one of the developers know.*
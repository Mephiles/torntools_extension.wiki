## Reporting Issues

We generally use [TornTools Discord server](https://discord.gg/ukyK6f6) for any issue reporting, but [TornTools forum thread](https://www.torn.com/forums.php#/p=threads&f=67&t=16243863&b=0&a=0) is a good place too. Before you post that you have any error, please make sure to include the following information:
1. Whether you are on PC or mobile.
2. The browser you are using.
    - On PC, this could be most browser like the following: Google Chrome, Mozilla Firefox, Brave Browser, Opera, etcetera.
    - On mobile, only a few browsers support extensions and it changes every so often so impossible to list.
3. The version of TornTools you are on. "Latest version" is not enough, as it depends per browser and which store you used (example: latest version on Chrome is v7.6, latest version on Firefox is v7.6.1 and latest version on Yandex is v6.26).
    - This can be found by visiting the changelog section in TornTools preferences page.
4. What status is the feature you are having issues with in? Check the Feature Manager section on this page for that.

## Debugging instructions

### Feature Manager

Our feature manager gives an overview of all features configured to run on your current page. It will also show their status:

* green checkmark = OK
* blue question mark = conditions not met (hover for full reason)
* orange cross = disabled in your settings
* red cross = BAD and should show you the error at the top

**Please note that just because the feature manager reports it is OK, doesn't mean that's working as intended.** It just means that no issues occurred in the usual flow. Features often also rely on delayed things or just handle Torn breaking stuff well which could mean that issues are not reported this way.

![image](https://github.com/user-attachments/assets/8a5acf84-40ad-4baf-940e-4502d0d44b61)

![image](https://github.com/user-attachments/assets/3e32b213-ab21-46f1-aff3-b79485a9043f)

#### Configuring the feature manager (should be fine by default, only needed if you changed it)

* Enable " Display running features on every page." (General in Preferences)
* Disable "Only display failed features."
* Disable "Hide disabled features."
* "Hide when there is nothing to display." doesn't matter what's in

![image](https://github.com/user-attachments/assets/b15aed75-a770-4d6c-8abd-a868e2129641)

### Popup

Our popup shows 2 important pieces of information, which you should include in most reports:
* Is there an API error?  
  <img width="539" height="209" alt="image" src="https://github.com/user-attachments/assets/e7da032f-fc13-4354-898a-c21c4c1a62fd" />
* When was the latest sucesfull data update?  
  <img width="539" height="187" alt="image" src="https://github.com/user-attachments/assets/acf6d32b-c8bd-404a-8aa7-b93644f9ed29" />

In case you don't know where you can find the popup, it depends on your browser:
* [Mozilla Firefox](https://support.mozilla.org/en-US/kb/extensions-button)
* [Google Chrome](https://www.pcworld.com/article/693465/how-to-pin-an-extension-to-chromes-toolbar.html) (and derivatives like Microsoft Edge and Brave)

### Console

1. Open the browser's console.
    - This can be done by pressing F12.
2. Look for any logs with red background and red X, like this:
![Sample Error](https://i.imgur.com/qft3BtO.png)
3. Screenshot those logs and post them in the Discord server in #bugs (you can also post them on the TornTools Torn forum thread). **Be sure to censor your API key**, if it is in those screenshots.
Any of our developers may contact you for additional information. **Never provide your API key to anyone.**

#### of the background or popup in Chrome (and deratives)

1. Visit chrome://extensions
2. Enable 'Developer mode' (top right)
3. Click the required view linked under TornTools
    - the background is called 'service worker' here
4. go to step 2. from the general instructions

#### of the background or popup in Firefox

1. Visit about:debugging#/runtime/this-firefox
2. Click 'Inspect' for TornTools
3. go to step 2. from the general instructions

## Configuration

<details>
  <summary>Configuration (v2.3.0 and earlier)</summary>

Changing config options is extremely simple and designed to make customization easier. So if you don't like something **disable it!**

You can change config options by opening the `config.json` file that can be found in the following paths:

<details>
  <summary>Windows</summary>

`~/Documents/Apple Music/config.json`

</details>
<details>
  <summary>MacOS</summary>

`Library/Application Support/apple-music-electron/config.json`

</details>
<details>
  <summary>Linux</summary>

`.config/Apple Music/config.json`

</details>

Once the `config.json` file is opened you'll be greeted with a ton of options followed by `true` or `false` statements, that is how we control the options so if you want to enable or disable something replace it with the `true` or `false` statements accordingly.

## Example:

### Before:

![Before](https://i.imgur.com/K30GuQe.png)

### After:

![After](https://i.imgur.com/FdBncfq.png)

---

Once you have finished configuring the application, restart the application (making sure the taskbar icon is gone) as by default you will have closeButtonMinimize on which means pressing the close button will just hide it.

</details>
<details>
  <summary>Configuration (v2.4.0 and later)</summary>

Configuration on this version is very straightforward. There is by default global shortcuts to open the settings menu, open the wiki and open where your application data is stored (including themes)

- CTRL + ALT + S (Mac: ⌘ + ⌥ + S) -> Opens Settings Menu (Can be configured)
- CTRL + ALT + H (Mac: ⌘ + ⌥ + H) -> Opens our wiki
- CTRL + ALT + C (Mac: ⌘ + ⌥ + C) -> Opens user folder

If you run the settings keybind or you click on your profile:

![profile](https://i.imgur.com/raYCfSH.png)

then click App Settings:

![App Settings](https://i.imgur.com/B6GW21M.png)

or on later versions, it's called Preferences.

All of the previous should have opened a GUI a lot like this:

![this](https://i.imgur.com/63OyTo3.png).

Go through here and configure the application the way you want to, then restart the application (either through the prompt or through the taskbar icon (or close if you disabled closeButtonMinimize)) and your settings should be applied.

</details>

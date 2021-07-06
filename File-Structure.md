

* `Apple Music Electron/`
  * `index.js` | Main File
  * `package.json` | Info for execution/building and has info on required prereqs
  * `resources` | Folder with the brains of the project
    * `applemusic.desktop` | Info for linux distros about application
    * `config.json` | Global Config (its just the default one, it doesn't affect the app)
    * `languages.json` | Collection of language codes for changing regions on Apple Music
    * `css` | Folder with the main CSS files needed for transparency or the macOS Scrollbar
    * `fuctions` | The literal brains
      * `handler` | The instance handlers
      * `init` | The files to initialize the application
      * `load` | The files load the required files/websites
      * `mpris` |
      * `rpc` | Discord Rich Presence
      * `userfiles` | Loads your config.json
      * `win` | Assets for the Windows media controls
      * `CreateBrowserWindow.js` | Creates/spawns the window
      * `CreateNotification.js` | Creates/spawns notifications on song change
      * `GetLocale.js` | Gets locale to change to correct region
      * `InjectFiles.js` | Injects files to make the necessary improvements
    * `icons` | Icons for the various platforms
    * `js` | Folder with the js to inject into the webpage. Used to inject elements or to get music metadata for the notification and/or Discord Rich Presence
    * `themes` | Folder that contains CSS themes 
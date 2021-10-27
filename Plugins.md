<div align="center">
  <b>IMPORTANT: This guide applies to 3.0.0 only.  Version 3.0.0 is still in active development and this page is subject to change.</b>
</div>

<br>
<br>

<b>Table of Contents</b>  
* [Installation](#installation)
  * [Windows](#getting-started-windows)
  * [macOS](#getting-started-macos)
* [Development](#development)
  * [Getting Started](#getting-started-development)
  * [Helper Class](#helper-class)
  * [ipcRenderer Messages](#ipc-messages)
  * [DevTools](#devtools)
  * [Settings](#settings)

<a name="installation"></a><h1>Installation</h1>
<a name="getting-started-windows"></a><h3>Windows</h3>
<ul>
<li>Navigate to <code>%appdata%\AppleMusic</code>
<ul>
<li>This can be done using (Windows Key) + R and entering this path</li>
</ul>
</li>
<li>Create a folder in this directory named <code>plugins</code></li>
<li>Copy the plugins <code>.js</code> files to the new <code>plugins</code> directory</li>
<li>Relaunch Apple Music Electron</li>
</ul>
<a name="getting-started-macos"></a><h3>macOS</h3>
<ul>
<li>
Navigate to <code>~/Library/Application Support/AppleMusic</code>
<ul>
<li>This can be done by opening the Finder, click the <code>Go</code> menu, and select <code>Go to folder...</code></li>
</ul>
</li>
<li>Create a folder in this directory named <code>plugins</code></li>
<li>Copy the plugins <code>.js</code> files to the new <code>plugins</code> directory</li>
<li>Relaunch Apple Music Electron</li>
</ul>

<a name="development"></a><h1>Development</h1>
<a name="getting-started-development"></a><h2>Getting Started</h2>
To get started developing a plugin create a new <code>.js</code> file in the plugins folder.
In this plugin.js file add a comment block to the top of your file in this format, and fill in the information: <br>
<img src="https://i.imgur.com/0ps9tXq.png"/><br>
After that you're good to go!  You can now start developing your plugin, we provide a <a href="#helper-class">helper class</a> with common Apple Music event handlers and functions that can speed up development.  As well as several ipcRenderer messages that can be viewed <a href="#ipc-messages">here</a>.

<h3>Development Resources</h3>
<a href="https://gist.github.com/booploops/b63be94c490a572fdce6cdad9edceffd">Example plugin</a>
<br>
<a href="https://developer.apple.com/documentation/musickitjs">MusicKit JS documentation</a>

<a name="helper-class"></a><h2>Helper Class</h2>

### AMEPluginHelper
The `AMEPluginHelper` class is available with common events and functions to help you develop your plugin, without having to reinvent the wheel.
<br>
More events and functions are being added as development continues, here are the available class methods:
<table>
<thead>
<th>Method</th>
<th>Type</th>
<th>Description</th>
<th>Example</th>
</thead>
<tbody>

<tr>
<td><b>Start</b></td>
<td>Event Handler</td>
<td>Executes once the application and web player has finished loading</td>
<td></td>
</tr>

<tr>
<td><b>OnNavigation</b></td>
<td>Event Handler</td>
<td>Executes when the user navigates different pages of the application or opens context menus</td>
<td></td>
</tr>

<tr>
<td><b>OnPlaybackStateChanged</b></td>
<td>Event Handler</td>
<td>Executes when the playback state has changed (new song, play/pause, etc).  This event is sent the current playback state attributes.
<hr>
<b>Attributes</b>
<table>
<thead>
<th>Key</th>
<th>Value</th>
</thead>
<tbody>

<tr>
<td>
<code>
status
</code>
</td>
<td>
Playback state, play/pause represented as true/false respectivly.
</td>
</tr>

<tr>
<td>
<code>
name
</code>
</td>
<td>
Current songs name
</td>
</tr>

<tr>
<td>
<code>
artwork
</code>
</td>
<td>
MusicKit artwork with <code>width</code>,<code>height</code>, and <code>url</code>
</td>
</tr>

<tr>
<td>
<code>
playParams
</code>
</td>
<td>
Playback paramaters
</td>
</tr>

<tr>
<td>
<code>
albumName
</code>
</td>
<td>
Current song album name
</td>
</tr>

<tr>
<td>
<code>
artistName
</code>
</td>
<td>
Current song artist name
</td>
</tr>

<tr>
<td>
<code>
genreNames
</code>
</td>
<td>
Returns array containing current song genres
</td>
</tr>

<tr>
<td>
<code>
remainingTime
</code>
</td>
<td>
Playback time remaining on current song
</td>
</tr>

<tr>
<td>
<code>
durrationInMillis
</code>
</td>
<td>
Current song playback duration in milliseconds
</td>
</tr>

<tr>
<td>
<code>
startTime
</code>
</td>
<td>
When the current song started playing in milliseconds
</td>
</tr>

<tr>
<td>
<code>
endTime
</code>
</td>
<td>
When the current song ended in milliseconds
</td>
</tr>

</tbody>
</table>
</td>
<td><code>OnPlaybackStateChanged(args = {Attributes: null})</code></td>
</tr>

<tr>
<td><b>OnHide</b></td>
<td>Event Handler</td>
<td>Executes when the app is hidden by the user</td>
<td></td>
</tr>

<tr>
<td><b>AddMenuItem</b></td>
<td>Function</td>
<td>
Adds a menu item entry to the 👤 Profile menu
<hr>
<b>Parameters</b>
<table>
<thead>
<th>Key</th>
<th>Value</th>
</thead>
<tbody>

<tr>
<td>
<code>Text</code>
</td>
<td>
Your menu item entry text
</td>
</tr>

<tr>
<td>
<code>OnClick(event)</code>
</td>
<td>
The onclick function, sends back the event to your function if defined.
</td>
</tr>


</tbody>
</table>
</td>
<td>
<code>this.AddMenuItem({
Text: "My Text",
OnClick: ()=>{ alert("Hello world!") }
})</code>
</td>
</tr>

</tbody>
</table>

<a name="ipc-messages"></a><h2>ipcRenderer Messages</h2>
<table>
<thead>
<th></th>
<th>Description</th>
</thead>
<tbody>

<tr>
<td>
<code>
ipcRenderer.send("minimize")
</code>
</td>
<td>
Minimize the application
</td>
</tr>

<tr>
<td>
<code>
ipcRenderer.send("maximize")
</code>
</td>
<td>
Maximize the application
</td>
</tr>

<tr>
<td>
<code>
ipcRenderer.send("back")
</code>
</td>
<td>
Navigate back a page
</td>
</tr>

<tr>
<td>
<code>
ipcRenderer.send("resize-window", [width], [height])
</code>
</td>
<td>
Resize the window
</td>
</tr>

<tr>
<td>
<code>
ipcRenderer.send("set-miniplayer", [true/false])
</code>
</td>
<td>
Set the mini player
</td>
</tr>

<tr>
<td>
<code>
ipcRenderer.send("alwaysOnTop", [true/false])
</code>
</td>
<td>
Set window to always on top
</td>
</tr>

<tr>
<td>
<code>
ipcRenderer.send("close")
</code>
</td>
<td>
Close the window, respecting the users close window behavior
</td>
</tr>

</tbody>
</table>

<a name="devtools"></a><h2>DevTools</h2>
Go to Preferences > Advanced Settings > Advanced Development Settings and enable DevTools.
<br>
Once relaunched pressing <code>CTRL + SHIFT + I</code> will bring up the DevTools.



<a name="settings"></a><h2>Interacting with our electron-store instance</h2>
<details>
<summary>From the main process</summary>

***

`app.cfg.get(item[, defaultValue])`
* `item` String - The value you want to get from the config
* `defaultValue` Bool (Optional) - Gets the default value of an item if the config doesn't exist

Fetches a value from the configuration.

***

`app.cfg.set(key, value)`
* `key` String - The configuration value you are aiming to change (I.e. `general.discordRPC`)
* `value` Any - The value you wish to set the config value to. (Must be JSON serializable)

Sets a value from the electron-store configuration.

***

`app.cfg.store`
Fetches the entire electron-store configuration

***

Read more about what you can do by reading the [electron-store documentation](https://github.com/sindresorhus/electron-store#instance).
</details>

<details>
<summary>From the renderer process</summary>

***

`ipcRenderer.invoke('getStoreValue', item[, defaultValue])`
* `item` String - The value you want to get from the config
* `defaultValue` Bool (Optional) - Gets the default value of an item if the config doesn't exist

Fetches a value from the configuration.

***

`ipcRenderer.invoke('setStoreValue', key, value)`
* `key` String - The configuration value you are aiming to change (I.e. `general.discordRPC`)
* `value` Any - The value you wish to set the config value to. (Must be JSON serializable)

Sets a configuration value

***

`ipcRenderer.sendSync('getStore')`

Fetches the entire electron-store configuration.

***

`ipcRenderer.sendSync('setStore', store)`
* `store` Object - The updated store that you want to set the electron-store configuration to

</details>

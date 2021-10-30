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

### Development Resources

* [Example Plugin](https://gist.github.com/booploops/b63be94c490a572fdce6cdad9edceffd)
* [MusicKit JS documentation](https://developer.apple.com/documentation/musickitjs)
* [Apple Music Electron Developer Documentation](https://github.com/Apple-Music-Electron/Apple-Music-Electron/wiki/Developer-Documentation)

<a name="helper-class"></a><h2>Helper Class</h2>

### AMEPluginHelper
The `AMEPluginHelper` class is available with common events and functions to help you develop your plugin, without having to reinvent the wheel.
<br>
More events and functions are being added as development continues, view the full developer documentation [here](https://github.com/Apple-Music-Electron/Apple-Music-Electron/wiki/Developer-Documentation).

<a name="devtools"></a><h2>DevTools</h2>
Go to Preferences > Advanced Settings > Advanced Development Settings and enable DevTools.
<br>
Once relaunched pressing <code>CTRL + SHIFT + I</code> will bring up the DevTools.

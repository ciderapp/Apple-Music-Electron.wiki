## How to compile Apple Music Electron
For most platforms, this is extremely straightforward as it only requires **1** simple CLI command to get it up and running.

Run the command associated with your platform below to compile but if that doesn't work continue reading.

### Requirements:
* [Node.js](https://nodejs.org/) (13+ preferably.)
* [yarn](https://www.npmjs.com/package/yarn) (_optional but recommended_)
* [Git](https://git-scm.com/)
* [windows-build-tools](https://www.npmjs.com/package/windows-build-tools) (_If on Windows. Should be installed with Node.js install but install this if you are having errors saying you do not have Visual Studio or VS19_)

* [![Apple Music](https://img.shields.io/badge/Apple_Music_Account-9933CC?style=flat&logo=apple-music&logoColor=white)](https://www.apple.com/apple-music/)
* Simple Command Line Knowledge
* Code Editor/IDE (_optional but recommended if you intend on editing files_)

Once you have those items on your machine, enter the command below. If you run into any compilation issues, please create an [issue](https://github.com/Apple-Music-Electron/Apple-Music-Electron/issues/new?assignees=&labels=compiling+bug&template=bug_report.md&title=[BUG]+).
<br />

## Instructions

<details>
  <summary>macOS / Linux</summary>
Please run the commands below via your terminal:

```
git clone --recursive https://github.com/Apple-Music-Electron/Apple-Music-Electron.git
cd Apple-Music-Electron
yarn install
yarn dist
```

After you compile your app, it should be in the source directory inside the `dist` folder.

> _If using `npm` only, replace the yarn commands with `npm i` and `npm run dist`_

***
</details>

<details>
  <summary>Windows 10/11</summary>

Please run the command below via Powershell:

```
git clone --recursive https://github.com/Apple-Music-Electron/Apple-Music-Electron.git; cd Apple-Music-Electron; yarn install; yarn postinstall; yarn dist
```

After you compile your app, it should be in the source directory inside the `dist` folder.

> _If using `npm` only, replace the yarn commands with `npm i` and `npm run dist`_
***

</details>






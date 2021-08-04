## How to compile Apple Music Electron
For most platforms, this is extremely straightforward as it only requires ~~3~~ **1** simple CLI commands to get it up and running.

Run the command below to compile but if that doesn't work continue reading.

### Requirements:
* [Node.JS](https://nodejs.org/) (13+ preferably.)
* [yarn](https://www.npmjs.com/package/yarn) (_optional but recommended_)
* [Visual Studio](https://visualstudio.microsoft.com/) ![Windows 10](https://img.shields.io/badge/Windows_Only-0078D6?style=flat&logo=windows&logoColor=white)
* [Git](https://git-scm.com/) ![Windows 10](https://img.shields.io/badge/Windows_Only-0078D6?style=flat&logo=windows&logoColor=white)
* Simple Command Line Knowledge
* ![Apple Music](https://img.shields.io/badge/Apple_Music_Account-9933CC?style=flat&logo=apple-music&logoColor=white)

Once you have those items on your machine, enter the command below. However, if you run into compilation issues please report them in [Issues](https://github.com/cryptofyre/Apple-Music-Electron/issues)
<br />
<br />
<br />
<br />

### Instructions 

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)![macOS](https://img.shields.io/badge/macOS-000000?style=flat&logo=macos&logoColor=white)
<details>
  <summary></summary>
Please run the commands below via your terminal:

```
git clone --recursive https://github.com/Apple-Music-Electron/Apple-Music-Electron.git
cd Apple-Music-Electron
yarn install
yarn dist
```

After you compile your app, it should be in the source directory inside the `dist` folder.

_If using `npm` only, replace the yarn commands with `npm i` and `npm run dist`_

***
</details>

![Windows 10](https://img.shields.io/badge/Windows-0078D6?style=flat&logo=windows&logoColor=white)
<details>
  <summary></summary>

Please run the command below via Powershell:

```
git clone --recursive https://github.com/Apple-Music-Electron/Apple-Music-Electron.git; cd Apple-Music-Electron; yarn install; yarn postinstall; yarn dist
```

After you compile your app, it should be in the source directory inside the `dist` folder.

_If using `npm` only, replace the yarn commands with `npm i` and `npm run dist`_
***

</details>






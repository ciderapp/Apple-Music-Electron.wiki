### Interacting with our electron-store instance
<details>
<summary>From the main process</summary>

***

`app.cfg.get(item[, defaultValue])` [**Function**]
* `item` String - The value you want to get from the config
* `defaultValue` Bool (Optional) - Gets the default value of an item if the config doesn't exist

Fetches a value from the configuration.

***

`app.cfg.set(key, value)` [**Function**]
* `key` String - The configuration value you are aiming to change (I.e. `general.discordRPC`)
* `value` Any - The value you wish to set the config value to. (Must be JSON serializable)

Sets a value from the electron-store configuration.

***

`app.cfg.store` [**Function**]

Fetches the entire electron-store configuration

***

Read more about what you can do by reading the [electron-store documentation](https://github.com/sindresorhus/electron-store#instance).
</details>

<details>
<summary>From the renderer process</summary>

***

`ipcRenderer.invoke('getStoreValue', item[, defaultValue])` [**Function**]
* `item` String - The value you want to get from the config
* `defaultValue` Bool (Optional) - Gets the default value of an item if the config doesn't exist

Fetches a value from the configuration.

***

`ipcRenderer.invoke('setStoreValue', key, value)` [**Function**]
* `key` String - The configuration value you are aiming to change (I.e. `general.discordRPC`)
* `value` Any - The value you wish to set the config value to. (Must be JSON serializable)

Sets a configuration value

***

`ipcRenderer.sendSync('getStore')` [**Function**]

Fetches the entire electron-store configuration.

***

`ipcRenderer.sendSync('setStore', store)` [**Function**]
* `store` Object - The updated store that you want to set the electron-store configuration to

</details>
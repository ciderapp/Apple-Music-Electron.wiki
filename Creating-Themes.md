<details>
  <summary>How to create themes for Apple Music Electron</summary>

Themes are very straightforward, if you have any knowledge in CSS you will find this process easy. Just find your application path using [this FAQ](https://github.com/Apple-Music-Electron/Apple-Music-Electron/wiki/FAQs#3-how-to-find-the-application-data-directory).

In this directory, you can find all the information you need. If you go into the `themes` directory, you can find all the themes that are currently downloaded on your installation, these are all cloned from [here](https://github.com/Apple-Music-Electron/Apple-Music-Electron-Themes) everytime you check the `overwriteThemes` in the advanced category in the settings. **If you are developing themes, do not check this as it will wipe your themes directory**.

Use the `Template.css` file in that directory and the existing themes to design your own. Once you've created the file and have defined the base metadata:
```css
/*
 * @name ThemeName
 * @author YouName (GitHub Link)
 * @description A good description
*/
```
If you restart the app, the theme name should appear in the themes list found in the visual category, select it and restart and your theme will be applied.

#### Requirements for Merging
*If you wish to get your theme on the main repository for the application, you will need to complete the following in order for it to be accepted.*
- Provide metadata tags with correct information with a clear description.
- Provide support for any transparency (Using `--transparency`)
- Provide clear support for light/dark mode (I.e. using `prefers-color-scheme:dark`). Ideally, we would like support for both light and dark mode.
- Provide a good-looking theme. 
- The theme should work correctly on any hardware and should not be dependent on any modules and/or elements of an operating system.
- The theme should not be plagiarized or copied without crediting the author.
- Have screenshots of the theme provided in the Pull Request.

Once you are done open a [Pull Request](https://github.com/Apple-Music-Electron/Apple-Music-Electron-Themes/pulls).

If you have any further additions that you wish to add to the application that are not themes, take a look at our [contributing guide](https://github.com/Apple-Music-Electron/Apple-Music-Electron/wiki/Contributing).
</details>

<details>
  <summary>How to create plugins for Apple Music Electron</summary>

(Coming Soon)
</details>
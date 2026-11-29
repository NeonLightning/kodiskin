# Terminal 80

Terminal 80 is a dark Kodi skin with VGA text, terminal backgrounds, and phosphor-green, amber, ice-blue, and violet color palettes. Media Info 2 is the default video library view.

![Terminal 80 Media Info 2 view with a fictional movie library](extras/screenshots/movies.jpg)

![Terminal 80 Settings dashboard in Phosphor Green, Amber, Ice Blue, and Violet](extras/screenshots/color-schemes.png)

## Live Terminal background

In **Skin Settings → Background**, check **Live Terminal** to override your selected static background. Kodi offers to install the companion service from the NeonLightning Repository the first time you select it. The service generates fast, fictional terminal action and a changing status panel. Uncheck the option to return to your selected background.

## Build an installable skin

Run `python3 scripts/build_skin.py` to validate the XML and package the current `addon.xml` version as `skin.terminal80-<version>.zip`. The ZIP contains the current skin source and assets under a `skin.terminal80/` folder; previous ZIPs are excluded.

For the next release, run `python3 scripts/build_skin.py --bump-patch --note "Describe the changes"`. This increments the patch version in `addon.xml`, appends the note to `changelog.txt`, and builds the new ZIP. Commit the source changes in kodiskin and the release ZIP in neonlightning.github.io/repo.

## Upstream attribution

Original skin: **Eminence 2.0** by **jurialmunkey**.
Upstream repository: https://github.com/jurialmunkey/skin.eminence.2

The upstream work is licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported (CC BY-NC-SA 3.0)**. This derivative is distributed under the same license. See `LICENSE.txt` for the upstream license notice and the upstream repository for full attribution and source history.

Terminal 80 visual assets and modifications are provided as a non-commercial derivative. The unmodified PxPlus IBM VGA 9x16 font is from VileR's [Ultimate Oldschool PC Font Pack](https://int10h.org/oldschool-pc-fonts/) and is distributed separately under CC BY-SA 4.0. See [the font license](fonts/OLDSCHOOL-PC-FONTS-LICENSE.txt).

# Installation and testing

## Current distribution

This repository currently contains Luau source code, not a packaged `.rbxm` or `.rbxmx` plugin. Do not place the file into a live game as a normal Script: it uses the Roblox Studio `plugin` API and must run in plugin context.

## Test workflow

1. Clone or download the repository.
2. Open `src/AnimStudioPro.plugin.lua` in your editor.
3. Use Roblox Studio's plugin-development workflow to create a plugin Script and transfer the source into it.
4. Save/test the plugin using the plugin workflow supported by your Roblox Studio version.
5. Open a test place, select a character Model containing a `Humanoid`, and open AnimStudio Pro from the Plugins toolbar.
6. Click **Detectar personaje seleccionado**.

Always test in a separate place file before using the plugin in an important project.

## Not yet included

A ready-to-install plugin model, automatic installer, and video-to-motion processor are not included in version 0.1.0.

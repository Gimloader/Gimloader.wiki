## Plugin Headers

At the top of your plugin you should include a jsdoc comment to give Gimloader some information about the plugin. This isn't mandatory, to keep compatibility with window.stores mods, but it is heavily recommended. Here is an example with all the possible fields:

```javascript
/**
 * @name Plugin Name
 * @description A description of the plugin
 * @author Your Name
 * @version 1.0.0
 * @reloadRequired true
 * @downloadUrl https://raw.githubusercontent.com/YourName/YourRepo/main/YourPlugin.js
 * @needsLib SomeLibrary
 * @needsLib SomeOtherLibrary | https://raw.githubusercontent.com/YourName/YourRepo/main/YourLibrary.js
 * @optionalLib SomeOptionalLib
 * @hasSettings true
 * @isLibrary false
 */
```

The fields are as follows:

- `name`: The name of the plugin. This is displayed in the plugin list, and will the the name of the file generated with the [build tools](./buildTools.md). Plugins must have unique names.
- `description`: A description of the plugin. This is displayed in the plugin list.
- `author`: The author of the plugin. This is displayed in the plugin list.
- `version`: The version of the plugin. This is optional, and has no effect on the plugin. Is displayed in the plugin list.
- `reloadRequired`: Whether or not the plugin requires a reload to take effect. This is optional, and defaults to false. If set to true, the user will be prompted to reload their page when the plugin is enabled.
- `downloadUrl`: A URL to download the raw plugin from, typically from a Github repo. Without this, the option to check for updates for the plugin will not be available.
- `needsLib`: Indicates that a plugin needs a library present to work. This should be in the format `[libraryName]` or `[libraryName] | [libraryDownloadUrl]`. This header can appear multiple times.
- `optionalLib`: Same as needsLib, but the plugin will still run without the library installed.
- `hasSettings`: Informs Gimloader whether this plugin exports an openSettingsMenu function. This is not required to have a settings menu, but it will inform the user that one exists when the plugin is disabled.
- `isLibrary`: Whether or not this is a library.

## Library Headers

Libraries have the same headers as plugins, except they are unable to use the reloadRequired, needsLib and optionalLib fields. Additionally, libraries must have the isLibrary header set to true.
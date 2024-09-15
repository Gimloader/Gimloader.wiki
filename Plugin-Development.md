# Plugin Development

## Plugin Structure

Plugins should start with a jsdoc comment that looks like this to give some information about the plugin (more info [here](https://github.com/TheLazySquid/Gimloader/wiki/Plugin-Headers)).

```javascript
/**
 * @name Plugin Name
 * @description A description of the plugin
 * @author Your Name
 */
```

If your plugin requires cleanup when turned off please export a function called onStop. Similarly, if you want your plugin to have a settings button in the plugin menu export an openSettingsMenu function to be called when the settings button is clicked.

```javascript
export function onStop() {
  // clean up whatever you need to here
}

export function openSettingsMenu() {
  alert("Settings menu opened")
}
```

## Library Structure

Libraries are the same as plugins, but they require @isLibrary at the top and do not recognize the openSettingsMenu function.

## API

The api reference can be found [here](https://github.com/TheLazySquid/Gimloader/wiki/Plugin-API).

## Build Tools

Gimloader provides an easy way to build more complex plugins. Find more information [here](https://github.com/TheLazySquid/Gimloader/wiki/Build-Tools).

## Types

When using gimloader for a project, toss this somewhere in your project to get types for the api:

```typescript
When using gimloader for a project, run `npm i -D @types/gimloader@github:TheLazySquid/Gimloader` to get types for the api.
```
# Plugin API

Here all the functionality of the plugin api, all params are displayed

## Plugin API

### `onPress = (params) => void`

This function fire when user click the button, this is the main piece of code to trigger something to happen, you can put anything here to trigger. 

#### `params: Object`

| name | Type | Description |
| :--- | :----: | :--- |
| config | `object` | see [`config`](#config-object) example bellow   |
| icon | `string` | Icon string e.g "on" or "default" |
| keyIndex | `number` | The current index of key this plugin is assigned |
| plugin | `string` | Your plugin name as seen by webdeck
| setIcon | `fn(string)` | see [`setIcon`](#seticon-fnstring--void) example bellow.
| title | `string` | Subtitle given to you plugin.

#### `config: Object`

The config is an object, and value can be set via the App controller. Example:

```tsx
export const onPress = ({ config }) => {
    if(config.myText) alert(config.myText);
    else alert("no text provided");
};

export const App = ({ config, setConfig }) => {
   return <input onChange={(e) => setConfig({ myText: e.target.value }) } value={config.myText|| ""} />
};
```

#### `setIcon: fn(string) => void`

This function set an icon conditional. This can be useful for sync action or toggle plugins.** This requires icon to be configured** in [`manifest`](##manifest--object), see manifest section bellow

### `App = ({ config, setConfig }) => JSX`

### `manifest = Object`

### `init = (config, deck) => function`

### `onPressDown = (config) => void`

### `onPressUp = (config) => void`
# Plugin API

Here all the functionality of the plugin api, all params are displayed

## Plugin API

### `onPress = ({ config, setIcon }) => void`

This function fire when user click the button, this is the main piece of code to trigger something to happen, you can put anything here to trigger. 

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

This function set an icon conditional. This can be useful for sync action or toggle plugins.** This requires icon to be configured** in [manifest](#manifest), see manifest section bellow

### `App = ({ config, setConfig }) => JSX`

### `manifest = Object`

### `init = (config, deck) => function`

### `onPressDown = (config) => void`

### `onPressUp = (config) => void`